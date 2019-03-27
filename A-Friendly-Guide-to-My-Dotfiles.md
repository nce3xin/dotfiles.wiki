# Welcome to my dotfiles wiki!
## Key Bindings
All of the bindings below are in the file `~/.config/i3/config` (easily accessible by typing `i3config` in the terminal, because I add an alias in `~/.zshrc` file) and can all be easily changed.

By `Mod` I mean the Super Key, usually known as "the Windows Key."
### Window Basics
- `Mod+Enter` - Spawn terminal (the default terminal is `tilix`; run `man tilix` for more detail.)
- `Mod+shift+q` - Close window
- `Mod+up/down/left/right` - Change focus
- `Mod+d` - Rofi (For running programs without shortcuts)
- `Mod+f` - Fullscreen mode for the focused container
- `Mod+shift+up/down/left/right` - Move focused window to up/down/left/right
- `Mod+h/v` - Split window in horizontal/vertical orientation
- `Mod+shift+space` - Toggle tiling / floating
- `Mod+space` - Change focus between tiling / floating windows
### Resize Window
- First press `Mod+r` to enter the resize mode; 
- Then press `up/down/left/right` key to change size;
- Finally, `Esc` to exit resize mode.
### Workspaces
There are ten workspaces.
- `Mod+(Number)` - Go to that number workspace
- `Mod+shift+(Number)` - Send window to that workspace
### i3wm
- `Mod+shift+c` -  reload the configuration file
- `Mod+shift+r` - restart i3 in place
- `Mod+shift+e` - exit i3
## The best way to store your dotfiles
[The best way to store your dotfiles: A bare Git repository.](https://www.atlassian.com/git/tutorials/dotfiles) This repo uses this method. 