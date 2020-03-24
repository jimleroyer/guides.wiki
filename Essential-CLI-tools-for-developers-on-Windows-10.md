
This is a guide for a proper Windows 10 CLI development environment. Yeah, Linux and
MacOSX are pretty awesome in there... but Microsoft has made some tremendeous improvements
in that direction. So either get on the ride with me for a comfy-slipper CLI
to work with on Windows 10. 

- [The essential tools](#the-essential-tools)
  - [Your Windows Terminal](#your-windows-terminal)
  - [Your package manager -- Scoop](#your-package-manager----scoop)
  - [Your download manager -- aria2](#your-download-manager----aria2)
  - [Your Shell extension -- pshazz](#your-shell-extension----pshazz)
  - [Your directory compass -- z.lua](#your-directory-compass----zlua)
  - [Your version control -- git](#your-version-control----git)
  - [Your container tool -- docker](#your-container-tool----docker)
- [The extra tools](#the-extra-tools)
  - [gitignore (from [psutils](https://github.com/lukesampson/psutils))](#gitignore-from-psutils)
  - [touch](#touch)
  - [PsHosts](#pshosts)
  - [sudo (from psutils)](#sudo-from-psutils)
- [The Windows Subsystem for Linux](#the-windows-subsystem-for-linux)
  - [Installation](#installation)
    - [Custom Linux distribution](#custom-linux-distribution)
  - [Running the Linux shell using WSL](#running-the-linux-shell-using-wsl)
  - [Graphical applications and misc.](#graphical-applications-and-misc)
  - [Caveats](#caveats)
- [Troubleshooting](#troubleshooting)
  - [unable to start ssh-agent service, error :1058](#unable-to-start-ssh-agent-service-error-1058)
  - [I see  icons on the command-line](#i-see--icons-on-the-command-line)
  - [With the `help` cmd, I keep seeing `Get-Help cannot find the Help files for this cmdlet on this computer.`](#with-the-help-cmd-i-keep-seeing-get-help-cannot-find-the-help-files-for-this-cmdlet-on-this-computer)
  - [Git ask me non-stop for my passphrase](#git-ask-me-non-stop-for-my-passphrase)


# The essential tools

These are the first and esssential CLI tools to install for a productive developer's experience 
on Windows 10.

## Your [Windows Terminal](https://github.com/microsoft/terminal)

> ℹ️ **A must-have** for its rich CLI experience that includes updated and modern features, bringing
the Linux/MacOSX experience to the Windows terminal world. For example, search and re-execute 
any previous command by hitting the `CTRL+R` shortcut.

> Windows Terminal is a new, modern, feature-rich, productive terminal application for 
command-line users. It includes many of the features most frequently requested by the Windows 
command-line community including support for tabs, rich text, globalization, configurability, 
theming & styling, and more.

At this time, the modern version of the Windows terminal is not yet available in Windows 10
default installation. So you need to [head to the Microsoft Store and install it from there](https://aka.ms/windowsterminal). 

If you already installed  [Chocolatey](https://chocolatey.org/) on your system, you can use
the following command, but if you don't have, get it through the [Microsoft Store](https://aka.ms/windowsterminal) instead, as we'll install Scoop next anyway. 

```
choco install microsoft-windows-terminal
```

To learn more on how to use and configure the terminal, head to 
[the documentation](https://github.com/microsoft/terminal/blob/master/doc/user-docs/index.md).
To learn about how to customize the background image or colors, [head
in that other direction](https://www.howtogeek.com/426346/how-to-customize-the-new-windows-terminal-app/).

## Your package manager -- [Scoop](https://scoop.sh/)

> Scoop installs the tools you know and love

```
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')
```

Scoop is a package manager for Windows 10, quite similar to MacOSX HomeBrew in spirit. There
are other package managers such as [Chocolatey](https://chocolatey.org/). From my observations, 
Scoop is more oriented to devtools whereas Chocolatey is more to general users' tools. For 
example, you can install Kotlin with Scoop but not with Chocolatey... but you can install 
the Windows Terminal with the latter! I prefer Scoop so far for its Homebrew feeling.

## Your download manager -- [aria2](https://aria2.github.io/)

> aria2 is a lightweight multi-protocol & multi-source command-line download utility. 
It supports HTTP/HTTPS, FTP, SFTP, BitTorrent and Metalink. aria2 can be manipulated 
via built-in JSON-RPC and XML-RPC interfaces.

```
scoop install aria2
```

This should speed up future downloads made by Scoop, as the latter automatically leverages 
[aria2](https://aria2.github.io/) once installed. 

> ℹ️ **A must-have** for its multi-format capabilities. For example, to download Ubuntu torrent
with secure encrypted transport and no limit on the seed ratio after the download 
is made (this will continue to seed after the download until you stop the command):

```
aria2c.exe --bt-force-encryption true --seed-ratio=0.0 -T .\ubuntu-19.10-desktop-amd64.iso.torrent
```

## Your Shell extension -- [pshazz](https://github.com/lukesampson/pshazz)

> Pshazz extends your powershell profile to add things like
> * A nicer prompt, including Git and Mercurial info
> * **Git and Mercurial tab completion**
> * An SSH helper that lets you **never enter your private key password again**
> * Sensible aliases, and an easy way to add your own aliases and remove ones you don't like

```
scoop install pshazz
```

> ℹ️ **A must-have** for its *git* command-line auto-completion and branch status.

![](https://github.com/jimleroyer/guides/raw/master/images/windows-10-cli-essentials/CLI-pshazz.png)

## Your directory compass -- [z.lua](https://github.com/skywind3000/z.lua)

> Tracks your most used directories, based on number of previously run commands. After a short learning phase, z will take you to the most popular directory that matches all of the regular expressions given on the command line. You can use Tab-Completion / Intellisense to pick directories that are not the first choice.

![Example of z.lua usage. ](https://github.com/jimleroyer/guides/raw/master/images/windows-10-cli-essentials/z.lua.png)

```
scoop install lua
scoop install z.lua

# Let's add the z.lua activation in your PowerShell profile (and create the latter
# if it doesn't exist yet). 
if (!(Test-Path $PROFILE.CurrentUserCurrentHost)) {
  New-Item $PROFILE.CurrentUserCurrentHost
}

$ZLuaLocation = "$(scoop info z.lua | select -Index 7 | ForEach-Object { $_.Trim() })\z.lua"
$ZLuaLine = "`n# z.lua activation`n" + 'Invoke-Expression ($(lua ' + $ZLuaLocation + '  --init powershell) -join "`n")'
Add-Content $PROFILE.CurrentUserCurrentHost $ZLuaLine 
```

## Your version control -- [git](https://git-scm.com/)

The popular distributed version control is installable via scoop.

```
scoop install git
```

## Your container tool -- [docker](https://www.docker.com/)

The one container solution that developers can't contain their jor for. ;)

```
scoop install docker
```


# The extra tools

A set of tools that are not essentials but quite nice to have on the CLI.

## [gitignore](https://www.gitignore.io/) (from [psutils](https://github.com/lukesampson/psutils))

> Fetches .gitignore file templates from gitignore.io and writes them to standard output.

```
scoop install gitignore
```

> ℹ️ **A must-have** to generate a gitignore file based on a combination of your favorite tools! For
example, if you are an unlikely Kotlin developer using vim to edit its files, the following would 
generate gitignore entries for both tools:

```
gitignore vim kotlin > .gitignore
```

## [touch](https://github.com/lukesampson/psutils)

The classic POSIX command, popularized by Gunther in a ding dong moment. 

```
scoop install touch
```

## [PsHosts](https://github.com/richardszalay/pshosts)

> PsHosts is a PowerShell Module that provides Cmdlets for manipulating the local hosts file on Windows, Linux, and macOS. Supports tab completion for hostnames.

```
# Install with admin account with..
Install-Module PsHosts 

# ..or with regular user but no creation/destruction commands will be permitted.
Install-Module PsHosts -Scope CurrentUser
```

## sudo ([from psutils](https://github.com/lukesampson/psutils))

A familiar tool to escalate permissions on the CLI.

```
scoop install sudo
```


# [The Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/faq)

The Windows Subsystem for Linux deserves a section of its own, as this requires some
extra instructions. Not all developers might want it but this is an indispensable when
required (or if you just prefer one of the Linux shell :neckbeard:).

> ℹ️ **A must-have** to have a Linux shell and tools a command away. Used to run projects 
and environments that heavily relies on Linux tools and has no compatibility for the 
Microsoft CLI tools. The WSL is a compatibility layer for running Linux binary executables 
(in ELF format) natively on Windows 10. Hence, with WSL enabled, Windows becomes a hybrid 
system that can adapt to the environments built for Linux command line environments (and 
potentially with POSIX compatible environments such as MacOSX), completely embracing 
these to provide the ultimate developer's experience. 

## Installation

The [installation guide is over here](https://docs.microsoft.com/en-us/windows/wsl/install-win10), 
but... here are the steps, basically:

1. Make sure the WSL is activated in your Windows 10 installation.

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

You will have to reboot if that wasn't already activated. 

You have two choices next...

2.a. Head over to the Windows store to install your favorite Linux distribution. 
[Here is the link for Ubuntu.](https://www.microsoft.com/en-us/p/ubuntu-1804/9n9tngvndl3q)

2.b. Or if you're a lazy programmer at heart and don't want to leave the comfort of the
command-line (for Ubuntu 18/x64 arch):

```
Add-AppxPackage .\CanonicalGroupLimited.Ubuntu18.04onWindows_1804.2018.817.0_x64__79rhkp1fndgsc.Appx
``` 

### Custom Linux distribution

Installing a custom distribution of your choice seems possible and some tools exist to 
make the task easy to perform. [WSLInstall](https://github.com/Biswa96/WSLInstall) is 
one which will require you to run the tool on your favorite distribution. 

## Running the Linux shell using WSL

To start the installed distribution into your session, you can either start it from your
Start menu or by executing the (*wsl*)[https://docs.microsoft.com/en-us/windows/wsl/reference] 
command on the prompt. With no parameters, the command will launch your default distribution:

```
wsl
```

Once the Linux-flavored shell comes up (most likely bash), make sure to update your distribution 
to its latest:

```
sudo apt update && sudo apt upgrade -y
```

Your distribution will keep its updates on the next WSL invocation, i.e. there
is no need to re-run it every time. Make sure to run it once in a while though
as this is no part of Windows 10 automated updates. 

## Graphical applications and misc. 

[The Ubuntu Wiki page on WSL](https://wiki.ubuntu.com/WSL) has many goodies on proper 
installation and even guidance on how to install graphical application using a *X Server*. 
**I didn't try it myself.**

## Caveats

> :warning: **A word of caution**: Do not modify the Linux files using the Windows application and tools.
For more information on that topic, [head over at this link](https://devblogs.microsoft.com/commandline/do-not-change-linux-files-using-windows-apps-and-tools/#comment-85115). 


# Troubleshooting

## unable to start ssh-agent service, error :1058

It's possible that the ssh-agent service is currently not running. Check the status with that command:

```
Get-Service | Where {$_.name –eq 'ssh-agent'}
```

If the status is *stopped*, run that command to start it:

```
Start-Service -Name ssh-agent
```

This should start the ssh-agent. 

## I see  icons on the command-line

The fonts that the custom shells use are UTF-8, so you'll need UTF-8 fonts installed. You'll also need so-called "powerline" fonts. Fortunately, there's a simple script you can run to install a whole bunch of cool fonts that will work nicely on your consoles.

Here are the steps for installing the fonts. Open a PowerShell and enter the following commands:

You will need UTF-8 fonts installed that the custom themes make use of. You can get them via
some github repository and by executing a PowerShell script with the following:

```
cd $projectDirectory
git clone https://github.com/powerline/fonts.git
.\install.ps1
```

## With the `help` cmd, I keep seeing `Get-Help cannot find the Help files for this cmdlet on this computer.`

The help files are probably not available on your Windows installation. Open a **PowerShell**
by **running it as an administrator**. You can't do that with the Windows Terminal: it has to
be a PowerShell terminal. Once opened, simply running the `help` alias command should trigger
the file download but you can explicitly ask for it by running this command:

```
Update-Help
```

All help files should be downloaded without any error. You can then have a help description
on the next execution of the `help` alias command, even for non-admin users and in the Windows
Terminal. 

## Git ask me non-stop for my passphrase

Follow steps as detailed [in this StackOverflow answer](https://stackoverflow.com/a/58784438/647641). 
This is the simplest solution for Windows 10 that does not involve extra installation of
tools whatsoever. 

