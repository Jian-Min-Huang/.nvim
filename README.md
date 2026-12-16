# .nvim

## Installation

```bash
brew install neovim yazi tig bat
brew install deepanshumishraa/tap/leaf
brew install ripgrep fd lazygit tree-sitter fzf imagemagick git-delta
```

```bash
# required
mv ~/.config/nvim{,.bak}

# optional but recommended
mv ~/.local/share/nvim{,.bak}
mv ~/.local/state/nvim{,.bak}
mv ~/.cache/nvim{,.bak}

git clone https://github.com/LazyVim/starter ~/.config/nvim

rm -rf ~/.config/nvim/.git
```

## Configuration

```bash
ln -s ~/.nvim/config ~/.config/nvim/lua/config
ln -s ~/.nvim/plugins ~/.config/nvim/lua/plugins
mkdir -p "$HOME/Library/Application Support/lazygit"
ln -s ~/.nvim/lazygit/config.yml "$HOME/Library/Application Support/lazygit/config.yml"
ln -s ~/.nvim/tig/.tigrc ~/.tigrc
ln -s ~/.nvim/yazi/yazi.toml ~/.config/yazi/yazi.toml
ln -s ~/.nvim/yazi/init.lua ~/.config/yazi/init.lua
ya pkg add yazi-rs/plugins:full-border
ya pkg add yazi-rs/plugins:no-status
```

```bash
mkdir -p ~/Library/LaunchAgents
cp cc.jianminhuang.weatherinfo.plist ~/Library/LaunchAgents/
chmod 644 ~/Library/LaunchAgents/cc.jianminhuang.weatherinfo.plist

shortcuts run WeatherInfo

launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/cc.jianminhuang.weatherinfo.plist
launchctl kickstart -k gui/$(id -u)/cc.jianminhuang.weatherinfo
launchctl print gui/$(id -u)/cc.jianminhuang.weatherinfo | grep 'last exit'
```

### ~/.zshrc

```text
# Load Custom Aliases
[[ -r "$HOME/.nvim/.zshrc_aliases" ]] && source "$HOME/.nvim/.zshrc_aliases"
```
