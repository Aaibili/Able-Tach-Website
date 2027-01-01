# License Scope

Copyright © 2026 Aai. All rights reserved. This document may be reproduced and distributed verbatim and in full only when accompanying copies of the GPL-3.0-only-covered program code, solely to explain the scope of that code license. This permission does not allow modification or standalone distribution of this document and does not add conditions to the GPL-covered code.

**Last updated:** 2027-01-01

[简体中文](#许可证适用范围)

This document identifies the parts of Able-Tach-Website that are licensed under the GNU General Public License v3.0 (GPL-3.0-only).

**Version choice:** The project's SPDX identifier is `GPL-3.0-only`. It means GNU GPL version 3 only; it does not offer the GPL version 3-or-later option.

**Public copyright attribution for original project-authored materials:** Aai (the creator's personal public pen name; not a separate legal entity).

**Website name:** Tianyuan Research Institute (田园研究所), which is the website name only.

## 1. GPL-3.0-only Covered Materials

Only the original program code in the specific files listed below is covered by GPL-3.0-only. File extensions or general categories of source code do not independently extend this license to other files.

The GPL-3.0-only-licensed program code currently identified in this repository is limited to the following original code:

- `generate_papers_manifest.py`;
- `generate_article_pages.py`;
- `.github/workflows/generate-papers-manifest.yml`;
- the original page structure and program hooks in `index.html`;
- the original license-reader page structure and program hooks in `license.html`;
- the homepage stylesheet in `assets/css/homepage.css`;
- the reusable page template in `page-layouts/article-page.html`;
- the shared homepage and article-page JavaScript in `assets/js/article-page.js`;
- the following article-page stylesheets:
  - `assets/css/article-pages/time-matter-model.css`;
  - `assets/css/article-pages/olea-1-virus.css`;
- the original page-shell program code in the following generated article-page files:
  - `Papers and Achievements/《时间物质理论与演算宇宙模型》.html`;
  - `Papers and Achievements/《欧油一型病毒研究报告》.html`.

The listed generated HTML pages contain the reusable page shell and references to separately stored content. The listed source files carry SPDX copyright and, where applicable, GPL-3.0-only identifiers; those identifiers apply to the original program code within the scope described in this document and do not override exclusions for separately stored content or third-party materials. A file-level `SPDX-License-Identifier` is retained only on files treated as wholly GPL-covered program or configuration files (`generate_papers_manifest.py`, `generate_article_pages.py`, `.github/workflows/generate-papers-manifest.yml`, `assets/css/homepage.css`, `assets/css/article-pages/time-matter-model.css`, `assets/css/article-pages/olea-1-virus.css`, and `assets/js/article-page.js`). The mixed-content HTML files — `index.html`, `license.html`, `page-layouts/article-page.html`, `Papers and Achievements/《时间物质理论与演算宇宙模型》.html`, and `Papers and Achievements/《欧油一型病毒研究报告》.html` — are intentionally not given a file-level SPDX license identifier, because the declared grant covers only their original program-code portions and not protected visitor-facing wording; their headers carry only an SPDX copyright line and a plain-language scope comment pointing to this document. GPL-3.0-only applies to their original program code, not to article prose or other creative content loaded from separate files. The article fragments in `Papers and Achievements/article-content/` are not included in the GPL-3.0-only grant. The metadata files `Papers and Achievements/articles.json` and `Papers and Achievements/papers.json`, as well as the paired `.txt` listing descriptions, are data or display-content files and are not included in the GPL-3.0-only grant by this scope notice. The file extension alone does not determine the license. The workflow file covers the project's own workflow configuration and commands only; GitHub Actions referenced through `uses:` (including `actions/checkout` and `actions/setup-python`) remain third-party components subject to their respective licenses.

### Article-specific markup and reusable page code

The HTML files in `Papers and Achievements/article-content/` are article-content documents. Their HTML elements and attributes organize and present the individual article—for example, article headings and sections, paragraphs, lists, tables, figures, captions, image and link references, and fragment-level `id`, `class`, and `data-*` attributes. For this project's intended licensing scope, that article-specific markup is part of the corresponding article content package and is excluded from the GPL-3.0-only grant along with the article prose and other article-specific material. This statement does not claim that every HTML tag, attribute, short phrase, class name, or simple document arrangement is independently copyrightable.

Reusable page code serves a different role. The template in `page-layouts/article-page.html` provides the shared document shell, disclaimer gate, site header and navigation, content mounting point, and footer structure. The shared script in `assets/js/article-page.js` implements common behavior, including disclaimer handling, metadata and content retrieval, fragment validation, parsing, insertion into the page, and plain-text retrieval of the original license files for the license-reader page. The listed Python generators create the published page shells and homepage manifest, while the listed stylesheets provide reusable presentation rules. The license-reader page `license.html` presents the original `LICENSE`, `LICENSE-SCOPE.md`, and `CONTENT-LICENSE.md` files as plain text through the shared loader; it does not convert or rewrite their source contents. These listed program-code components remain within the GPL-3.0-only scope described here. Most site-wide visitor-facing wording and the disclaimer are stored in separate `site-content/` files; article titles and descriptions are sourced from the separate article metadata and listing-description files. The license-reader page `license.html` also contains a small set of static Chinese fallback labels and explanatory text, including its title, section headings, navigation labels, and download labels, so that basic page content remains available if the shared copy file fails to load. These fallback strings are visitor-facing non-program wording and, like the separately stored copy, are not included in the GPL-3.0-only grant, to the extent they are protected by applicable law. Any other independent visitor-facing wording that remains embedded in a listed program file is likewise not granted under GPL merely because it appears in that file, to the extent such wording is protected by applicable law.

Article-fragment classes, IDs, and data attributes may act as hooks that the shared loader or GPL-3.0-only-licensed stylesheets recognize. Their presence in an article fragment does not, by itself, make the fragment reusable page code or express an intention to license the article content under GPL-3.0-only. Likewise, the browser's runtime insertion of an article fragment into the shared page shell does not, by itself, expand the project's stated GPL grant to that fragment. This is a statement of the project's intended licensing scope, not a definitive legal ruling on whether a particular combination of HTML, CSS, or other material forms a derivative or combined work under applicable law.

**Visitor-facing wording is distinct from the covered program code.** Most site-wide interface copy and the disclaimer are stored in `site-content/`, while article-specific prose and descriptions are stored in the article-content, metadata, and listing-description files identified above. They are not included in the GPL-3.0-only grant. If independent non-program wording is embedded in or emitted by a listed program file, the project's intended grant remains limited to the program code and does not separately license that wording, to the extent the wording is protected by applicable law. This clarification does not remove GPL coverage from the HTML structure, CSS rules, JavaScript, template logic, or generator logic expressly listed above.

This list defines the current scope. No other file or component is covered merely because it has a listed file extension, belongs to the same directory, or contains similar code. Only original program code that the project has the right to license, and that is not subject to a separate or third-party license, is covered. A future source file will be covered only after it is expressly added to this scope or carries a file-specific notice that clearly licenses the applicable original code under GPL-3.0-only.

## 2. Materials Not Included by Default

Unless an individual file or accompanying notice expressly states otherwise, the following are not included in the GPL-3.0-only grant:

- original articles, essays, research reports, and other written works;
- visitor-facing static content stored in `site-content/`, including the disclaimer fragment and interface-copy data;
- original illustrations, photographs, website backgrounds, cover images, and other visual assets;
- AI-generated images and other creative media;
- logos, icons, project identity materials, and branding;
- third-party fonts, libraries, icons, images, and other externally sourced materials;
- article metadata, generated publication-list data, and paired `.txt` descriptions, unless a separate notice expressly states otherwise;
- user-facing static editorial or interface text embedded in files listed as GPL-covered program code, to the extent such text is protected by applicable law.

For the intended permissions governing creative content, see [`CONTENT-LICENSE.md`](CONTENT-LICENSE.md).

## 3. Individual File Notices and Third-Party Licenses

The current browser-facing site does not load externally hosted fonts, JavaScript libraries, CSS frameworks, or remote image assets. The GitHub Actions workflow references `actions/checkout@v4` and `actions/setup-python@v5`; their upstream projects identify them as MIT-licensed, and their respective upstream license texts and notices govern those dependencies. The source and rights status of local image assets are tracked separately in `ASSET-SOURCES.md`.

A specific file may carry its own license or permission notice. Third-party materials remain governed by their respective licenses and terms. If a file-specific notice or third-party license applies, consult that notice rather than assuming the general project rule applies. Nothing in this document overrides a license granted by a third-party rights holder.

## 4. Root LICENSE File

The root `LICENSE` file contains the full text of the GNU General Public License version 3 for materials within the scope described above, which are designated GPL-3.0-only. Its presence should not be interpreted as relicensing every repository file under GPL-3.0-only.

## 5. Contributions

Contributors should submit only material they have the right to contribute. Contributions intended to become part of GPL-covered source code should be clearly identified as such. Contributions of articles, images, or other creative content do not automatically become GPL-3.0-only merely because they are submitted to this repository; the applicable terms should be agreed and documented.

The maintainer confirms having the rights and permissions needed to retain and distribute the original program code and written project materials currently covered by this notice, and confirms that other contributors have participated. The Git history currently identifies one additional human author: GitHub account `Lusiyusu666`, commit `51606e0c24a6114114eb8a196dd9508a089a17c7` dated 2026-10-30. That commit made a one-line correction in `index.html` to remove literal escaped newline markers around the publication-data block. This is a record of Git attribution only; it does not independently verify legal identity, copyright ownership, assignment, or the complete list of contributions outside Git history. The maintainer's general confirmation of rights and permissions is recorded above; this Git record is not itself evidence of a copyright assignment or other transfer from the contributor. Any contributor rights not expressly transferred remain unaffected.
### Historical GPL scope and earlier releases

Earlier Git history contains a generated page shell at `Papers and Achievements/《黑体生物研究报告》.html` with an SPDX `GPL-3.0-only` notice, and the stylesheet `assets/css/article-pages/black-body-organism.css` with an SPDX `GPL-3.0-only` notice. The generated page was present before its removal in commit `5b3d481`; the stylesheet's historical GPL header is visible in commit `6ad6de5`. Those paths are not part of the current GPL-covered file list above. This current scope description does not retroactively revoke or narrow GPL rights already granted to recipients of earlier revisions. Any recipient who received those historical program-code files under GPL-3.0-only retains the rights granted by that license, subject to its terms. The historical article fragment under `Papers and Achievements/article-content/` was separately stored content and is not newly included in the current GPL scope by this historical note.

---

# 许可证适用范围

版权所有 © 2026 Aai。保留相关权利。本文件仅可为说明 GPL 授权程序代码的范围之目的，在分发该等程序代码时逐字、完整复制和分发。本许可不允许修改本文件或将其作为独立作品单独分发，也不对 GPL 授权代码增加任何条件。

**最后更新日期：** 2027年1月1日

本文档明确 Able-Tach-Website 中哪些内容采用 GNU GPL v3.0（GPL-3.0-only）授权。

**版本选择：** 本项目使用的 SPDX 标识符为 `GPL-3.0-only`，即仅采用 GNU GPL 第三版，不提供“第三版或任何后续版本”的选择。

**本项目原创材料的公开版权署名：** Aai（创作者本人使用的公开笔名，并非独立法人或组织）。

**网站名称：** 田园研究所（Tianyuan Research Institute），仅为网站名称。

## 一、GPL-3.0-only 授权范围

GPL-3.0-only 仅适用于下方逐项列出的文件中属于本项目原创的程序代码。文件扩展名或源代码类型本身，不会使其他文件自动纳入该许可证范围。

当前仓库明确纳入 GPL-3.0-only 授权范围的程序代码，仅限于以下文件中的本项目原创代码：

- `generate_papers_manifest.py`；
- `generate_article_pages.py`；
- `.github/workflows/generate-papers-manifest.yml`；
- `index.html` 中原创的页面结构与程序挂载标记；
- `license.html` 中原创的许可证阅读页面结构与程序挂载标记；
- 首页样式表 `assets/css/homepage.css`；
- 可复用页面模板 `page-layouts/article-page.html`；
- 共享首页与文章页面 JavaScript `assets/js/article-page.js`；
- 以下文章页面样式表：
  - `assets/css/article-pages/time-matter-model.css`；
  - `assets/css/article-pages/olea-1-virus.css`；
- 以下生成式文章页面文件中的原创页面外壳程序代码：
  - `Papers and Achievements/《时间物质理论与演算宇宙模型》.html`；
  - `Papers and Achievements/《欧油一型病毒研究报告》.html`。

上述生成的 HTML 页面包含可复用的页面外壳，以及指向独立存储文章内容的引用。列明的源文件带有 SPDX 版权标识，并按情况带有 GPL-3.0-only 标识；该标识仅适用于本文件所界定的原创程序代码，不覆盖另行存储的内容或第三方材料。文件级 `SPDX-License-Identifier` 仅保留在整体视为 GPL 覆盖的程序或配置文件上（`generate_papers_manifest.py`、`generate_article_pages.py`、`.github/workflows/generate-papers-manifest.yml`、`assets/css/homepage.css`、`assets/css/article-pages/time-matter-model.css`、`assets/css/article-pages/olea-1-virus.css` 和 `assets/js/article-page.js`）。混合内容的 HTML 文件——`index.html`、`license.html`、`page-layouts/article-page.html`、`Papers and Achievements/《时间物质理论与演算宇宙模型》.html` 和 `Papers and Achievements/《欧油一型病毒研究报告》.html`——有意不添加文件级 SPDX 许可证标识，因为所声明的授权仅覆盖其中的原创程序代码部分，不覆盖受保护的面向访问者展示的文字；这些文件的文件头只保留 SPDX 版权行和指向本文件的通俗范围说明注释。GPL-3.0-only 仅适用于其中的原创程序代码，不适用于从独立文件加载的文章正文或其他创作性内容。`Papers and Achievements/article-content/` 目录中的文章内容片段不纳入 GPL-3.0-only 授权范围。`Papers and Achievements/articles.json`、`Papers and Achievements/papers.json` 以及用于首页列表展示的同名 `.txt` 简介文件，属于数据或展示内容文件，本范围说明不将其纳入 GPL-3.0-only。不能仅凭文件扩展名判断许可证。工作流文件仅覆盖项目自行编写的工作流配置和命令；通过 `uses:` 引用的 GitHub Actions（包括 `actions/checkout` 和 `actions/setup-python`）仍属于第三方组件，适用各自的许可证。

### 文章专属标记与可复用页面程序代码的区别

`Papers and Achievements/article-content/` 目录中的 HTML 文件属于文章内容文档。其 HTML 元素和属性用于组织、呈现各篇文章自身的内容，例如文章标题与章节、段落、列表、表格、插图、图片说明、图片及链接引用，以及 `id`、`class` 和 `data-*` 等片段级属性。按照本项目声明的授权意图，这些文章专属标记与文章正文及其他文章专属材料一并作为文章内容处理，不纳入 GPL-3.0-only 授权范围。本说明并不主张每个 HTML 标签、属性、短语、类名或简单文档编排都必然构成可独立享有版权的作品。

可复用页面程序代码承担的是不同职责。`page-layouts/article-page.html` 模板提供共享的文档外壳、免责声明阅读入口、网站页眉与导航、文章内容挂载位置以及页脚结构。`assets/js/article-page.js` 实现通用功能，包括免责声明确认、元数据和正文读取、内容片段校验、解析及插入页面，也负责为许可证阅读页面读取并以纯文本展示原始许可文件。清单中列出的 Python 生成脚本负责生成发布页面外壳和首页成果清单，列出的样式表则提供可复用的呈现规则。许可证阅读页面 `license.html` 通过共享加载器以纯文本方式展示原始 `LICENSE`、`LICENSE-SCOPE.md` 和 `CONTENT-LICENSE.md` 文件，不会转换或改写这些源文件的内容。上述列明的程序代码组件仍按本文件所述范围适用 GPL-3.0-only。网站范围内的大部分面向访问者展示的文案及免责声明分别存放在 `site-content/` 文件中；文章标题、简介及正文则来自单独的文章元数据、简介和正文文件。许可证阅读页 `license.html` 另保留少量静态中文备用标签和说明文字，包括页面标题、区块标题、导航标签及下载链接标签，以便共享文案文件加载失败时仍可显示基本页面。这些备用文字同样属于面向访问者展示的非程序性文案，不纳入 GPL-3.0-only 授权范围，但仅限于其受到适用法律保护的范围。若列明的程序文件中还嵌有其他独立的、面向访问者展示的非程序性文字，也不会仅因其出现在该文件中就将其纳入 GPL 授权；同样仅限于该文字受到适用法律保护的范围。

文章内容片段中的类名、ID 和数据属性，可能被共享加载器或采用 GPL-3.0-only 的样式表识别并用作连接标记。它们出现在文章片段中，并不因此使文章片段变成可复用页面程序代码，也不表示项目有意将文章内容采用 GPL-3.0-only 授权。同样，浏览器在运行时将文章片段插入共享页面外壳这一技术过程，本身并不扩大项目声明的 GPL 授权范围，使该文章片段自动纳入 GPL-3.0-only。本段说明的是项目拟定的授权范围，并非对特定 HTML、CSS 或其他材料组合是否构成适用法律下的衍生作品或组合著作作出最终法律认定。

**面向访问者展示的文字与授权程序代码相互区分。** 网站范围内的大部分界面文案及免责声明存放于 `site-content/`，文章正文、标题和简介分别存放于上文列明的文章正文、元数据及简介文件中，均不纳入 GPL-3.0-only 授权范围。若列明的程序文件中仍嵌入或输出独立的非程序性文字，项目拟定的授权范围仍仅限于程序代码，不会另外授予对该文字的 GPL 许可，但仅限于该文字受到适用法律保护的范围。本说明不影响同一文件中已明确列入 GPL 范围的 HTML 结构、CSS 规则、JavaScript、模板逻辑或生成器逻辑。

以上清单界定当前授权范围。其他文件不会仅因具有相同扩展名、位于同一目录或包含类似代码而自动纳入 GPL-3.0-only。只有项目有权授权、属于项目原创且不受其他单独声明或第三方许可证约束的程序代码，才纳入本范围。今后新增的源代码，只有在本范围说明中被明确列出，或在具体文件中通过清晰的单独声明明确将相关原创代码采用 GPL-3.0-only 授权后，才适用 GPL-3.0-only。

## 二、默认不纳入 GPL-3.0-only 的内容

除非具体文件或随附声明明确另行授权，以下内容不纳入 GPL-3.0-only 授权范围：

- 原创文章、随笔、研究报告及其他文字作品；
- 存储于 `site-content/` 的面向访问者展示的静态内容，包括免责声明片段和界面文案数据；
- 原创插画、照片、网站背景图、封面图及其他视觉素材；
- AI 生成图片及其他创作性媒体；
- Logo、图标、项目识别素材及品牌标识；
- 第三方字体、代码库、图标、图片及其他外部来源素材；
- 嵌入 GPL 授权代码文件、面向网站访问者展示的静态编辑性文字或界面文案；但仅在此类文字受适用法律保护的范围内。

有关创作性内容的具体授权意图，请参阅 [`CONTENT-LICENSE.md`](CONTENT-LICENSE.md)。

## 三、单独文件声明与第三方许可证

当前网站前端没有加载外部托管字体、JavaScript 库、CSS 框架或远程图片资源。GitHub Actions 工作流引用了 `actions/checkout@v4` 和 `actions/setup-python@v5`；其上游项目声明采用 MIT 许可证，并分别适用上游许可证文本及声明。本地图片的来源及权利状态另见 `ASSET-SOURCES.md`。

具体文件可能附带独立的许可证或授权声明。第三方素材仍由其各自的许可证和使用条款约束。如果文件级声明或第三方许可证适用，应以相应声明为准，不应直接假定项目的一般规则适用于该文件。本文档不覆盖或取消第三方权利人已经授予的许可。

## 四、根目录 LICENSE 文件

根目录中的 `LICENSE` 文件提供 GNU GPL 第三版的完整文本，适用于上述明确界定并标注为 GPL-3.0-only 的授权范围。该文件的存在不应被理解为仓库中的所有文件均自动采用 GPL-3.0-only。

## 五、贡献

贡献者应仅提交其有权贡献的材料。对 GPL 授权源代码的贡献，应明确标识。文章、图片或其他创作性内容不会仅因被提交到本仓库就自动采用 GPL-3.0-only；相关授权条件应事先协商并记录。

维护者确认，自己拥有保留和分发本说明当前覆盖的原创程序代码及文字材料所需的权利或授权，并确认项目还存在其他贡献者。当前 Git 历史中可识别的一位额外人工贡献者是 GitHub 账户 `Lusiyusu666`，其提交 `51606e0c24a6114114eb8a196dd9508a089a17c7` 的日期为 2026 年 10 月 30 日。该提交只对 `index.html` 做了一行修正，移除了成果数据块前后用于换行的字面转义标记。此处仅记录 Git 署名信息，并不单独证明其法律身份、版权归属、权利转让情况，也不构成 Git 历史之外的完整贡献者名单。维护者对权利或授权的总体确认已在前文记录；本 Git 记录本身不构成贡献者签署的版权转让或其他权利转移文件。未明确转让的贡献者权利仍不受影响。
### 历史 GPL 范围与早期版本

Git 历史中的早期版本曾包含生成页面外壳 `Papers and Achievements/《黑体生物研究报告》.html`，其文件头带有 SPDX `GPL-3.0-only` 声明；样式表 `assets/css/article-pages/black-body-organism.css` 也带有 SPDX `GPL-3.0-only` 声明。该生成页面在提交 `5b3d481` 删除前仍存在；该样式表的历史 GPL 文件头可在提交 `6ad6de5` 中查见。上述路径不属于本文件当前列出的 GPL 授权文件范围。本次当前范围说明不追溯撤销或缩小早期版本已经授予接收者的 GPL 权利。曾经依 GPL-3.0-only 收到上述历史程序代码文件的接收者，仍可在遵守该许可证条款的前提下行使其已经取得的权利。历史版本中的 `Papers and Achievements/article-content/` 文章片段属于单独存储的内容；本段历史说明不会将其新纳入当前 GPL 授权范围。
