# GitHub Pages 发布步骤

本文档用于把 `D:\qianbaoyanjiu_site` 发布为 GitHub Pages 静态网站。

目标网站用途：支持 Chainlink Data Streams API access 申请，展示 Qianbao Market Research 的只读研究项目介绍。

---

## 0. 当前本地网站目录

```text
D:\qianbaoyanjiu_site
├── index.html
├── README.md
├── chainlink-request.md
└── assets\
    ├── logo.svg
    ├── hero-visual.svg
    └── data-flow.svg
```

发布前确认：

- 联系邮箱：`qraini52@gmail.com`
- 不包含 API key
- 不包含私钥
- 不包含钱包敏感信息
- 不包含具体交易策略细节
- 不宣称盈利

---

## 1. 推荐 GitHub 仓库名

推荐：

```text
qianbao-market-research
```

发布后的 URL 通常是：

```text
https://<你的GitHub用户名>.github.io/qianbao-market-research/
```

例如：

```text
https://aaronmoore.github.io/qianbao-market-research/
```

实际用户名以你的 GitHub 账号为准。

---

## 2. 在 GitHub 创建仓库

1. 登录 GitHub。
2. 点击右上角 `+`。
3. 选择 `New repository`。
4. Repository name 填：

```text
qianbao-market-research
```

5. Visibility 建议选择：

```text
Public
```

GitHub Pages 免费公开页面通常用 Public 最省事。

6. 不要勾选：

```text
Add a README file
Add .gitignore
Choose a license
```

因为本地目录已经有 README。

7. 点击 `Create repository`。

---

## 3. 本地初始化 Git 仓库

在 PowerShell 中运行：

```powershell
cd D:\qianbaoyanjiu_site
git init
git add .
git commit -m "Initial Qianbao Market Research website"
```

如果 Git 提示没有配置用户名/邮箱，先运行：

```powershell
git config --global user.name "Aaron Moore"
git config --global user.email "qraini52@gmail.com"
```

然后再提交：

```powershell
git commit -m "Initial Qianbao Market Research website"
```

---

## 4. 连接远程 GitHub 仓库

GitHub 创建仓库后，会显示仓库地址，格式类似：

```text
https://github.com/<你的GitHub用户名>/qianbao-market-research.git
```

运行：

```powershell
git branch -M main
git remote add origin https://github.com/<你的GitHub用户名>/qianbao-market-research.git
git push -u origin main
```

把 `<你的GitHub用户名>` 替换成你的真实 GitHub 用户名。

---

## 5. 开启 GitHub Pages

进入 GitHub 仓库页面：

```text
Settings → Pages
```

在 `Build and deployment` 里设置：

```text
Source: Deploy from a branch
Branch: main
Folder: /root
```

然后点击 Save。

GitHub 会开始部署。

通常 1-3 分钟后生效。

---

## 6. 查看网站地址

部署完成后，GitHub Pages 页面会显示：

```text
Your site is live at https://<用户名>.github.io/qianbao-market-research/
```

打开这个 URL，确认页面显示正常。

---

## 7. 提交给 Chainlink 申请时使用的信息

### Project Website

填 GitHub Pages URL：

```text
https://<用户名>.github.io/qianbao-market-research/
```

### Project Name

```text
Qianbao Market Research
```

### Project Description

可以填：

```text
Qianbao Market Research is a read-only research project focused on Polymarket crypto prediction market data, wallet behavior analysis, and oracle settlement-source verification.
```

### Data Streams Use Case

可以参考本地文件：

```text
D:\qianbaoyanjiu_site\chainlink-request.md
```

---

## 8. Chainlink 申请重点问题

申请时重点问：

```text
1. Can Data Streams reports be fetched by timestamp or queried around a specific timestamp?
2. For crypto v3 reports, should settlement-style applications use price, bid, ask, or another field?
3. Which timestamp should be used for window alignment: observationsTimestamp, validFromTimestamp, or another field?
4. Are BTC/USD, ETH/USD, SOL/USD, and DOGE/USD available on mainnet Data Streams?
5. Are there rate limits or usage guidelines for research-grade polling?
```

---

## 9. 安全注意事项

不要上传：

```text
.env
API_KEY
API_SECRET
私钥
钱包助记词
服务器 SSH key
内部策略参数
真实下单配置
```

如果未来拿到 Chainlink key，只放在本机或服务器环境变量：

```text
CHAINLINK_DATASTREAMS_API_KEY=***
CHAINLINK_DATASTREAMS_API_SECRET=***
```

不要写进 GitHub 仓库。

---

## 10. 后续更新网站

修改网页后：

```powershell
cd D:\qianbaoyanjiu_site
git add .
git commit -m "Update website content"
git push
```

GitHub Pages 会自动重新部署。

---

## 11. 当前状态

本文件只是发布步骤文档。

尚未执行：

- 创建 GitHub 仓库
- 上传代码
- 开启 GitHub Pages
- 对外发布网站

执行这些步骤前，建议再次检查网站内容和邮箱。
