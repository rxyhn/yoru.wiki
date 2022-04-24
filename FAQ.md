In this page, you can find frequently asked questions or issues on the dotfiles.

## Common Issues
### Missing $TODO_PATH for `todo`

+ You can fix it by exporting the environment variable via your shell to somewhere safe to store your to-dos. Example:
  ```sh
  export $TODO_PATH=$HOME/.cache/todofile
  ```

## Common Questions
+ **Configure theme's colors/aesthetics?**
  - `awesome/theme/day/theme.lua` for light theme.
  - `awesome/theme/night/theme.lua` for dark theme.
+ **Configure panels and bars?**
  - `awesome/ui`
+ **Configure start-up and default applications**
  - `awesome/rc.lua`
  - `awesome/configuration/autostart`
+ **Configure Keybindings?**
  - `awesome/configuration/keys.lua`
+ **Configure client rules/behaviour?**
  - `awesome/configuration/ruled.lua`
+ **Configure client tags/workspaces?**
  - `awesome/configuration/init.lua`
+ **Configure the compositor?**
  - `awesome/theme/picom.conf`