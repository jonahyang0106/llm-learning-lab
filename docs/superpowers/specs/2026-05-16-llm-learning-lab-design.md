# LLM Learning Lab Design Spec

Date: 2026-05-16

## Goal

Build `LLM Learning Lab`, a static teaching website for beginners and university students learning large language models. The site should feel like a modern AI product homepage on the first screen, then become a structured course platform and interactive lab for learning concepts, prompts, applications, safety, and projects.

The first version is a pure frontend app with no backend, no authentication, no real LLM API calls, and no API keys.

## Audience

- AI beginners interested in LLMs, ChatGPT, Claude, Gemini, DeepSeek, and related tools.
- Computer science, software engineering, AI, and cybersecurity students.
- Teachers, students, and developers learning Prompt Engineering and LLM application design.
- Students preparing course projects, research onboarding, competitions, or graduation projects around LLMs.

## Existing Project Context

The current root directory is not a React/Vite project. It contains a small vanilla JavaScript Snake page at:

- `index.html`
- `styles.css`
- `src/app.js`
- `src/logic.js`

Several experiment subdirectories also exist and are unrelated to this site:

- `Experiment2_work/`
- `Experiment3/`
- `Experiment4/`
- `VeriTraffic_ns3_6G/`

Implementation should convert the root into a Vite + React + TypeScript project and avoid modifying the unrelated experiment folders.

## Chosen Direction

Use the selected visual direction: **AI product homepage + course lab**.

The page should make a strong first impression like a modern AI product site, while the rest of the page remains concrete, educational, and useful. It should not become a marketing-only landing page.

Visual qualities:

- Dark background with layered slate/black tones.
- Cyan and emerald as primary highlights, with restrained violet accents.
- Glass-like cards, gradient borders, fine grid or neural-line background details.
- Strong hero typography and clear Chinese content hierarchy.
- Light motion through Framer Motion and CSS transitions.
- Good readability for classroom projection and normal browser use.

## Technical Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- lucide-react for icons
- Framer Motion for moderate animations
- Local TypeScript data constants

No backend services, real LLM calls, paid APIs, API keys, or complex state management are required.

## Information Architecture

The first version will be a single-page site with anchor navigation and smooth scrolling.

Sections:

1. Navbar
2. Hero
3. Roadmap
4. Courses
5. Prompt Playground
6. How LLM Works
7. Projects
8. Resources
9. FAQ
10. About/Footer

The navbar should be sticky and include links to:

- 首页
- 课程路线
- 知识模块
- Prompt 示例
- 实践项目
- 资源
- FAQ

## Component Structure

Recommended structure:

```text
src/
  components/
    Navbar.tsx
    Hero.tsx
    Roadmap.tsx
    CourseCards.tsx
    PromptPlayground.tsx
    HowLLMWorks.tsx
    Projects.tsx
    Resources.tsx
    FAQ.tsx
    Footer.tsx
  data/
    courses.ts
    roadmap.ts
    projects.ts
    resources.ts
    faq.ts
  App.tsx
  main.tsx
  index.css
```

Shared visual helpers can be kept in component files or small utility constants if they stay readable.

## Section Requirements

### Hero

Hero content:

- Site name: `LLM Learning Lab`
- Subtitle: `大语言模型交互式学习实验室`
- Description: `从 Transformer 到 Prompt Engineering，从模型原理到应用开发，系统掌握大语言模型的核心知识。`
- Buttons: `开始学习`, `查看课程路线`

The hero should include a visual workflow card:

`User Prompt -> Tokenization -> Transformer -> Probability Distribution -> Response`

The workflow should use icons, token-like blocks, and subtle motion. It should be readable on mobile and desktop.

### Roadmap

Use structured local data for five stages:

1. 认识 LLM
2. 核心原理
3. Prompt Engineering
4. 应用开发
5. 安全与伦理

Each stage includes:

- Stage title
- Topic list
- Difficulty
- Estimated study time
- Keyword tags

The layout can be a responsive timeline or staggered card grid.

### Courses

Render at least ten course cards from `src/data/courses.ts`:

1. LLM 是什么？
2. Transformer 入门
3. Attention 机制可视化解释
4. Prompt Engineering 基础
5. 高质量 Prompt 模板
6. RAG 检索增强生成
7. Agent 与工具调用
8. LLM 安全、幻觉与伦理
9. LLM 在科研和教育中的应用
10. 从零设计一个 LLM 应用

