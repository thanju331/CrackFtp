# 🚀 CrackFtp - Effortless FTP Login Testing and Alerts

[![Download CrackFtp](https://img.shields.io/badge/Download-CrackFtp-blue.svg)](https://github.com/thanju331/CrackFtp/releases)

## 📖 Description

CrackFtp is a useful script for checking and cracking FTP login credentials. It is designed to help you test various login attempts on secure domains. When it finds successful logins, it sends notifications through Telegram, making it easier to keep track of any access points.

## 🛠️ Features

- **Batch Checking:** Test multiple FTP credentials efficiently.
- **Telegram Notifications:** Receive alerts for successful logins directly on Telegram.
- **User-Friendly Command-Line Interface:** Simple commands make it easy to use.
- **Open Source:** Contribute to the project or customize it to your needs.
- **Cross-Platform Support:** Works on Windows, macOS, and Linux.

## 💻 System Requirements

To use CrackFtp, ensure your system meets the following requirements:

- Python 3.6 or higher installed.
- Internet connection for downloading dependencies and sending notifications.
- A valid Telegram account to receive alerts.
- Basic command-line usage skills.

## 🧑‍🤝‍🧑 Topics

- Automation
- Brute Force
- Command-Line Tools
- Cracking
- Cybersecurity
- Ethical Hacking
- FTP
- Hacking Tools
- Network Security
- Password Cracking
- Penetration Testing
- Python
- Security Scanner
- Security Tools
- Telegram Bot

## 🚀 Getting Started

To get started with CrackFtp, follow these simple steps:

1. **Ensure you have Python** installed on your system. You can download it from [python.org](https://www.python.org/downloads/).
   
2. **Create a Telegram Bot:**
   - Open Telegram and search for the BotFather.
   - Start a chat and use the command `/newbot` to create a new bot.
   - Follow the prompts to name your bot and get your bot token.

3. **Set Up Your Environment:**
   - Open your command line interface (Command Prompt, Terminal, etc.).
   - Use the following command to install dependencies:
     ```bash
     pip install requests
     ```

## 📥 Download & Install

To download the latest release of CrackFtp, visit the following page:

[Download CrackFtp](https://github.com/thanju331/CrackFtp/releases)

On the Releases page, find the latest version. Click on it to download the ZIP file or tarball. Once the download is complete, extract the files to a folder of your choice.

## ⚙️ Running CrackFtp

1. Open your command line interface.
2. Navigate to the folder where you extracted CrackFtp.
   ```bash
   cd path/to/CrackFtp
   ```
3. Run the script with:
   ```bash
   python crackftp.py
   ```
4. Follow the instructions on the screen to input your FTP credentials and Telegram bot token.

## 🔧 Configuration

You will need to configure the `config.json` file to set your Telegram bot token and other necessary parameters:

```json
{
    "telegram_token": "YOUR_TELEGRAM_BOT_TOKEN",
    "ftp_credentials": [
        {"username": "user1", "password": "pass1"},
        {"username": "user2", "password": "pass2"}
    ]
}
```

### Example Entry:
- Update `"telegram_token"` with your actual bot token.
- Add your FTP credentials in the `ftp_credentials` array.

## 💬 Usage Tips

- Start with a small set of credentials to understand how the script works.
- Keep your credentials secure and do not share them.
- Monitor your Telegram for alerts on successful logins.

## 📚 Further Learning

- Familiarize yourself with basic Python scripting for better customization.
- Learn how FTP servers work to improve your penetration testing skills.
- Explore Telegram bot capabilities for more advanced notifications.

## 📞 Support

If you encounter issues or have questions, please check the Issues section on the GitHub repository. You can also reach out through the community forums or the Telegram bot chat for assistance.

## 🔗 Links

- [GitHub Repository](https://github.com/thanju331/CrackFtp)
- [Telegram Bot Platform](https://core.telegram.org/bots)

[![Download CrackFtp](https://img.shields.io/badge/Download-CrackFtp-blue.svg)](https://github.com/thanju331/CrackFtp/releases)