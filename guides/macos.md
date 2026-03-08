# macOS

- [macOS](#macos)
  - [Xcode Command Line Tools](#xcode-command-line-tools)
  - [Homebrew](#homebrew)
  - [Install the main tools](#install-the-main-tools)
  - [Visual Studio Code](#visual-studio-code)

This guide documents the steps to install, on _macOS-based_ laptops and
desktops, all the software needed to attend the hands-on session of this
**Advanced C++ ** course.

## Xcode Command Line Tools

The _Xcode Command Line Tools (CLT)_ are required in order to successfully
install the _Homebrew_ package manager. Moreover they ensure that a second
compiler is available as a fallback solution in case of problems with the
preferred one (_GCC_).

To install the _CLT_, open a _Terminal_ and issue:

```shell
% xcode-select --install
```

A pop-up window will open, asking to confirm the installation.

Proceed by following the instructions (which will likely include the request to
type your account's password or authenticate using the fingerprint reader).

Once the installation is completed, you can verify that the procedure was
successful by issuing the following command, and checking that its output is
consistent with:

```shell
% xcode-select -p
/Library/Developer/CommandLineTools
```

Alternatively, if you have already installed the full _Xcode_ suite, the
following output is equivalently valid:

```shell
% xcode-select -p
/Applications/Xcode.app/Contents/Developer
```

## Homebrew

We use the [`Homebrew`](https://brew.sh/) _package manager_ (hereafter referred to as
_brew_) to install the tools used during the course.

To proceed with the installation, the minimal requirements are:

- A 64-bit Intel or Apple Silicon CPU
- macOS Monterey (14) or later
- the Command Line Tools (CLT) for Xcode (or Xcode)

If all of them are satisfied, open a _Terminal_ and issue the following command:

```shell
% /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

If, during the installation, errors appear complaining about missing
certificates when the `curl` command is ran, try to open the offending URL
within the Safari browser, and _entrust_ all certificates. Then, issue the
installation command again.

Please note that, to complete the installation, **instructions may appear at the
bottom of the terminal where the installation command was ran**. If needed,
please follow them as well.

To verify the installation was correctly achieved, issue:

```shell
% brew
```

If all went as expected, the command output will start with the following lines:

```shell
Example usage:
  brew search TEXT|/REGEX/
  brew info [FORMULA|CASK...]
  brew install FORMULA|CASK...
  brew update
  brew upgrade [FORMULA|CASK...]
  brew uninstall FORMULA|CASK...
  brew list [FORMULA|CASK...]
  ...
```

## Install the main tools

Once _Homebrew_ is correctly functioning, run the following command:

```shell
% brew install git gcc clang-format cmake ninja
```

## Visual Studio Code

If you have also installed Visual Studio Code, follow [these
instructions](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line)
to be able to start `code` from the terminal.
