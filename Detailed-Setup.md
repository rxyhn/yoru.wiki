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
| `wireless_tools` | A set of tools allowing to manipulate the Wireless Extensions. | Wi-Fi Widgets |
| `pulseaudio`, `pulseaudio-alsa`, `alsa-tools`, `alsa-utils` | An alternative implementation of Linux sound support. | Volume Widgets |
| `mpd`, `mpdris2` | Server-side application for playing music. | Music Widgets |
| `mpc` | Minimalist command line interface to MPD. | Music Widgets |
| `ncmpcpp` | Featureful ncurses based MPD client. | Music Player |
| `playerctl` | MPRIS media player command-line controller. | Music Player CLI Controller |
| `maim` | Make image. | Screenshot Tool |
| `jq` | A lightweight and flexible command-line JSON processor. | Filtering Weather JSON Data |
| `xclip` | Command line interface to the X11 clipboard. | Screenshot Tool |
| `ffmpeg` | Complete solution to record, convert and stream audio and video. | Screen Recording Tool |
| `brightnessctl` | A program to read and control device brightness. | Screen Brightness Kontoller
| `redshift` | Sets color temperature of display according to time of day. | Blue Light Widget |
| `todo-bin` | Simple todo cli program written in Rust. :octocat: | TO-DO Widget |

### Required Fonts
+ **[`Iosevka`](https://github.com/ryanoasis/nerd-fonts/)**

+ **[`Icomoon`](https://www.dropbox.com/s/hrkub2yo9iapljz/icomoon.zip?dl=0)**

+ **[`Material Design`](https://github.com/Templarian/MaterialDesign-Font)**

## Changing User Preferences
### Changing default applications (the tutorial™️)

+ First of all, spawn a terminal by pressing <kbd>Super</kbd> + <kbd>Return</kbd>. 
+ Once you have a terminal session active, you may want to navigate to the AwesomeWM config directory. You can do this by running `cd $HOME/.config/awesome`.
+ Then, open up the file `rc.lua` with your favorite text editor like `vim` or `nano` (e.g `nano rc.lua`) and look up for the section named **`🌊 Default Applications`** and change the values to your liking.

### Changing applications on startup

+ Once again, spawn a terminal by pressing <kbd>Super</kbd> + <kbd>Return</kbd>. 
+ Once you have a terminal session active, navigate to AwesomeWM config directory by running `cd $HOME/.config/awesome`.
+ Then, open up the file `configutation/autostart` with your favorite text editor like `vim` or `nano` (e.g `nano configutation/autostart`).
+ Lastly, change the values to your liking. To add a application, you can add `start <COMMAND TO START APP>` on the autostart file.