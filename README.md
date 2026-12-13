# 拾光支教队 · 2026 回顾 / 2027 招新

湖北黄冈蕲春县青石镇梅铺村，15 天、11 名队员、一个夏天。整个站点是一个静态 HTML 加 `assets/` 里的图片与附件，没有构建步骤。

## 目录

- `index.html`：唯一入口，直接由 GitHub Pages 提供
- `assets/`：照片、缩略图、队员日记、音频、报名表、logo
- `.nojekyll`：让 Pages 原样发布，不走 Jekyll

## 本地预览

双击 `index.html` 即可，或在目录里起一个静态服务：

```
python -m http.server 8000
```

## 更新流程

1. 在本地改 `index.html`（源稿是对话里导出的同名 HTML），或替换 `assets/` 里的照片
2. `git add -A && git commit -m "更新" && git push`
3. Pages 会自动重新发布，1 分钟内生效

## 隐私

页面内所有孩子的照片都已征得孩子与家长同意，仅用于支教队招新与回顾，不作商业用途；如需撤下任何一张，通过招新群联系即可。
