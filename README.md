# My Digital Journal

Technical learning journal built with **Hugo** + **PaperMod**.

Live site: https://thehwang.github.io/

## Local preview

```bash
cd p-repos/my-digital-journal
hugo server -D
```

Open http://localhost:1313/

- English home: `/`
- 中文 home: `/zh/`
- RSS: `/index.xml` and `/zh/index.xml`
- Categories / Tags / Archives / Search: via top nav

## New post

```bash
# English
hugo new content content/en/posts/my-topic.md

# 中文
hugo new content content/zh/posts/my-topic.md
```

Set `draft: false` when ready, then refresh the local server.

## Layout (high level)

```
my-digital-journal/
├── hugo.yaml          # site + bilingual + PaperMod config
├── content/
│   ├── en/            # English pages & posts
│   └── zh/            # 中文 pages & posts
├── .github/workflows/ # GitHub Pages deploy
└── themes/PaperMod/   # git submodule
```

## Deploy

Push to `main`. GitHub Actions builds Hugo and publishes to GitHub Pages.

```bash
git add -A
git commit -m "Update site"
git push
```
