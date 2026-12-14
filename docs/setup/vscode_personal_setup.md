---
title: VS Code Setup on Your Own Computer
parent: Setup
nav_order: 4
---

# VS Code Setup on Your Own Computer

<!-- Video: put the YouTube embed here when it is recorded.
<iframe width="720" height="405" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>
-->

This page sets up VS Code so that the Run button runs your code on a Raspberry Pi. VS Code keeps the code on your computer. When you save a file, VS Code copies it to the Pi. When you click Run, the Pi runs the code with its own Python and hardware.

Use this setup for any project that must run on the Pi, for example [DPEAlings](https://github.com/dpengineering/dpealings) or an exhibit.

{: .warning }
This page is for your own computer. It does not work on the DPEA workstations. On a workstation, use [PyCharm Remote Development Setup](../deploying_pi/pycharm_remote_setup.html).

{: .note }
This page does not use the Remote - SSH extension. That extension keeps the code on the Pi, so Git must also run on the Pi.

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with the Python extension from Microsoft.
- A Pi that runs the DPEA image. See [Flash the SD Card](../deploying_pi/flash_sd_card.html).
- A connection to the Pi. With an Ethernet cable, do [Set Your Ethernet IP Address](ethernet_ip.html) before you start this page. With Wi-Fi, skip that page.
- Your project open in VS Code. Use **File > Open Folder** and choose the top folder of the repo. The examples on this page use the [dpealings](https://github.com/dpengineering/dpealings) repo.
- The Pi password. Ask a mentor for the password.

## 1. Find the Pi's address

- **Ethernet cable:** If your computer connects to the Pi with a cable, the address is always 172.17.21.2.
- **Wi-Fi:** The address is different for each Pi. Find it on the Pi dashboard, as shown in [Find Your Raspberry Pi's IP Address](../deploying_pi/pycharm_remote_setup.html#step-2-find-your-raspberry-pis-ip-address). If you cannot find it, ask a mentor or another student.

The username is always pi.

The examples on this page use 172.17.21.2. If you use Wi-Fi, type the address of your Pi in its place.

## 2. Connect to the Pi one time

This step makes sure that your computer can reach the Pi. It also makes the folder for your code.

1. In VS Code, open **Terminal > New Terminal**.
2. Connect to the Pi:

   ```bash
   ssh pi@172.17.21.2
   ```

3. If the terminal asks "Are you sure you want to continue connecting?", type yes and press Enter.
4. Type the Pi password and press Enter. The characters do not show while you type.
5. Make the folder for your code. Type the name of your project in place of `<project_name>`. The examples on this page use dpealings.

   ```bash
   mkdir -p /home/pi/src/<project_name>
   ```

6. Leave the Pi:

   ```bash
   exit
   ```

## 3. Install the SFTP extension

The SFTP extension copies your files to the Pi.

1. Open the Extensions panel. On macOS, press Cmd + Shift + X. On Windows, press Ctrl + Shift + X.
2. Search for SFTP.
3. Install the extension named SFTP from the publisher Natizyskunk.

{: .note }
More than one extension has the name SFTP. Make sure that the publisher is Natizyskunk.

## 4. Tell the extension where your code goes

1. Open the Command Palette. On macOS, press Cmd + Shift + P. On Windows, press Ctrl + Shift + P.
2. Type SFTP: Config and press Enter. The extension makes the file .vscode/sftp.json in your project and opens it.
3. Replace everything in the file with this:

   ```json
   {
     "name": "pi",
     "host": "172.17.21.2",
     "protocol": "sftp",
     "port": 22,
     "username": "pi",
     "remotePath": "/home/pi/src/dpealings",
     "uploadOnSave": true,
     "ignore": [".vscode", ".git", ".venv", ".idea", "__pycache__", ".pytest_cache", ".DS_Store"]
   }
   ```

4. Save the file.

| Setting | What it does |
|:--|:--|
| host | The address of the Pi. |
| remotePath | The folder on the Pi that gets your code. Use the folder from step 2. Do not use /tmp. The Pi deletes /tmp when it restarts. |
| uploadOnSave | Copies a file to the Pi each time you save it. |
| ignore | Files and folders that stay on your computer. The .venv folder of your computer does not work on the Pi, and it is slow to upload. |

## 5. Upload the code

1. Open the Command Palette.
2. Type SFTP: Sync Local -> Remote and press Enter.
3. If VS Code shows a list of folders, choose your project folder.
4. Type the Pi password when VS Code asks for it.
5. Wait for the upload to finish. The status bar at the bottom of the window shows each file while it uploads.

After this, the extension uploads a file each time you save it.

{: .note }
The extension only uploads a file when you save it in VS Code. After a git pull, or after you change the branch, run SFTP: Sync Local -> Remote again.

## 6. Add the Run button

A launch configuration lets you click Run instead of typing a command on the Pi.

1. In the .vscode folder, make a file named launch.json.
2. Paste this into the file:

   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "name": "Run on Pi",
         "type": "node-terminal",
         "request": "launch",
         "command": "ssh -t pi@172.17.21.2 \"cd /home/pi/src/dpealings && uv run dpealings/run.py\""
       }
     ]
   }
   ```

3. Save the file.

The command has three parts:

| Part | What it does |
|:--|:--|
| ssh -t pi@172.17.21.2 | Connects to the Pi. |
| cd /home/pi/src/dpealings | Goes to the folder from step 4. |
| uv run dpealings/run.py | Runs the script with the Python environment of the project. |

To run a different script, change dpealings/run.py. The path starts from the project folder.

{: .tip }
A program with a window, for example a Kivy app, must know which screen to use. Put DISPLAY=:0 before uv run: `DISPLAY=:0 uv run main.py`. The window then opens on the screen of the Pi.

## 7. Run it

1. Press F5. You can also open the **Run and Debug** panel, choose **Run on Pi**, and click the green arrow.
2. Type the Pi password in the terminal and press Enter.
3. Read the output in the terminal. The first run is slow, because uv makes the Python environment on the Pi.
4. To stop the program, click in the terminal and press Ctrl + C.
5. If an exercise fails its check, fix the file and save it. The extension uploads the change. Press F5 again.

## 8. Stop the password prompts (optional)

With an SSH key, the Pi does not ask for the password on each upload and each run.

1. Make a key. Press Enter at each question to accept the defaults. If you already have the file ~/.ssh/id_ed25519, skip this step.

   ```bash
   ssh-keygen -t ed25519
   ```

2. Copy the key to the Pi. Type the Pi password when the terminal asks for it.

   On macOS or Linux:

   ```bash
   ssh-copy-id pi@172.17.21.2
   ```

   On Windows, in PowerShell:

   ```powershell
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh pi@172.17.21.2 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
   ```

3. In .vscode/sftp.json, add this line below the username line:

   ```json
   "privateKeyPath": "~/.ssh/id_ed25519",
   ```

4. Save the file and press F5. The Pi does not ask for the password.

The key only works on the Pi that you copied it to. Do step 2 again for each new Pi.

## 9. Turn on autocomplete (optional)

VS Code reads Python packages from your computer, not from the Pi. Until you install the packages on your computer, VS Code underlines the imports.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) on your computer.
2. In the VS Code terminal, install the packages of the project:

   ```bash
   uv sync
   ```

3. Open the Command Palette and run Python: Select Interpreter.
4. Choose the interpreter in the .venv folder of the project.

Some packages only install on a Pi. If VS Code still underlines an import, the code can still run on the Pi.

## Keep your settings out of Git

The files in .vscode hold settings for your computer and your Pi. Do not commit them.

1. Run git status in the terminal.
2. If the output shows .vscode/, add this line to the .gitignore file of the project:

   ```
   .vscode/
   ```

## If something goes wrong

| What you see | What to do |
|:--|:--|
| Connection timed out, or No route to host | Make sure that the Pi has power and that the address is correct. With a cable, do [Set Your Ethernet IP Address](ethernet_ip.html) again. |
| Permission denied | The password is wrong. Ask a mentor for the Pi password. |
| REMOTE HOST IDENTIFICATION HAS CHANGED | Every Pi uses 172.17.21.2 on a cable, and your computer remembers the last Pi. Run `ssh-keygen -R 172.17.21.2`, then connect again. |
| uv: command not found | The Pi does not run the DPEA image. See [Flash the SD Card](../deploying_pi/flash_sd_card.html). |
| The Pi runs old code | Run SFTP: Sync Local -> Remote again. Make sure that the file is not in the ignore list. |
