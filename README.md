# Moto G Play (2026) PC Webcam

A lightweight Python wrapper around **ADB** and **scrcpy** that turns your **Moto G Play (2026)** into a 1080p PC webcam over USB—no Android app installations or watermarks required.

## Prerequisites

1. **Python 3.10+**
2. **scrcpy (v2.2+) & ADB** installed and added to your system `PATH`:
   - **Windows:** `winget install Genymobile.scrcpy`
   - **macOS:** `brew install scrcpy android-platform-tools`
   - **Linux (Debian/Ubuntu):** `sudo apt install scrcpy adb v4l2loopback-dkms`
3. **Phone Setup:**
   - Open **Settings > About phone** and tap **Build number** 7 times to enable Developer Options.
   - Open **Settings > System > Developer options** and turn on **USB debugging**.
   - Plug your phone into your computer with a USB data cable and tap **Allow** on the debugging prompt.

## Usage

```bash
# Default: 1080p 30fps using the higher-quality rear camera
python moto_webcam.py

# Use the front selfie camera at 720p
python moto_webcam.py --facing front --size 1280x720

# Include phone microphone audio
python moto_webcam.py --audio

# Check exact camera IDs and resolutions supported by your Moto G Play
python moto_webcam.py --list-cameras

# Linux: Pipe directly into a virtual webcam device (appears natively in Zoom/Meet)
sudo modprobe v4l2loopback exclusive_caps=1 card_label="Moto G Play Webcam"
python moto_webcam.py --v4l2 /dev/video2
```

## Using in Zoom, Teams, Discord, or Google Meet

- **Linux:** Pass `--v4l2 /dev/videoX` (check your device path with `ls /dev/video*`) to expose the phone directly as a hardware camera.
- **Windows / macOS:** Run `python moto_webcam.py`, open **OBS Studio**, add a **Window Capture** source targeting `Moto G Play 2026 Webcam`, and click **Start Virtual Camera**. Select **OBS Virtual Camera** inside your video call app.
