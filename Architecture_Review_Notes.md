# Architecture Review Notes (Feedback)

## Overall Assessment
الخطة الحالية ممتازة كأساس للـ MVP، والقرارات المتعلقة بـ Claude وMCP وBlender Persistent Service صحيحة.

## نقاط القوة

### 1. Blender Persistent Service
- إبقاء Blender يعمل طوال الوقت.
- الحفاظ على الـ Scene في الذاكرة.
- سرعة أعلى.
- مناسب للتعديلات المتتابعة.

### 2. Planner → Executor → Critic
تقسيم ممتاز:
- Planner
- Executor
- Critic
- Retry عند الحاجة

### 3. Provider Agnostic
عدم ربط النظام بـ Claude فقط.

الهدف النهائي:

```text
AI Provider
 ├── Claude
 ├── GPT
 ├── Gemini
 └── Ollama
```

### 4. RAG داخل Node
قرار مناسب للـ MVP.

---

# التحسينات المقترحة

## Plugin Architecture

بدلاً من:

```text
Core
 |
Blender
```

الأفضل:

```text
Core
 |
Plugin Manager
 |
Blender Plugin
```

لكن لا نبني Plugin System ضخم الآن.

يكفي Interface بسيط:

```ts
interface Plugin {
  execute()
}
```

وفي البداية يوجد Plugin واحد فقط:

- BlenderPlugin

ثم مستقبلاً:

- MayaPlugin
- UnrealPlugin
- UnityPlugin

---

## لا نبالغ في الـ Architecture

لا نضيف الآن:
- Event Bus
- Marketplace
- Multi-Agent
- Plugin Marketplace

كلها تؤجل.

---

## Memory

يفضل تقسيمها إلى:

- Session Memory
- Project Memory
- Long-term Knowledge
- Asset Memory

RAG جزء من الذاكرة وليس كل الذاكرة.

---

## Workflow

حالياً:

Planner → Executor

لاحقاً:

Workflow Engine → Planner → Executor

---

# Claude Strategy

في البداية:

- استخدام Claude Wrapper لتقليل التكلفة.

لكن النظام يعتمد على:

```text
AI Provider Interface
```

وليس Claude مباشرة.

لاحقاً يمكن استبداله بـ:

- Claude API
- GPT
- Ollama

بدون تعديل الـ Core.

---

# Architecture المقترحة للـ MVP

```text
Core

├── AI Provider
│      └── Claude Wrapper
│
├── Plugin Manager
│      └── Blender Plugin
│
├── Prompt Manager
│
├── Tool Registry
│
└── Memory (Basic)
```

---

# الخلاصة

- الاحتفاظ بالـ Architecture الحالية.
- إضافة Plugin Interface بسيط فقط.
- عدم بناء Plugin System كامل الآن.
- عدم إضافة Event Bus في الـ MVP.
- التركيز على الوصول لنسخة تعمل بسرعة.
- الحفاظ على قابلية التوسع مستقبلاً.
