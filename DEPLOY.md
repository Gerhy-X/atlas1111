# ATLAS 部署指南

## 🚀 方案一：Vercel 部署（推荐，永久免费）

Vercel 是 Next.js 官方推荐的部署平台，完全免费且支持一键部署。

### 步骤：

1. **初始化 Git 仓库**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: ATLAS architectural design system"
   ```

2. **创建 GitHub/GitLab/AtomGit 仓库**
   - 访问 https://github.com 或 https://atomgit.com
   - 创建新仓库（命名为 `atlas`）

3. **推送代码到远程仓库**
   ```bash
   git remote add origin https://[您的仓库地址].git
   git branch -M main
   git push -u origin main
   ```

4. **一键部署到 Vercel**
   - 访问 https://vercel.com
   - 使用 GitHub/GitLab 账号登录
   - 点击 "Import Project"
   - 选择您的 `atlas` 仓库
   - 点击 "Deploy"
   - 等待 1-2 分钟，部署完成！

5. **获取公共链接**
   - 部署完成后，Vercel 会提供类似 `https://atlas-xxx.vercel.app` 的公共链接

---

## 🛜 方案二：本地隧道（临时链接）

如果您需要快速分享本地运行的项目，可以使用以下工具：

### Cloudflare Tunnel（推荐）
```bash
# 1. 安装 cloudflared
# Windows: 下载 https://github.com/cloudflare/cloudflared/releases
# macOS: brew install cloudflared

# 2. 运行隧道（假设本地服务器在 3003 端口）
cloudflared tunnel --url http://localhost:3003
```

### ngrok
```bash
# 1. 安装 ngrok
# 访问 https://ngrok.com/download

# 2. 运行隧道
ngrok http 3003
```

---

## 📦 当前本地访问

开发服务器正在运行中：
- **本地地址**：http://localhost:3003/agent-test

---

## 🏗️ 项目信息

- **框架**：Next.js 14.2.5
- **语言**：TypeScript
- **状态**：开发服务器正在运行
- **页面**：/agent-test

---

## 📝 注意事项

1. **环境变量**：此项目不需要额外环境变量
2. **API 路由**：已包含完整的后端代理
3. **构建**：`npm run build` 已验证可以正常编译

---

## 🎯 快速体验

本地服务器正在运行，您可以：
1. 使用方案一部署到 Vercel 获取永久公共链接
2. 使用方案二的隧道工具获取临时公共链接
