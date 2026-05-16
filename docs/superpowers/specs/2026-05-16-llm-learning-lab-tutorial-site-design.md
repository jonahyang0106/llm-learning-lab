# LLM Learning Lab Tutorial Site Design Spec

Date: 2026-05-16

## Goal

Expand `LLM Learning Lab` from a single-page teaching showcase into a more formal tutorial website inspired by tutorial portals such as Runoob. The site should support tutorial discovery, category browsing, multi-page article reading, chapter navigation, and structured learning paths for LLM beginners and university students.

The first version remains a pure frontend React app with local TypeScript data. It does not require a backend, CMS, authentication, search service, real LLM API calls, or API keys.

## Chosen Direction

Use the selected approach: **Tutorial portal + article reading pages**.

The current homepage can keep its AI product style, but the expanded learning experience should feel more like a formal tutorial site:

- Clear top navigation.
- Tutorial center page organized by categories.
- Article pages with left chapter navigation, central readable content, and right page outline.
- Previous/next lesson links.
- Beginner-friendly explanations, examples, tips, and exercises.
- A calmer reading surface than the current landing page, while preserving the cyan/emerald LLM Learning Lab identity.

## Scope

Implement a first full tutorial-site version with 12 to 15 tutorial lessons. The target count is **15 lessons**.

This is a single implementation scope because all pages share the same data model, routing shell, navigation, and article rendering components.

## Technical Direction

Add client-side routing with React Router.

Routes:

- `/`: existing landing page, adjusted to link into the tutorial center.
- `/tutorials`: tutorial portal and category index.
- `/tutorials/:slug`: tutorial article reader.
- `/projects`: practice project index page.
- `/resources`: learning resources index page.
- `/about`: about page.

Use Vite static build. Browser URLs should look formal and shareable, such as `/tutorials/transformer-intro`. Static deployment may require a history fallback configuration later; local Vite dev server supports this route style.

## Information Architecture

Tutorial categories:

1. LLM 基础
2. 核心原理
3. Prompt Engineering
4. 应用开发
5. 安全伦理

Tutorial lessons:

### LLM 基础

1. 什么是大语言模型
2. 生成式 AI 与传统 AI
3. Token 与上下文窗口

### 核心原理

4. Transformer 入门
5. Attention 机制
6. 预训练与微调
7. RLHF / RLAIF 基本概念

### Prompt Engineering

8. Prompt 四要素
9. Few-shot Learning
10. 结构化输出
11. Prompt 评估与迭代

### 应用开发

12. RAG 入门
13. Agent 与工具调用
14. 从零设计一个 LLM 应用

### 安全伦理

15. 幻觉、隐私与内容安全

The requested range is 12 to 15 lessons. This design uses 15 so each major topic gets at least one complete article.

## Data Model

Create local tutorial data in TypeScript. A lesson should include:

- `slug`
- `category`
- `order`
- `title`
- `description`
- `difficulty`
- `duration`
- `tags`
- `prerequisites`
- `objectives`
- `sections`
- `quiz`
- `relatedSlugs`

Article section block types:

- `paragraph`
- `list`
- `callout`
- `code`
- `prompt`
- `formula`
- `steps`

This keeps content structured and easy to render consistently without introducing Markdown parsing in the first version.

## Page Designs

### Landing Page `/`

Keep the current high-impact product-style landing page, but adjust navigation and calls to action:

- Add `教程中心` as a primary nav item.
- `开始学习` should link to `/tutorials`.
- Course cards can link to relevant tutorial slugs instead of only anchoring within the landing page.
- Existing sections can remain as a strong overview and marketing/course introduction layer.

### Tutorial Portal `/tutorials`

The tutorial portal should feel like a formal index page:

- Page title: `LLM 教程中心`
- Short explanation of how to learn.
- Category cards for the five tutorial categories.
- A full lesson list grouped by category.
- Each lesson row/card shows title, description, difficulty, duration, tags, and entry link.
- A small `推荐学习顺序` panel.

Design style:

- Less dramatic than the hero page.
- Dense but readable.
- Similar to a technical tutorial site and online course index.

### Tutorial Article `/tutorials/:slug`

Use a three-column desktop layout:

