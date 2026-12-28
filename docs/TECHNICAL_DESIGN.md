# 技术设计

## 1. 目标与约束

PoCompare MVP 是一个**纯静态、单页、本地优先**的装备比较工具。

- 不运行 PoB2，不打包 PoB2 的 Lua 代码或数据。
- 不调用服务端、不做账号、不读取远程数据。
- 不用 LLM 或统计模型做判断；比较逻辑是确定性的轻量启发式。
- 只给“可靠的属性差 + 倾向建议”，不输出精确 DPS/EHP。
- 以简为先：优先可读、可测的函数，不引入超出需要的框架。

## 2. 技术栈

| 关注点 | 选择 |
|---|---|
| 构建 | Vite |
| UI | React + TypeScript（`strict`） |
| 样式 | Tailwind CSS |
| PoB2 分享码解压 | `fflate`（MIT） |
| XML | 浏览器原生 `DOMParser` |
| 状态 | React 本地状态；不引入全局状态库 |
| 测试 | Vitest + React Testing Library；Playwright 作为可选 E2E 冒烟 |
| 包管理 | pnpm，提交 lockfile |

额外规则：

- 不引入 Next.js（无 SSR 需求）、WASM、Lua 运行时、后端框架、数据库、PWA/Service Worker。
- 不引入 UI 组件库/图标库；文本和简单 CSS 足够。
- 不引入第三方字体、CDN 资源或运行时外部脚本。
- 新依赖必须有明确必要性和许可证说明，并同步更新 README 或依赖清单。

## 3. 目录建议

```text
src/
  App.tsx
  main.tsx
  components/             # 展示组件，不包含领域规则
  domain/
    types.ts
    pob2/
      decode.ts           # base64url + zlib + XML
      parseBuild.ts       # 提取装备/技能/天赋/缓存面板
    items/
      splitItems.ts
      parseItem.ts        # 中/英文本 -> ParsedItem
      labelRules.ts       # 本地化标签与词缀模式
      inferSlots.ts
    build/
      buildProfile.ts     # 技能/天赋/面板 -> BuildProfile
      skillTags.ts
      treeTags.ts
    compare/
      extractSignals.ts
      compareItems.ts
      verdict.ts
      rules.ts            # 版本化权重与阈值，唯一来源
  data/
    skill-tags.json       # 人工维护的练级技能标签
    tree-node-tags.json   # 从 GGG 天赋树导出生成的关键词映射
    meta.json             # 数据来源、版本、生成时间
  storage/
    persistedState.ts
  i18n/
    zh-CN.ts
  test/
    fixtures/
docs/
AGENTS.md
```

领域层（`domain/`）必须是纯函数优先，不导入 React，不访问 DOM/网络/`localStorage`；I/O 通过参数传入或放在 `storage/`、`components/`。

## 4. 总体数据流

```text
PoB2 分享码
  → base64url 解码
  → zlib 解压
  → DOMParser
  → 提取 Build / Items / Skills / Tree / PlayerStat
  → BuildSnapshot

粘贴文本
  → 分件
  → 解析为 ParsedItem
  → 槽位推断
  → 与当前槽位装备比较

BuildSnapshot + 当前物品 + 候选物品
  → 生成可靠差异 + 相关性信号
  → 规则判断（输出倾向 / 生存倾向 / 结论 / 理由）
```

所有步骤在浏览器内完成，不产生运行时网络请求。

## 5. PoB2 分享码读取

### 5.1 解码

- 输入是 PoB2 分享码：base64url（也接受标准 base64），内容是 zlib 压缩的 XML。
- 规整空白、补 `=`、把 `-`/`_` 换回 `+`/`/`；解码后尝试 zlib inflate（若真实样本为 raw deflate，则仅对该样本增加兼容分支并写测试）。
- 以 UTF-8 解码；XML 根节点必须是 `PathOfBuilding2`。`PathOfBuilding`（PoE1/PoB1）明确拒绝并提示。
- 防御性限制：对编码长度、解压后字节数、XML 节点规模设上限，并在超限时返回可读错误。常量集中管理，不散落魔数。
- 解析 XML 前拒绝 `<!DOCTYPE` / `<!ENTITY`，防止实体相关风险；检测 `DOMParser` 的 `parsererror`。
- 不向外部请求 DTD、schema 或任何资源。

