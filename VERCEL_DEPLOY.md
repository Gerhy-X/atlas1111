# 🚀 超简单 Vercel 部署指南

## 方式一：最简单（推荐）

### 只需 3 步！

#### 第一步：去 GitHub 创建仓库
1. 访问：https://github.com/new
2. 仓库名称填：`atlas`
3. 选择 **Public**（公开）
4. 点击 **Create repository**（创建仓库）

#### 第二步：上传代码
1. 在 GitHub 仓库页面，点击 **uploading an existing file**
2. 打开 `d:\GMIIII coding\atlas` 文件夹
3. **全选所有文件**（不要选外面的 atlas 文件夹，选里面的所有内容）
4. 拖拽到 GitHub 页面
5. 点击 **Commit changes**（提交）

#### 第三步：一键部署到 Vercel
1. 访问：https://vercel.com
2. 点击 **Sign Up**（注册），用 GitHub 账号登录
3. 点击 **Add New** → **Project**
4. 找到你的 `atlas` 仓库，点击 **Import**
5. 点击 **Deploy**（部署）
6. **等待 1-2 分钟**，部署完成！

---

## 方式二：有 Git 的话

如果你电脑有 Git，用这个更专业：

```bash
cd "d:\GMIIII coding\atlas"
git init
git add .
git commit -m "ATLAS architectural design system"
```

然后按照 GitHub 的提示推送到仓库，再去 Vercel 部署。

---

## 🎉 部署完成后

你会得到一个类似这样的链接：
`https://atlas-xxx.vercel.app`

任何人都可以访问这个链接！

---

## ✅ 当前状态

- 本地服务器：http://localhost:3003/agent-test（可用）
- 项目已准备好部署
