<div align="center">

# 🏋️ FitAI Pro

**面向中国健身用户的 AI 一体化训练 · 营养 · 装备助手（全栈 Web 版）**

由一个 Streamlit 原型 1:1 重写为现代全栈应用。

`Next.js 14` · `TypeScript` · `Prisma + SQLite` · `DeepSeek` · `通义千问 VL` · `Tailwind` · `react-three-fiber`

</div>

---

## ✨ 功能模块

| 模块 | 路由 | 能力 |
|---|---|---|
| 🏠 首页 | `/` | 欢迎栏 · 今日训练大卡 · 经期关怀 · 训练统计 · 模块入口 |
| 👤 用户档案 | `/profile` | 基础档案 + 进阶档案（体测/围度）+ 经期管理（女性） |
| 🏋️ 力量训练 | `/training` | 7 个 Tab：今日打卡 · 训练日历（周/月历）· 计划库 · **AI 教练**（流式对话即时解析计划）· 训后总结（3D 疲劳人体 + AI 报告）· 联动建议 · 进步曲线 |
| 💊 补剂推荐 | `/supplements` | 品牌库 · 产品库 · 五维社区评分 · 服用周期 · **我的补剂清单 + AI 三分类**（推荐/安慰/不符合）· AI 营养师 |
| 🛡️ 辅助工具 | `/equipment` | 护具/装备品牌库 · 五维评分 · AI 装备顾问（结构与补剂一致） |
| 🩺 伤病筛查 | `/injury` | 症状表单 → AI 即时评估 → 深度筛查多轮对话 |
| 🧍 体态评估 | `/posture` | 上传 4 张照片 → 通义千问 VL 识别高低肩/圆肩/骨盆前倾等 → 改善动作 |

**核心亮点**
- **AI 用户记忆**：档案 / PR / 在用补剂 / 伤病史自动注入 system prompt，AI 答复始终个性化
- **力量训练强度模型**：容量 × 强度 × 频率 → 各肌群疲劳度 + 动态恢复时间
- **3D 肌肉解剖图**：react-three-fiber 按疲劳度（0-10 级蓝→红）着色，可旋转
- **文本 + 视觉双 AI**：DeepSeek 负责文本，通义千问 VL 负责体态图像识别

---

## 🚀 本地启动

```bash
cp .env.example .env          # 填入你的 DEEPSEEK_API_KEY（视觉功能再填 VISION_API_KEY）
npm install
npm run db:push               # 初始化 SQLite 表结构
npm run db:seed               # 灌入补剂/装备品牌库种子数据
npm run dev                   # 打开 http://localhost:3000
```

> 没有 API key 也能跑：所有 AI 功能会走降级文案 / 示例结果，UI 照常可点。

### 环境变量（`.env`）

```ini
DEEPSEEK_API_KEY=sk-...                  # 文本 AI（必填才有真实回答）
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat

# 体态评估（可选）— DeepSeek 不支持图片，视觉单独走通义千问 VL（阿里云百炼）
VISION_API_KEY=sk-...
VISION_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
VISION_MODEL=qwen-vl-max

DATABASE_URL="file:./prisma/dev.db"
```

---

## 🧱 技术栈与架构

| 层 | 选型 |
|---|---|
| 前端 | Next.js 14 App Router + React + TypeScript + Tailwind |
| 后端逻辑 | Server Actions（服务端函数，前端直接调用） |
| 数据 | Prisma ORM + SQLite（单用户 MVP，`id=1`） |
| AI | DeepSeek（OpenAI 兼容，文本/流式）+ 通义千问 VL（多模态视觉） |
| 3D / 图表 | react-three-fiber / three.js + 自绘 SVG 折线图 |

```
app/                # 各功能页（page.tsx + actions.ts 服务端函数）
components/         # nav / 3D 人体 / 聊天框 / 表单封装 等
lib/               # prisma · deepseek · memory · intensity · plans · ...
prisma/            # schema + seed（品牌/产品目录）
```

---

## 🗄️ 数据库

- 单用户 MVP，`id=1` 首次访问自动建出
- SQLite 文件：`prisma/dev.db`
- 改 `schema.prisma` 后跑 `npm run db:push`
- 可视化查看：`npm run db:studio`

---

## 📱 移动端（离线 APK）

本仓库是**全栈 Web 版**（需联网/服务器）。
另有一个**移动端版本**：把数据层换成手机本地 IndexedDB、用 Capacitor 打包成可**离线运行的安卓 APK**，AI 从手机直连。详见独立的移动端仓库。

---

## 📄 License

MIT
