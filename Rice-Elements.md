# Dashboard
+ Activate it with <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd> **OR** middle clicking **OR** pressing the AwesomeWM logo on the bar.
+ **To be filled**
+ **To be filled**

# Dock
This section is about the current version of the dock and how to make it your own (if you want to copy it to your rice or use this rice and want to modify it or add/remove some pinned apps)

## Usage
After requiring the dock it can be initialized with `dock.init`. In the current version the init function is used in the following format: `dock.init(screen, height, bottom_offset, shaping, pinned_apps)`. Note, that the bottom_offset needs to be bigger than 0, or else you wont be able to have the dock shown on your screen, because the trigger mechanism is very very simple right now. The overall shaping is applied on every object that can have a shape.

The pinned_apps consist of an array with the single pinned apps, each having a `start_cmd` and `icon` attribute. Right now both need to be supplied or else the app will not be shown. The activity stats are not visible on the pinned app icon itself, as this functionality isn't implemented here (it will be there some time tho). The pinned_apps are only application starters for now.

example usage:
```
dock.init(screen.primary, 50, 5, gears.shape.rounded_rect, {
  {
    start_cmd = "firefox",
    icon = "/path/to/icon"
  },
  {
    start_cmd = "discord",
    icon = "/path/to/icon"
})
```
in this example, Firefox would be left of Discord in the dock

## Some TODO's on the dock (for paulhersch, see this as TODO for the yet to be dock repo):
- [ ] use more modern declarative init structure
- [ ] make pinned apps behave like a part of the tasklist
- [ ] add a few more theming options (shapes and colors)
- [ ] simplify helper functions (nobody wants boilerplate code in the main definitions)
- [ ] publish as singular project for easier usage