### 5.2 结构提取

以下结构以 PoB2 的 `PathOfBuilding2` 保存格式为准，并允许缺失/变体：

- **Build**
  - `className`、`ascendClassName`、`level`、`targetVersion`、`mainSocketGroup`；
  - 其后代 `PlayerStat`：`stat`、`value`；
  - 未来出现的新字段应被忽略而不是导致整体失败。
- **Items**
  - 使用 `activeItemSet` 指向的 `ItemSet`；找不到时取第一个并在 warnings 标注。
  - PoB2 常见格式：`<Item id="...">原始物品文本</Item>` 与 `<ItemSet><Slot name="..." itemId="..."/></ItemSet>` 平级；用 `itemId` 关联。
  - 兼容性分支可支持 `<Slot><Item>...</Item></Slot>`，但必须有自己的测试。
  - 只读取当前激活装备套装；忽略未激活套装。
- **Skills**
  - 使用 `activeSkillSet` 指向的 `SkillSet`；按 `mainSocketGroup` 找到主技能组。
  - 解析 `Skill` 的 `enabled`、`mainActiveSkill`、`label` 和其中 `Gem` 的 `nameSpec`、`skillId`、`gemId`、`level`、`enabled`。
  - 主技能组不可确定时，选第一个启用的技能组并显示 warning；UI 允许用户从技能组中手动选择。
- **Tree**
  - 使用 `activeSpec` 指向的 `Spec`；`nodes` 是已分配天赋 ID 列表；同时保留 `treeVersion`。
  - 不解析未激活的 `Spec`。
  - 节点 ID 到关键词的映射由静态数据提供（见 5.3），不在运行时请求网络。

### 5.3 缓存面板值

- PoB2 保存时会写入 `<PlayerStat stat="..." value="...">`（例如生命、护盾、DPS、抗性等）。这是 PoB2 桌面版的**缓存值，可能过期或缺失**。
- 解析为 `cachedStats` 的已知键映射；保留原始未知键（可忽略展示）。无法识别的值不参与比较。
- 缺失时：
  - 不根据装备/天赋自行推算基础总量；
  - 仍可计算“相对当前装备的差值”；
  - 依赖总量的判断（例如抗性距 75% 还差多少、需求是否满足）必须显示“缺少基准，无法判断”。
- 允许用户补填可选的面板值。手动值需带来源标记，并在结果中显示。
- 若缓存 DPS 与当前主技能不一致，不把它当作权威 DPS；只显示为“PoB2 缓存参考”。

### 5.4 天赋与技能上下文

**天赋数据**

