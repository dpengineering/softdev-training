---
title: PyCharm Setup on Your Own Computer
parent: Setup
nav_order: 3
---

# PyCharm Setup on Your Own Computer

<iframe width="720" height="405" src="https://www.youtube.com/embed/34kylFUKecc?start=215" frameborder="0" allowfullscreen></iframe>

This page sets up PyCharm so that the Run button runs your code on a Raspberry Pi. PyCharm keeps the code on your computer. When you save, it copies the code to the Pi. When you click Run, the Pi runs it with its own Python and hardware.

Use this setup for any project that must run on the Pi, for example [DPEAlings](https://github.com/dpengineering/dpealings) or an exhibit.

{: .note }
The video and the screenshots show DPEAlings as a folder in the DPEA_DPi repo. DPEAlings now has its own repo. Where they show DPEA_DPi, use dpealings.

{: .warning }
This page is for your own computer. It does not work on the DPEA workstations. On a workstation, use [PyCharm Remote Development Setup](pycharm_remote_setup.html).

## What you need

- PyCharm Professional, a Pro trial, or a student license. Remote interpreters over SSH are a Pro feature. If you do not have Pro, use [VS Code Setup on Your Own Computer](../setup/vscode_personal_setup.html).
- A Pi that runs the DPEA image. See [Flash the SD Card](flash_sd_card.html).
- A connection to the Pi. With an Ethernet cable, do [Set Your Ethernet IP Address](../setup/ethernet_ip.html) before you start this page. With Wi-Fi, skip that page.
- Your project open in PyCharm. The examples on this page use the [dpealings](https://github.com/dpengineering/dpealings) repo.
- The Pi password, or an SSH key that is already on the Pi. Ask a mentor for the password.

## 1. Find the Pi's address

- **Ethernet cable:** If your computer connects to the Pi with a cable, the host is always 172.17.21.2.
- **Wi-Fi:** The address is different for each Pi. Find it on the Pi dashboard, as shown in [Find Your Raspberry Pi's IP Address](pycharm_remote_setup.html#step-2-find-your-raspberry-pis-ip-address). If you cannot find it, ask a mentor or another student.

The username is always pi.

## 2. Add an SSH interpreter

The interpreter tells PyCharm which Python runs your code. You want the Python on the Pi, not the one on your computer.

1. Open Settings. On macOS, press Cmd + , (comma). On Windows, press Ctrl + Alt + S.
2. Go to **Python > Interpreter**.
3. Click **Add Interpreter**, then choose **On SSH**.
4. Select **New**. Type the Pi's address in **Host** and pi in **Username**. Leave **Port** at 22.

   ![SSH host and username](../assets/Images/PyCharmSSHHost.png)

5. Click **Next**. If PyCharm asks for a password, type the Pi password.
6. Wait for PyCharm to connect and inspect the Pi. Click **Next** after each step finishes.
7. On the last step, select **Generate new** and set **Type** to **uv**. Leave **Python version** at **Default**.
8. Change **Location** to a folder next to where your code goes on the Pi. For dpealings, use /home/pi/src/dpealings/.venv.

   ![uv environment on the Pi](../assets/Images/PyCharmUvEnvironment.png)

   {: .note }
   The video uses a folder with no .venv on the end. Add .venv so that uv run and PyCharm use the same environment.

9. Click **Create**. PyCharm makes the environment and installs the dependencies. This can take a few minutes.
10. Click **OK** to close Settings.

## 3. Name the SSH connection (optional)

PyCharm saved the connection from step 2. A name helps you find it later.

1. Open Settings and go to **Tools > SSH Configurations**.
2. Select the connection to your Pi. Give it a name, for example wired-pi.
3. Click **OK**.

## 4. Map your folder to the Pi

The deployment settings tell PyCharm where your code goes on the Pi.

1. Open Settings and go to **Build, Execution, Deployment > Deployment**.
2. Select the server for your Pi. On the **Connection** tab, make sure **SSH configuration** is the one from step 3.
3. Open the **Mappings** tab. **Local path** is your project folder.
4. PyCharm sets **Deployment path** to a folder in /tmp. The Pi deletes /tmp when it restarts, so change it. Click the folder icon and choose /home/pi/src/dpealings.

   ![Deployment path on the Pi](../assets/Images/PyCharmDeploymentMappings.png)

5. Open the **Excluded Paths** tab. Click **Add excluded path** and choose your local .venv folder. Your computer's environment does not work on the Pi, and it is slow to upload.
6. Click **OK**.

## 5. Upload the code

1. In the Project panel, right-click the project folder.
2. Choose **Deployment > Upload to** your Pi.
3. Wait for the File Transfer panel to say the upload finished.
4. Open **Tools > Deployment** and make sure **Automatic Upload** is checked. PyCharm then uploads each file when you save it.

## 6. Make a run configuration

A run configuration lets you click Run instead of typing a command on the Pi.

1. Click the configuration menu at the top right, then **Edit Configurations**.
2. Click **+** and choose **Python**.
3. Set these fields:
   - **Name:** dpealings
   - **Interpreter:** the SSH interpreter from step 2
   - **Script:** dpealings/run.py in your local project
   - **Working directory:** your local project folder
   - **Path mappings:** your local project folder mapped to /home/pi/src/dpealings
4. Click **Modify options** and turn on **Run with uv run**.

   ![Run configuration](../assets/Images/PyCharmRunConfiguration.png)

5. Click **Apply**, then **OK**.

## 7. Run it

1. Click the green Run button.
2. Look at the first line of the Run panel. It shows ssh:// and the Pi's address. This tells you the code ran on the Pi.
3. If an exercise fails its check, fix the file and save it. PyCharm uploads the change. Click Run again.
