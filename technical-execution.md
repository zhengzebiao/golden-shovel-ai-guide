# 金铲铲之战 AI 向导技术执行文档

## 1. 文档目标

本文档基于 `prd.md`，将产品需求拆解为可执行的技术方案，覆盖 MVP 阶段的系统架构、模块划分、数据模型、接口设计、推荐流程、知识库建设、工程排期、验收标准与后续迭代路径。

MVP 核心目标：先实现“手动录入局面 + 版本知识库 + 规则评分 + RAG + LLM 输出建议”的闭环，不在首版实现截图识别、实时悬浮窗、自动对局操作和端到端训练。

## 2. MVP 范围

### 2.1 必做能力

- 手动录入当前局面：版本、阶段、等级、血量、金币、连胜/连败、英雄、装备、海克斯、羁绊、目标。
- 推荐 1-3 条阵容路线：主推、稳吃分、上限路线。
- 输出当前回合操作建议：升人口、D 牌、存钱、合装备、上场羁绊、过渡方向。
- 输出后续阶段运营计划：2/3/4/5 阶段节奏。
- 使用版本化知识库检索，约束模型输出。
- 每条建议包含理由、风险、备选方案、置信度和缺失信息。
- 管理后台支持版本数据、阵容配置、攻略知识片段的导入与发布。
- 记录用户反馈与最终结果，为后续排序模型训练准备数据。

### 2.2 暂不实现能力

- 截图/OCR/视觉识别。
- 实时局内悬浮窗。
- 自动读取游戏内存、自动点击或自动操作。
- 训练专用大模型。
- 多端复杂客户端。

### 2.3 MVP 成功标准

- 覆盖当前版本 80% 以上主流阵容。
- 建议结构化输出格式合规率不低于 95%。
- 单次普通分析平均响应时间不超过 3 秒。
- 复杂分析响应时间不超过 8 秒。
- 每条建议至少能说明 2 个推荐依据。
- 玩家主观有用率不低于 70%。

## 3. 技术选型建议

### 3.1 前端

推荐技术栈：

- Next.js + React + TypeScript。
- Tailwind CSS 或 shadcn/ui 用于快速搭建表单和卡片。
- Zod 用于前端表单校验和接口类型对齐。
- TanStack Query 用于请求状态管理。

选择理由：

- Web/H5 优先，方便快速验证 MVP。
- 表单录入和建议卡片展示实现成本低。
- 后续可复用组件扩展到阵容百科、复盘页和截图上传页。

### 3.2 后端

推荐技术栈：

- Node.js + NestJS 或 Fastify + TypeScript。
- Prisma 作为 ORM。
- PostgreSQL 存储结构化数据。
- pgvector 作为 MVP 向量检索方案。
- Redis 用于热点版本数据、会话和分析结果缓存。
- BullMQ 或 Temporal 用于异步数据导入、知识库构建和评估任务。

选择理由：

- TypeScript 前后端统一，降低早期协作成本。
- pgvector 可减少额外向量数据库运维成本。
- 后续规模扩大后可平滑迁移到 Qdrant、Milvus 或独立检索服务。

### 3.3 模型与 AI 服务

MVP 模型层由三部分组成：

- Embedding 模型：将知识片段向量化。
- LLM 生成模型：基于召回知识和规则评分输出结构化建议。
- 规则评分引擎：对候选阵容和候选操作进行确定性过滤与打分。

MVP 不训练模型，先通过版本知识库、规则引擎、提示词和输出校验保证可控性。

### 3.4 存储规划

- PostgreSQL：英雄、羁绊、装备、海克斯、阵容、阶段计划、对局样本、用户反馈。
- pgvector：知识片段向量索引。
- Redis：版本配置缓存、热门阵容缓存、分析结果缓存。
- Object Storage：后续截图、录屏、原始数据集和训练集文件。

## 4. 系统架构

### 4.1 MVP 架构图

```text
用户 Web/H5
  -> 局面输入表单
  -> API Gateway / Backend
      -> 状态标准化模块
      -> 版本数据服务
      -> 阵容召回模块
      -> 规则评分模块
      -> 知识库检索模块
      -> LLM 生成模块
      -> 输出校验模块
  -> 建议结果页
  -> 用户反馈采集

管理后台
  -> 版本数据导入
  -> 阵容配置维护
  -> 攻略文本导入
  -> 知识库构建任务
  -> 发布版本知识库
```

