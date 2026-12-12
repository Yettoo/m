---
title: "Hugo + Stack 纯小白个人博客搭建与避坑指南"
description: ""
date: 2026-12-12T12:41:53+08:00
image: 
math: 
license: 
comments: true
draft: false
tags: ["Hugo", "Github"]
categories: ["笔记"]
build:
    list: always    # Change to "never" to hide the page from the list
---

## 一、环境准备

1. 安装 Git：[下载地址](https://git-scm.com/install/windows)，一路 Next 即可。
2. 安装 Go ：[下载地址](https://go.dev/dl/)，选 `.msi` 安装包，一路 Next。
3. 安装 Scoop（Windows 包管理器）：在 `Windows PowerShell` 中运行：
   ```
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
   
   ```

4. 安装 Hugo Extended & Sass：在 `Windows PowerShell` 中运行：
   ```
   scoop install hugo-extended
   scoop install sass
   ```

 ⚠️ 国内网络环境，直接用 Go 拉取主题极易失败（报错 `Empty reply from server`）。在终端执行以下命令配置国内镜像：` go env -w GOPROXY=https://goproxy.cn,direct`

## 二、获取模板与基础配置

1. 打开 Stack Starter 模板仓库[GitHub地址](https://github.com/CaiJimmy/hugo-theme-stack-starter)，点击右上角 `Use this template` → `Create a new repository`，命名为 ` my-blog `。
2. 克隆到本地并进入目录：
   ```
	git clone https://github.com/你的用户名/你的仓库名.git
    cd 你的仓库名
   ```
3. 修改基础配置：打开 `config/_default/hugo.toml` 文件修改：
   ```toml
   baseURL = "https://你的用户名.github.io/你的仓库名/"   # 必须在末尾带斜杠
   languageCode = "zh-cn"
   title = "我的博客"
   ```

⚠️ 线上发布时：`baseURL` 必须是 GitHub Pages 的网址。本地预览时：如果直接运行 `hugo server`，可能会变成纯文本。解决办法：本地预览时，要么把 `baseURL` 改回 `http://localhost:1313/`，要么在启动命令加上 `hugo server --baseURL=http://localhost:1313/`。记住：推送到线上前，一定改回线上网址！

##  三、写作与本地预览

1. 新建文章：在终端进入项目目录，运行：
   ```
   hugo new post/my-first-post.md 
   ```
   (建议：文件名用英文或拼音，避免网址出现火星文，中文标题写在内容里即可)

2. 编辑文章：用 VS Code 打开 `content/post/my-first-post.md`。
   把头部信息的 `draft: true` 改为 `draft: false`（非常重要，否则线上不显示）。在 `---` 下方写正文并保存。

3. 本地预览：运行 `hugo server`。修改文件保存后，浏览器会自动刷新。

## 四、部署到线上 (GitHub Pages)

1. 开启 Pages 功能：进入 GitHub 仓库 → `Settings` → 左侧 `Pages` → 在 `Build and deployment` 下，把 `Source` 切换为 `GitHub Actions`。

2. 首次提交前的 Git 身份配置（仅需一次）：
   ```bash
   git config --global user.name "你的GitHub名字"
   git config --global user.email "你的GitHub注册邮箱"
   ```

3. 提交并推送：
   ```bash
   git add .
   git commit -m "发布第一篇博客"
   git push origin main
   ```

⚠️  如果 `git push` 报错 `Connection reset`，检查是否开启了代理。首次 push 会弹出网页授权，直接点击绿色按钮 `Authorize`。

4. 查看部署状态：点击仓库顶部的 Actions 标签页。等到变成**绿色的对勾**（约 1-2 分钟），访问你的网址即可。

## 附：日常写作“三连”口诀

以后每次写了新文章，只需要这三步：

1. 写文章，把 `draft` 改为 `false`。
2. 确认 `baseURL` 是线上地址。
3. 终端运行：
   ```bash
   git add .
   git commit -m "更新了什么(备注信息)"
   git push origin main
   ```
4. 去 GitHub 的 Actions 看绿勾，1分钟后刷新网页。