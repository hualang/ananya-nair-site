# Ananya Nair · Personal Site

Gemini 复刻的个人品牌单页（静态 HTML + 切图素材）。

## 本地预览

```bash
cd ananya-nair-site
python3 -m http.server 8080
```

浏览器打开：<http://127.0.0.1:8080>

## 推到 GitHub（首次）

```bash
cd ananya-nair-site
git init
git add .
git commit -m "Initial commit: Ananya Nair personal site"
gh repo create ananya-nair-site --public --source . --remote origin --push
```

没有 `gh` 或不想用 CLI 时：在 GitHub 网页新建空仓库，然后：

```bash
git remote add origin git@github.com:<你的用户名>/ananya-nair-site.git
git push -u origin main
```

## GitHub Pages（GHA 自动部署）

仓库里已有 `.github/workflows/deploy-pages.yml`。

推送 `main` 后：

1. 打开 GitHub 仓库 → **Settings** → **Pages**
2. **Build and deployment** → Source 选 **GitHub Actions**
3. 等 Actions 跑绿，访问：`https://<用户名>.github.io/ananya-nair-site/`

之后每次 `git push`，GHA 会自动重新部署。

## 目录

```
ananya-nair-site/
├── index.html          # 单页站点
├── assets/             # GPT 切图素材
└── .github/workflows/  # Pages 部署流水线
```
