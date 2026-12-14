# WiFi Commander 2.1.0

Windows desktop utility for Android ADB-over-Wi-Fi and scrcpy.

## Wireless ADB setup

- Put the phone and PC on the same Wi-Fi network.
- Android 11+: enable Developer options → Wireless debugging.
- To pair this PC, choose **Pair device with pairing code** on Android, then enter the phone IP, the displayed pairing port and six-digit code in WiFi Commander.
- Pairing port and connection port are different. After pairing, use **AUTO-DISCOVER**; ADB mDNS provides the current dynamic TLS connection port. You can also enter the connection IP and port shown on the main Wireless debugging screen.
- Older Android devices can use USB setup to enable classic ADB TCP mode on port 5555.

ADB discovery checks mDNS, existing ADB connections, the local ARP table and classic ADB ports on responsive local hosts. Android's random TLS connection port is advertised through mDNS; it cannot be reliably guessed by scanning arbitrary ports. The device must be paired/authorized.

## Screen tools

- **Record 10s** uses scrcpy's video stream and writes the MP4 directly to the laptop. No recording file is created on the phone.
- **SCRCPY WINDOW** launches a normal visible scrcpy window for live display and control.
- Volume is set through Android's media-session command with a key-event fallback.

## Required tools

Place the official Android Platform Tools files (adb.exe and its required DLLs) and the complete Windows scrcpy release files (scrcpy.exe, its server file and DLLs) in the `tools/` folder. Alternatively, install adb and scrcpy and make them available on Windows PATH. The uploaded source archive does not bundle these third-party binaries.

## Build

Run `npm install`, then `npm run build`. GitHub Actions is configured in the source archive to build the Windows NSIS installer on pushes and publish it when a `v*` tag is pushed.
