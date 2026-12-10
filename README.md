# yu-video-screen-capture
Lightweight portable screen and webcam recorder for Windows powered by FFmpeg

Download Latest Version

[https://github.com/yu-video/yu-video-screen-capture/releases/tag/1.1](https://github.com/yu-video/yu-video-screen-capture/releases/tag/1.1)

**Getting Started**

1. Click File to set your output file.
2. Select a Screen to capture.
3. Select a Sound Device.
4. Adjust the video settings as needed, or keep the default settings.
5. Click Start Rec, or minimize the program and press Alt + Q to start recording
6. Click Stop Rec, or press Alt + Q to stop recording

Video Quality
Ultra: Maximum clarity, crisp text, high CPU (high-spec PCs)
Best: Very sharp, minimal artifacts, moderate CPU (high-detail work)
Good: Clear image, balanced file size, low CPU (general recording)
Low: Smallest file, lowest CPU (long sessions or low-spec PCs)

<img width="587" height="332" alt="image" src="https://github.com/user-attachments/assets/b5f7b258-9994-46d4-9f6e-49361dfd9a17" />

**User Guide & Troubleshooting**

Video Recording
Supported Formats: The application can save video recordings in MP4, MOV, or MKV formats.
Window Capture Troubleshooting: If capturing a specific Window fails, switch the capture mode to Desktop instead.
Refreshing Windows: If you open the target window after launching this program, click the Refresh button to update the active windows list.

Audio & Hardware Settings
Connecting Devices Later: If you plug in an input device after the program is already running (such as a webcam or a microphone), click the "Refresh Hardware" button to detect and update the device list.
Enable Stereo Mix: To record system audio, ensure that Stereo Mix is enabled under Windows Settings (Sound > All sound devices).
Grant Access Permission: Verify that Stereo Mix is configured to "Allow apps and Windows to use this device" so the program can access the audio stream.

Fix Black Screen Issues (Hardware Acceleration)
Apps with Hardware Acceleration: If you get a black screen when recording certain apps (e.g., web browsers or media players), please disable "Use graphics acceleration when available" in that app's settings, or change this program's capture source to Desktop.

Support the Developer
====
If you find Yu Video Screen Capture useful and would like to support future updates, you can buy me a coffee at:
[https://ko-fi.com/yuvideo](https://ko-fi.com/yuvideo)
Thank you for your support!

About the Program
===
- Program Name: Yu Video Screen Capture
- Software Type: Freeware (Free to use)
- Platform: Windows 7 SP1 / 8.1 / 10 / 11 (Requires .NET Framework 4.8)

**Portable Usage**
1. Extract the .zip file to your preferred folder (e.g., C:\Yu Video Screen Capture\).
2. Make sure the following files remain in the same folder:
   - Yu Video Screen Capture.exe
   - ffmpeg.exe
   - ffplay.exe
3. Double-click Yu Video Screen Capture.exe to run immediately without installation.

**External Binaries Used**
- This program calls ffmpeg.exe to process video and audio recording.
- ffplay.exe displays the webcam video preview before recording.
- No system modifications or permanent background services are installed on the user's computer.

**Notes & Troubleshooting**
- This software is developed as Freeware; users can download and use it for free.
- The developer has not obtained a developer certificate or digital signature (Code Signing Certificate) for the program files, so the system may warn about unfamiliar or new files.

If you open the program and see the "Windows protected your PC" prompt (from Microsoft Defender SmartScreen) that prevents it from running:
1. Click "More info" on the warning dialog.
2. Click "Run anyway" to confirm running the program (one-time action).

Alternatively, use the Unblock method (one-time action):
1. Before opening the program, right-click "Yu Video Screen Capture.exe" and select "Properties".
2. On the General tab, check the "Unblock" box near the bottom, then click "OK".
3. When you open the program again, the SmartScreen warning dialog will no longer interrupt.

- If Microsoft Defender SmartScreen or your browser warns about a new or unfamiliar file, please verify the file before running it.

  **Security & Hash Verification**
- On VirusTotal, Yu Video Screen Capture.exe received a single "moderate Confidence" detection from Elastic (1/70 vendors), which is a false positive common to unsigned independent Windows utilities.
- SHA-256 (Yu Video Screen Capture.exe): 6d9e2c83f1247fd97679709f97ff90c89ba918824b0036ef0ea07703968f7690