### 4.2 核心服务拆分

#### 4.2.1 Game State Service

职责：

- 接收用户局面输入。
- 校验阶段、等级、血量、金币等基础字段。
- 统一英雄、装备、海克斯、羁绊名称。
- 生成标准化 `GameState` 对象。
- 标记缺失信息和低可信输入。

关键输出：

```ts
type GameState = {
  patch: string;
  stage: string;
  level: number;
  hp: number;
  gold: number;
  streak?: "win" | "loss" | "none";
  streakCount?: number;
  augments: string[];
  boardUnits: Array<{ name: string; star: 1 | 2 | 3; items?: string[] }>;
  benchUnits: string[];
  components: string[];
  completedItems: string[];
  activeTraits: string[];
  shopUnits?: string[];
  opponents?: Array<{ compName?: string; keyUnits?: string[] }>;
  goal: "stable_top4" | "first_place" | "fun" | "force_comp";
};
```

#### 4.2.2 Version Data Service

职责：

- 按补丁版本隔离英雄、装备、羁绊、海克斯、阵容和知识片段。
- 提供当前版本可用状态。
- 支持版本数据发布、回滚和废弃。
- 防止旧版本知识污染新版本建议。

#### 4.2.3 Composition Recall Service

职责：

- 根据当前局面召回候选阵容。
- 初步过滤不满足条件的阵容。
- 输出候选阵容列表，供评分引擎排序。

召回信号：

- 已有英雄命中。
- 已有装备适配。
- 海克斯适配。
- 当前阶段和经济是否支持。
- 版本强度和阵容 tier。
- 玩家目标。

#### 4.2.4 Scoring Engine

职责：

- 对候选阵容进行综合评分。
- 对候选操作进行规则过滤。
- 给出可解释的分项得分。

推荐初始权重：

```text
总分 = 海克斯适配分 * 0.25
     + 装备适配分 * 0.25
     + 已有英雄命中分 * 0.20
     + 当前阶段可成型分 * 0.15
     + 版本强度分 * 0.10
     + 对局环境分 * 0.05
```

每个分项采用 0-100 分，最终按加权得分排序。

#### 4.2.5 Knowledge Retrieval Service

职责：

- 根据局面、候选阵容、阶段、海克斯、装备召回知识片段。
- 同时支持关键词检索和向量检索。
- 返回带来源、版本、置信度的知识片段。

检索策略：

- 必须过滤 `patch`。
- 优先召回与候选阵容 `comp_id` 绑定的知识片段。
- 对当前阶段和相邻阶段提高权重。
- 对专家审核来源提高权重。
- 对样本量不足或低置信来源降低权重。

#### 4.2.6 LLM Recommendation Service

职责：

- 拼装系统提示词、用户局面、候选阵容评分和检索知识。
- 调用 LLM 输出建议。
- 要求模型返回严格 JSON。
- 禁止模型编造知识库不存在的版本数据。

输出原则：

- 当前回合先给明确动作。
- 推荐路线不超过 3 条。
- 每条路线说明为什么推荐、风险是什么、何时转向。
- 如果输入信息不足，必须降低置信度并列出需要补充的信息。

#### 4.2.7 Output Validation Service

职责：

- 校验 LLM 返回 JSON 是否符合 schema。
- 校验阵容、英雄、装备、海克斯是否存在于当前版本。
- 校验是否引用了非当前版本知识。
- 格式失败时自动重试一次。
- 仍失败时返回规则引擎兜底建议。

#### 4.2.8 Feedback Service

职责：

- 记录用户是否采纳建议。
- 记录用户反馈：有用/无用/错误/信息不足。
- 记录后续阶段状态和最终名次。
- 为后续评估和训练排序模型提供样本。

## 5. 核心数据模型

### 5.1 patch_versions

