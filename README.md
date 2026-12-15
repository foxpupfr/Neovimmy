# Neovimmy
___

# Table of contents

- [1. About the config](#about)
- [2. Installation of dependencies](#installation-of-dependencies)
- [3. Installation of actuall configuration](#actual-installation)
- [4. Usage](#usage)
- [5. Known quirks and fixes](#known-quirks-and-fixes)

# About

This is a neovim configuration which focuses on being minimalistic and having not so many hard Keybinds to learn

I have aimed to make the installation and usage as much easy as possible hope you enjoy :3

If you don't know what vim or neovim is you can checkout https://www.vim.org and https://neovim.io 

# Installation of dependencies

- Make sure you have `Neovim (v0.12+)`, `Python3`, `nerdfonts`, `git`,`ripgrep`, `a c compiler` and `tree-sitter-cli` installed on your system.
- `git` is expected to installed already.
- Most installation methods listed here make use of the terminal
- Some installation methods for Neovim, python3, tree-sitter-cli etc... are listed below.
- Method to install basic nerdfonts have been provided for Windows and linux users
- If you want custom nerdfonts please visit https://nerdfonts.com

#### For arch and arch based distros
```
sudo pacman -S neovim python3 tree-sitter-cli ripgrep gcc
```

#### For windows
- First open powershell then enter the following line by line
```
winget install neovim 
```
```
winget install python3 --id Python.Python.3.14
```
```
winget install BurntSushi.ripgrep.MSVC
```
```
winget install Zig.Zig
```
```
winget install ryanoasis.CaskaydiaCove -s winget-font
```
#### Nerdfont installation for linux users
```
curl -fsSL https://raw.githubusercontent.com/getnf/getnf/main/install.sh | bash && ~/.local/bin/getnf -i CascadiaCode
```
#### Universal method (for treesitter)
```
npm install -g tree-sitter-cli # Universal Node.js installtion method
```

# Actual installation

- To use the nvim config for current user paste this in terminal.
- These commands assume that either you have no nvim config or you dont need you existing one if you do want to save existing config please back it up.

### linux
```
git clone https://github.com/foxpupfr/neovimmy.git
rm -rf ~/.config/nvim
cp -r dotfiles/nvim ~/.config 
```
- To remove this nvim config 
```
rm -rf ~/.config/nvim 
```
- You will have to install lsp server manually and add `vim.lsp.enable("<name-of-lsp-server>")` in your `~/.config/nvim/init.lua` use internet for help maybe !

### Windows
- I suggest using powershell
- Before installing you have to enable the nerdfont you installed in powershell go to powershell properties (right click on top bar of powershell) -> font -> Select CaskaydiaCove NFM in the font Selection window -> click ok
```
git clone https://github.com/foxpupfr/neovimmy.git
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "~/AppData/Local/nvim-data"
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "~/AppData/Local/nvim"
cp -Recurse dotfiles/nvim ~/Appdata/Local
```
- To remove this nvim config 
```
Remove-Item -Recurse -Force "~/Appdata/Local/nvim-data" 
Remove-Item -Recurse -Force "~/Appdata/Local/nvim"
```
- You will have to install lsp server manually and add `vim.lsp.enable("<name-of-lsp-server>")` in your `~/Appdata/Local/nvim/init.lua` use internet for help maybe !

# Usage

- Enter nvim in either powershell (for windows) or your linux terminal and press enter 

## Keybinds
- `<space>` has been assigned as the leaderkey 
- use all keybinds in normal mode

##### Telescope (fuzzy finder)
- For nvim-telescope live grep use  `<space> + fg` (fg stands for fuzzy grep)
- For nvim-telescope file find use `<space> + ff` (ff stands for fuzzy files)
- For nvim-telescope buffers use `<space> + fb` (fb stands for fuzzy buffers) // Not so important
- For nvim-telescope help tags use `<space> + fh` (fh stands for fuzzy help)  // Not so important

##### Filetree
- For nvim-filetree-open use `<space> + fs + <enter>` to open filetree. (fs stands for filetree start)
- For nvim-filetree-close use `<space> + fe + <enter>` to close filetree. (fe stands for filetree end)

##### Search Plugin
- For onesearch use `<space> + ss` (ss starts for search start)
- For aborting onesearch use `<space> + se` (se stands for search end)

##### Themes and transparency
- For making nvim transparent use `<space> + tt` (tt stands for transparent toggle) //Not so important 
- For changing themes use '<space> + th' (th stands for themes)

- For adding themes to or remove themes you have to modify the conifig at `~/.config/nvim/lua/conifg/plugins/themery.lua` (`~/Appdata/Local/nvim/lua/conifg/plugins/themery.lua` for windows) and `~/.config/nvim/lua/conifg/plugins/themes.lua` (`~/Appdata/Local/nvim/lua/conifg/plugins/themes.lua` for windows) or  (I suggest taking help of AI too help you learn how to modify conifgs, learn while doing tho :D )

## Commands
- For installing treesitter parser for syntax highlighting while in Neovim normal mode paste this, then exit and reopen Neovim.
```:TSInstall <language-name>```
- Example

```:TSInstall python```
```:TSInstall rust```
# Known quirks and fixes
- Nothing as of now if you follow everything correctly

