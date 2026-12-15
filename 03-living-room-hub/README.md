# 03 · Living Room Hub: Home Assistant, a Native iPad App & a Camera Monitor

> **Status: working, in daily use.** Next: a night mode and confirming the TV's HDMI input commands (see [What's next](#whats-next)).

A wall-style control panel for my living room, built from an iPad Air that Apple stopped updating in 2019. It controls the lights, the TV and a Fire TV Stick, and shows the security cameras. Behind it is Home Assistant on my always-on Raspberry Pi, plus a second Pi that drives the camera monitor.

| Home screen | TV remote |
|---|---|
| ![Home screen: the living room drawn from above, with glowing lights](images/home.png) | ![TV remote page with a round arrow pad, inputs and apps](images/tv-remote.png) |

_Screenshots use sample data._

## Why I built it

I wanted one place on the wall to run the room, and I had an old iPad that can't install modern apps. My Home Assistant ran on the homelab server, which is off most of the time, so the smart home went down with it. This project fixed that and let me practice what I don't get to at work: native iOS development, home automation, working with APIs, and running services across network segments.

## Architecture

```
                      iPad Air (iOS 12) · Living Room Hub app
                 ┌────────────────────┴───────────────────────┐
         REST API + token                             HTTP API + token
                 │                                            │
   Raspberry Pi 4 (always on, homelab network)    Raspberry Pi 5 (IoT network)
    └── Home Assistant (Docker)                    ├── mpv: cameras full screen on the wall monitor
          ├── Android TV Remote ─▶ Google TV        ├── watchdog: keeps the picture live
          ├── Android Debug Bridge ─▶ Fire TV Stick └── control API: switch cameras, live feed
          └── TP-Link ─▶ 2 light switches                     │
                                                         RTSP ─▶ 3 security cameras
```

**Design choices**
- **Home Assistant moved to the always-on Pi** (Docker, host networking), next to my other always-on services, so the smart home survives the server being off.
- **Home Assistant does the device work; the app is only a front end.** Swapping a device means changing Home Assistant, not the app.
- **Cameras don't go through Home Assistant.** The Pi already showing them serves a small authenticated API instead, so there's no second copy of the video stream when nobody's watching.
- **Devices stay on the IoT network.** Home Assistant on the homelab network reaches into it; the IoT devices don't need access back.

## What I did

### Home Assistant on the Pi
- Moved Home Assistant from a VM on the server to Docker on the always-on Raspberry Pi.
- Added the TV (Android TV Remote and Google Cast), the Fire TV Stick (ADB, after turning on developer debugging on the stick) and two TP-Link light switches.
- Created a long-lived access token for the iPad, kept out of Git.

### A native app for a 2013 iPad
- **Stuck on iOS 12:** no SwiftUI, no async/await, no SF Symbols and no built-in WebSocket. I used UIKit, drew every icon and the whole room in code, and polled the REST API every 2 seconds with optimistic updates so taps feel instant.
- **Current Xcode won't run apps on iOS 12.** I sign a Release build with my paid developer account and install it with Apple Configurator's command-line tool. One script builds, numbers and installs each version.
- **Floor-plan home screen:** the room is drawn from above, turned so the TV is at the top, as seen from the couch. Tap a light to switch it, hold for brightness. Each lamp casts a glow that matches its real brightness. Lighting images are painted once, and dimming only changes their opacity, so it stays smooth on old hardware.
- **Full TV remote:** arrow pad, volume and channel, a channel keypad, HDMI inputs, apps and power for both the TV and the Fire Stick. One "NBA" button turns on the TV, wakes the Fire Stick, switches input and opens the NBA app, since the TV's own app stutters.
- **Design:** I mocked up the screens with an image generator, then rebuilt them as real controls, fixing what the AI got wrong (duplicate buttons, an extra chair).

### Camera monitor
- The wall monitor is a Pi 5 playing a camera feed full screen. Over Wi-Fi it slowly fell seconds behind live. I wrote a watchdog that measures the delay, briefly speeds up playback to catch up, reloads the stream if it freezes, and shows the last frame during an outage instead of a black screen.
- Added a small token-protected API so the iPad can switch cameras and show a live 10 fps feed, only while its camera page is open. Camera logins stay on the Pi in a root-only file and never leave it.
- Install and update scripts test the new version and roll back automatically if it doesn't start.

## Problems I hit and how I fixed them

| Symptom | Cause | Fix |
|---|---|---|
| Xcode: "iOS 12.5.7 is not supported" | Current Xcode dropped running on iOS 12 | Sign a Release build and install it with Apple Configurator's `cfgutil` |
| "Invalid flow specified" adding the discovered TV | The discovery card's setup didn't start | Add the Android TV Remote integration manually and pair with the code on the TV |
| Fire Stick wouldn't connect | ADB debugging off, then an unaccepted prompt | Turn on ADB debugging, accept "Allow USB debugging?" on the TV |
| Camera monitor drifted seconds behind live | Wi-Fi hiccups pile up video in the socket buffer, and the player never drains it | Measure the backlog and play at 1.5× until it's gone; reload only if it freezes |
| Fire Stick play/pause did nothing | Home Assistant has no name for that key | Send Android's raw key code (`input keyevent 85`) |
| HDMI buttons didn't switch inputs | Each TV brand uses its own input service | Found the TV's input app in Home Assistant's history and switched to that brand's input links (being tested) |
| New build installed but the old app showed | The old copy was still open | Close it fully after installing; each build now has a unique number to check |

## What I learned
- **Old hardware is a real constraint.** Picking frameworks by what the device supports, and keeping animations cheap, mattered more than the newest APIs.
- **Read the source when the docs run out.** Key names and launch behaviour came from the open-source libraries Home Assistant uses.
- **Use the data you already have.** Home Assistant's history showed which input app the TV really used, which beat guessing.
- **Keep secrets where they're used.** Tokens live in a file Git ignores; camera logins never leave the Pi.
- **Build in a way back.** Automatic rollback made it safe to update the camera Pi while it was in use.

## What's next
- Confirm the HDMI and Live TV commands on this TV model.
- Night mode: dim to a clock after a few minutes, wake with a tap.
- Monitor the camera Pi in Uptime Kuma, and give it a proper name and DNS record.
- Move the always-on Pi to an SSD, since Home Assistant's database writes wear out SD cards.

## Skills demonstrated
Swift / UIKit (iOS 12) · Xcode code signing & provisioning · Apple Configurator · Home Assistant (REST API, integrations) · Android TV & ADB · Docker · Raspberry Pi · Python (systemd service, HTTP API, video pipeline with mpv/ffmpeg) · RTSP · VLAN / IoT network segmentation · secrets hygiene · troubleshooting
