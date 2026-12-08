# 主场 HOME FIELD

湖美设计 · 重大体育赛事（2008—2026）线上展览。

网站地址：https://douhe001.github.io/home-field/

五个展厅包含 63 件图片作品和 12 件视频作品，配有武汉三维城市地图、开场影像与背景音乐。

## 发布方式

本项目通过 GitHub Actions 发布至 GitHub Pages。Pages 的发布来源设为 **GitHub Actions**。

完整网站源码和媒体资源位于 Release `web-20261209` 的附件 `home-field-site.zip` 中。解压后 `index.html` 位于根目录，无需构建。

该附件的 SHA-256：

```text
ef594c72dc2789e7ea124f1b216dce06482ec9c3b2b466c40390afe7fe253f21
```

工作流会下载附件、校验完整性并发布网站。发布时在 Actions 中运行 **Publish HOME FIELD to GitHub Pages**，等待成功后检查网站。

## 更新网站

1. 更新网站资源，保留目录结构、相对路径和 `.nojekyll`。
2. 打包网站根目录，确保 ZIP 中直接包含 `index.html`。
3. 创建新的 Release 并上传名为 `home-field-site.zip` 的附件。
4. 修改 `.github/workflows/pages.yml` 中的 `RELEASE_TAG` 和 `ARCHIVE_SHA256`。
5. 运行发布工作流，并检查电脑、手机、展厅、作品和视频播放。

展览通过静态文件运行；访客不需要 GitHub 账号。手机可横屏浏览，也可在提示中选择继续竖屏体验。
