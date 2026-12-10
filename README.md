# gh-pages · GitHub Pages 发布包

这个目录就是仓库 **`Kevinnest/gh-pages`** 的根目录内容。

```
index.html               # 目录页（访问站点根路径时显示；不需要可以删）
minimax-h3-arch.html     # 报告本体，单文件、无外部依赖
.nojekyll                # 告诉 GitHub 不要用 Jekyll 处理（省一次构建，也避免 Liquid 误解析）
README.md                # 本文件
```

发布后的地址（项目页，路径里带仓库名）：

- https://kevinnest.github.io/gh-pages/ → 目录页
- https://kevinnest.github.io/gh-pages/minimax-h3-arch.html → 报告

> 想要像 `https://kevinnest.github.io/minimax-h3-arch.html` 这种**不带 `/gh-pages/`** 的地址，
> 需要把仓库改名成 `Kevinnest.github.io`（GitHub → Settings → Rename），
> 然后 `git remote set-url origin https://github.com/Kevinnest/Kevinnest.github.io.git`，
> Pages 里重新选一次分支即可，文件不用动。

---

## 现在只差一步 push

仓库已建好、内容还是空的。本目录已经 `git init` + commit + 配好 remote 和公司代理，
直接执行：

```powershell
cd gh-pages
git push -u origin master
```

首次会弹 GitHub 登录窗（Git Credential Manager）：**用户名**填 `Kevinnest`，
**密码**处填 **Personal Access Token**（不是登录密码）。
Token：GitHub → Settings → Developer settings → Personal access tokens →
Fine-grained tokens → 只给 `gh-pages` 仓库 **Contents: Read and write**。

> 本机 SSH 到 github.com 不通（22 / 443 都超时），所以用 HTTPS；
> 直连也被墙，已在 `.git/config` 里配了公司代理 `http://proxyde.huawei.com:8080`。

---

## 然后开启 Pages（一次性）

仓库 **Settings → Pages**：

- Source 选 **Deploy from a branch**
- Branch 选 **master**，目录选 **/ (root)** → **Save**
- 等 30–60 秒，打开 https://kevinnest.github.io/gh-pages/minimax-h3-arch.html

## 以后更新报告

```powershell
# 覆盖 gh-pages/minimax-h3-arch.html 后：
cd gh-pages
git add -A
git commit -m "update report"
git push
```

推送后 30–60 秒生效；浏览器强刷（Ctrl+F5）避免缓存。

## 另一条路：网页上传（不需要 git 和代理）

1. 打开 https://github.com/Kevinnest/gh-pages
2. **Add file → Upload files**，把 `index.html`、`minimax-h3-arch.html` 拖进去 → Commit
3. **Add file → Create new file**，文件名 `.nojekyll`（内容留空）→ Commit
4. 再做上面的「开启 Pages」

---

## 常见坑

| 现象 | 原因 / 解决 |
|---|---|
| push 报 `Could not connect to server` | 代理没生效：确认 `git config --get http.proxy` 有值；离开公司网就 `git config --unset http.proxy` |
| push 报 403 / authentication failed | 密码处必须填 PAT，不是 GitHub 登录密码；PAT 过期要重新生成 |
| push 报 `non-fast-forward` | 远端已有 commit（建仓库时勾了 README）：先 `git pull --rebase origin master` |
| 打开是 404 | Pages 还没发布完；或仓库名/分支/目录选错；或文件不在所选目录 |
| 页面样式全丢、显示源码 | 选成了别的目录，或把文件放进了子目录却没写路径 |
| 私密仓库开不了 Pages | 免费账号只支持公开仓库；私密仓库需要 Pro/Team |
| 改了没生效 | 等 Actions 里 `pages build and deployment` 跑完，再强刷 |
| 中文乱码 | 文件必须是 UTF-8（本目录已是） |

## 体积与限制

GitHub Pages 软限制：站点 ≤ 1 GB、月流量 ≤ 100 GB、每小时 ≤ 10 次构建。
本报告 162 KB，单文件无依赖，完全够用。