---
name: fruit-report
description: 中国大陆水果应用研发报告生成与归档技能（v4.0）。当用户要求查询、整理、调研某种水果并产出固定结构的内部研发资料（品种卡片与全年供应热力矩阵、价格口径与上市期、研发行动结论与风味加工指标、现制饮品竞品、T1-T6信源分级证据链，输出交互HTML与紧凑A4 PDF并归档）时使用。简单营养问答、单次价格查询或不需要成体系报告时不触发完整流程。
---

# 水果应用研发报告 v4.0（视觉与检索双倍提效版）

面向饮品研发、采购和产品人员的**检索—分级证据—结构化—质检—视觉渲染—归档**技能。HTML/PDF 是交付层，核心是资料准确、口径清楚、信源分级可追溯、缺失不编造，并让研发/采购人员在首屏 10 秒内抓取供应窗口、价格口径与打样重点。

## 0. 先判断是否需要完整报告

- 用户明确说“做报告 / 整理资料 / 品种和饮品调研 / 出 HTML/PDF”时，走完整流程。
- 只问“荔枝热量”“今天荔枝多少钱”“某个品种甜不甜”时，直接回答或做轻量检索，不强制生成报告。
- 报告默认面向**中国大陆市场 + 饮品研发内部参考**；若用户改为海外市场，重新确认产区、币种、渠道和品牌范围。

## 1. 路径与配置

归档根目录解析优先级：

1. 命令行 `--root`
2. 环境变量 `FRUIT_REPORT_ROOT`
3. 默认 `D:\桌面\工程部设备资料\水果报告\`

目录结构：

```text
<ROOT>/
├── index.json
└── <水果名>/
    ├── facts.md
    ├── data.json
    ├── <水果名>.html
    ├── <水果名>.pdf
    └── images/
```

脚本位于本 Skill 的 `scripts/`。执行前将 `<SKILL_DIR>` 替换为本 `SKILL.md` 所在目录的绝对路径。Python 依赖：

```powershell
python -m pip install -r "<SKILL_DIR>\requirements.txt"
```

## 2. 严格工作流

### 第一步：查存档

```powershell
python "<SKILL_DIR>\scripts\archive.py" lookup "荔枝" --root "<ROOT>"
```

- `HIT`：默认直接返回已有 HTML/PDF，并说明报告日期与价格/饮品截止日期。
- 用户明确要求“更新价格 / 更新饮品 / 重新生成 / 刷新”时才重做对应板块；品种特征、图片和风味资料可复用。
- `MISS`：继续初始化与检索。

### 第二步：初始化并按 5+1 证据线并行检索

新水果直接初始化工作区（v4.0 自动按中文名/别名匹配 `references/query-packs/`，无需手记 `--pack`；无预置包时自动生成带当前年月的高信噪比 `query-checklist.md`）：

```powershell
python "<SKILL_DIR>\scripts\new_report.py" "葡萄" --root "<ROOT>"
```

不要先写页面。按 `query-checklist.md` 与 `references/search-playbook.md` 并行检索：

1. **品种与外观（V）**：主力品种 4–6 个，每个必须覆盖果形、果皮颜色、纹理/皮壳特征、单果大小（不适用项显式说明）；其余放入 `more`。
2. **价格与口径（P）**：优先 T1 政府监测 / T2 批发市场，严格区分田头价、产地分级价、批发价、零售/电商价与冷库/进口价；反季无品种价写“无独立公开报价”，严禁编造。
3. **上市期与供应（S）**：分产区写早熟/主供/晚熟窗口与跨年月份（`12-2p`），渲染层将自动汇总生成 **12 个月全年供应热力矩阵**。
4. **风味、加工与 B2B 工业原料（F）**：糖酸、可食率、出汁率、香气、褐变、稳定性，并补充**冷冻原浆 / HPP / NFC / 糖渍果丁**等工业原料形态与打样验证项；文献区间必须标注“需样品实测”。
5. **现制饮品竞品（D）**：优先头部连锁和可验证上新，区分经典常驻款与当年新品；带图饮品最多 5 款，其余转纯文字清单。

每条关键结论落入 `## evidence` 表，并按 **T1 政府监测 > T2 批发市场 > T3 科研标准 > T4 行业媒体 > T5 品牌官方 > T6 消费参考** 取舍冲突（渲染层自动识别并标注信源等级徽章）。

