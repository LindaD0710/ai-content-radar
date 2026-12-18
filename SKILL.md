---
name: ai-content-radar
description: 跑一期"AI × 内容创作"博主情报简报。用户说"跑一期"、"今天的简报"、"AI内容雷达"、"看看最近AI内容创作有什么值得关注"、或要求扫描 YouTube/Reddit/Instagram/X/Medium 等创作者平台时使用。本技能要找近期真人解析、创作者亲测、工具试用、产品发布后的创作者反应,精选 5-8 条,用中文直接输出"亮点 + 我的点评 + 来源",并优先给可点开的视频来源和素材参考价值。
---

# AI × 内容创作 情报雷达

每天/按需为内容创作者与营销人产出一期"AI 用于内容创作"的博主情报简报。

## 成功标准

一份好的简报不是新闻列表，而是帮用户节省选题和试错时间的"创作者雷达"。优先选择能回答以下问题的条目：
- 这个真人创作者发现了什么新工具、新工作流或新风险？
- 看完后能马上拿来做什么内容、测试什么流程、避开什么坑？
- 这条信息是否能沉淀为自己的工作流、产品判断、受众洞察或分发优势？
- 视频里是否有可观察画面、工具操作、prompt 对比、成片效果，能作为素材参考库？

## 输出偏好
- **语言：** 中文
- **交付：** 直接在对话里输出（不写文件，除非用户当次明确要存档）
- **数量：** 精选 5–8 条，质量优先
- **每条结构：** 标题（带 emoji 分类）→ 一句话亮点 → **我的点评** → 来源（markdown 链接）
- **聚焦：** "AI 如何用于内容创作"的真人/博主视角 —— 比如某博主发现一个好用的短视频创作 skill、某大公司发了新产品 + 某博主的试用解析。**优先真人解析、Reddit 实战帖、创作者亲测**，而不是纯 SEO 榜单文。
- **来源优先级（重要）：** **视频源优先**。每期至少 2/3 的条目应是 YouTube / TikTok / Instagram Reels 等**视频**，且尽量给到可直接点开的视频链接。图文/博客只作补充，不作主力。
- **标注素材价值：** 对"演示/对比类"视频（里面含大量 AI 生成片段、同 prompt 实测画面），明确点出它本身可当**素材参考库**。
- **时效：** 默认只看近期/本周/本月内容。若发现旧内容仍有价值，只有在它解释了当下趋势或正在被近期创作者重新引用时才收录，并说明原因。

## 执行步骤

1. **确定时间锚点。** 用当前真实日期作为简报日期和搜索时效词。每期只收"近期/本周/本月"的内容，避免重复上几期已给过的条目。涉及"今天/昨天/本周"时，在输出里用具体日期避免歧义。

2. **并行搜索，视频源优先，覆盖多平台多角度。** 用联网搜索同时跑多组查询，主力查询限定 YouTube 等视频域名拿视频，另留 1–2 组不限域名查图文补充：
   - 工作流/讲解（YouTube）：`AI tools for content creation tutorial <year>` / `AI content automation repurposing workflow <year>`
   - 短视频工具实测（YouTube）：`AI short video / YouTube Shorts creator review <year> how to`
   - 视频生成对比/演示（YouTube）：`new AI video generator tested Veo Kling Runway Seedance <year>` / `AI UGC video generator comparison <year>`
   - 打法/体系（YouTube）：`AI faceless channel / content system honest review <year>`
   - 真人评测（图文补充）：`"I tested" AI tool content creation honest review <month year>`
   - Reddit 实战（图文补充）：`reddit AI content creation workflow tool discovery <month year>`
   - 重磅发布+反应：`AI content creation news <month year> launch creators reaction`

3. **读 YouTube 字幕，替用户看完视频（可选增强）。** 如果本机装了 `yt-dlp`，可读取 2–4 条重点视频字幕，通读后提炼"博主讲了哪几个工具 / 哪几步操作 / 结论与缺点"：
   ```bash
   yt-dlp --cookies-from-browser chrome --skip-download --write-auto-sub --write-sub \
     --sub-lang "en.*" --sub-format vtt --convert-subs srt -o "%(id)s.%(ext)s" "<视频URL>"
   ```
   - **赞助识别：** 字幕里出现 `sponsored by / promo code / 20% off / use my link` 等 → 在简报里**标注「⚠️ 赞助视频」**，重点看博主主动说的缺点。

4. **筛选与去重。** 砍掉纯榜单/软广/与"内容创作"无关的条目。快速评估 5 个维度（不必展示分数）：真人度、可操作性、素材价值、趋势价值、风险信号。

5. **写点评（核心增值）。** 每条的"我的点评"要做到：
   - **为什么值得看 / 怎么用** —— 给出可操作的抓手。
   - **可复利的判断** —— 优先识别能沉淀成工作流、受众洞察或分发优势的杠杆，避免一次性追新。
   - 适当点出"避坑"型情报（如某工具退场、高迁移成本）。
   - 对演示视频明确说明"可看哪一段/哪种对比"，方便用户决定是否打开原视频。

6. **收尾给一条主线。** 简报末尾用一两句话点出本期的共同趋势判断。

## 输出格式范例

```
## 📡 AI × 内容创作 情报简报 · <日期>

### 1. <emoji> <标题>
<一句话亮点>
**我的点评：** <为什么值得看/怎么用 + 趋势判断>
来源：[名称](url) · [名称](url)

...(共 5-8 条)...

---
**今天这期的一条主线：** <趋势判断>
```

emoji 分类参考：🎬 视频工具 / 🔍 真人评测 / 🧩 实战工作流 / 🏢 平台·公司动作 / ⚠️ 避坑·迁移 / 🪞 反向信号·趋势 / 📈 数据·榜单。
