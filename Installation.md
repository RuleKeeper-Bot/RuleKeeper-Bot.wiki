This page will tell you how to install the RuleKeeper bot and dashboard on Linux, Windows, and macOS systems.

&nbsp;

## Linux

### Prerequisites
Ensure you have the following installed:
- **Git**
  - For Debian/Ubuntu Linux run: `sudo apt install git`.
  - For Fedora Linux run: `yum install git` (up to Fedora 21) or `dnf install git` (Fedora 22 and later).
  - For Gentoo Linux run: `emerge --ask --verbose dev-vcs/git`.
  - For Arch Linux run: `pacman -S git`.
  - For other Linux distributions check the [git downloads page](https://git-scm.com/downloads/linux).
- **Python**
  - For Debian/Ubuntu Linux run: `sudo apt install python3 python3-pip python3-venv`.
  - For other Linux distributions, refer to your distribution’s package manager or documentation.
- **FFmpeg**
  - For Debian/Ubuntu Linux run: `sudo apt install ffmpeg`.
  - For Fedora Linux run: `sudo dnf install ffmpeg`.
  - For Arch Linux run: `sudo pacman -S ffmpeg`.
  - For other Linux distributions, refer to your distribution’s package manager or documentation.
- **screen** (optional)
  - If screen is not already installed, run: `sudo apt install screen` (Debian/Ubuntu) or check your distro's package manager.

### Setup

Open a **terminal** and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [**Discord Developer Portal**](https://discord.com/developers/applications).
   - Create a new application and set up your bot.

3. **Set up environment variables:**
   - Create a `.env` file in the project root:
   ```plaintext
   BOT_TOKEN=GET_FROM_DISCORD_DEVELOPER_PORTAL
   SECRET_KEY=REPLACE_WITH_A_RANDOM_STRING
   ADMIN_PASSWORD=CHOOSE_A_VERY_STRONG_PASSWORD
   FRONTEND_URL=http://localhost:5000
   API_URL=http://localhost:5003
   DISCORD_CLIENT_ID=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_CLIENT_SECRET=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_REDIRECT_URI=http://localhost:5000/callback
   DATABASE_PATH=bot/bot.db
   ENABLE_LEVELING=true
   ENABLE_MODERATION=true
   ENABLE_APPEALS=true
   ```

> Replace all placeholder values (like GET_FROM_DISCORD_DEVELOPER_PORTAL) with the actual values from your Discord Developer Portal.

> ⚠️ **Never share your .env file publicly — it contains sensitive secrets!**

### Running the Bot and Dashboard

1. **Start a screen session:**
   ```bash
   screen -S rulekeeperbot
   ```
2. **Make the virtual environment:**
   ```bash
   python3 -m venv venv
   ```  
3. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate
   ```
4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
5. **Run the bot:**
   ```bash
   python main.py
   ```

> Note: If you edit any files after starting the bot, restart it to apply the changes.

Alternatively, if you don't want to use a screen session, you can run the bot and dashboard in the background:
```bash
nohup python main.py &
```

> Note: Logs will be written to `nohup.out`.

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

To detach from a screen session, press `Ctrl + A` then `Ctrl + D`.

To reattach to your screen session later, run `screen -r rulekeeperbot`.

---

## Windows

### Prerequisites
Ensure you have the following installed:
- **Git**
  - Visit the [download page](https://git-scm.com/downloads/win) for git and install the standalone version.
- **Python**
  - Visit the [download page](https://www.python.org/downloads/windows) for python.
  - When installing python, make sure to **check the box** to "Add Python to PATH" and install pip.
- **FFmpeg**
  - Visit the [download page](https://github.com/BtbN/FFmpeg-Builds/releases) for FFmpeg and download the newest win64 release.
  - Google how to add it to path.

### Setup

Open a **command prompt** as an administrator and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [**Discord Developer Portal**](https://discord.com/developers/applications).
   - Create a new application and set up your bot.

3. **Set up environment variables:**
   - Create a `.env` file in the project root:
   ```plaintext
   BOT_TOKEN=GET_FROM_DISCORD_DEVELOPER_PORTAL
   SECRET_KEY=REPLACE_WITH_A_RANDOM_STRING
   ADMIN_PASSWORD=CHOOSE_A_VERY_STRONG_PASSWORD
   FRONTEND_URL=http://localhost:5000
   API_URL=http://localhost:5003
   DISCORD_CLIENT_ID=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_CLIENT_SECRET=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_REDIRECT_URI=http://localhost:5000/callback
   DATABASE_PATH=bot/bot.db
   ENABLE_LEVELING=true
   ENABLE_MODERATION=true
   ENABLE_APPEALS=true
   ```

> Replace all placeholder values (like GET_FROM_DISCORD_DEVELOPER_PORTAL) with the actual values from your Discord Developer Portal.

> ⚠️ **Never share your .env file publicly — it contains sensitive secrets!**

### Running the Bot and Dashboard

1. **Make the virtual environment:**
   ```bash
   python -m venv venv
   ```  
2. **Activate the virtual environment:**
   ```bash
   venv\Scripts\activate.bat
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the bot:**
   ```bash
   python main.py
   ```

> Note: If you edit any files after starting the bot, restart it to apply the changes.

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

---

## macOS

### Prerequisites
Ensure you have the following installed:
- **Git** (you have one of two options)
  - (Option 1) Install [homebrew](https://brew.sh) and run: `brew install git`.
  - (Option 2) Install [MacPorts](https://www.macports.org) and run: `sudo port install git`.
- **Python**
  - Visit the [download page](https://www.python.org/downloads/macos) for python.
- **FFmpeg**
  - Install [homebrew](https://brew.sh) and run: `brew install ffmpeg`.

### Setup

Open a **terminal** and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [**Discord Developer Portal**](https://discord.com/developers/applications).
   - Create a new application and set up your bot.

3. **Set up environment variables:**
   - Create a `.env` file in the project root:
   ```plaintext
   BOT_TOKEN=GET_FROM_DISCORD_DEVELOPER_PORTAL
   SECRET_KEY=REPLACE_WITH_A_RANDOM_STRING
   ADMIN_PASSWORD=CHOOSE_A_VERY_STRONG_PASSWORD
   FRONTEND_URL=http://localhost:5000
   API_URL=http://localhost:5003
   DISCORD_CLIENT_ID=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_CLIENT_SECRET=GET_FROM_DISCORD_DEVELOPER_PORTAL
   DISCORD_REDIRECT_URI=http://localhost:5000/callback
   DATABASE_PATH=bot/bot.db
   ENABLE_LEVELING=true
   ENABLE_MODERATION=true
   ENABLE_APPEALS=true
   ```

> Replace all placeholder values (like GET_FROM_DISCORD_DEVELOPER_PORTAL) with the actual values from your Discord Developer Portal.

> ⚠️ **Never share your .env file publicly — it contains sensitive secrets!**

### Running the Bot and Dashboard

1. **Make the virtual environment:**
   ```bash
   python3 -m venv venv
   ```  
2. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the bot:**
   ```bash
   python main.py
   ```

> Note: If you get errors about `python` being version 2.x, always use `python3` instead.

> Note: If you edit any files after starting the bot, restart it to apply the changes.

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

---

## Troubleshooting (all operating systems)

- If you get "command not found" errors for `python`, try using `python3` instead (or vice versa).
- If you get "ModuleNotFoundError", make sure your virtual environment is activated and dependencies are installed.
- If your bot isn't responding after running `main.py`, double-check your `.env` variables.