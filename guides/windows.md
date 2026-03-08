# Windows Setup

- [Windows Setup](#windows-setup)
  - [Setup WSL](#setup-wsl)
    - [For Windows 10, Build 19041 or higher, and Windows 11](#for-windows-10-build-19041-or-higher-and-windows-11)
    - [For earlier version of Windows](#for-earlier-version-of-windows)
  - [Setup the distribution](#setup-the-distribution)
  - [Setup an X Server](#setup-an-x-server)
  - [Visual Studio Code](#visual-studio-code)
  - [Setup workspace](#setup-workspace)

This guide documents the steps to install, on _Windows-based_ laptops and
desktops, all the software needed to attend the hands-on session of
this **Advanced C++** course.

## Setup WSL

To enable the most recent version of Windows Subsystem for Linux, Virtualization
must be enabled on your device. You can check if Virtualization is enable by
opening the Task Manager (`Ctrl+Shift+Esc`) in the Performance tab.

If Virtualization is disabled, you should be able to enable it from the BIOS.
The procedure varies based on you PC manufacturer; check [this
article](https://www.bleepingcomputer.com/tutorials/how-to-enable-cpu-virtualization-in-your-computer-bios/)
for an example.

The setup of WSL depends on the version of the OS installed:

### For Windows 10, Build 19041 or higher, and Windows 11

Open PowerShell as an administrator and issue the following command:

```powershell
wsl --install -d Ubuntu-24.04
```

to install the Ubuntu 24.04 distribution.

### For earlier version of Windows

The manual installation requires a few more steps. You can follow the guide [here](https://learn.microsoft.com/en-us/windows/WSL/install-manual)

## Setup the distribution

Once you have installed WSL, you need to create a user account and password for
your newly installed Linux distribution.

To start a WSL session, look for the Ubuntu App in the Start menu and start it,
which will open a terminal.

From the command line, run the following commands to setup the working
environment (they are the same as on Linux):

```bash
sudo apt update && sudo apt upgrade
sudo apt install g++ git clang-format cmake ninja-build libsfml-dev
```

## Setup an X Server

If you want to use graphical applications in Linux, you need to setup an X
Server on Windows. If the Windows Build version is 21364 or higher, WSL supports
an X Server natively.

To verify, in WSL run the following commands:

```bash
sudo apt install x11-apps
xclock
```

If no error occurs, no further action is needed.

Otherwise, try first updating your WSL version, by running from PowerShell:

```powershell
wsl --update
```

If this doesn't help, you have to install an external X Server, following for
example this
[guide](https://aalonso.dev/blog/how-to-use-gui-apps-in-wsl2-forwarding-x-server-cdj).

## Visual Studio Code

Download and install Visual Studio Code **on Windows** from the [VSCode
website](https://code.visualstudio.com/), making sure to select the "Add to
PATH" option during the installation.

Download and install the [Remote Development
Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

With the Remote Development Extension you can now run the `code` command from
WSL to open VSCode (you may need to restart WSL the first time).

## Setup workspace

