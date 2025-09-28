# Remote YouTube Controller

A lightweight web-based remote to open and close YouTube videos in Google Chrome on your macOS laptop from your phone. Automatically normalizes short `youtu.be` links into full YouTube URLs.

---

## Features

- Open YouTube links directly in Chrome from your phone.
- Automatically converts `youtu.be/<video_id>` links to `youtube.com/watch?v=<video_id>`.
- Close only the video tab that was opened via the remote.
- Mobile-friendly web interface accessible on the same WiFi network.

---

## Requirements

- **OS:** macOS
- **Python:** 3.8+
- **Browser:** Google Chrome
- **Python Packages:**

```bash
pip install flask flask-socketio
```

- **macOS Permissions:**

  - Terminal/Python must have Accessibility & Automation permissions:

    - System Settings → Privacy & Security → Accessibility → allow Terminal/Python
    - System Settings → Privacy & Security → Automation → allow Terminal/Python to control Google Chrome

---

## Installation

1. Clone this repository:

```bash
git clone <repo_url>
cd Remote-youtube-controller
```

2. Install dependencies:

```bash
pip install flask flask-socketio
```

3. Run the application:

```bash
python remote_youtube_controller.py
```

---

## Usage

1. Find your laptop’s local IP (same network as your phone):

```bash
ipconfig getifaddr en0   # macOS
```

2. Open on your phone:

```
http://<your-laptop-ip>:5000
```

3. **Open a YouTube video:**

   - Paste a YouTube link in the input box.
   - Press **Open Link**.
   - Short URLs (`youtu.be/...`) are converted automatically.

4. **Close video tab:**

   - Press **Close Video Tab** to close only the tab you opened.

---

## How It Works

- Flask serves a lightweight web interface.
- Flask-SocketIO handles real-time communication between your phone and laptop.
- AppleScript controls Google Chrome to open and close tabs.
- Short YouTube URLs are normalized to full URLs for consistency.

---

## Limitations

- Only works on **macOS**.
- Requires **Google Chrome**.
- Can only close the **last opened video tab**.
- No playback or volume controls.

---

## Future Improvements

- Support multiple opened video tabs with independent controls.
- Add playback controls (Play/Pause, Volume, Skip).
- Enhance UI for mobile experience.

---
