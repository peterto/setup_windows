# Ansible Playbook to Setup Windows (10)

The goal of this playbook should ideally be for initial setup only, this is not a maintenance playbook where it will automatically update installed applications to the latest version. This ansible playbook is to install apps that I regularly install and use when setting up a windows PC or VM with the latest version as of this repo being pushed. I've only tested this on Windows 10 IoT Enterprise LTSC 2021, but this should work on other versions of Windows 10/11.

## Caveats

- Latest version of Microsoft Windows Terminal in chocolatey is not compatible with the version of Windows 10 that I installed (wasn't launching for me and not installed in standard install `Program Files/WindowsApps` directory), so I have a role to install the latest stable release of Windows Terminal by getting the latest portable zip version and adding the exe to the Path environment variable. This is using the chocolatey package manager for portability. 
- This playbook is setup for AMD platform (AMD CPU). This also installs the latest windows updates. 
- Downloads for msixbundles and zip files of applications will be in `C:\downloads`, portable apps will be installed in `C:\apps`, both of the these variables can be changed in the [windows.yml](group_vars/windows.yml) under `download_directory` and `install_directory` variables.
- I suggest a reboot after playbook runs successfully.
- Set the name of the server/computer you are setting up by editing `computer_name` under `vars` in the [main.yml](main.yml) file.
- Windows Updates "Install Updates" task will sometimes timeout on me. If this happens to you, then comment out this task and then run windows updates manually before or after you run this playbook.
- This playbook also configures and installs a set of extensions for firefox that I use. If you do not want this done and want to install your own set, comment out the task in the [main.yml](main.yml) file titled: "Setup and configure firefox".


## Windows Client Prerequisites

- Activate Windows

- Developer Mode needs to enabled. Navigate to Settings --> Update and Security --> For Developers --> Toggle On for Developer Mode

- Set Network to Private under Windows Settings --> Network & Internet --> For the active network adapter go to Properties --> Set to Private

- Since ansible can't run natively on a windows host, you have to either use another linux machine or use WSL to run this playbook. The following also needs to be enabled on the windows client via powershell, these can be disabled and set to `$false` after running the playbook. Before running playbook, create a restore point just in case. 



`Enable-PSRemoting -Force`

`Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true`

`Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true`

<!-- <code>
New-NetFirewallRule -DisplayName "WinRM HTTP" -Direction Inbound -Protocol TCP -LocalPort 5985 -Action Allow
</code> -->

## Setup python and ansible requirements

<code>
sudo apt install python3.13-venv<br>
python3 -m venv venv<br>
source venv/bin/activate<br>
pip3 install -r requirements.txt<br>
</code>


## Create an inventory file based on the inventory.example, then run the following to test

`ansible win10 -i inventory -m win_ping`

`ansible win10 -i inventory -m setup`


<!-- ## Install requirements modules -->

<!-- `ansible-galaxy install -r requirements.yml` -->


## Command to run the playbook

`ansible-playbook -i inventory main.yml -v`

<!-- https://github.com/microsoft/winget-cli/releases/download/v1.28.240/Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle -->

<!-- https://github.com/microsoft/terminal/releases/download/v1.24.10921.0/Microsoft.WindowsTerminal_1.24.10921.0_8wekyb3d8bbwe.msixbundle -->

## Some caveats

### These apps are hardcoded portable installs, will need to be updated for future compatible versions. Executable Paths are added to the local machine `Path` variable.

- godot
- orcaslicer
- mpc-hc
- microsoft windows terminal

### These apps are hardcoded portable, but using latest version installs, so nothing really needs to change unless the download URLs change on the developer sites. Executable Paths are added to the local machine `Path` variable.

- xyplorer

<!-- ### These are hardcoded non-portable installs (using msixbundles), will need to be updated for future compatible versions. -->

<!-- - terminal -->
<!-- - winget -->

### These are hardcoded, but using latest versions of msixbundles to install, so nothing really needs to change unless the download URLs change on the developer sites.

- 1password

### These are installed via chocolatey, but using the portable versions, there's a task to create shortcuts for these after installing. To update the app list, use the `.portable` versions from chocolatey and update [windows.yml](group_vars/windows.yml) with apps.

- CPU-Z
- HWiNFO64