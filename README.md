# Yu Video Screen Capture

Lightweight portable screen and webcam recorder for Windows powered by FFmpeg.

**[Download Latest Version (v1.1)](https://github.com/yu-video/yu-video-screen-capture/releases/tag/1.1)**

![Yu Video Screen Capture](images/screen-capture.jpg)

---

## Getting Started

1. Click **File** to set your output file path and format.
2. Select a **Screen** (or target window) to capture.
3. Select a **Sound Device**.
4. Adjust the video settings as needed, or keep the default settings.
5. Click **Start Rec**, or minimize the program and press `Alt + Q` to start recording.
6. Click **Stop Rec**, or press `Alt + Q` to stop recording.

### Video Quality Presets

| Preset | Description | CPU Usage | Best For |
| :--- | :--- | :--- | :--- |
| **Ultra** | Maximum clarity, crisp text | High | High-spec PCs |
| **Best** | Very sharp, minimal artifacts | Moderate | High-detail work |
| **Good** | Clear image, balanced file size | Low | General recording |
| **Low** | Smallest file size | Lowest | Long sessions or low-spec PCs |

---

## Portable Usage

1. Extract the `.zip` archive to your preferred folder (e.g., `C:\Yu Video Screen Capture`).
2. Make sure the following files remain in the same folder:
   * `Yu Video Screen Capture.exe`
   * `ffmpeg.exe`
   * `ffplay.exe`
3. Double-click `Yu Video Screen Capture.exe` to run immediately without installation.

### External Binaries Used
* **`ffmpeg.exe`**: Handles video and audio recording and encoding.
* **`ffplay.exe`**: Displays the live webcam video preview before recording.
* No system modifications or permanent background services are installed on the user's computer.

---

## User Guide & Troubleshooting

### Video Recording
* **Supported Formats:** Save video recordings in `MP4`, `MOV`, or `MKV` formats.
* **Window Capture:** If capturing a specific window fails, switch the capture source to **Desktop** instead.
* **Refreshing Windows:** If you open a target window after launching the program, click **Refresh** to update the active windows list.

### Audio & Hardware Settings
* **Connecting Devices Later:** If you plug in a webcam or microphone after launching the program, click **Refresh Hardware** to detect and update the device list.
* **Enable Stereo Mix:** To record system audio, enable **Stereo Mix** under Windows Settings (`Sound > All sound devices`).
* **Grant Access Permission:** Ensure **Stereo Mix** is set to *"Allow apps and Windows to use this device"* so the program can capture the audio stream.

### Fix Black Screen Issues (Hardware Acceleration)
* If you get a black screen when recording certain apps (such as web browsers or media players), disable **"Use graphics acceleration when available"** in that app's settings, or switch this program's capture source to **Desktop**.

---

## Notes & Security

* **Software Type:** Freeware (free to use).
* **Platform:** Windows 7 SP1 / 8.1 / 10 / 11 (Requires **.NET Framework 4.8**).

### Windows SmartScreen Warning
Because the executable is not signed with a commercial Code Signing Certificate, Microsoft Defender SmartScreen may display a *"Windows protected your PC"* prompt on first launch:
1. Click **More info** on the warning dialog.
2. Click **Run anyway** to confirm running the program (one-time action).

**Alternative (Unblock via File Properties):**
1. Before opening the program, right-click `Yu Video Screen Capture.exe` and select **Properties**.
2. On the **General** tab, check the **Unblock** box at the bottom, then click **OK**.

### Security & Hash Verification
* **VirusTotal:** `Yu Video Screen Capture.exe` received a single *"Moderate Confidence"* detection from Elastic (`1/70` vendors), a common false positive for unsigned independent Windows utilities.
* **SHA-256 (`Yu Video Screen Capture.exe`):** `6d9e2c83f1247fd97679709f97ff90c89ba918824b0036ef0ea07703968f7690`

---

## Support the Developer

If you find **Yu Video Screen Capture** useful and would like to support future updates, you can buy me a coffee at:

**[https://ko-fi.com/yuvideo](https://ko-fi.com/yuvideo)**

Thank you for your support!
