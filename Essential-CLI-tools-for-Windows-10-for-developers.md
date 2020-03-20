# Welcome

This is a guide for a proper Windows 10 CLI development environment. Yeah, Linux and
MacOSX are pretty awesome in there... but Microsoft has made some tremendeous improvements
in that direction. So either you got no choice or you simply want a comfy slipper CLI
to work with on your native OS, please get on the ride with me... 

# The essential tools

## [Windows Terminal](https://github.com/microsoft/terminal)

> Windows Terminal is a new, modern, feature-rich, productive terminal application for 
command-line users. It includes many of the features most frequently requested by the Windows 
command-line community including support for tabs, rich text, globalization, configurability, 
theming & styling, and more.

At this time, the modern version of the Windows terminal is not yet available in Windows 10
default installation. [Head to the Microsoft Store and install it from there](https://aka.ms/windowsterminal).

**A must-have** for its rich CLI experience. For example, search and re-execute any previous 
command by hitting the `CTRL+R` shortcut.

If you already installed  [Chocolatey](https://chocolatey.org/) on your system (but we'll
install Scoop instead next in this guide)...

```
choco install microsoft-windows-terminal
```

## [Scoop](https://scoop.sh/)

> Scoop installs the tools you know and love

```
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')
```

Scoop is a package manager for Windows 10, quite similar to MacOSX HomeBrew in spirit. There
are other package managers such as [Chocolatey](https://chocolatey.org/). From my observations, 
Scoop is more oriented to devtools whereas Chocolatey is more to general users' tools. For 
example, you can install Kotlin with Scoop but you can install the Windows Terminal with Chocolatey. 
I prefer Scoop so far for its Homebrew feeling.

## [aria2](https://aria2.github.io/)

> aria2 is a lightweight multi-protocol & multi-source command-line download utility. 
It supports HTTP/HTTPS, FTP, SFTP, BitTorrent and Metalink. aria2 can be manipulated 
via built-in JSON-RPC and XML-RPC interfaces.

```
scoop install aria2
```

This should speed up future downloads made by Scoop, as the latter can leverage 
[aria2](https://aria2.github.io/). 

**A must-have** for its multi-format capabilities. For example, to download Ubuntu torrent
with secure encrypted transport and no limit on the seed ratio after the download 
is made (this will continue to seed after the download until you stop the command):

```
aria2c.exe --bt-force-encryption true --seed-ratio=0.0 -T .\ubuntu-19.10-desktop-amd64.iso.torrent
```

## [git](https://git-scm.com/)

The popular distributed version control is installable via scoop.

```
scoop install git
```

## [pshazz](https://github.com/lukesampson/pshazz)

> Pshazz extends your powershell profile to add things like
> * A nicer prompt, including Git and Mercurial info
> * **Git and Mercurial tab completion**
> * An SSH helper that lets you **never enter your private key password again**
> * Sensible aliases, and an easy way to add your own aliases and remove ones you don't like

```
scoop install pshazz
```

**A must-have** for its *git* command-line auto-completion.

## sudo [from psutils](https://github.com/lukesampson/psutils)

A familiar tool to escalate permissions on the CLI.

```
scoop install sudo
```

# The extra tools

A set of tools that are not essentials but quite nice to have on the CLI.

## [gitignore](https://www.gitignore.io/) (from [psutils](https://github.com/lukesampson/psutils))

> Fetches .gitignore file templates from gitignore.io and writes them to standard output.

```
scoop install gitignore
```

**A must-have** to generate a gitignore file based on a combination of your favorite tools! For
example, if you are an unlikely vim user and Kotlin developer, the following would generate
gitignore entries for both tools:

```
gitignore.cmd vim kotlin
```

## [touch](https://github.com/lukesampson/psutils)

The classic POSIX command, popularized by Gunther in a ding dong moment. 

```
scoop install touch
```