- 使用 GGG 官方 PoE2 被动天赋树导出（[poe2-skilltree-export](https://github.com/grindinggear/poe2-skilltree-export)）作为节点文本来源，在构建/维护阶段生成精简的 `tree-node-tags.json`。
- 数据只保留分析所需的关键词计数或标签，不复制整套天赋树原始数据；记录来源仓库、commit、treeVersion。
- 运行时只查静态文件；不访问 GGG 网站或任何外部接口。
- `treeVersion` 与节点映射不匹配时发出 warning；可使用技能/辅助标签和用户手动覆盖继续，但显示置信度降低。

**技能标签**

- `skill-tags.json` 是人工维护的小型表，优先用 `gemId` / `skillId` 匹配，其次用规范化名称匹配。
- 标签至少包含：
  - 输出方式：`attack` / `spell` / `minion`；
  - 伤害类型：`physical` / `fire` / `cold` / `lightning` / `chaos`；
  - 可选的额外提示（如 `projectile`、`melee` 只用于词缀相关性，不用于重新计算）。
- 辅助技能也提供标签；主技能标签优先于辅助，辅助用于补充/加强权重。
- 找不到标签时，使用技能名和辅助名称中的关键词做有限回退；若仍有歧义，标记为未知并让用户选择，不默认成“通用伤害”。

**天赋关键词**

- 仅为相关性权重服务：统计已分配节点中与生命/护盾、抗性、属性、攻击/法术/召唤、五类伤害、速度、暴击等相关的词频。
- 不试图复现具体天赋乘法关系，不声称“精确天赋收益”。
- 归一化计数进入 `rules.ts` 的权重计算；原始/归一化结果在开发调试面板可见。

### 5.5 类型草案

类型名和字段可微调，但领域边界应保持：

```ts
type BuildSnapshot = {
  source: "pob2";
  character: { className?: string; ascendancy?: string; level?: number };
  mainSkill?: { name?: string; skillId?: string; gemId?: string; supports: string[] };
  tree: { version?: string; nodeIds: string[] };
  itemsBySlot: Record<string, { rawText: string; itemId?: string }>;
  cachedStats: Record<string, number>;
  warnings: Diagnostic[];
};

type ParsedItem = {
  rawText: string;
  language: "zh-Hans" | "en" | "unknown";
  claimedSlots: string[];
  properties: Record<string, number | string>;
  requirements: { level?: number; strength?: number; dexterity?: number; intelligence?: number };
  mods: ParsedMod[];
  diagnostics: Diagnostic[];
};

type Diagnostic = { code: string; severity: "info" | "warning" | "error"; message: string; line?: number };
```

不要只存派生后的“分数”。保留原始文本与解析诊断，才能解释和修 bug。

## 6. 装备文本解析

### 6.1 分件与语言

- 输入先按语言规则切分为多个物品块；显示分件预览，单件/多件均使用同一解析器。
- 语言限简体中文与英文。语言由标签与行模式评分判定；不确定时优先让用户确认，不错误地当作英文。
- 解析器不依赖 React 或 DOM；仅一个 `parseItemText(raw)` 纯函数及其子函数。
- 分件/解析失败不得丢弃文本；错误码与行号在 UI 中展示。

### 6.2 读取内容

- 物品类别、稀有度、名称/基底、品质；
- 需求：等级、力量、敏捷、智慧（可见时）；
- 属性：物理/元素/混沌伤害、每秒攻击次数、暴击率、护甲、闪避、能量护盾等（可见时）；
- 插槽、镶嵌物仅保留；MVP 不对其做数值判断；
- 等级、腐化/破裂/附魔等标记保留；
- 词缀行：原始文本 + 解析出的归一化信号。

PoB2 保存码中的当前装备文本可能带 PoB 元数据（如 `Crafted`、`Prefix`、`Suffix`、`Implicits`、`LevelReq`、`{range:...}` 等）。解析器必须识别并忽略这些元数据对词缀判断的影响，但保留原文；候选物品与当前物品使用同一个解析器。

### 6.3 归一化信号

只把可可靠识别的词缀转成信号；其余保留为未知，不猜测：

- 防御：最大生命、护盾、法力、护甲、闪避、三抗、混沌抗、全部元素抗性、格挡等（仅已支持者）；
- 属性：力量/敏捷/智慧；
- 资源：精魂；
- 进攻：已识别伤害类型、攻击/施法速度、暴击、技能等级、命中、穿透等；
- 功能：移动速度、插槽相关简单属性（如未建模则忽略）。

解析要求：

- 数值区间如 `(8-12)` 或 `8-12` 保留上下限；用于判断时使用物品当前实际显示的数值，若只有范围则标记不确定，不自行取平均。
- 百分比与平面值必须区分；多行/复合词缀不重复计数。
- `to all Elemental Resistances` 与 `to all Resistances` 的区别要按游戏文本和样例 fixture 测试；不确定时列为未知。
- 不从普通文本推断 T 阶；进阶文本中的级别仅保留，不作为核心判断。
- 不使用“最接近的已知词缀”来凑数；宁可 unknown。

### 6.4 武器本地 DPS

仅当武器的基础伤害区间与攻击速度可解析时计算：

```text
weaponLocalDps ≈ (avgPhysical + avgElemental + avgChaos) × attacksPerSecond
```

- 不额外应用品质修正（物品显示值已包含品质），不应用技能倍率、增伤、暴击或全局修正。
- 必须标注“武器本地 DPS（估算），不等于角色总 DPS”。
- 仅在攻击类主技能下作为高相关信号；在法术/召唤 build 中降权或忽略。
- 当前武器与候选武器都解析成功时可显示本地 DPS 的相对变化；否则只显示候选绝对值或未知。

## 7. 槽位与替换

- 槽位以 PoB2 槽位名为主键（如 `Helmet`、`Body Armour`、`Gloves`、`Boots`、`Belt`、`Amulet`、`Ring 1`、`Ring 2`、`Weapon 1`、`Weapon 2` 等）；显示时映射为简体中文。
- 用物品类别/基础类型和属性行推断可替换槽位。映射表集中放在 `data` 或解析器规则中，并有 fixture 测试。
- 支持：
  - 单槽位防具/饰品；
  - 戒指分别测试 `Ring 1` 与 `Ring 2`；
  - 单手/主手武器、副手盾牌/焦点/箭袋；
  - 双手武器替换主手 + 副手（显示被替换的两件）；
  - 当前槽位为空时按空槽比较。
- 不做：珠宝、药剂、护符、武器切换组；遇到时展示“不支持”而不是错误匹配。
- 当前为双手武器、候选为副手装备时，不擅自组合，提示“需要手动调整主手装备”。
- 当前装备记录找不到、物品类别不明确或存在多个同样合理的槽位时，要求手动指定槽位。

## 8. 启发式比较

### 8.1 输入与阶段

输入：`BuildSnapshot`、当前槽位物品（可空）、候选物品、用户覆盖的 build 上下文、规则版本。

步骤：

1. **构建上下文**：得到输出方式、主要伤害类型、防御取向、天赋/技能权重。
2. **可靠差值**：对已识别且可相减的信号计算 `candidate - current`；把无法相减的项、未知词缀和缺失基准列入诊断。
3. **相关性**：按技能标签、辅助标签、天赋关键词、防御取向给每个信号分配相关性；无关信号可列出但不影响结论。
4. **倾向判断**：产生输出倾向、生存倾向、硬性阻碍（需求不满足等）、理由、数据缺口与置信度。
5. **结论**：按 8.3 的优先级映射为五档。
6. **排序**：多候选使用同一结果排序，不做另一套隐藏算法。

### 8.2 权重政策

权重与阈值必须集中在版本化的 `rules.ts`（或只读配置），不得散落在 UI 组件里。规则配置文件至少定义：

- 支持的信号及其归一化方式（生命每点、抗性每百分点等）；
- 不同输出方式和伤害类型的相关性权重；
- 防御取向如何影响生命/护盾权重；
- 75% 抗性上限参考值（仅在基准已知时使用）；
- 何为“主要提升/主要损失”的阈值；
- 置信度/数据不足的条件；
- 规则版本号，随结果一起显示。

初始权重按以下产品优先级确定，具体数值以测试与真实用例调校：

1. **硬性项**：等级/属性需求不满足、当前装备或候选关键部分无法解析。
2. **高相关**：与当前伤害类型相符的伤害词缀、攻击 build 的武器本地 DPS、生命/护盾（按防御取向）、未达上限的元素抗性、相关技能等级、精魂、靴子移动速度。
3. **中相关**：攻击/施法速度、暴击、属性、与 build 相关的防御属性、已溢出抗性的小部分价值。
4. **低相关/忽略**：与当前输出方式无关的伤害类型、法术/召唤 build 的武器本地 DPS、溢出的抗性、无法解析的条件效果。

原则：

- 天赋关键词可放大对应伤害类型的权重，但不得超过当前主技能/辅助标签给出的主方向；用户手动覆盖优先。
- 没有基准面板时，不能计算“换后抗性差多少/需求是否满足”；抗性仅按词缀变化给出弱相关性，且结论必须降低置信度。
- 规则不使用随机数、日期、时间、网络数据或模型生成。
- 不为某件具体装备写特例；所有特殊情况通过数据/规则表达并有测试。

### 8.3 结论映射建议

按优先级从高到低：

1. **数据不足**：当前/候选关键部分解析失败，所需基准缺失，或关键旧词缀未识别到无法判断。仍展示已知差异。
2. **需要先处理**：已识别出等级/属性需求不满足，或换装会产生明确硬性阻碍。
3. **推荐换上**：有明确且与 build 相关的主要提升，没有主要相关损失。
4. **不建议换**：主要相关损失大于相关提升，且没有足以抵消的主要提升。
5. **可以换**：其余情况（有得有失、只有小幅提升、主要变为中性/混合）。

具体的“主要提升/主要损失”判定必须由 `rules.ts` 定义，并有测试；不要直接使用未经说明的魔法数字。

### 8.4 结果对象

每个结果至少包括：

```ts
type ComparisonResult = {
  itemId: string;
  slotCandidates: string[];
  chosenSlot?: string;
  verdict: "推荐换上" | "可以换" | "不建议换" | "需要先处理" | "数据不足";
  offense: "上升" | "基本不变" | "下降" | "未知";
  survival: "上升" | "基本不变" | "下降" | "未知";
  facts: Array<{ label: string; delta?: number | string; note?: string }>;
  reasons: string[];
  ignored: Array<{ raw: string; reason: string }>;
  assumptions: string[];
  confidence: "高" | "中" | "低";
  rulesVersion: string;
};
```

- `facts` 只放可靠数据；`offense`/`survival` 是倾向而非精确数值。
- 任何缺失值用 `undefined`/明确文本，不用 0。
- 不能把 `facts`、`reasons` 里的任意一项隐藏后只显示总分。

## 9. UI 实现

- 单页，建议分四个区域：当前角色 / 调整判断 / 候选装备 / 结果。
- 所有用户可见文字放入 `src/i18n/zh-CN.ts`，便于后续翻译；MVP 不引入 next-intl 等 i18n 框架。
- 结果卡片中结论标签与颜色同时出现，不能仅靠颜色；键盘可操作，移动端单列。
- 原始物品文本以 `<pre>`/纯文本展示，禁止 `dangerouslySetInnerHTML`、`eval`、`new Function`。
- 发生错误时显示用户能做什么，例如：
  - “这不是 PoB2 PoE2 分享码。”
  - “未识别到缓存面板值，只能比较已识别词缀的差值。”
  - “这段装备文本无法解析，已保留原文，可修正后重试。”
- 空白页需要简短隐私说明：“所有数据只在本机处理；没有账号和上传。”
- 结果区的固定免责声明：“这是基于当前角色和装备文本的快速建议，不是 PoB2 模拟结果。”

## 10. 本地持久化

- 使用 `localStorage`，键名带应用前缀与版本，例如 `pocompare:v1:state`。
- 持久化内容建议：
  - 最近一次成功解析的 PoB2 分享码原文；
  - 最近最多 20 件候选装备原文；
  - 用户的手动覆盖与最近选择；
  - 数据 schema 版本。
- 不持久化计算中间过程；可从原始输入重现。
- 读写需容错：JSON 损坏、配额不足、版本不识别时不崩溃，回到空状态并提示。
- 导出：下载一个清晰的 JSON 文件（含 schema 版本、原始文本、用户设置，不含隐藏元数据）。
- 清除：确认后移除所有 `pocompare:*` 键，重置内存状态。

## 11. 安全与隐私

- 运行时无数据网络请求；只有本站静态资源。
- 不加载第三方脚本、字体、分析、错误上报 SDK。
- 不读取剪贴板 API；用户使用系统粘贴即可。
- 不要求/保存 token、Cookie 或账号凭据。
- 对 PoB2 XML 与装备文本按不可信输入处理：限制大小、禁用 DTD/外部实体、捕获解析错误。
- 不使用 `eval` / 动态远程代码；依赖尽量少，并保留 lockfile。
- PoB2 分享码和装备文本可能含个人/角色信息；文档和 UI 提醒只存本地，清除功能必须真实有效。

## 12. 测试计划

### 12.1 单元测试

**PoB2 解码/提取**

- 合成 PoB2 码（有效的 base64url + zlib + XML）解码成功。
- 标准 base64、缺 padding、带空白输入。
- 错误 base64、损坏的 zlib、根节点为 `PathOfBuilding`、巨型输入、`<!DOCTYPE` 等被拒绝并产生错误码。
- 提取当前激活装备、技能组、天赋节点、`PlayerStat`；缺字段/缺套装/缺缓存时行为符合规范。
- 当前装备 PoB 文本中的元数据行不进入词缀信号。

**装备解析**

- 简体中文与英文 fixture：武器、头盔、胸甲、戒指、项链、靴子、腰带、手部；普通文本与进阶文本。
- 多件粘贴正确分件；其中一段失败不影响其他段。
- 数值区间、百分比/平面值、抗性类型、属性需求、未知词缀、损坏文本。
- 范围仅为范围时不被当成确定值；T 阶不从普通文本推断。

**槽位/比较**

- 戒指 1/2 分别比较；双手武器替换组合；空槽；不支持类别提示。
- 当前为双手武器时副手候选的提示。
- 攻击/法术/召唤 × 不同伤害标签 × 生命/护盾取向；无关词缀不拉升结论。
- 属性需求未满足 → `需要先处理`；缺基准 → `数据不足`；未知词缀不静默计入。
- 75% 抗性参考仅在有基准时生效；溢出抗性降权。
- 规则版本改变会反映在结果中；相同输入、相同规则版本产生稳定输出。

**持久化**

- 保存→重新加载恢复；损坏 JSON 回退；版本不识别处理；清除所有应用键；导出结构稳定。

### 12.2 集成/E2E

- 一条 happy path：PoB2 码 → 角色摘要 → 候选装备 → 结果。
- 一条错误路径：PoB1 码/损坏码有可读错误。
- 一条数据路径：刷新后保留本地输入；清除后为空。
- 网络守卫：运行时拦截并断言无网络请求（除静态资源加载）。
- 视口：手机宽度可完成主要流程。

测试 fixture 使用合成或匿名数据，不提交真实用户的角色名/私密分享码。真实样本由维护者私有验证，不进入仓库。

## 13. 性能

- 典型 PoB2 码与几十件候选在普通桌面浏览器内解析/比较目标交互延迟 `<500ms`。
- 纯函数优先；同一角色上下文只解析一次，候选解析按输入缓存；不做 Worker/WASM。
- 多件候选使用同步循环即可；若实测阻塞，优先减少重复解析，不先引入 Worker。
- 页面体积保持轻量；不打包大体积游戏数据。

## 14. 本地开发与构建（代码落地后采用）

计划中的脚本（由 AI coder 在搭建脚手架时实现并在 `package.json` 中固定）：

```text
pnpm install
pnpm dev
pnpm typecheck
pnpm test
pnpm build
```

构建产物是可部署到任意静态托管的 `dist/`。不提供服务器部署、数据库或环境变量密钥。

## 15. 已知限制

- 需要用户提供 PoB2 分享码；不提供从官方站点或第三方站点自动导入。
- 判断是启发式，不是 PoB2 的伤害/防御计算；条件效果和复杂机制通常未建模。
- 依赖 PoB2 保存的缓存面板值；缺失时只能给相对差异，不能判断抗性缺口或属性门槛。
- 仅解析简体中文与英文装备文本；仅支持常见装备槽位。
- 不覆盖天赋树版本升级带来的数据差异；缺失/不匹配时提示并降权。