### 第三步：并行准备图片（v4.0 防返工增强）

- 品种图最短边 ≥ 400px，饮品图最短边 ≥ 300px；禁止把多格图鉴小格裁成主图。
- 不裁剪、抹除水印或版权标识；无法确认授权时标“品种示意”并保留来源。
- 候选图写入 `image-candidates.json`，**推荐使用结构化 `fallbacks`**（每个备用地址自带 `credit` 和 `source_url`），避免备用图成功后署名错位：

```json
{
  "local": "v1.jpg",
  "url": "https://primary.example/v1.jpg",
  "kind": "variety",
  "credit": "主图来源",
  "source_url": "https://primary.example/page",
  "fallbacks": [
    {"url": "https://alt.example/v1.jpg", "credit": "备用图来源", "source_url": "https://alt.example/page"}
  ]
}
```

- 启动批量下载（v4.0 自动执行**低清自动切备用源** + **Hero 宽/竖图自动 1:1 居中裁切** + **备用源自动同步署名**）：

```powershell
python "<SKILL_DIR>\scripts\batch_images.py" `
  --report-dir "<ROOT>\葡萄" `
  --candidates image-candidates.json `
  --workers 4 --retries 2 --timeout 15
```

- 候选 JSON 落盘后后台启动下载，同时写 `facts.md`；下载完毕查看 `contact-sheet.jpg` 做品种与饮品目检（图片角标 `[ALT]` 表示已切换备用源、`[1:1]` 表示已自动方裁）。

### 第四步：写 facts.md

完整字段见 `references/facts-format.md`。v4.0 简化与新增点：

- 头部可省略 `theme`（默认按水果名自动匹配 `berry / grape / citrus / orchard / botanical` 低饱和主题色，也可手动指定）。
- `metrics` 表格不再强制填写“百分比”列，直接写 `| 指标 | 值 | 绿色 |` 即可（仍兼容旧 4 列格式）。
- 品种行和饮品行建议全部绑定对应证据编号（如 `P1,V1` / `D1`），HTML 报告会自动渲染为可点击跳转锚点。

### 第五步：一键转换、质检、渲染

```powershell
$fruit = "葡萄"
$dir = Join-Path "<ROOT>" $fruit

python "<SKILL_DIR>\scripts\build_report.py" $fruit --root "<ROOT>" --timer
python "<SKILL_DIR>\scripts\timer.py" mark --dir $dir --name pdf_qa_done
python "<SKILL_DIR>\scripts\timer.py" report --dir $dir
```

`check.py` 有 ERROR 必须修正后重跑；同时关注 v4.0 新增的 4 类智能 WARN（未绑定证据 ID、孤立 P/V/D 证据、价格截止日与最新 P 证据偏差超 30 天、元/斤与元/公斤混用未注明换算）。

### 第六步：人工复核与交付

- 核对首屏 KPI 条、价格/饮品截止日、12 个月供应热力矩阵与品种卡片是否一致；
- 核对 PDF 分页（通常 3–4 页 A4）、中英文字体（DM Sans + 思源/Noto Sans SC）、P/S/V/F/D 证据分组色彩与 T1–T6 信源徽章是否清晰可读；
- 交付 HTML 与 PDF 路径，并用一句话说明价格截止日、饮品截止日与主要数据限制。

## 3. 同一水果的增量更新

用户要求“更新价格 / 看最新饮品 / 刷新某水果”时：
1. `archive.py lookup` 命中旧报告并读取旧 `facts.md`；
2. 复用品种形态、标准指标、加工机制、品种图与仍有效的 V/F/S 证据；
3. 仅刷新 P（价格）和 D（饮品）证据、更新 `price_cutoff` / `drinks_cutoff`；
4. 仅在新增图片时运行 `batch_images.py`，随后 `build_report.py --timer` 重建。

## 4. 参考文件

- `references/search-playbook.md`：中国市场垂直高信噪比信源清单、T1–T6 分级规则、5+1 检索词与 B2B 原料口径。
- `references/facts-format.md`：v4.0 `facts.md` 格式、可选主题色与证据编号规范。
- `references/efficiency.md`：并行编排、实测耗时与增量更新路径。
- `references/typography.md`：DM Sans + 思源黑体字体栈、OFL 许可与 PDF 渲染检查。
- `references/query-packs/`：预置水果动态日期检索包（葡萄、桃子、百香果、草莓、荔枝）。
