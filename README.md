# MobaXterm Color

![Theme sneak peak](./theme_sneak_peak.png)

This repository contains a simple color configuration setup for MobaXterm on Windows that is close to doom-one color theme.
It also describes a nice [Oh My Posh](https://ohmyposh.dev/) theme that matches nicely with doom-one.

# Terminal Color Theme

First the terminal color, go in MobaXterm's **Settings>Configuration>Terminal>Default color settings** and import the [color theme](mobaxterm_doom-one.mxtcolors).

**Note**: The colors in this them file are in RGB and can be updated to your linking if you wish to do so.

# Oh My Posh

Second is Oh My Posh, this gives a nice command line with command execution time and git branch information.
To install, follow instructions on [Oh My Posh](https://ohmyposh.dev/). But here after the commands to run for a quick install on Linux (tested on Ubuntu 22.02).

Install last version:
``` sh
curl -s https://ohmyposh.dev/install.sh | bash -s
```

Copy [OhMyPoshThem](nordcustom.omp.json) to you home and edit or create ~/.profile with the following line:
``` sh
eval "$(oh-my-posh init bash --config ~/nordcustom.omp.json)"
```
