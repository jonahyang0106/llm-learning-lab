# LLM Learning Lab Visual Learning Blocks Design Spec

Date: 2026-05-16

## Goal

Add visual and interactive learning blocks to every tutorial article in `LLM Learning Lab` so students can understand LLM concepts through diagrams, lightweight animation, and hands-on micro-interactions.

The chosen direction is **hybrid teaching components**:

- Every tutorial should include at least one visual block.
- Key concepts should use reusable interactive components.
- The implementation should stay pure frontend with local TypeScript data.
- No real API calls, external image services, backend, or API keys are required.

## Current Context

The app already has:

- React + TypeScript + Vite.
- React Router tutorial pages.
- 15 structured tutorial lessons in `src/data/tutorials.ts`.
- `TutorialBlock` union types rendered by `ArticleBlock.tsx`.
- Article pages rendered by `TutorialArticle.tsx`.

Current blocks include paragraph, list, callout, code, prompt, formula, and steps. This spec extends that block system with visual learning blocks.

## Visual Block Strategy

Implement 8 reusable visual block types:

1. `llm-flow`: Prompt → Token → Model → Response flow diagram.
2. `ai-comparison`: Traditional AI / Generative AI / LLM comparison.
3. `token-explorer`: interactive token splitting demo.
4. `transformer-stack`: Transformer architecture stack diagram.
5. `attention-heatmap`: interactive attention weight heatmap.
6. `training-pipeline`: pretraining → fine-tuning → alignment diagram.
7. `prompt-quality-meter`: interactive Prompt quality scoring demo.
8. `rag-retrieval-demo`: interactive query → retrieved chunks → cited answer demo.

Interactive in first version:

- `token-explorer`
- `attention-heatmap`
- `prompt-quality-meter`
- `rag-retrieval-demo`

Static or lightly animated in first version:

- `llm-flow`
- `ai-comparison`
- `transformer-stack`
- `training-pipeline`

## Data Model

Extend `TutorialBlock` with:

```ts
| {
    type: "visual";
    visual:
      | "llm-flow"
      | "ai-comparison"
      | "token-explorer"
      | "transformer-stack"
      | "attention-heatmap"
      | "training-pipeline"
      | "prompt-quality-meter"
      | "rag-retrieval-demo";
    title: string;
    caption: string;
  }
```

Each tutorial should include one visual block near the beginning of the article, usually in the `核心概念` or `课堂例子` section.

## Tutorial-to-Visual Mapping

Use this mapping for the 15 lessons:

- 什么是大语言模型: `llm-flow`
- 生成式 AI 与传统 AI: `ai-comparison`
- Token 与上下文窗口: `token-explorer`
- Transformer 入门: `transformer-stack`
- Attention 机制: `attention-heatmap`
- 预训练与微调: `training-pipeline`
- RLHF / RLAIF 基本概念: `training-pipeline`
- Prompt 四要素: `prompt-quality-meter`
- Few-shot Learning: `prompt-quality-meter`
- 结构化输出: `prompt-quality-meter`
- Prompt 评估与迭代: `prompt-quality-meter`
- RAG 入门: `rag-retrieval-demo`
- Agent 与工具调用: `llm-flow`
- 从零设计一个 LLM 应用: `rag-retrieval-demo`
- 幻觉、隐私与内容安全: `ai-comparison`

## Component Architecture

Add:

- `src/components/visuals/VisualBlock.tsx`
- `src/components/visuals/LLMFlowDiagram.tsx`
- `src/components/visuals/AIComparisonVisual.tsx`
- `src/components/visuals/TokenExplorer.tsx`
- `src/components/visuals/TransformerStackVisual.tsx`
- `src/components/visuals/AttentionHeatmap.tsx`
- `src/components/visuals/TrainingPipelineVisual.tsx`
- `src/components/visuals/PromptQualityMeter.tsx`
- `src/components/visuals/RagRetrievalDemo.tsx`

Update:

- `src/data/tutorials.ts`
- `src/components/ArticleBlock.tsx`
- `src/index.css`
- `src/test/App.test.tsx`

`ArticleBlock` should delegate visual blocks to `VisualBlock`.

## Visual Design

Visual blocks should feel like formal teaching diagrams inside a modern AI lab:

- Dark panels compatible with the current article page.
- Cyan and emerald as primary teaching highlights.
- Violet or amber only for contrast or warnings.
- No heavy 3D or excessive animation.
- Use CSS/SVG/React components rather than external images.
- Each visual block has a clear title, a short caption, and readable labels.
- Each interactive component has visible controls, hover/focus states, and sensible defaults.

## Component Requirements

### LLM Flow Diagram

Show:

`Prompt → Tokenization → Transformer → Probability Distribution → Response`

Use connected cards and token chips. Add subtle CSS motion, but keep it readable.

### AI Comparison Visual

Compare:

- Traditional AI
- Generative AI
- LLM

Show input, model behavior, output, and typical task examples.

### Token Explorer

Interactive:

- Offer 2-3 example sentences.
- Clicking an example updates token chips.
- Show approximate token count and explanation.

No need for real tokenizer accuracy. This is a teaching approximation.

### Transformer Stack Visual

Show layered architecture:

- Token Embedding
- Positional Encoding
- Multi-Head Attention
- Feed Forward Network
- Output Distribution

Use stacked cards and arrows.

### Attention Heatmap

Interactive:

- Show a short sentence such as `学生 阅读 论文 因为 他 要 汇报`.
- Clicking a token updates heatmap emphasis.
- Explain that brighter cells represent stronger attention.

This is illustrative, not a real model output.

### Training Pipeline Visual

Show:

- Pretraining
- Supervised Fine-tuning
- RLHF / RLAIF
- Safer assistant behavior

Use timeline cards with input/output notes.

### Prompt Quality Meter

Interactive:

- Provide three preset prompts: vague, better, high-quality.
- Show score and four checks: task, context, format, constraints.
- Use progress bar and checklist.

### RAG Retrieval Demo

Interactive:

- Provide 2-3 query buttons.
- Show matched document snippets.
- Show a generated answer with citation-style markers.
- Explain that RAG reduces hallucination by grounding answers in retrieved context.

## Accessibility

- Interactive controls must be real buttons.
- Visual meaning cannot rely only on color.
- Labels must be readable on mobile.
- Blocks should not overflow horizontally.
- SVG or visual diagrams should include accessible text nearby through title/caption.

## Tests

Add tests that verify:

1. A tutorial article renders at least one visual block.
2. Token Explorer switches examples and updates token chips/count.
3. Attention Heatmap responds to token clicks.
4. Prompt Quality Meter switches presets and updates the score.
5. RAG Retrieval Demo switches query and updates snippets/answer.
6. Existing tutorial navigation tests still pass.

## Verification

Before completion:

- Run `npm test`.
- Run `npm run build`.
- Start Vite dev server.
- Use the in-app browser to inspect at least:
  - `/tutorials/tokens-context-window`
  - `/tutorials/attention-mechanism`
  - `/tutorials/prompt-four-elements`
  - `/tutorials/rag-intro`
- Capture screenshots of at least one tutorial article containing a visual block.

## Out of Scope

- Real tokenizer libraries.
- Real model attention values.
- Real RAG API or vector database.
- External generated images.
- Canvas/WebGL heavy visualizations.
- Per-lesson bespoke animation systems.

These can be added later after the reusable visual block framework is stable.
