# 吴清扬学术网站维护指南

英文首页是 `/`，中文首页是 `/zh/`。六个栏目对应的页面在 [`_pages`](../_pages) 和 [`_pages/zh`](../_pages/zh)。改动源文件前先确认内容可公开。源码与构建输出都可能公开。日常更新在具有 Git 历史的工作副本进行，从最新的 `origin/main` 建立分支。`ZIP` 快照可保留作备份。

## 内容更新

| 操作                           | 文件与字段                                                                                                                                                                                                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 修改简介、使命和联系方式       | 在 [`_data/profile.yml`](../_data/profile.yml) 更新 `biography.en`、`biography.zh` 和 `mission`。经批准的邮箱填入 `email`，首页、合作页和页脚共享该字段。平台主页从 `links` 统一维护。                                                                                                  |
| 更新长期方向与当前研究         | 长期支柱位于 [`_data/research.yml`](../_data/research.yml)。当前研究位于 [`_data/projects.yml`](../_data/projects.yml)，每项包含唯一 `id`、双语 `title`、`category`、`summary` 和 `status: ongoing`。条目自动出现在研究页，首页标题自动链接至各条目。稳定保留已发布的 `id`。            |
| 更新合作方向                   | 在 [`_data/collaboration.yml`](../_data/collaboration.yml) 维护双语 `title` 和 `summary`。                                                                                                                                                                                              |
| 新增论文与索引链接             | 在 [`_bibliography/papers.bib`](../_bibliography/papers.bib) 添加 `@article` 与唯一键。录入完整作者列表及正式题录，填写 `doi`，按需保存出版商 `url`。比对 DOI、题名及作者后，用 `pmid = {数字}`、`pmcid = {PMC数字}` 生成 PubMed 和 PMC 链接。                                          |
| 修改贡献与精选                 | `role` 接受 `first`、`cofirst` 或 `coauthor`，以正式论文声明为准。`selected = {true}` 控制首页精选与发表页标记。本人署名的变体在 `_config.yml` 的 `scholar.first_name` 和 `scholar.last_name` 中维护。                                                                                  |
| 更新会议、访学及 CV            | 在 [`_data/academic.yml`](../_data/academic.yml) 的 `conferences` 或 `international` 更新对应记录。会议标题采用原文，其他字段按现有双语结构填写。只有获准作为首页亮点的记录才设置 `highlight: true`。CV 复用 `appointments`、`education`、`international`、`skills`、会议、荣誉及专利。 |
| 新增学术动态、荣誉、资助及专利 | 动态位于 [`_data/updates.yml`](../_data/updates.yml)，`title`、`date`、`summary` 可双语填写，最新记录放前面。荣誉与资助在 `academic.yml` 的 `honors` 和 `grants`，使用相同结构。专利由 `id`、`application`、双语 `title`、ISO 格式字符串 `granted` 和 `url` 组成。                      |
| 同步双语页面                   | 每条双语记录同步填写 `en` 与 `zh`。页首说明在 [_pages](../_pages) 与 [_pages/zh](../_pages/zh) 的 `description`、`lead`，界面词汇和路由在 [`_data/interface.yml`](../_data/interface.yml)。                                                                                             |

## 肖像与学术照片

先核对照片的公开许可与画面内容。遮盖证件、二维码和其他敏感信息，删除 EXIF、GPS 和设备信息。只把已优化的 WebP 或 JPEG 网页副本写入 `assets/img/`。肖像宜用竖版，学术照片宜用 3:2 横版，裁剪时保留主体。

同一图片配置格式用于 `profile.yml` 的 `portrait`，以及 `academic.yml` 中相应会议或访学记录的 `photo`。宽高填写导出文件的实测值。肖像留空时显示 QW 字母，会议或访学照片字段省略时使用文字布局。

```yaml
src: /assets/img/portrait.webp
width: 760
height: 1064
alt:
  en: Academic portrait of Qingyang Wu, MD
  zh: 吴清扬的学术肖像
```

## 本地构建与预览

使用 Ruby 3.4.7 和 [Gemfile.lock](../Gemfile.lock) 中锁定的 Bundler 与 gem。当前 Mac 的站点专用 Ruby 安装在项目同级的 `.website-build/ruby`，[脚本](../bin/website) 会自动识别。换机时，可用 [ruby-build](https://github.com/rbenv/ruby-build#usage) 安装 Ruby 3.4.7 并置于当前终端的 `PATH`，或使用现有 Ruby 版本管理器选中 3.4.7。macOS 安装原生 gem 时需要 Xcode Command Line Tools。脚本将项目 gem 安装到 `vendor/bundle`。

首次配置或锁文件变更后运行 `bin/website install`。内容更新后重新执行构建：

```bash
bin/website build
bin/website preview
```

打开 [英文首页](http://127.0.0.1:4000/) 或 [中文首页](http://127.0.0.1:4000/zh/)。用 `Ctrl+C` 停止当前终端的服务。端口被占用时可运行 `bin/website preview 4001`。每次重新构建后刷新已有预览。发布前通过 `npm ci`、`npm run lint:prettier` 检查格式。

## 搜索与站点所有权

保留源码根目录的 Google Search Console HTML 验证文件原名及原始内容。文件无需 Front Matter。每次发布后确认同名线上地址能访问，且验证文件未进入 sitemap。英中首页的 ProfilePage JSON-LD 共享同一个 Person 标识，读取 `profile.yml` 的姓名、身份、肖像及平台链接，以及 `academic.yml` 中首条当前任职。更新后运行生产构建并检查两份首页生成的 JSON-LD。

## 域名、部署和回滚

1. 使用 GitHub 用户站点时，[配置](../_config.yml) 的 `url` 为 `https://todaycarol.github.io`，`baseurl` 为空字符串。自定义域名启用后，更新 `url`，在 GitHub Pages 设置里核验并绑定域名，按 GitHub 指引配置 DNS 与 HTTPS。重新检查 canonical、hreflang、Open Graph 和 sitemap。
2. 完成人工内容与隐私验收并取得部署批准后，先检查旧模板工作流与 Pages 源设置，再将已审查的源码合并到保留原远程历史的 `main`。确认 `main` 上只保留手动部署定义，随后启用仓库 Actions，并在 Settings → Pages → Source 选择 **GitHub Actions**，允许 `main` 使用 `github-pages` 环境。
3. 通过 Actions → **Deploy academic website** → **Run workflow**，选 `main`。构建作业在 Ubuntu 24.04 上使用 Ruby 3.4.7 和锁定依赖，随后上传 Pages artifact 并部署。更新工作流里的 action 版本时，同步核对仓库的 Actions 允许列表。部署后访问两种语言和各栏目，确认 Assets、sitemap 及 404。
4. 回滚时，先确认上一处已验收的发布标签。恢复相关站点文件并提交新的修复，或用 `git revert` 撤回引入问题的内容提交。保留手动部署配置与 Git 历史，复验后合并并手动运行同一工作流。
5. ZIP 快照同步时，在独立目录从远程 `main` 创建有历史的工作副本，创建开发分支，将本地站点的源文件改动复制进去。核对因模板清理而应删除的已跟踪文件。审查 `git status --short`、`git diff --stat` 和暂存差异，确认审计报告、运行时依赖、构建物及截图均在公开提交之外。

[GitHub Pages 自定义工作流](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [自定义域名说明](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
