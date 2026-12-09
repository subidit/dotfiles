# Subidit's dotfiles guide

Install Ghostty.

Create the directories and empty config files.
```sh
mkdir -p ~/{Developer,Sites} ~/.{config/{zsh,ghostty},cache,local/{share,state}}
touch ~/.{zshenv,config/{zsh/.zshrc,ghostty/config.ghostty}}
```
1. Add the XDG environment variables to `~/.zshenv`.
2. **Restart** your terminal/Ghostty or open a new terminal session to load them.

## Install Homebrew

Visit the [Homebrew website](https://brew.sh/) to install Homebrew.

## Install Zsh Plugins

```sh
brew install powerlevel10k zsh-autosuggestions zsh-syntax-highlighting
```
