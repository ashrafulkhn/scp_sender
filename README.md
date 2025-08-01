# Overview
This application will send files and directories over SCP to remote device. Just you need adjust your config.ini file to manage. No need to touch the  code and run the python file from your termianl from any directory.

# scp_sender

`scp_sender` is a lightweight Python-based tool to **synchronize and send files to a remote embedded Linux device** over SSH using SCP. Designed for embedded developers working with boards like phyBOARD (i.MX 8M Plus), Raspberry Pi, and similar minimal Linux devices.

---

## ✨ Features

- Transfers files over SSH using `scp`
- Syncs only changed files
- Supports ignoring files and folders with `.scpignore`
- Works on Linux, macOS, and Windows (with Python 3)
- Minimal and fast — great for embedded workflows

---

## 📁 Project Structure

```
scp_sender/
├── scp_send.py         # Main Python script for file transfer
├── .scpignore          # List of files/folders to exclude
├── sync_config.json    # Configuration for source and destination
├── README.md           # Project documentation
```

---

## 🚀 Usage

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/scp_sender.git
cd scp_sender
```

### 2. Create a Configuration File

Create `sync_config.json` with your remote details:

```json
{
  "remote_host": "192.168.3.110",
  "remote_user": "root",
  "remote_path": "/root/ev360_1",
  "local_path": "./",
  "port": 22
}
```

### 3. Define Ignore Rules

Create a `.scpignore` file with patterns to skip during sync:

```
.git/
*.log
__pycache__/
.env
*.pyc
```

### 4. Run the Script

```bash
python3 scp_send.py
```

It will prompt for your SSH password unless key-based authentication is set up.

---

## 🔐 Optional: SSH Key Authentication

To avoid entering a password every time:

```bash
# Generate key if not already
ssh-keygen

# Copy key to remote
ssh-copy-id root@192.168.3.110
```

---

## ✅ Requirements

- Python 3.6+
- `scp` installed and available in PATH
- Remote device with SSH server (OpenSSH or Dropbear)

---

## 🧪 Tested On

- Host: Windows 11, Ubuntu 22.04
- Remote: phyBOARD (i.MX 8M Plus), Raspberry Pi OS
- Python: 3.10, 3.11

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome!  
Open a pull request or file an issue to improve the project.

---

## 📬 Contact

Created and maintained by [Your Name or GitHub Username]  
Feel free to reach out via GitHub Issues.