# vps-stups
## VPS and Update
```
apt update && apt upgrade -y
```

## git install
```
apt install git -y
```
```
git config --global user.email "abdelatifrehamnia1@gmail.com"
git config --global user.name "Your Name"
```

## github ssh connect
```
ssh-keygen -t ed25519 -C "abdelatifrehamnia1@gmail.com"
```
```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
```
cat ~/.ssh/id_ed25519.pub
```

### test connection

```
ssh -T git@github.com
```

## Install code-server
```
curl -fsSL https://code-server.dev/install.sh | sh && systemctl enable --now code-server@root
```
### Configure for External Access
```
apt install nano -y && nano ~/.config/code-server/config.yaml
```
Look for the bind-addr line and change it from 127.0.0.1:8080 to 0.0.0.0:8080. This allows it to accept connections from outside.

Copy your password from the password: field in this file. You will need it to log in.

Save and exit (Press Ctrl + O, Enter, then Ctrl + X).

```
systemctl restart code-server@root
```
## install ollama
```
curl -fsSL https://ollama.com/install.sh | sh
```
## Install Claude Code
```
curl -fsSL https://claude.ai/install.sh | bash
```
## opencode
```
curl -fsSL https://opencode.ai/install | bash
```
