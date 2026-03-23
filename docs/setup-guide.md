# 🖥️ Mac 开发环境装机手册

> 从零开始配置 Mac 开发环境
> 基于 utowooCN 的实际开发配置

---

## 📋 目录

1. [系统准备](#1-系统准备)
2. [基础开发工具](#2-基础开发工具)
3. [编程语言环境](#3-编程语言环境)
4. [开发工具与编辑器](#4-开发工具与编辑器)
5. [数据库与服务](#5-数据库与服务)
6. [常用软件安装](#6-常用软件安装)
7. [Git 配置](#7-git-配置)
8. [终端美化](#8-终端美化)
9. [验证安装](#9-验证安装)

---

## 1. 系统准备

### 安装 Homebrew（包管理器）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> 💡 中国大陆地区可使用镜像：
> ```bash
> /bin/bash -c "$(curl -fsSL https://ghproxy.com/https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
> ```

### 更新系统工具

```bash
brew update
brew upgrade
```

---

## 2. 基础开发工具

```bash
# 安装基础命令行工具
brew install git
brew install wget
brew install curl
brew install zsh

# 设置 zsh 为默认 shell
chsh -s /usr/local/bin/zsh
```

---

## 3. 编程语言环境

### Node.js

```bash
# 使用 nvm 管理 Node.js 版本
brew install nvm

# 创建 nvm 目录
mkdir ~/.nvm

# 添加到 zshrc
echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.zshrc
echo '[ -s "/usr/local/opt/nvm/nvm.sh" ] && . "/usr/local/opt/nvm/nvm.sh"' >> ~/.zshrc

# 安装 Node.js LTS 版本
nvm install --lts
nvm use --lts

# 验证
node --version  # v22.x.x
npm --version   # 10.x.x
```

### Python

```bash
# macOS 已自带 Python 3，建议使用 pyenv 管理多版本
brew install pyenv

# 添加到 zshrc
echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc

# 安装 Python 3.11
pyenv install 3.11.4
pyenv global 3.11.4

# 验证
python3 --version  # Python 3.11.4
```

### Java

```bash
# macOS 已自带 Java 8
java -version  # 1.8.0_333

# 如需更高版本，使用 SDKMAN
brew install sdkman
# 或手动安装 JDK
```

---

## 4. 开发工具与编辑器

### VS Code

```bash
brew install --cask visual-studio-code
```

### Cursor (AI 编程助手)

```bash
brew install --cask cursor
```

### JetBrains 全家桶

```bash
# IntelliJ IDEA
brew install --cask intellij-idea

# PyCharm
brew install --cask pycharm

# WebStorm
brew install --cask webstorm

# GoLand
brew install --cask goland

# DataGrip (数据库)
brew install --cask datagrip
```

### Xcode

```bash
# 通过 App Store 或命令行
xcode-select --install
```

---

## 5. 数据库与服务

### Docker

```bash
brew install --cask docker
```

> 启动 Docker Desktop 后验证：`docker --version`

### MongoDB Compass

```bash
brew install --cask mongodb-compass
```

### MySQL

```bash
brew install mysql
brew services start mysql
```

### PostgreSQL

```bash
brew install postgresql
brew services start postgresql
```

### Redis

```bash
brew install redis
brew services start redis
```

---

## 6. 常用软件安装

### 通讯工具

```bash
# 微信
brew install --cask wechat

# QQ
brew install --cask qq

# Discord
brew install --cask discord

# Slack
brew install --cask slack

# 企业微信
brew install --cask wworkweixn
```

### 设计工具

```bash
# Figma
brew install --cask figma

# Sketch
brew install --cask sketch
```

### 办公工具

```bash
# Microsoft Office
brew install --cask microsoft-office

# Notion
brew install --cask notion

# Notion Calendar
brew install --cask notion-calendar
```

### 浏览器

```bash
# Chrome
brew install --cask google-chrome

# Firefox
brew install --cask firefox

# Edge
brew install --cask microsoft-edge
```

### 开发辅助

```bash
# Postman (API 测试)
brew install --cask postman

# Charles (抓包工具)
brew install --cask charles

# iTerm2 (增强终端)
brew install --cask iterm2

# TablePlus (数据库 GUI)
brew install --cask tableplus

# SwitchHosts (Hosts 管理)
brew install --cask swithosts
```

### 实用工具

```bash
# 百度网盘
brew install --cask baidunetdisk

# OneDrive
brew install --cask onedrive

# OBS (直播录屏)
brew install --cask obs

# The Unarchiver (解压缩)
brew install --cask the-unarchiver
```

---

## 7. Git 配置

```bash
# 设置用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "your.email@example.com"

# 添加到 SSH Agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# 复制公钥到剪贴板
pbcopy < ~/.ssh/id_ed25519.pub
# 然后添加到 GitHub → Settings → SSH Keys
```

### Git 别名（提升效率）

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.df diff
git config --global alias.lg "log --oneline --graph --all"
```

---

## 8. 终端美化

### Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

> 💡 中国大陆：
> ```bash
> sh -c "$(curl -fsSL https://ghproxy.com/https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
> ```

### 插件推荐

```bash
# zsh-autosuggestions (命令建议)
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting (语法高亮)
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

# z (快速跳转)
git clone https://github.com/agkozak/zsh-z ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-z
```

### 修改 .zshrc 启用插件

```bash
# 编辑 .zshrc
nano ~/.zshrc

# 找到 plugins=()，修改为：
plugins=(
  git
  zsh-autosuggestions
  zsh-syntax-highlighting
  z
  docker
  node
  npm
  python
)
```

### Starship (Prompt 美化)

```bash
brew install starship

# 添加到 .zshrc
echo 'eval "$(starship init zsh)"' >> ~/.zshrc
```

---

## 9. 验证安装

运行以下命令验证环境：

```bash
# 基础工具
node --version     # Node.js
npm --version      # npm
python3 --version  # Python
java -version      # Java
git --version      # Git
docker --version   # Docker
brew --version     # Homebrew

# 检查 zsh
zsh --version

# 检查服务
brew services list
```

---

## 📦 快速安装脚本

创建 `setup.sh` 一键安装：

```bash
#!/bin/bash

echo "🔧 开始安装开发环境..."

# 安装 Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 基础工具
brew install git wget curl zsh

# 编程语言
brew install nvm pyenv

# 开发工具
brew install --cask visual-studio-code cursor docker

# 数据库
brew install mysql postgresql redis

# 终端美化
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

echo "✅ 环境安装完成！"
```

---

## 🔗 相关链接

- [Homebrew 官网](https://brew.sh)
- [Oh My Zsh](https://ohmyz.sh)
- [nvm](https://github.com/nvm-sh/nvm)
- [pyenv](https://github.com/pyenv/pyenv)
- [Starship](https://starship.rs)

---

*本手册基于 utowooCN 的开发环境配置*
*最后更新：2026-03-23*
