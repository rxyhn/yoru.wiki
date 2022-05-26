In this page, you can find a more detailed step-by-step methods on how to install these dotfiles.

## Dependencies
### Required Dependencies

| Name | Description | Why? |
| ---- | ----------- | ---- |
| [`awesome-git`](https://github.com/awesomeWM/awesome) | A highly configurable, next generation framework window manager for X. | Isn't it obvious? |

### Other (Important) Dependencies

| Name | Description | Why? |
| ---- | ----------- | ---- |
| [`picom-git`](https://github.com/yshui/picom) | A compositor for X11. | Compositor. |
| `alacritty` | A modern terminal emulator that comes with sensible defaults, but allows for extensive configuration. | am kewl hackerman 1337 |
| `acpi`, `acpid`, `acpi_call` | A flexible and extensible daemon for delivering [ACPI events](https://wiki.archlinux.org/title/ACPI_modules "ACPI modules"). | Battery Widgets |
| `upower` | upower - UPower command line tool | Battery widget |
| `wireless_tools` | A set of tools allowing to manipulate the Wireless Extensions. | Wi-Fi Widgets |
| `pipewire`, `pipewire-pulse`, `pipewire-alsa`, | An alternative implementation of Linux sound support. | Volume Widgets |
| `rofi` | A window switcher, Application launcher and dmenu replacement. | App Launcher |
| `mpd`, `mpdris2` | Server-side application for playing music. | Music Player |
| `mpc` | Minimalist command line interface to MPD. | Music Player |
| `ncmpcpp` | Featureful ncurses based MPD client. | Music Player |
| `playerctl` | MPRIS media player command-line controller. | Music Player |
| `scrot` | Simple command-line screenshot utility for X | Screenshot Tool |
| `gpick` | Advanced color picker written in C++ using GTK+ toolkit | Color Picker |
| `xclip` | Command line interface to the X11 clipboard. | Screenshot Tool & Color Picker |
| `jq` | A lightweight and flexible command-line JSON processor. | Filtering Weather JSON Data |
| `brightnessctl` | A program to read and control device brightness. | Screen Brightness Kontoller
| `redshift` | Sets color temperature of display according to time of day. | Blue Light Widget |
| `todo-bin` | Simple todo cli program written in Rust. :octocat: | TO-DO Widget |

### Required Fonts

+ **[`SF Pro Display`](https://github.com/sahibjotsaggu/San-Francisco-Pro-Fonts)**
+ **[`SFMono Nerd Font`](https://github.com/epk/SF-Mono-Nerd-Font)**
+ **[`Material Icons`](https://github.com/google/material-design-icons)**
+ **[`Icomoon`](https://www.dropbox.com/s/hrkub2yo9iapljz/icomoon.zip?dl=0)**

## Changing User Preferences
### Changing default applications and Applications on startup

+ First of all, spawn a terminal by pressing <kbd>Mod</kbd> + <kbd>Return</kbd>. 
+ Once you have a terminal session active, you may want to navigate to the AwesomeWM config directory. You can do this by running `cd $HOME/.config/awesome/configuration`.
+ Then, open up the file `apps.lua` with your favorite text editor like `vim` or `nano` (e.g `nano apps.lua`) and look up for the section named **`Default Applications`** and for the startup applications look up for **`run_on_start_up`** section. and then change the values to your liking.
