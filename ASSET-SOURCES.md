# Asset Sources and Provenance Register

**Last updated:** 2027-01-01

**Copyright:** © 2026 Aai. All rights reserved. This document may be reproduced verbatim and in full only when accompanying copies of the GPL-3.0-only-covered program code, as set out in Section 6 of `CONTENT-LICENSE.md`. This permission does not allow modification or standalone distribution of this document.

This register records the local image files currently present under `images/`. The listed role is based on the file's current reference in the website source. The project maintainer has confirmed that all six images currently listed below are AI-generated and has identified the generation service for each. A generation date is now recorded for `hero1.png` as October 17, but the year has not been confirmed. The original prompt for `time-matter-model-cover.png` has been recovered from its saved generation record and matched to the local file by SHA-256. Dates for the other images, the service terms applicable at generation time, and the rights status of any reference inputs remain unverified. A local file's presence in this repository does not, by itself, establish exclusive copyright or unrestricted redistribution rights.

| File | Current use in the site | Creator / origin recorded in repository | Rights status | SHA-256 |
|---|---|---|---|---|
| `images/Icon1.png` | Site brand icon used in the homepage and article-page headers; fallback thumbnail for homepage publication cards when no valid article cover is found; also referenced in the Time-Matter Model article fragment | AI-generated with Doubao (豆包); confirmed by the project maintainer | The maintainer has expressly permitted use of the site name and associated brand-identifying assets, including this icon; the detailed conditions of that permission are not fully specified. Generation date and service terms are not recorded; no conclusion about exclusive copyright or unrestricted reuse of the generated image | `d5febad015c00917b79b17d96df08c71dd6331ae6a8248c04f1669230021a88d` |
| `images/hero1.png` | Homepage hero background, referenced by `assets/css/homepage.css` | AI-generated with ChatGPT image generation; prompt supplied by the project maintainer | Generation date recorded as October 17 (year not confirmed); prompt recorded below. Applicable service terms and reference-input rights have not been verified; no conclusion about exclusive copyright or unrestricted reuse | `847d31e19d8d9d250526a79b025ca3144d29e3e78cf543327ded3f3b1767a0fd` |
| `images/time-matter-model-cover.png` | Image in the Time-Matter Model article fragment; also used as the homepage publication card thumbnail | AI-generated with ChatGPT image generation; confirmed by the project maintainer | Original prompt recovered from the saved generation record for `时间物质理论宇宙模型.png`; its SHA-256 exactly matches this local file. Generation date, applicable service terms, and reference-input rights remain unverified; no conclusion about exclusive copyright or unrestricted reuse | `404ed8497046e4262e57e4aa578aca999d395863330c5df6253390bcabeec49d` |
| `images/research-director-reviewing-departments.jpg` | Homepage research gallery image | AI-generated using WeChat image AI; confirmed by the project maintainer | Generation date, applicable service terms, and prompt/reference-input rights are not recorded; no conclusion about exclusive copyright or unrestricted reuse | `3a829ed9bf6f9512e66fdba0d04ffaadf47f66b142d9296f74bcd8ce15e8d660` |
| `images/researchers-discussing-ideas.jpg` | Homepage research gallery image | AI-generated with Baidu Netdisk AI (百度网盘AI); confirmed by the project maintainer | Generation date, applicable service terms, and prompt/reference-input rights are not recorded; no conclusion about exclusive copyright or unrestricted reuse | `85b410365cc6838aa104fa0ade48879b59cadbf3355ccc2e33a499164d03a3bf` |
| `images/professors-exchanging-views.jpg` | Homepage research gallery image | AI-generated with Qianwen (千问); confirmed by the project maintainer | Generation date, applicable service terms, and prompt/reference-input rights are not recorded; no conclusion about exclusive copyright or unrestricted reuse | `752e44d0977075a6e9f0f60b5e2e7e0207ba0390b94fbcabef72e963d61ef002` |

## Recorded Generation Prompts

The following prompts are preserved as provenance notes. Recording a prompt does not establish the generation service's terms, copyright status, or rights in any reference input.

### `images/hero1.png`

- Service: ChatGPT image generation.
- Date supplied by the maintainer: October 17; the year has not been confirmed.
- Prompt supplied by the maintainer:

```text
生成一张带有生物学要素和天文学要素的背景图片，让物体往外放，不要集中在中心
```

- Reference-input history and the service terms applicable on the generation date have not been recorded.

### `images/time-matter-model-cover.png`

- Service: ChatGPT image generation.
- Prompt source: recovered from the saved generation record for `时间物质理论宇宙模型.png`.
- Identity check: the recovered image record and this repository file have the same SHA-256 value, `404ed8497046e4262e57e4aa578aca999d395863330c5df6253390bcabeec49d`.
- Generation date, service terms applicable at the time, and reference-input history have not been independently verified.
- Recovered prompt:

