---
name: knowledge-forge
description: "知识锻造管线。一键串联：微信读书信源(weread-skills)→内容结构化(dbs-content-system)→内容创作(khazix-writer/viral-writer)→去AI味(humanizer-zh)→终验(compile-and-verify)。触发词：知识锻造/从读书到文章/把划线变成文章/知识转化/读书笔记转文章/一键出稿。不适用场景：单环节操作→直接调用对应skill; 没有微信读书数据→告知用户先积累。正例：'帮我把微信读书里的划线变成一篇公众号文章'→触发; '从我的书架里找3本书提炼一篇文章'→触发。反例：'帮我搜一本书'→不触发→weread-skills。"
version: "1.0.0 | created: 2026-06-08 | synthesized from: weread-skills+dbs-content-system+khazix-writer+humanizer-zh"
---

# Knowledge-Forge — 知识锻造管线

**从读书划线到可发布文章，一键锻造。**

## 管线架构（继承 3 个 skill）

```
weread-skills ──→ dbs-content-system ──→ khazix-writer ──→ humanizer-zh ──→ compile-and-verify
(信源提取)        (内容结构化)            (风格化写作)       (去AI味)          (终验)
```

---

## Phase 1: 信源提取 (weread-skills)

### Step 1.1: 确定范围
- 用户指定书? → 直接拉取该书划线
- 用户给主题? → 搜索相关书籍 → 拉取 top 3 的划线
- 用户无明确范围? → 拉取最近 30 天划线 + 热门书籍推荐

### Step 1.2: 素材筛选
从划线中筛选 ≥10 条高价值素材，标准：
- 有明确观点（不是纯描述性划线）
- 有反常识或独特性
- 可独立理解（不依赖上下文）

### 门禁: ≥10 条有效素材 | 每条带出处(书名+章节)

---

## Phase 2: 内容结构化 (dbs-content-system)

### Step 2.1: 拆解为 5 类单元
- QST: 素材回应的核心问题
- CON: 素材中的关键概念
- OPI: 素材中的观点(依原书+我的立场)
- CAS: 素材中的案例/故事
- SOL: 素材中可执行的方案

### Step 2.2: 建立关系
≥5 条关系链接(回应/解释/证明/冲突)

### 门禁: 5 类单元各 ≥1 个 | ≥5 条关系链接

---

## Phase 3: 风格化写作 (khazix-writer)

### Step 3.1: HKR 选题判断
基于结构化单元评估：
- Hook: 有让人好奇的角度吗？(1-5)
- Knowledge: 有独特洞察吗？(1-5)
- Resonance: 与目标受众相关吗？(1-5)
≥9 分才动笔

### Step 3.2: 生成正文
用卡兹克风格：肉身实验法+人物画像法+文化升维+句式断裂+回环呼应

### Step 3.3: 四层自检 (L1-L4)

### 门禁: HKR≥9 | 四层自检全部通过

---

## Phase 4: 去 AI 味 (humanizer-zh)

- 5 维诊断扫描(句式/用词/结构/情感/细节)
- 反例库对照
- 平台策略匹配(公众号/小红书/抖音)

### 门禁: 5维均分≥3.5 | 零禁用词

---

## Phase 5: 终验 (compile-and-verify)

- 目标达成检查
- 来源可追溯(每个观点可回溯到原始划线)
- 无幻觉(无编造数据/案例)

### 门禁: 全部核查通过

---

## 产物

```
D:\KnowledgeBase\_alchemist\output\knowledge-forge\<日期>_<主题>\
├── phase1_sources.md     # 筛选后的素材(带出处)
├── phase2_units.md       # 5类内容单元+关系
├── phase3_draft.md       # 风格化初稿
├── phase4_humanized.md   # 去AI味终稿
└── phase5_audit.md       # 终验报告
```

---

## 失败模式与兜底

| 失败模式 | 原因 | 兜底 |
|---------|------|------|
| Phase 1 素材不足(<10条) | 微信读书该主题积累不够 | 扩大搜索范围或换主题 |
| Phase 2 单元分类混乱 | 素材类型模糊 | 人工标记5条样本确定边界后继续 |
| Phase 3 HKR<9 | 选题本身吸引力不足 | 回到Phase 1换角度提取素材 |
| Phase 4 去AI味后风格变差 | 原文已有个人风格 | 仅做禁用词扫描，不改结构 |

## G1-G6

| 门禁 | 状态 |
|------|------|
| G1 ≤10KB | ✅ |
| G2 触发层 | ✅ |
| G3 可执行(5Phase串联3skill) | ✅ |
| G4 验证(每Phase有门禁) | ✅ |
| G5 失败兜底(4模式) | ✅ |
| G6 安全 | ✅ |