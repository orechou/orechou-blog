# 奥力手记

博客使用 Kami 主题，需要 Hugo 0.165.0 或更新版本。文章、日记和周刊在 `content/`，画廊和页脚音乐分别读取 `data/paintings.json` 和 `data/music.json`。

## 本地预览

在 `orechou-blog` 目录运行以下命令，可直接联调工作区内的 `../hugo-theme-kami`。

```sh
hugo server --themesDir .. --port 4324 --renderToMemory
```

单独检出博客，或需要预览生产使用的主题版本时，在博客目录初始化 Kami 子模块。

```sh
git submodule update --init
hugo server --renderToMemory
```

博客通过子模块指针固定 Kami 版本。升级主题时，先将主题提交推送到 GitHub，再在博客目录运行 `git submodule update --remote themes/hugo-theme-kami`，并提交子模块指针的变更。

## 发布

推送到 `master` 且变更涉及站点内容、构建配置、主题子模块或发布工作流时，GitHub Actions 会构建并将产物发布到 `orechou/orechou.github.io` 的 `master` 分支。发布使用博客仓库的 `PERSONAL_TOKEN` secret，站点域名由 `config.toml` 的 `baseURL` 和工作流的 `cname` 共同配置。