```text
A wide, cinematic, sci-fi infographic/cover-style illustration in a dark space/galaxy aesthetic, with a clean, high-detail, glowing digital art style and Chinese text overlay, like a scientific concept poster or theory illustration. Overall scene: a cosmic, infographic visualization of a theoretical model, with a central time/space funnel and layered universes, many labeled elements and diagrams, floating in a starry background with nebulae, galaxies, and tech-like glowing lines. The composition is panoramic, with the main title at the top, explanatory labels around the image, a large central hourglass/warp-tunnel/stream motif, and a lower row of icons/diagrams and a right-side “parallel universe”/timeline stack. The color scheme is deep blues, purples, gold/orange highlights, with neon-like light trails, particle effects, and crisp infographic typography in white and light colors. No humans present.

Top-left large title in bold white Chinese characters: “时间物质理论与演算宇宙模型”. Beneath it, smaller subtitle-like line in white: “—— 以时间为物质， 以演算为驱动， 构建多宇宙的统一框架 ——”. The background is space with stars and galaxies.

Left upper section: a panel about “时间的三态模型” with white heading “时间的三态模型” and smaller line “时间是一种具有固、液、气三态的物质实体”. Under it, three circular/planet-like icons in a row with arrows between them: first icy/crystalline blue cube/ice-like icon with label “固态时间” and smaller text “（过去时间）” and “记忆熵 · 因果熔点”; middle liquid droplet/globe-like blue sphere icon with label “液态时间” and “（现在时间）” and “演算能 · 观测潜热”; right gaseous/nebula-like purple-pink sphere icon with label “气态时间” and “（未来时间）” and “可能性沸点 · 不确定性”.

Center: a dramatic, glowing, hourglass-like or layered disk structure/flow: at top a bright, golden, swirling disk/galaxy-like layer with vertical light stream descending; at the top center a bright seed/flare labeled “创世火种” with small text to the right: “宇宙的初始参数” and “自动激活，启动演算”. The vertical column funnels down into a bright central “演算进程” area, with text on the right reading “演算进程” and smaller line(s) “驱动时间流动的底层机制” and “消耗现在时间，抽取未来时间”. The funnel flows into a wide, luminous, layered “time” plane with a grid-like disk and streaming particles, with colorful nebula/galaxy-like highlights and a bright central flow.

On the right side is a stack of layered, curved “parallel time” panels: a label at top “平行时间线” with text “包含全部平行宇宙” and “不同的演算进程， 相同的内容”. Nearby a vertical set of translucent ribbon-like layers showing galaxy miniatures, with a vertical ellipsis indicator and arrow/annotation “演算进程不同”. Further right/center-right a label “平行宇宙” with text “由不同的创世火种生成” and “内容完全不同” and a diagram of multiple bubble/planet/universe spheres (colored galaxies) in an oval/row, with “…” indicating more.

Bottom-left area: a section labeled “暗物质与错误时间” with subtitle “暗物质可转化为多种空白时间” and “（错误时间的一种）”. Below/near it a dark, cloudy/purple nebula-like blob labeled “暗物质” with arrows to two circular/time icons: one labeled “分叉时间” with smaller “（跨宇宙插入）” and another labeled “未来时间” with smaller “（必然循环）”. A curved loop/arrow diagram labeled “时间循环” leads toward a rocky/asteroid-like debris sphere labeled “时间废料” with text “相变失败或循环完成后的残留物”.

Bottom center: a row of concept blocks under heading “核心物理量” with hexagon/icon style symbols and labels: “因果熔点” (with network/connection icon), “可能性沸点” (atom-like icon), “观测潜热” (eye icon), “记忆熵” (stacked disks/icon), “演算能” (gear icon).

Bottom right: a section titled “核心机制与关系” with a flow/diagram of connected boxes/arrows: leftmost “创世火种” → “演算进程” → “时间三态” (to the right/upper) and a lower loop with “暗物质” → “分叉时间 / 未来时间” and then “时间循环 / 时间废料” (arrows linking).

At the very bottom center, a subtle footer line and tagline in spaced white text: “—— 时间  ·  物质  ·  演算  ·  平行  ·  宇宙 ——”. The typography is clean, sans-serif-like, glowing white/blue, with some lines and brackets/pointers connecting labels to the graphics; overall a polished infographic with glows, lens-like light, galactic background, and a mixture of 2D/3D sci-fi elements.
```

## Third-party runtime and workflow dependencies

No externally hosted fonts, JavaScript libraries, CSS frameworks, or remotely hosted image assets were found in the current browser-facing site source during the 2027-01-01 inspection.

The GitHub Actions workflow references `actions/checkout@v4` and `actions/setup-python@v5`. These are third-party workflow dependencies, not website runtime assets. Their upstream repositories identify the actions as MIT-licensed: [actions/checkout](https://github.com/actions/checkout) and [actions/setup-python](https://github.com/actions/setup-python). Consult the upstream repositories for the applicable license text and notices.

## Completing this register

For future images or updates to these files, record the actual creator or generation method, generation service, generation date, applicable license or service terms in effect at the time, any relevant prompt/reference-input rights, and required attribution. Do not infer exclusive copyright or unrestricted reuse permission solely from AI generation. Update the SHA-256 value if a file changes.

See `CONTENT-LICENSE.md` for the project's general content and visual-asset permissions.
