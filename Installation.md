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
  - For other Linux distributions just do a quick Google search.

### Setup

Open up a terminal and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [Discord Developer Portal](https://discord.com/developers/applications).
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

---

## Running the Bot and Dashboard

1. **Start a screen session:**
   ```bash
   screen -S rulekeeperbot
   ```
2. **Make the virtual environment:**
   ```bash
   cd rulekeeperbot
   python3 -m venv env
   ```  
3. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate
   ```
4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
5. **Add your bot token:**
   - Open `secrets.json` and replace the token with your bot's token.
6. **Run the bot:**
   ```bash
   python main.py
   ```
   
Alternatively, run the bot and dashboard in the background without a screen session:
```bash
nohup python main.py &
```

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

To detach from a screen session, press `Ctrl + A` then `Ctrl + D`.

---

## Windows

### Prerequisites
Ensure you have the following installed:
- **Git**
  - Visit the [download page](https://git-scm.com/downloads/win) for git and install the standalone version.
- **Python**
  - Visit the [download page](https://www.python.org/downloads/windows) for python.
  - When installing python make sure to add python to path and install pip.

### Setup

Open up a command prompt as an administrator and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [Discord Developer Portal](https://discord.com/developers/applications).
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

---

## Running the Bot and Dashboard

1. **Make the virtual environment:**
   ```bash
   cd rulekeeperbot
   python3 -m venv env
   ```  
2. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate.bat
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Add your bot token:**
   - Open `secrets.json` and replace the token with your bot's token.
5. **Run the bot:**
   ```bash
   python main.py
   ```

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

---

## macOS

### Prerequisites
Ensure you have the following installed:
- **Git** (you have one of two options)
  (Option 1) - Install [homebrew](https://brew.sh) and run: `brew install git`.
  (Option 2) - Install [MacPorts](https://www.macports.org) and run: `sudo port install git`.
- **Python**
  - Visit the [download page](https://www.python.org/downloads/macos) for python.

### Setup

Open up a terminal and follow the steps below.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Wesley-Playz/rulekeeperbot.git
   cd rulekeeperbot
   ```

2. **Create a Discord Bot:**
   - Go to [Discord Developer Portal](https://discord.com/developers/applications).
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

---

## Running the Bot and Dashboard

1. **Make the virtual environment:**
   ```bash
   cd rulekeeperbot
   python3 -m venv env
   ```  
2. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate.bat
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Add your bot token:**
   - Open `secrets.json` and replace the token with your bot's token.
5. **Run the bot:**
   ```bash
   python main.py
   ```

Once running, access the dashboard:
- **Local access:** http://localhost:5000
- **Remote access:** http://OtherPCsIPAddress:5000

To detach from a screen session, press `Ctrl + A` then `Ctrl + D`.