- Left sidebar: all categories and lessons, grouped by category, with current lesson highlighted.
- Main content: article title, metadata, summary, objectives, content blocks, quiz/exercise.
- Right aside: page outline generated from section headings, lesson metadata, related lessons.

On mobile:

- Left sidebar collapses into a top chapter selector or horizontal scroll list.
- Right aside moves below article or hides nonessential parts.
- Main content remains readable with no horizontal overflow.

Article content conventions:

- Chinese-first explanations.
- English technical terms kept where useful, such as Token, Transformer, Attention, Prompt, RAG, Agent.
- Include beginner-friendly examples.
- Include code or Prompt examples in readable blocks.
- Include `小结` and `练习` where appropriate.

### Projects `/projects`

Move the current projects section into a page while preserving a short preview on the landing page.

The page should include:

- Project cards.
- Knowledge points.
- Recommended stack.
- Difficulty.
- Expected outcome.
- Suggested tutorial links for prerequisite learning.

### Resources `/resources`

Move the current resources section into a page while preserving a short preview on the landing page.

The page should include:

- Resource categories.
- Resource type badges.
- Recommendation level.
- Placeholder links.
- Optional filtering by category if simple to implement.

### About `/about`

Move the current about/footer explanation into a dedicated page:

- Why this site exists.
- Who it serves.
- Suitable teaching scenarios.
- Suggested classroom use.

## Component Architecture

Add or update components:

- `App.tsx`: route definitions.
- `layouts/SiteLayout.tsx`: shared navbar/footer wrapper.
- `layouts/TutorialLayout.tsx`: tutorial article layout.
- `components/Navbar.tsx`: route-aware top nav.
- `components/TutorialPortal.tsx`: `/tutorials` page.
- `components/TutorialArticle.tsx`: article renderer for `/tutorials/:slug`.
- `components/TutorialSidebar.tsx`: grouped chapter navigation.
- `components/PageToc.tsx`: current-page outline.
- `components/ArticleBlock.tsx`: structured content block renderer.
- `pages/HomePage.tsx`: landing page composition.
- `pages/ProjectsPage.tsx`
- `pages/ResourcesPage.tsx`
- `pages/AboutPage.tsx`
- `data/tutorials.ts`

Existing landing sections can remain under `components/landing/` or stay in `components/` if the code remains readable. The implementation should avoid one giant component file.

## Navigation Behavior

- Top nav links should use React Router links.
- Logo links to `/`.
- Tutorial cards and lesson rows link to `/tutorials/:slug`.
- Article pages include previous/next lesson links based on `order`.
- Unknown tutorial slugs show a friendly not-found state with a link back to `/tutorials`.
- Browser back/forward should work.

## Visual Direction

Overall tone: **formal technical tutorial site with a modern AI lab identity**.

Compared with the current landing page:

- Keep dark theme, cyan/emerald identity, and polished cards.
- Reduce decorative intensity on article pages.
- Increase reading contrast and line-height.
- Use a stable documentation layout with clear hierarchy.
- Avoid large marketing-style hero sections on tutorial pages.

Article reading surface:

- Main article card or panel should be calm and readable.
- Code and Prompt blocks should have high contrast.
- Callouts should distinguish concept, warning, example, and exercise.
- Typography should support long Chinese reading.

## Testing Requirements

Add tests for:

1. Tutorial portal renders category names and lesson links.
2. A tutorial lesson link navigates to an article page.
3. Article page renders the lesson title, objectives, at least one content block, and previous/next navigation.
4. Unknown tutorial slug shows a not-found tutorial state.
5. Existing Prompt Playground and FAQ behavior remain covered.

Use React Testing Library with a memory router or browser router test setup.

## Verification

Before completion:

- Run `npm test`.
- Run `npm run build`.
- Start Vite dev server.
- Verify `/`, `/tutorials`, at least two `/tutorials/:slug` pages, `/projects`, `/resources`, and `/about` return and render locally.
- Verify mobile layout does not visibly overflow.

## Out of Scope

- Full-text search.
- Real CMS or Markdown pipeline.
- User login.
- Saved learning progress.
- Real API calls.
- Comments or discussion forum.
- Multi-language routing.
- Server-side rendering.

These can be considered after the static tutorial site structure is stable.
