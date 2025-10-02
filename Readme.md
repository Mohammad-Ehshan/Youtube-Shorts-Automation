# 🎬 YouTube Live Auto Shorts Bot

This project is a **YouTube automation tool** built with **Node.js** that lets you instantly clip highlights from your livestreams and upload them to your YouTube channel.

Whenever you type a command like:

!shorts30

yaml
Copy code

in your livestream chat, the bot will:

1. 🎥 Connect to **OBS** and save the current replay buffer  
2. ✂️ Use **FFmpeg** to cut the last 30 seconds from the saved video  
3. ☁️ Upload the clip to your YouTube channel as an **Unlisted Short**  

Perfect for creators who want to capture epic moments live without manual editing!

---

## ✨ Features
- 🔌 Connects to **OBS WebSocket** (via `obs-websocket-js`)  
- 💾 Automatically saves and trims replay buffer clips  
- 📤 Uploads directly to YouTube using **YouTube Data API v3**  
- ⚡ Triggered by simple chat commands like `!shorts30`, `!shorts60` etc.  
- 🛠 Built fully in **Node.js**

---

## 📦 Installation

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/youtube-auto-shorts.git
cd youtube-auto-shorts
2. Install dependencies
bash
Copy code
npm install
3. Install FFmpeg
Download FFmpeg essentials build from ffmpeg.org

Extract and add the bin folder to your PATH

Test with:

bash
Copy code
ffmpeg -version
⚙️ Configuration
Create a .env file in the root folder:

env
Copy code
# OBS WebSocket
OBS_WEBSOCKET_HOST=localhost:4455
OBS_WEBSOCKET_PASSWORD=your_obs_password

# YouTube OAuth
YOUTUBE_CLIENT_ID=your_client_id
YOUTUBE_CLIENT_SECRET=your_client_secret
YOUTUBE_REDIRECT_URI=http://localhost:3000/oauth2callback
YOUTUBE_REFRESH_TOKEN=your_refresh_token

# Replay buffer save directory (must match OBS settings)
OBS_REPLAY_PATH=C:/Users/YourName/Videos/OBS/
▶️ Usage
Start the bot:

bash
Copy code
npm run start
In your YouTube livestream chat, type:

diff
Copy code
!shorts30
The bot will:

Save replay from OBS

Trim the last 30 seconds

Upload the clip to your channel as Unlisted

🛠 Tech Stack
Node.js

OBS WebSocket

FFmpeg

YouTube Data API v3

🚀 Roadmap
 Add support for Twitch chat commands

 Auto-generate titles & descriptions with AI

 Allow custom branding (intros/outros)

 Upload directly as Shorts with proper aspect ratio

📜 License
MIT License © 2025 YourName

