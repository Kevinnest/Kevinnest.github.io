# gh-pages · GitHub Pages 发布包

这个目录就是 `<username>.github.io` 仓库的根目录内容，直接推上去即可。

```
index.html               # 目录页（根路径打开时显示；不需要可以删）
minimax-h3-arch.html     # 报告本体，单文件、无外部依赖
.nojekyll                # 告诉 GitHub 不要用 Jekyll 处理（省一次构建，也避免 Liquid 误解析）
README.md                # 本文件
```

发布后的地址：

- https://kevinnest.github.io/  →  目录页
- https://kevinnest.github.io/minimax-h3-arch.html  →  报告

---

## 路线 A：网页上传（最省事，不需要 git）

1. 打开 https://github.com/new
   - Repository name 必须正好是 **`Kevinnest.github.io`**（先小写也认，但仓库名按 GitHub 用户名走）
   - 选 **Public**（免费账号的 Pages 只能从公开仓库发布）
   - 不要勾 "Add a README file"，直接 Create repository
2. 进入仓库 → **Add file → Upload files** → 把 `index.html`、`minimax-h3-arch.html` 拖进去 → **Commit changes**
3. 再 **Add file → Create new file** → 文件名填 `.nojekyll`（内容留空）→ Commit
4. 仓库 **Settings → Pages**
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)** → **Save**
5. 等 30–60 秒，打开 https://kevinnest.github.io/minimax-h3-arch.html

## 路线 B：本机 git 推上去（已 init 并提交好，只差 push）

> 注意：这台机器 **SSH 到 github.com 不通**（22 和 443 都超时，已在 2026-12-10 验证），
> 但 **HTTPS 走代理是通的**（`git ls-remote` 成功），所以请用 HTTPS。

```powershell
cd gh-pages

# 首次推送会弹窗要账号：用户名填 GitHub 账号，密码处填 Personal Access Token（不是登录密码）
git push -u origin main
```

Token 生成：GitHub → Settings → Developer settings → Personal access tokens →
Tokens (classic) → Generate new token，勾 **repo**；或 Fine-grained token 只给该仓库 **Contents: Read and write**。

如果仓库名不是 `Kevinnest.github.io`（比如想用项目页 `my-reports`）：

```powershell
git remote set-url origin https://github.com/Kevinnest/my-reports.git
git push -u origin main
# 地址变成 https://kevinnest.github.io/my-reports/minimax-h3-arch.html
```

## 以后更新报告

```powershell
# 覆盖 gh-pages/minimax-h3-arch.html 后：
cd gh-pages
git add -A
git commit -m "update report"
git push
```

推送后 30–60 秒生效；浏览器强刷（Ctrl+F5）避免缓存。

---

## 常见坑

| 现象 | 原因 / 解决 |
|---|---|
| 404 | 仓库名不是 `<用户名>.github.io`；或 Pages 还没发布完；或文件不在所选目录（root / docs） |
| 页面样式全丢、显示源码 | 选错了目录，或者把文件放进了子目录却没加路径 |
| 打开是 Jekyll 构建失败 | 仓库里 `_` 开头的文件/目录被 Jekyll 忽略，加 `.nojekyll` |
| 私密仓库开不了 Pages | 免费账号只支持公开仓库；私密仓库需要 Pro/Team |
| 改了没生效 | 等构建（Actions 里有 pages build and deployment 记录），再强刷 |
| 中文乱码 | 文件必须是 UTF-8（本目录已是） |

## 体积与限制

GitHub Pages 软限制：站点 ≤ 1 GB、月流量 ≤ 100 GB、每小时 ≤ 10 次构建。
本报告 162 KB，单文件无依赖，完全够用。