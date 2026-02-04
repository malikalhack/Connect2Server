# Secure Launcher

**Secure Launcher** is a graphical Python (Tkinter) application that allows you to securely connect to remote network drives via SSH/CIFS using system bash scripts.

## ✨ Features
- Clean and intuitive graphical interface
- Secure handling of credentials (passed via stdin, not exposed in process history)
- Support for mounting and unmounting network drives
- Integration with system bash scripts
- Logging of operations for troubleshooting
- Built-in *Usage* and *About* menus for quick reference

## 📂 Project Structure
- `launcher.py` — graphical interface (Python/Tkinter)
- `connect` — bash script for mounting/unmounting drives
- `/var/log/connection.log` — log file

## ⚙️ Requirements
- Python 3.8+
- Bash 5.3+
- Tkinter (usually included with Python)
- CIFS/SSH utilities (`mount.cifs`, `sshfs` if needed)
- Superuser privileges for mounting operations

## 🚀 Usage
1. Install dependencies:
```bash
   sudo apt-get install python3-tk cifs-utils
```
2. Run the graphical interface:
```bash
   python3 launcher.py
```
or simply double‑click the .desktop file from your desktop or launch it via the Start menu.
3. Fill in:
    - Security (sudo) password
    - Server username (connect only)
    - Server password (connect only)
    - Select the desired drive from the dropdown (drive letter or Unmount option)
4. Click Run to connect/disconnect.

## Example .desktop file
To integrate the launcher into your desktop environment, create a file **SecureLauncher.desktop** in `~/.local/share/applications/`:
```Ini
   [Desktop Entry]
   Type=Application
   Name=Connect to Server drive
   Exec=python3 /path/to/launcher.py
   Icon=network-server
   Comment=Securely connect to remote drives
   Categories=Network;
   Terminal=false
```

## Screenshots
![The main window](./Images/main.png)
![Success](./Images/successful.png)

## 📝 Logging

All operations are recorded in a log file: `/var/log/connection.log`

## 📜 License

This project is licensed under the MIT License.
© 2026 Anton Chernov
