---
title: VS Code Setup on Your Own Computer
parent: Setup
nav_order: 4
---

# VS Code Setup on Your Own Computer

<iframe width="720" height="405" src="https://www.youtube.com/embed/tE2cVbgEUyg" frameborder="0" allowfullscreen></iframe>

This page sets up VS Code so that the Run button runs your code on a Raspberry Pi. The code stays on your computer. VS Code copies each file to the Pi when you save it.

{: .warning }
This page is for your own computer. On a DPEA workstation, use [PyCharm Remote Development Setup](../deploying_pi/pycharm_remote_setup.html).

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with the Python extension.
- A Pi that runs the DPEA image. See [Flash the SD Card](../deploying_pi/flash_sd_card.html).
- A connection to the Pi. With an Ethernet cable, do [Set Your Ethernet IP Address](ethernet_ip.html) first.
- Your project folder open in VS Code.
- The Pi password. Ask a mentor.

## 1. Find the Pi's address

- **Ethernet cable:** 172.17.21.2
- **Wi-Fi:** See [Find Your Raspberry Pi's IP Address](../deploying_pi/pycharm_remote_setup.html#step-2-find-your-raspberry-pis-ip-address).

The username is pi.

The examples use 172.17.21.2 and `<project_name>`. Type your address and the name of your project in their place.

## 2. Make the folder on the Pi

1. Open a terminal in VS Code and connect to the Pi:

   ```bash
   ssh pi@172.17.21.2
   ```

2. Make the folder:

   ```bash
   mkdir -p /home/pi/src/<project_name>
   ```

3. Type exit.

## 3. Install the SFTP extension

1. Open the Extensions panel.
2. Install SFTP by Natizyskunk.

## 4. Add sftp.json

1. Open the Command Palette and run SFTP: Config.
2. Replace the contents of the file with this:

   ```json
   {
     "name": "pi",
     "host": "172.17.21.2",
     "protocol": "sftp",
     "port": 22,
     "username": "pi",
     "remotePath": "/home/pi/src/<project_name>",
     "uploadOnSave": true,
     "ignore": [".vscode", ".git", ".venv", ".idea", "__pycache__", ".pytest_cache", ".DS_Store"]
   }
   ```

## 5. Upload the code

Open the Command Palette and run SFTP: Sync Local -> Remote.

After this, the extension uploads a file when you save it. Run the sync again after a git pull or a branch change.

## 6. Add the Run button

1. Make the file .vscode/launch.json and paste this into it:

   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "name": "Run on Pi",
         "type": "node-terminal",
         "request": "launch",
         "command": "ssh -t pi@172.17.21.2 \"cd /home/pi/src/<project_name> && uv run main.py\""
       }
     ]
   }
   ```

2. Change main.py to the script that you want to run. For DPEAlings, use dpealings/run.py.

{: .tip }
For a Kivy app, put DISPLAY=:0 before uv run.

## 7. Run it

Open the **Run and Debug** panel, choose **Run on Pi**, and click the green arrow.

## 8. Use an SSH key (optional)

With a key, the Pi does not ask for the password.

1. Make a key:

   ```bash
   ssh-keygen -t ed25519
   ```

2. Copy the key to the Pi. On macOS or Linux:

   ```bash
   ssh-copy-id pi@172.17.21.2
   ```

   On Windows, paste the contents of the file .ssh\id_ed25519.pub in your user folder into the file ~/.ssh/authorized_keys on the Pi.

3. Add this line to sftp.json:

   ```json
   "privateKeyPath": "~/.ssh/id_ed25519",
   ```

## 9. Turn on autocomplete (optional)

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) on your computer.
2. Run uv sync in the project folder.
3. Open the Command Palette, run Python: Select Interpreter, and choose the .venv of the project.

## Keep .vscode out of Git

Add .vscode/ to the .gitignore file of the project.

## Troubleshooting

| What you see | What to do |
|:--|:--|
| Connection timed out, or No route to host | Check the power of the Pi and the address. |
| Permission denied | The password is wrong. |
| REMOTE HOST IDENTIFICATION HAS CHANGED | Run `ssh-keygen -R 172.17.21.2`, then connect again. |
| uv: command not found | The Pi does not run the DPEA image. |
| The Pi runs old code | Run SFTP: Sync Local -> Remote again. |
