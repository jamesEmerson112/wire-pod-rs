# Patch notes

What changed in wire-pod-rs, newest first. The repo has no version numbers yet, so each entry is dated. The full plan and every finding behind these notes are in `docs/translation.md`.

## 2026-09-30: battery fixes from the soak

### Fixed

- A FULL battery reading below 3.9 V is now ignored. Right after a deep drain the robot's firmware can report FULL on an empty battery, and the energy estimate had taken that as a full charge. A real full charge reads 4.00 to 4.06 V.
- When the robot leaves the charger reading below 3.9 V, the trip now starts from the lower of the estimate and that voltage.
- A docking voltage now teaches the runtime a quarter of the way toward what it observed, instead of half. One high reading had moved the learned runtime from 17 to 27 minutes.
- The energy trigger now retries a drive home that did not reach the charger on the next poll, 30 seconds later, with no cooldown and no give-up. With the Go watchdog's 10-minute cooldown, one failed search for the charger let the robot die. The trigger stands down once his low-battery flag rises, because his own emergency behaviour takes over at that point.
- The mDNS registration loop and the browse loop now each keep one daemon for their whole life. Building a new daemon every 30 seconds, as Go builds a new zeroconf server, leaked about 116 Windows handles an hour in mdns-sd 0.11.5. After the fix the count held flat.

### Known issues

- The HTTP/2 connection to the robot is sometimes torn down with `ResourceExhausted: h2 protocol error`, which ends a drive home in progress. It has turned an on-time low-energy warning into a dead robot. The cause is not confirmed yet, and it is the first thing to fix before the cutover.
- The robot's port-80 heartbeat connections stay open after he reboots without closing them, and nothing times them out.

### Setting

- Raising `gohome_percent` from the default 25 to 40 leaves about seven minutes before the low-battery flag, which is room for two searches for the charger.

## 2026-09-28: the energy estimate, the first deploy, and the web interface moves in

### Added

- The server keeps an estimate of the robot's remaining energy. On this firmware the reported battery voltage does not change while he is off the charger, so a voltage-based watchdog, Go's included, cannot see him drain. The estimate is 100% at a full charge and 0% when his low-battery flag rises, which still leaves about four minutes before he shuts down. It falls at a learned runtime off the charger and refills at a learned charge time on it. The runtime starts at 20 minutes and is learned from his low-battery flag and from the voltage he reports on docking. The charge time starts at 60 minutes and is learned from his FULL reading. The model is saved per robot in `energy.json` at the root of the data directory, which the Go server never reads, so a rollback is unaffected.
- `GET /api-energy?serial=<esn>` answers the estimate as JSON, with the watchdog's `gohome_percent` beside it. It never contacts the robot and never resets the idle timer.
- The battery watchdog sends the robot home when the estimate reaches `gohome_percent`. The voltage trigger stays exactly as Go has it. A voltage of 0, which a robot switched on off the charger reports until he first docks, now only disables the voltage trigger, so the energy trigger still works.
- The home page and the dashboard show the energy estimate in place of the voltage-based percentage. Against a server without `/api-energy`, such as Go, they fall back to the voltage.
- The dashboard's navigation panel draws a small copy of the robot's live nav map.
- Every authored element of the web pages carries a `data-testid` attribute, in the scheme set out in `docs/frontend-testids.md`. Nothing a user sees changes.

### Changed

- The web interface is now this repo's own source, in `frontend/`. It is no longer synced from the Go fork, and `cargo xtask sync-assets` no longer touches it.
- `scripts/deploy-windows.ps1` copies `frontend/` over the install's `webroot` and keeps Go's copy as `webroot-go`. `-WebrootOnly` copies only the web interface and leaves the running server alone, and `-SkipWebroot` leaves the web interface alone.
- The deploy script retries the copy over the server binary for up to ten seconds, because Windows can take a moment to release a stopped process's file.
- Connecting to the robot now gives up after 20 seconds, as grpc-go does, and the connect-time battery check has the same limit. The battery watchdog bounds each poll at five seconds, so one robot that stops answering can no longer stall it for every robot.
- The battery watchdog queues its control request before waiting on the control stream, which saves about a second. It also prints errors in Go's `rpc error: code = ... desc = ...` form.
- Nav maps that the robot's gateway cuts short are counted apart from malformed ones. The gateway can send the end of a map before its last batches of quads under load, and nothing on the wire allows the missing quads to be recovered.

### Tested

- The Rust build was installed over the Go server for the first time. The tray, voice commands and the robot's connection all worked over the same address and ports.
- A 24-hour soak followed. The server answered all 26 hourly checks, its memory held flat at 664 to 672 MB, and mDNS resolved in every check. The soak found the handle leak and the battery problems fixed on 2026-09-30.

## 2026-09-27: the first full robot session

### Tested

- The robot found the server over mDNS on his own. "What time is it" and "go home" were transcribed and matched, `goToPose` and `lookAroundInPlace` ran, and the nav map feed worked.

### Fixed

- When a second viewer opens the camera stream, the first viewer's feed now closes before the new viewer turns the camera on. Before, the old feed closed late and turned the camera off under the new viewer.
- The log ring takes debug lines and above but no trace lines, since Go has no trace level. The dashboard's protocol probe had filled the ring with trace lines.