```sql
CREATE TABLE patch_versions (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL UNIQUE,
  name VARCHAR(128),
  status VARCHAR(32) NOT NULL,
  released_at TIMESTAMP,
  published_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

状态建议：

- `draft`：编辑中。
- `reviewing`：待审核。
- `published`：线上可用。
- `archived`：已归档。

### 5.2 heroes

```sql
CREATE TABLE heroes (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  name VARCHAR(64) NOT NULL,
  cost INT NOT NULL,
  traits TEXT[] NOT NULL,
  role VARCHAR(64),
  skill_summary TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (patch, name)
);
```

### 5.3 items

```sql
CREATE TABLE items (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  name VARCHAR(64) NOT NULL,
  item_type VARCHAR(32) NOT NULL,
  components TEXT[],
  suitable_roles TEXT[],
  effect_summary TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (patch, name)
);
```

### 5.4 augments

```sql
CREATE TABLE augments (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  name VARCHAR(128) NOT NULL,
  tier VARCHAR(32),
  appear_stages TEXT[],
  effect_summary TEXT,
  suitable_comp_tags TEXT[],
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (patch, name)
);
```

### 5.5 compositions

```sql
CREATE TABLE compositions (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  comp_id VARCHAR(128) NOT NULL UNIQUE,
  name VARCHAR(128) NOT NULL,
  tier VARCHAR(8) NOT NULL,
  playstyle VARCHAR(32) NOT NULL,
  final_units JSONB NOT NULL,
  core_units TEXT[] NOT NULL,
  traits TEXT[] NOT NULL,
  carry_items JSONB NOT NULL,
  best_augments TEXT[] NOT NULL DEFAULT '{}',
  avoid_augments TEXT[] NOT NULL DEFAULT '{}',
  conditions TEXT[] NOT NULL DEFAULT '{}',
  risks TEXT[] NOT NULL DEFAULT '{}',
  source_refs TEXT[] NOT NULL DEFAULT '{}',
  stats JSONB,
  status VARCHAR(32) NOT NULL DEFAULT 'draft',
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 5.6 stage_plans

```sql
CREATE TABLE stage_plans (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  comp_id VARCHAR(128) NOT NULL,
  stage VARCHAR(16) NOT NULL,
  level_target INT,
  gold_rule TEXT,
  roll_rule TEXT,
  board_goal TEXT,
  items_rule TEXT,
  transition_notes TEXT[] NOT NULL DEFAULT '{}',
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (patch, comp_id, stage)
);
```

### 5.7 knowledge_chunks

```sql
CREATE TABLE knowledge_chunks (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  chunk_id VARCHAR(128) NOT NULL UNIQUE,
  type VARCHAR(64) NOT NULL,
  title VARCHAR(256) NOT NULL,
  content TEXT NOT NULL,
  metadata JSONB NOT NULL,
  source_ref VARCHAR(128),
  confidence NUMERIC(4, 3),
  embedding VECTOR(1536),
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 5.8 analysis_requests

```sql
CREATE TABLE analysis_requests (
  id UUID PRIMARY KEY,
  user_id UUID,
  patch VARCHAR(32) NOT NULL,
  game_state JSONB NOT NULL,
  recalled_comps JSONB,
  retrieved_chunks JSONB,
  response JSONB,
  latency_ms INT,
  status VARCHAR(32) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 5.9 user_feedback

```sql
CREATE TABLE user_feedback (
  id UUID PRIMARY KEY,
  analysis_request_id UUID NOT NULL,
  user_id UUID,
  adopted BOOLEAN,
  usefulness_score INT,
  feedback_tags TEXT[] NOT NULL DEFAULT '{}',
  feedback_text TEXT,
  final_placement INT,
  later_state JSONB,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### 5.10 decision_samples

```sql
CREATE TABLE decision_samples (
  id UUID PRIMARY KEY,
  patch VARCHAR(32) NOT NULL,
  stage VARCHAR(16) NOT NULL,
  state JSONB NOT NULL,
  action_taken TEXT,
  reason TEXT,
  result JSONB,
  label_quality VARCHAR(32),
  source_ref VARCHAR(128),
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

## 6. API 设计

### 6.1 分析当前局面

```http
POST /api/v1/analysis
```

请求体：

```json
{
  "patch": "14.12",
  "stage": "3-2",
  "level": 6,
  "hp": 68,
  "gold": 32,
  "streak": "loss",
  "streakCount": 3,
  "augments": ["海克斯A"],
  "boardUnits": [
    { "name": "英雄A", "star": 2, "items": ["装备A"] }
  ],
  "benchUnits": ["英雄B"],
  "components": ["反曲弓", "大剑"],
  "completedItems": [],
  "activeTraits": ["羁绊A"],
  "shopUnits": ["英雄C"],
  "goal": "stable_top4"
}
```

响应体：

```json
{
  "analysisRequestId": "uuid",
  "summary": "当前建议走阵容 X，短期目标是 3-2 拉 6 稳血。",
  "confidence": "medium",
  "currentAction": {
    "priority": "high",
    "action": "拉 6，小 D 10-20 金币找两星前排和核心过渡卡",
    "reason": "当前血量和连败状态需要稳血，已有装备适合阵容 X。",
    "risk": "如果 D 不到关键卡，4 阶段会继续掉血。",
    "fallback": "若未找到核心牌，转向阵容 Y 的通用前排过渡。"
  },
  "recommendedPaths": [
    {
      "name": "阵容 X",
      "rank": 1,
      "score": 82,
      "why": ["海克斯适配", "装备适配", "已有核心过渡卡"],
      "risks": ["同行多时主 C 难两星"],
      "nextConditions": ["4-1 前找到主 C", "至少保留 30 金币上 8"]
    }
  ],
  "stagePlan": [
    {
      "stage": "3-2",
      "goal": "稳血",
      "actions": ["拉 6", "补前排", "合成通用输出装"]
    }
  ],
  "itemAdvice": [
    {
      "item": "装备A",
      "priority": "now",
      "holder": "英雄A",
      "reason": "通用输出装，当前阶段能提升战力。"
    }
  ],
  "needMoreInfo": ["是否有同行", "当前商店牌"],
  "sourceRefs": ["patch_14_12_knowledge_001"]
}
```

### 6.2 获取当前可用版本

```http
GET /api/v1/patches?status=published
```

### 6.3 获取版本阵容列表

```http
GET /api/v1/patches/{patch}/compositions
```

### 6.4 获取阵容详情

```http
GET /api/v1/compositions/{compId}
```

### 6.5 提交用户反馈

```http
POST /api/v1/analysis/{analysisRequestId}/feedback
```

请求体：

```json
{
  "adopted": true,
  "usefulnessScore": 4,
  "feedbackTags": ["建议清晰", "装备判断准确"],
  "feedbackText": "3-2 小 D 后确实稳住了",
  "finalPlacement": 3
}
```

### 6.6 管理后台导入版本数据

```http
POST /api/admin/patches/{patch}/import
```

### 6.7 构建知识库索引

```http
POST /api/admin/patches/{patch}/knowledge/build
```

### 6.8 发布版本知识库

```http
POST /api/admin/patches/{patch}/publish
```

## 7. 推荐执行流程

### 7.1 在线分析流程

```text
1. 用户提交局面输入。
2. 后端进行字段校验和名称标准化。
3. 选择对应 patch 的版本数据。
4. 阵容召回模块返回候选阵容。
5. 规则评分模块对候选阵容打分并排序。
6. 候选操作生成模块生成升人口、D 牌、存钱、合装备等动作。
7. 知识库检索模块按 patch、comp_id、stage、augment、item 检索片段。
8. LLM 根据局面、评分、候选动作和知识片段生成 JSON 建议。
9. 输出校验模块校验 JSON schema 与版本实体合法性。
10. 保存分析请求、返回结果。
11. 用户反馈进入反馈闭环。
```

### 7.2 候选阵容召回规则

候选阵容至少满足以下任意条件之一：

- 当前已有 1 个以上核心英雄或关键过渡英雄。
- 当前装备能合成该阵容主 C 或主 T 的核心装备。
- 已选海克斯在该阵容 `best_augments` 中。
- 当前目标为指定阵容且阵容仍有可行成型路径。
- 阵容属于当前版本 S/A 级，且没有明显装备冲突。

硬过滤规则：

- patch 不一致直接过滤。
- 当前阶段已明显错过成型窗口且经济不足时过滤。
- 核心装备完全不匹配且没有可替代装备时降低优先级或过滤。
- 用户目标是稳吃分时，过高风险上限阵容不得作为第一推荐。

### 7.3 当前动作生成规则

按阶段生成动作：

- 2 阶段：判断是否拉 4/5、保连胜/连败、是否合成通用装备。
- 3 阶段：判断 3-2 是否拉 6、小 D 稳血、路线是否收敛。
- 4 阶段：判断 4-1/4-2 拉 7/8、大 D、转阵容与锁血目标。
- 5 阶段：判断是否上 9、追三星四/五费、补强和站位调整。

动作优先级：

- `high`：当前回合必须执行，否则明显影响血量或经济节奏。
- `medium`：建议执行，但可根据商店和对手情况调整。
- `low`：信息不足或收益有限，仅作为备选。

### 7.4 置信度规则

- 高：版本数据完整、候选阵容得分高、关键装备/海克斯/英雄至少命中两类、输入信息完整。
- 中：路线可行但存在装备、经济、血量或同行不确定性。
- 低：输入缺失较多、阵容得分接近、当前局面处于高风险转型节点。

## 8. 知识库建设流程

### 8.1 版本空间创建

每个补丁创建独立版本空间，例如：

```text
patch_14_12/
  raw_sources/
  normalized_data/
  compositions/
  stage_plans/
  knowledge_chunks/
  evaluation_cases/
```

### 8.2 数据导入流程

```text
1. 导入官方版本改动。
2. 更新英雄、羁绊、装备、海克斯静态表。
3. 导入或人工录入 10-20 个主流阵容。
4. 为每个阵容维护核心装备、海克斯、过渡、阶段计划和风险点。
5. 导入攻略文本或自有编辑内容。
6. 进行名称归一、去重和来源标注。
7. 按阵容、阶段、装备、海克斯、站位进行知识分块。
8. 生成 embedding 并写入向量索引。
9. 使用测试局面进行离线评估。
10. 通过人工审核后发布。
```

### 8.3 知识片段分块规范

每个知识片段应满足：

- 只描述一个主题，例如“阵容 X 的 3-2 运营”。
- 必须绑定 patch。
- 尽量绑定 comp_id、stage、item 或 augment。
- 必须记录来源和置信度。
- 内容控制在 200-800 字，便于检索和拼接。

推荐类型：

- `comp_guide`：阵容完整攻略。
- `stage_rule`：阶段运营规则。
- `augment_rule`：海克斯选择规则。
- `item_rule`：装备合成和分配规则。
- `positioning_rule`：站位原则。
- `transition_rule`：转阵容条件。

## 9. LLM 提示词与输出约束

### 9.1 系统提示词原则

系统提示词应明确：

- 你是金铲铲之战局内运营助手。
- 必须基于输入局面、规则评分和知识库片段回答。
- 不允许编造当前版本不存在的英雄、装备、海克斯或阵容。
- 不确定时降低置信度，并说明需要补充的信息。
- 输出必须是符合 schema 的 JSON。
- 建议必须具体到当前回合可执行动作。
- 不提供自动操作、外挂或违反游戏规则的建议。

### 9.2 输出 JSON Schema

```ts
type RecommendationResponse = {
  summary: string;
  confidence: "high" | "medium" | "low";
  currentAction: {
    priority: "high" | "medium" | "low";
    action: string;
    reason: string;
    risk: string;
    fallback?: string;
  };
  recommendedPaths: Array<{
    name: string;
    rank: number;
    score?: number;
    why: string[];
    risks: string[];
    nextConditions: string[];
  }>;
  stagePlan: Array<{
    stage: string;
    goal: string;
    actions: string[];
  }>;
  itemAdvice: Array<{
    item: string;
    priority: "now" | "wait" | "avoid";
    holder?: string;
    reason: string;
  }>;
  positioningAdvice?: string[];
  needMoreInfo: string[];
  sourceRefs: string[];
};
```

### 9.3 兜底策略

当 LLM 超时、格式错误或校验失败时：

- 返回规则引擎生成的第一推荐阵容。
- 当前动作使用阶段默认规则。
- 置信度设置为 `low` 或 `medium`。
- 明确提示“当前为规则兜底建议”。

## 10. 前端页面执行方案

### 10.1 首页

功能：

- 展示产品定位和使用入口。
- 选择当前版本。
- 进入局面输入页。

### 10.2 局面输入页

表单分区：

- 基础状态：版本、阶段、等级、血量、金币、连胜/连败。
- 海克斯：已选强化符文。
- 英雄：场上英雄、星级、备战席英雄。
- 装备：散件、成装、装备持有者。
- 羁绊：当前已激活羁绊。
- 目标：稳吃分、冲第一、娱乐、指定阵容。
- 可选信息：商店、对手、同行数量。

交互要求：

- 尽量用选择器减少用户输入成本。
- 英雄、装备、海克斯选择项按当前版本加载。
- 缺失必填项时前端阻止提交。
- 可选项缺失时允许提交，但结果中降低置信度。

### 10.3 建议结果页

卡片结构：

- 当前回合最优操作卡。
- 推荐阵容路线卡，最多 3 张。
- 后续阶段计划卡。
- 装备建议卡。
- 风险与备选路线卡。
- 需要补充的信息卡。
- 用户反馈卡。

### 10.4 管理后台

MVP 后台功能：

- 版本列表与状态管理。
- 英雄、装备、海克斯、羁绊导入。
- 阵容配置 CRUD。
- 阶段计划 CRUD。
- 攻略文本导入与知识分块预览。
- 知识库构建任务触发。
- 发布前质量检查。

## 11. 后端模块执行清单

### 11.1 项目初始化

- 初始化 Monorepo 或单体仓库。
- 配置 TypeScript、ESLint、Prettier。
- 配置数据库连接和迁移工具。
- 配置环境变量管理。
- 接入日志、错误处理和请求追踪。

### 11.2 数据基础模块

- 建立 patch、hero、item、augment、trait、composition、stage_plan 表。
- 实现后台导入接口。
- 实现名称归一工具。
- 实现版本隔离查询。

### 11.3 推荐核心模块

- 实现 GameState 校验和标准化。
- 实现候选阵容召回。
- 实现阵容评分函数。
- 实现阶段动作生成函数。
- 实现知识片段检索。
- 实现 LLM 调用和 JSON 输出校验。
- 实现兜底建议。

### 11.4 反馈与评估模块

- 记录分析请求。
- 记录用户反馈。
- 提供简单后台统计：采纳率、有用率、响应时间、格式合规率。
- 支持导出评估样本。

## 12. 测试与验收方案

### 12.1 单元测试

重点覆盖：

- 阶段字段校验。
- 名称归一。
- 版本隔离查询。
- 阵容召回规则。
- 评分函数。
- 输出 JSON schema 校验。

### 12.2 集成测试

重点覆盖：

- 提交局面后返回完整建议。
- LLM 格式错误时触发重试或兜底。
- patch 不存在时返回明确错误。
- 输入英雄/装备不属于当前版本时返回校验错误。
- 用户反馈能正确关联分析请求。

### 12.3 离线评估

构造 100-300 个测试局面：

- 2 阶段开局强势/弱势。
- 3-2 拉 6 小 D 场景。
- 4-1 转阵容或启动大 D 场景。
- 低血量保命场景。
- 高经济冲上限场景。
- 装备不适配需要转向场景。

评估维度：

- 推荐阵容是否合理。
- 当前动作是否可执行。
- 装备建议是否误导。
- 风险提示是否完整。
- 置信度是否匹配局面。
- 输出格式是否合规。

### 12.4 性能验收

- 普通分析 P50 不超过 3 秒。
- 复杂分析 P95 不超过 8 秒。
- 知识检索 P95 不超过 500ms。
- 规则召回与评分 P95 不超过 200ms。
- LLM 超时时间建议设置为 6 秒，超时走兜底。

## 13. 合规与安全要求

MVP 必须遵守：

- 不做自动点击、自动操作或替玩家自动游戏。
- 不读取未经用户授权的本地敏感信息。
- 截图/录屏能力上线前必须提供用户授权说明。
- 数据采集遵守来源网站服务条款和 robots.txt。
- 公开展示统计数据时标注来源和更新时间。
- 用户上传数据需要脱敏处理。
- 管理后台需要鉴权，避免未授权修改版本知识库。

## 14. 四周执行排期

### 第 1 周：项目基础与数据结构

目标：完成项目骨架和核心数据模型。

交付物：

- 前后端项目初始化。
- PostgreSQL + pgvector + Redis 本地环境。
- 数据库 migration。
- 版本、英雄、装备、海克斯、阵容、阶段计划表。
- 管理后台基础导入页面或导入脚本。
- 手工整理一个版本 10-20 个主流阵容。

验收标准：

- 能创建 patch。
- 能导入基础静态数据。
- 能维护阵容和阶段计划。
- 所有数据都绑定 patch。

### 第 2 周：知识库与推荐引擎

目标：完成 RAG 和规则评分主链路。

交付物：

- 知识片段表和 embedding 构建任务。
- 阵容召回模块。
- 阵容评分模块。
- 阶段动作生成模块。
- 知识检索模块。
- 基础 LLM 推荐接口。
- JSON schema 校验与兜底策略。

验收标准：

- 输入局面后能返回候选阵容评分。
- 能检索当前版本知识片段。
- 能输出结构化建议 JSON。
- patch 隔离有效。

### 第 3 周：前端 MVP 与反馈闭环

目标：完成用户可用的 MVP 页面。

交付物：

- 首页。
- 局面输入页。
- 建议结果页。
- 用户反馈提交。
- 分析请求记录。
- 管理后台发布流程简版。

验收标准：

- 用户能完整录入一局局面。
- 用户能看到当前动作、阵容路线、阶段计划和装备建议。
- 用户能提交反馈和最终名次。
- 后台能查看请求与反馈记录。

### 第 4 周：评估、优化与内测

目标：提升建议质量，准备内测。

交付物：

- 100-300 个测试局面。
- 离线评估脚本或评估后台。
- 提示词优化。
- 评分权重调整。
- 常见错误规则修复。
- 内测发布清单。

验收标准：

- 输出格式合规率不低于 95%。
- 单次普通分析平均响应时间不超过 3 秒。
- 玩家评审有用率不低于 70%。
- 主流阵容覆盖率不低于 80%。

## 15. 版本迭代路线

### V1.1

- 支持截图上传识别海克斯、装备、英雄。
- 增加阵容百科页面。
- 增强用户反馈闭环。
- 增加结果复盘页面。

### V1.2

- 接入对局统计数据。
- 训练轻量排序模型。
- 支持站位可视化。
- 增加同行和对手阵容影响因子。

### V2.0

- 实时局内助手。
- 个性化运营风格推荐。
- 高分局复盘学习。
- 新版本 24 小时内自动构建基础知识库。

## 16. 风险与应对

| 风险 | 影响 | 技术应对 |
| --- | --- | --- |
| 版本变化频繁 | 知识过期 | patch 隔离、知识库快速重建、发布前评估 |
| 数据质量不稳定 | 推荐错误 | 来源评分、样本量阈值、专家审核 |
| 模型幻觉 | 误导用户 | RAG、实体校验、JSON schema、兜底规则 |
| 用户输入不完整 | 建议不准 | 缺失信息提示、置信度降级、可选字段引导 |
| 响应时间过长 | 体验下降 | 缓存热门版本数据、检索限流、LLM 超时兜底 |
| 合规风险 | 产品不可持续 | 只做建议不做自动操作，采集遵守授权和 ToS |
| 后台误发布 | 线上质量事故 | 发布状态机、发布前检查、可回滚版本 |

## 17. 内测发布清单

发布前必须确认：

- 当前 patch 状态为 `published`。
- 至少 10-20 个主流阵容已审核。
- 每个 S/A 阵容至少包含最终阵容、核心装备、推荐海克斯、阶段计划、风险点。
- 知识片段 embedding 已构建完成。
- 100 个以上测试局面通过离线评估。
- LLM 输出 schema 合规率达到 95%。
- 反馈入口可用。
- 错误日志和延迟监控可用。
- 管理后台已开启鉴权。

## 18. 推荐开发顺序

建议按以下顺序推进，避免先做复杂 AI 能力导致主链路不可用：

1. 先完成版本化数据模型。
2. 再完成阵容和阶段计划人工维护能力。
3. 然后实现规则召回和评分。
4. 再接入知识库检索。
5. 最后接入 LLM 生成和输出校验。
6. 前端优先保证局面输入和结果展示闭环。
7. 内测前重点打磨测试局面和规则权重。

## 19. MVP 最小闭环定义

只要满足以下链路，即可视为 MVP 技术闭环完成：

```text
维护一个 patch 的阵容与阶段计划
  -> 用户手动输入局面
  -> 系统召回 1-3 个候选阵容
  -> 规则评分排序
  -> 检索对应知识片段
  -> LLM 输出结构化建议
  -> 前端展示建议
  -> 用户提交反馈
  -> 后台查看反馈与分析记录
```

首版应优先保证该闭环稳定、可解释、可评估，再逐步加入 OCR、统计数据和排序模型。
