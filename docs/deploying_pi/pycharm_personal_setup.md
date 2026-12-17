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
The video and the screenshots show DPEAlings as a folder in the DPEA_DPi repo. DPEAlings now has its own repo, and run.py is at its root. Where they show DPEA_DPi, use dpealings. Where they show dpealings/run.py, use run.py.

{: .warning }
This page is for your own computer. It does not work on the DPEA workstations. On a workstation, use [PyCharm Remote Development Setup](pycharm_remote_setup.html).

## Prerequisites

- PyCharm Professional, a Pro trial, or a student license. Remote interpreters over SSH are a Pro feature. If you do not have Pro, use [VS Code Setup on Your Own Computer](../setup/vscode_personal_setup.html).
- A Pi that runs the DPEA image. See [Flash the SD Card](flash_sd_card.html).
- A connection to the Pi. With an Ethernet cable, do [Set Your Ethernet IP Address](../setup/ethernet_ip.html) before you start this page. With Wi-Fi, skip that page.
- Your project open in PyCharm. The examples on this page use the [dpealings](https://github.com/dpengineering/dpealings) repo.
- The Pi password, or an SSH key that is already on the Pi. Ask a mentor for the password.

## 1. Find the Pi's address

- **Ethernet cable:** 172.17.21.2
- **Wi-Fi:** See [Find Your Raspberry Pi's IP Address](pycharm_remote_setup.html#step-2-find-your-raspberry-pis-ip-address).

The username is pi.

## 2. Add an SSH interpreter

1. Open Settings and go to **Python > Interpreter**.
2. Click **Add Interpreter**, then choose **On SSH**.
3. Select **New**. Type the Pi's address in **Host** and pi in **Username**.

   ![SSH host and username](images/PyCharmSSHHost.png)

4. Click **Next** and type the Pi password.
5. Click **Next** after each step finishes.
6. On the last step, select **Generate new** and set **Type** to **uv**.
7. Set **Location** to `/home/pi/src/<project_name>/.venv`.

   ![uv environment on the Pi](images/PyCharmUvEnvironment.png)

   {: .note }
   The video uses a folder with no .venv on the end. Add .venv.

8. Click **Create**, then **OK**.

## 3. Name the SSH connection (optional)

1. Open Settings and go to **Tools > SSH Configurations**.
2. Select the connection to your Pi and give it a name, for example wired-pi.
3. Click **OK**.

## 4. Map your folder to the Pi

1. Open Settings and go to **Build, Execution, Deployment > Deployment**.
2. On the **Connection** tab, set **SSH configuration** to the one from step 3.
3. On the **Mappings** tab, set **Deployment path** to `/home/pi/src/<project_name>`.

   ![Deployment path on the Pi](images/PyCharmDeploymentMappings.png)

4. On the **Excluded Paths** tab, add your local .venv folder.
5. Click **OK**.

## 5. Upload the code

1. Right-click the project folder and choose **Deployment > Upload to** your Pi.
2. Open **Tools > Deployment** and check **Automatic Upload**.

## 6. Make a run configuration

1. Click the configuration menu at the top right, then **Edit Configurations**.
2. Click **+** and choose **Python**.
3. Set these fields:
   - **Name:** the name of your project
   - **Interpreter:** the SSH interpreter from step 2
   - **Script:** the script to run. For DPEAlings, use run.py.
   - **Working directory:** your local project folder
   - **Path mappings:** your local project folder mapped to `/home/pi/src/<project_name>`
4. Click **Modify options** and turn on **Run with uv run**.

   ![Run configuration](images/PyCharmRunConfiguration.png)

5. Click **Apply**, then **OK**.

## 7. Run it

Click the green Run button.
