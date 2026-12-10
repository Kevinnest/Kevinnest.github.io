# Kevinnest.github.io · 发布包

这个目录就是仓库 **`Kevinnest/Kevinnest.github.io`**（用户主页站）的根目录内容。

```
index.html               # 目录页（访问站点根路径时显示；不需要可以删）
minimax-h3-arch.html     # 报告本体，单文件、无外部依赖
.nojekyll                # 告诉 GitHub 不要用 Jekyll 处理（省一次构建，也避免 Liquid 误解析）
README.md                # 本文件
```

线上地址（无项目名前缀，因为仓库名就是 `<用户名>.github.io`）：

- https://kevinnest.github.io/ → 目录页
- https://kevinnest.github.io/minimax-h3-arch.html → 报告

> 历史：仓库原本叫 `gh-pages`（项目站，地址带 `/gh-pages/`），2026-12-10 已重命名为
> `Kevinnest.github.io`，Pages 配置（`master` / `(root)`）自动跟随，旧路径 `/gh-pages/...` 现在返回 404。

---

## 发布状态

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/Kevinnest/Kevinnest.github.io |
| 默认分支 | `master` |
| Pages | Deploy from a branch → `master` / `(root)`，状态 `built` |
| 站点 | https://kevinnest.github.io/ |
| 构建 | 每次 push 自动跑 `pages build and deployment`，约 30–60 秒 |

## 以后更新报告

```powershell
# 覆盖 gh-pages/minimax-h3-arch.html 后：
cd gh-pages
git add -A
git commit -m "update report"
git push
```

推送后 30–60 秒生效；浏览器强刷（Ctrl+F5）避免缓存。

## 新增一份报告

1. 把 `new-report.html` 放进本目录并 push
2. 在本目录的 `index.html` 里加一张卡片：

```html
<a class="card" href="./new-report.html">
  <div class="t">标题<span>new-report.html</span></div>
  <div class="d">一句话说明。</div>
</a>
```

3. 访问 `https://kevinnest.github.io/new-report.html`

---

## 网络与凭证（本机特有）

- **SSH 不通**：github.com 的 22 / 443 都超时，只能用 HTTPS。
- **直连被墙**：已在 `gh-pages/.git/config` 配了公司代理 `http://proxyde.huawei.com:8080`。
  离开公司网络时执行 `git config --unset http.proxy`，回来再加回。
- **凭证**：Git Credential Manager 已缓存 GitHub 凭据，push 不会再弹登录窗；
  需要重新登录时，密码处填 **Personal Access Token**（不是登录密码）。

## 常见坑

| 现象 | 原因 / 解决 |
|---|---|
| push 报 `Could not connect to server` | 代理没生效：`git config --get http.proxy` 应有值 |
| push 报 403 / authentication failed | 密码处必须填 PAT；PAT 过期要重新生成 |
| push 报 `non-fast-forward` | 先 `git pull --rebase origin master` |
| 打开 404 | 构建还没跑完；或文件不在 `master` 根目录 |
| 旧 `/gh-pages/...` 链接 404 | 仓库已改名，Pages 不做旧路径跳转，更新外链即可 |
| 改了没生效 | 等 Actions 里 `pages build and deployment` 完成，再强刷 |
| 私密仓库开不了 Pages | 免费账号只支持公开仓库 |

## 体积与限制

GitHub Pages 软限制：站点 ≤ 1 GB、月流量 ≤ 100 GB、每小时 ≤ 10 次构建。
本报告 162 KB，单文件无依赖，完全够用。