## 2026-09-26: the Windows tray and packaging

### Added

- The Windows tray, translated from the WirePod wrapper. It has Go's icon, menu (Quit, Web Interface, Config Folder, Run On Startup and About), tooltips, single-instance check, crash dump and `-d` flag. It calls Win32 directly where Go uses getlantern/systray and ncruces/zenity.
- A `tray` Cargo feature builds `chipper.exe` as a Windows GUI program, so a bare `chipper` or `chipper -d` starts the tray, as the Start menu and the Run key launch it. The five tray icons and a Common Controls 6 manifest are embedded in the binary.
- Warnings and errors that Go shows as a message box in its packaged build now do the same here.
- `scripts/gate-packaged.sh` lints and builds the configuration that ships, with the Vosk engine and the tray, which CI cannot build.
- `scripts/deploy-windows.ps1` swaps the Rust build in over the installed Go binary, keeping Go as `chipper-go.exe`, and `-Rollback` swaps it back. It stops the server only by a PID it has checked, never by name, because the development server has the same name.

### Changed

- `serve` is split into an init step and a start step so the tray can drive it. It reads `WEBSERVER_PORT` and keeps running when port 80 is already taken.
- The log ring takes every level of wire-pod's own lines, as Go's does. Before, the filter dropped debug lines before they reached the ring. `LOG_FILE` is honoured.
- The jdocs pinger's mDNS browse is on, so the server follows a robot whose IP address has changed.
- `ApiConfig`, `BotInfo` and `Env` no longer print keys in their debug output.
- A file rename that Windows refuses is retried for about a second instead of 14 ms, so a virus scanner holding the file no longer costs a write.

## 2026-09-25: motion, state and map logging

### Added

- Every motion call logs its round trip and the robot's decoded answer at debug level. The transport reports success whether or not he moved, so only the decoded answer shows whether he obeyed.
- Go opens an event stream when it connects to the robot, filtered to `stimulation_info`, and never reads it. This port opens that stream filtered to `robot_state` instead and reads it. It logs urgent changes, and whether he moved after a motion call.
- Every behaviour-control grant and release is logged, and so is the battery watchdog's drive home.
- A nav map page at `/navmap` and a snapshot route at `/api-navmap/snapshot`, which answer the robot's latest map with every quad's position reconstructed. The map feed runs only while something keeps polling.
- Two Lua functions with no Go counterpart, `goToPose` and `lookAroundInPlace`. They return the robot's decoded answer, and a `goToPose` that times out cancels its queued action.
- `docs/robot-api.md` gained a section on how the robot maps, localizes and plans.

## 2026-09-20: voice, Lua and setup, and the translation is complete

### Added

- The voice pipeline: audio decoding for Ogg-Opus and raw PCM, voice activity detection, the Vosk speech engine behind the `stt-vosk` feature, intent matching with parameter extraction, behaviour control, and the three request processors.
- The Lua host, on mlua with Lua 5.1. `/api-lua/run_script` runs a script on the robot, and a custom intent runs the script attached to it.
- Setup: the web UI can generate the certificate pair and the server config, and `/api-ssh/setup` can push a robot through onboarding.
- `docs/robot-api.md` and `docs/robot-api.html`, a reference for what the robot exposes, read out of the WireOS sources.

### Not translated, by decision

- The LLM and knowledge-graph features. A voice command the intent list does not match reaches `intent_system_unmatched`.
- The five speech engines other than Vosk: Coqui, Leopard, Whisper over the network, whisper.cpp and Houndify.
- Go's `.so` plugin loader, which Rust cannot load from. The Lua host is the extension path.
- Bluetooth onboarding, which is deferred. The Go server's Windows build stubs it out as well.

With this, every one of the 9,309 Go lines in scope is in Rust, out of 12,130 in the `chipper` module.

## 2026-09-19: the plan reset, the listener and the web UI

### Changed

- The project switched to a file-by-file translation of the Go server. The older phased plan is kept in `docs/archive/` for reference.

### Added

- One TLS listener, offering HTTP/2 and HTTP/1.1, serves the chipper, jdocs and token gRPC services and the `/ok` and `/ok:80` routes. It replaces Go's cmux. mDNS advertises the server as `escapepod`, and `chipper serve` starts it all.
- The whole web UI runs on the Rust server: every page, all 22 `/api` routes and all 45 `/api-sdk` routes, the static mounts, the camera stream, the battery watchdog and the idle sweeper. It was compared side by side with the Go server.
- `serve --web-only` runs only the web UI, beside a running Go server.
- Weather is translated.

### Tested

- The robot completed TLS with the Rust listener, read his jdocs, and held his heartbeat on port 80.

## 2026-08-19 to 2026-09-18: groundwork

- The workspace, with the protos vendored byte-identically from the Go module cache, the runtime assets vendored from the Go repo, and spikes for the TLS listener, the audio filters and Vosk.
- The core state layer: Go-compatible JSON encoding and decoding, float and time formatting, atomic file writes, the config file, the jdocs store, session certificates, the SDK ini file, the token stores and the robot's JWT.
- The SDK-app trial, which serves the dashboard routes on `127.0.0.1:18080` beside the Go server, with a script that compares their answers.

This work came from an earlier plan that aimed at byte-exact parity with Go. It stays on master, and everything above builds on it.
