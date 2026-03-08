# Linux setup

- [Linux setup](#linux-setup)

This short guide includes the steps to install, on Ubuntu 24.04 and in general
on _Debian_-based laptops and desktops, the software needed to attend the
hands-on sessions of this **Advanced C++** course. However, any other recent
Linux distribution is fine.

First, make sure to update the software on your computer, by running the
following commands from the terminal:

```bash
sudo apt update
sudo apt upgrade
```

Then, install the following packages:

```bash
sudo apt install g++ git clang-format cmake ninja-build libsfml-dev
```

If you use a different Linux distribution, commands and names of the software
packages may be different.
