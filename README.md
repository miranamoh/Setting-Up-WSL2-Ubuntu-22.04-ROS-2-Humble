# Setting Up WSL2 + Ubuntu 22.04 + ROS 2 Humble

A complete documentation of the process of setting up a ROS 2 development environment on a Windows machine, using WSL2 and the Ubuntu 22.04 LTS distribution.

---

## 1. Starting Situation

Before starting, the following was already in place:

- **WSL** was already installed (WSL2, later confirmed via `wsl --version`).
- One Ubuntu distribution was already installed, simply named `Ubuntu`.
- Upon checking its actual version, it turned out to be **Ubuntu 24.04.1 LTS (Noble)** — newer than needed, not outdated as initially assumed.
- ROS 2 Humble specifically requires **Ubuntu 22.04 LTS (Jammy)**, so it was decided to install an additional distribution rather than removing the existing one.

---

## 2. Checking and Verifying WSL

### Check WSL version
```powershell
wsl --version
```
**Output:**
```
WSL version: 2.7.10.0
Kernel version: 6.18.33.2-2
...
```
✅ WSL2 was already installed and up to date, so `wsl --update` was not needed.

### List installed distributions
```powershell
wsl --list --verbose
```
**Output:**
```
NAME      STATE           VERSION
* Ubuntu    Stopped         2
```

### Check the actual Ubuntu version installed
```powershell
wsl -d Ubuntu -- lsb_release -a
```
**Output:**
```
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.1 LTS
Release:        24.04
Codename:       noble
```

📌 **Decision:** Keep `Ubuntu 24.04` as is, and install `Ubuntu-22.04` as a separate distribution dedicated to ROS, instead of deleting anything.

---

## 3. Installing Ubuntu 22.04 as a New Distribution

### List distributions available online for installation
```powershell
wsl --list --online
```
From the list, the correct name needed was:
```
Ubuntu-22.04    Ubuntu 22.04 LTS
```

### Install command
```powershell
wsl --install -d Ubuntu-22.04
```

During installation, the system prompted for a default user:
```
Provisioning the new WSL instance Ubuntu-22.04
This might take a while...
Create a default Unix user account: *****
New password:********
Retype new password:********
passwd: password updated successfully
```
✅ User `yourusername` was created successfully.

### Setting it as the default distribution (optional)
```powershell
wsl --set-default Ubuntu-22.04
```

⚠️ **Common mistake that occurred here:** This command was mistakenly typed inside the Ubuntu terminal instead of PowerShell, resulting in:
```
Command 'wsl' not found, but can be installed with:
sudo apt install wsl
```
**Cause:** `wsl` is a Windows PowerShell command, not a Linux command, so it doesn't work inside the Linux terminal.
**Fix:** Run the command from a PowerShell window (line starts with `PS C:\...>`), not from the Ubuntu window (line starts with `user@host:~$`).

---

## 4. Updating the System Inside Ubuntu 22.04

```bash
sudo apt update && sudo apt upgrade -y
```

To confirm working inside the correct distribution before any step:
```bash
lsb_release -a
```
Should show `22.04` and `jammy`.

---

## 5. Installing ROS 2 Humble

### Step 1: Install prerequisites
```bash
sudo apt install software-properties-common curl -y
```

### Step 2: Download the ROS GPG key
```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

### Step 3: Add the ROS 2 repository
```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

#### ⚠️ Error #1
The URL was mistakenly typed as `https;//` (semicolon) instead of `http://` (colon), causing:
```
E: Malformed entry 1 in list file /etc/apt/sources.list.d/ros2.list (URI parse)
E: The list of sources could not be read.
```
**Fix:** Delete the faulty file and rewrite it correctly:
```bash
sudo rm /etc/apt/sources.list.d/ros2.list
```

#### ⚠️ Error #2
While pasting into the terminal, the word `echo` was not copied along with the rest of the text, so the system tried to execute the command's content directly as if it were a file path:
```
bash: deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main: No such file or directory
```
**Cause:** An issue with copy-pasting inside Windows Terminal (the paste shortcut is `Ctrl+Shift+V`, not the regular `Ctrl+V`).
**Fix:** Re-copy the full line, visually confirming it starts with `echo` and ends with `/dev/null` before pressing Enter.

### Verify the file is correct
```bash
cat /etc/apt/sources.list.d/ros2.list
```
**Correct output:**
```
deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main
```

### Step 4: Update package lists
```bash
sudo apt update
```

### Step 5: Install ROS 2 Humble Desktop
```bash
sudo apt install ros-humble-desktop -y
```
(This step takes a relatively long time due to the large download size)

**Successful installation output:**
```
Setting up ros-humble-desktop (0.10.0-1jammy.20260612.213429) ...
Processing triggers for libc-bin (2.35-0ubuntu3.14) ...
```

---

## 6. Enabling ROS Automatically in Every Session

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 7. Final Verification of the Installation

### First attempt (did not work as expected)
```bash
ros2 --version
```
**Output:**
```
usage: ros2 [-h] [--use-python-default-buffering] Call `ros2 <command> -h` for more detailed usage. ...
ros2: error: unrecognized arguments: --version
```
📌 **Note:** This is not an actual installation error — the `--version` flag simply isn't supported this way in this version. The important thing is that the system already recognized `ros2` as a command (if it weren't installed, it would have shown `command not found`).

### Correct verification (successful)
```bash
ros2 pkg list
```
**Output:** A long list of hundreds of packages appeared, such as:
```
action_msgs
action_tutorials_cpp
...
ament_index_cpp
ament_index_python
```
✅ This confirms that **ROS 2 Humble was installed successfully** and all packages are available.

---

## 8. Summary of Issues and Fixes

| # | Issue | Cause | Fix |
|---|-------|-------|-----|
| 1 | `wsl: command not found` | Ran the `wsl` command inside a Linux terminal instead of PowerShell | Run it from PowerShell, not from the Ubuntu window |
| 2 | `Malformed entry 1 in list file` | Typo in the URL (`https;//` instead of `http://`) | Deleted the file and rewrote it carefully |
| 3 | `No such file or directory` on paste | The word `echo` was not fully copied along with the text while pasting | Used `Ctrl+Shift+V` and visually verified the full line before running it |
| 4 | `ros2: error: unrecognized arguments: --version` | `--version` flag isn't supported in this `ros2` build | Used `ros2 pkg list` instead to verify the installation |

---

## 9. Tools and Versions Used

- **Host OS:** Windows 10 (Build 26200)
- **WSL:** Version 2.7.10.0 (WSL2)
- **Pre-existing distribution:** Ubuntu 24.04.1 LTS (Noble) — kept unchanged
- **Newly installed distribution:** Ubuntu 22.04 LTS (Jammy)
- **ROS version:** ROS 2 Humble Desktop

---

## 10. Quick Reference Cheat Sheet

```powershell
# List installed distributions
wsl --list --verbose

# List distributions available for installation
wsl --list --online

# Install a specific distribution
wsl --install -d Ubuntu-22.04

# Set a distribution as default
wsl --set-default Ubuntu-22.04

# Enter a specific distribution
wsl -d Ubuntu-22.04
```

```bash
# Quick functional test of ROS (two separate terminal windows)
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
```
