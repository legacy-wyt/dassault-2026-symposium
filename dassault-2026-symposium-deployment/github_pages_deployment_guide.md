# 2026达索系统低空经济数字化转型研讨会 - 永久网站部署指南

本指南将详细介绍如何将您获得的“2026达索系统低空经济数字化转型研讨会”网页部署到 GitHub Pages，从而获得一个免费且永久在线的网站。您还可以选择配置自定义域名，以获得更专业、更符合您要求的网址。

## 1. GitHub Pages 简介

GitHub Pages 是 GitHub 提供的一项免费服务，允许用户直接从 GitHub 仓库托管静态网站。它非常适合个人项目、组织网站或产品展示页面，具有以下优点：

*   **免费托管**：无需支付服务器费用。
*   **版本控制**：与 Git 仓库集成，方便管理网站内容和历史版本。
*   **简单易用**：部署流程相对简单，尤其适合静态网站。
*   **HTTPS 支持**：自动为您的网站提供 HTTPS 加密，确保数据传输安全。

## 2. 部署前提条件

在开始部署之前，请确保您已具备以下条件：

*   **GitHub 账号**：如果您还没有，请访问 [GitHub 官网](https://github.com/) 注册一个免费账号。
*   **网站文件**：您已获得我提供的网站文件包（`dassault-2026-symposium` 文件夹内的所有内容，包括 `index.html`、`images` 文件夹等）。

## 3. 部署到 GitHub Pages 的步骤

请按照以下步骤将您的网站部署到 GitHub Pages：

### 步骤 3.1：创建新的 GitHub 仓库

1.  登录您的 GitHub 账号。
2.  点击页面右上角的“+”号，选择“New repository”（新建仓库）。
3.  **Repository name (仓库名称)**：建议命名为 `dassault-2026-symposium` 或其他有意义的名称。**如果您希望使用 `username.github.io` 这样的个人主页域名，仓库名称必须是 `您的GitHub用户名.github.io`。**
4.  **Description (描述)**：填写仓库的简要描述，例如“2026达索系统低空经济数字化转型研讨会官方网站”。
5.  **Public (公开)**：选择“Public”，因为 GitHub Pages 只能托管公开仓库的网站。
6.  **Add a README file (添加 README 文件)**：**不要勾选**，我们稍后会上传自己的文件。
7.  点击“Create repository”（创建仓库）。

### 步骤 3.2：上传网站文件

1.  进入您刚刚创建的 GitHub 仓库页面。
2.  点击“uploading an existing file”（上传现有文件）链接。
3.  将我提供的 `dassault-2026-symposium` 文件夹内的所有文件和文件夹（`index.html`、`images` 文件夹等）直接拖拽到 GitHub 页面中的文件上传区域。
4.  在页面底部，填写提交信息（例如“Initial website commit”），然后点击“Commit changes”（提交更改）。

### 步骤 3.3：启用 GitHub Pages

1.  在您的仓库页面，点击顶部的“Settings”（设置）选项卡。
2.  在左侧导航栏中，点击“Pages”。
3.  在“Branch”（分支）部分，选择您的主分支（通常是 `main` 或 `master`），然后点击“Save”（保存）。
4.  GitHub Pages 将开始构建您的网站。通常需要几分钟时间。页面会显示“Your site is published at [您的网站URL]”。

### 步骤 3.4：访问您的网站

*   **默认网址**：您的网站将通过以下格式的 URL 访问：
    *   如果仓库名称是 `username.github.io`，则网址为 `https://username.github.io`。
    *   如果仓库名称是其他名称（例如 `dassault-2026-symposium`），则网址为 `https://username.github.io/dassault-2026-symposium/`。

## 4. 配置自定义域名（可选）

如果您希望拥有一个更专业、更易记的网址（例如 `www.dassault-symposium-2026.com`），您可以配置自定义域名。

### 步骤 4.1：购买自定义域名

1.  选择一个域名注册商（例如阿里云、腾讯云、GoDaddy、Namecheap 等）。
2.  搜索并购买您想要的域名，例如 `dassault-symposium-2026.com`。

### 步骤 4.2：配置 DNS 记录

您需要在域名注册商的 DNS 管理界面中添加或修改 DNS 记录，指向 GitHub Pages 的服务器。

1.  **添加 A 记录**：
    *   主机记录（Host）：`@` (代表您的主域名，例如 `dassault-symposium-2026.com`)
    *   记录类型（Type）：`A`
    *   记录值（Value）：填写以下 GitHub Pages 的 IP 地址（请全部添加）：
        *   `185.199.108.153`
        *   `185.199.109.153`
        *   `185.199.110.153`
        *   `185.199.111.153`

2.  **添加 CNAME 记录（可选，用于 `www` 子域名）**：
    *   主机记录（Host）：`www`
    *   记录类型（Type）：`CNAME`
    *   记录值（Value）：填写您的 GitHub Pages 默认域名，例如 `username.github.io`。

    *注意：DNS 记录的更改可能需要几分钟到几小时才能全球生效。*

### 步骤 4.3：在 GitHub Pages 中设置自定义域名

1.  回到您的 GitHub 仓库页面，点击“Settings”（设置）选项卡。
2.  在左侧导航栏中，点击“Pages”。
3.  在“Custom domain”（自定义域名）部分，输入您的自定义域名（例如 `www.dassault-symposium-2026.com` 或 `dassault-symposium-2026.com`）。
4.  点击“Save”（保存）。
5.  勾选“Enforce HTTPS”（强制 HTTPS）选项，确保您的网站通过安全连接访问。

*注意：如果 DNS 配置正确，GitHub Pages 会自动为您配置 SSL 证书，这可能需要一些时间。*

## 5. 网站优势重申

无论您选择默认的 GitHub Pages 域名还是自定义域名，您的网站都将具备以下优势：

*   **(a) 更直观地探索数据**：通过交互式图表和进度条，您可以清晰地看到数字化赋能的各项价值维度。
*   **(b) 更好地理解趋势**：实时倒计时和结构化的议程安排，帮助您快速把握行业动态和会议重点。
*   **(c) 方便保存或分享**：网页内置一键下载功能，您可以随时保存高清邀请函图片或将网页链接分享给合作伙伴。

## 6. 总结

通过以上步骤，您将能够成功部署您的“2026达索系统低空经济数字化转型研讨会”网站，并使其永久在线。如果您在部署过程中遇到任何问题，可以查阅 GitHub Pages 的官方文档或寻求社区帮助。

**作者：Manus AI**
