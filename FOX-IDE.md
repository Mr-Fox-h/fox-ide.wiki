Hello people on the internet, welcome to the __FOX IDE__ wiki.

## What is the FOX IDE?

Fox IDE is a simple IDE create with Neovim config and written in Lua. The goal of that to increase your speed of writing and more customizable.

Checkout my website: https://mr-fox-h.github.io

## Install

First you need to install Neovim (Version 0.8.3 or last version of Neovim) on your computer. For Linux, use this command:

```
$ git clone https://github.com/Mr-Fox-h/fox-ide.git ~/.config/nvim --depth 1 && nvim
```

For Windows, use this command:

```
$ git clone https://github.com/Mr-Fox-h/fox-ide.git $HOME\AppData\Local\nvim --depth 1 && nvim
```

Then, open Neovim and use this command:

```
:PackerUpdate
```

## Uninstall

Linux / Mac (Unix):
``` 
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
```

Windows:

```
rd -r ~\AppData\Local\nvim
rd -r ~\AppData\Local\nvim-data
```