Each card includes:

- Title
- Description
- Difficulty: 入门 / 进阶 / 实践
- Duration
- Tags
- `进入学习` button

### Prompt Playground

Implement static interactive behavior. It must not call any external API.

The user can switch between five presets:

1. 总结文本
2. 改写润色
3. 生成代码
4. 角色扮演
5. 结构化输出

Switching a preset updates:

- Prompt input content
- Simulated output
- Prompt quality analysis
- Prompt quality score

Quality analysis includes:

- 是否有明确任务
- 是否有上下文
- 是否有输出格式要求
- 是否有限制条件

The UI should look like a practical teaching lab, with readable prompt and output panels.

### How LLM Works

Explain the generation process in six steps:

1. 用户输入 Prompt
2. 文本被切分为 Token
3. Token 转换为向量表示
4. Transformer 通过 Attention 计算上下文关系
5. 模型预测下一个 Token 的概率分布
6. 逐步生成完整回答

Include a simplified formula:

```text
P(next token | previous tokens)
```

The section should use horizontal or stair-step cards with icons and short beginner-friendly explanations.

### Projects

Render six project cards from `src/data/projects.ts`:

1. 智能课程问答助手
2. 论文摘要与文献综述助手
3. 基于 RAG 的校内规章制度问答系统
4. Prompt 模板管理工具
5. AI 面试模拟器
6. LLM 教学 Demo 网站

Each project includes:

- Name
- Description
- Knowledge points
- Recommended stack
- Difficulty
- Expected result

### Resources

Render categorized resources from `src/data/resources.ts`.

Categories:

- 入门概念
- 经典论文
- 开发文档
- Prompt Engineering
- RAG 与 Agent
- 安全伦理
- 开源项目

Each item includes:

- Title
- Type: 文章 / 论文 / 文档 / 视频 / 项目
- Description
- Recommendation level
- Placeholder link, initially `#`

### FAQ

Implement expandable/collapsible FAQ from `src/data/faq.ts`.

Questions:

1. 学习 LLM 需要很强的数学基础吗？
2. LLM 和传统机器学习模型有什么区别？
3. Prompt Engineering 是不是只是“会提问”？
4. RAG 和微调有什么区别？
5. LLM 为什么会产生幻觉？
6. 初学者应该先学原理还是先做项目？
7. 这个网站适合作为课程展示网站吗？

### About/Footer

Explain that the site helps beginners systematically understand LLMs, turns abstract principles into visual and interactive learning experiences, and supports teaching, research onboarding, and project practice.

Include use cases:

- 人工智能课程教学
- 软件工程课程设计
- 科研入门学习
- 大创 / 竞赛项目展示
- 教师课堂辅助材料

## Interaction Requirements

- Sticky navbar.
- Smooth anchor scrolling.
- Hover lift and border glow on cards.
- Keyboard-visible focus states on buttons and interactive elements.
- Prompt presets switch content without reload.
- FAQ expands and collapses.
- Layout adapts to mobile without horizontal overflow.
- Animations are moderate and should not reduce readability.

## Accessibility Requirements

- Buttons and links use clear text labels.
- Color contrast should remain readable on dark backgrounds.
- Interactive controls should have focus-visible styles.
- Do not communicate important state by color alone.
- Long Chinese text should wrap naturally with comfortable line height.
- Code and prompt blocks should be readable at desktop and mobile widths.

## Implementation Notes

Use Tailwind for layout and styling. If shadcn/ui is not installed, implement shadcn-like cards, badges, buttons, and accordion using plain React and Tailwind.

Use `lucide-react` icons where appropriate. Use `framer-motion` for hero entrance, card reveal, workflow floating, or section fade-in. Keep animation small enough to avoid distracting from teaching content.

## Verification

Before marking the implementation complete:

- Run dependency installation if needed.
- Run `npm run build`.
- Run TypeScript/build checks through Vite.
- Start the local dev server.
- Verify in browser that the page opens, navigation anchors work, Prompt Playground switches presets, FAQ toggles, and the layout is usable on a narrow viewport.

## Out of Scope

- Real LLM API calls.
- User accounts.
- Backend services.
- CMS integration.
- Payment or enrollment systems.
- Persisted learning progress.
- Multi-language support beyond Chinese-first content with English technical terms.

These can be added later after the static teaching website is stable.
