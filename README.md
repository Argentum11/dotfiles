# dotfiles

## Setup

```bash
# 1. Run install script
cd ~/dotfiles
chmod +x install.sh
./install.sh

# 2. Add the source line to ~/.zshrc
echo 'source ~/dotfiles/shell/aliases.sh' >> ~/.zshrc

# 3. Reload your shell
source ~/.zshrc

# 4. Install global Claude Code instructions
mkdir -p ~/.claude
mkdir -p ~/claude-review
cp ./claude/CLAUDE.md ~/.claude/

# 5. Merge Claude Code settings (keeps the other keys in ~/.claude/settings.json)
[ -s ~/.claude/settings.json ] || echo '{}' > ~/.claude/settings.json
jq -s '.[0] * .[1]' ~/.claude/settings.json ./claude/settings.json > /tmp/claude-settings.json \
  && mv /tmp/claude-settings.json ~/.claude/settings.json
```
