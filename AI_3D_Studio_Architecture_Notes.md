# AI 3D Studio Architecture Notes

## Vision

بناء منصة AI مستقلة للتحكم في Blender وإنتاج مشاهد ثلاثية الأبعاد، مع
إمكانية استبدال نموذج الذكاء الاصطناعي (Claude, GPT, Ollama...) دون
تغيير بقية النظام.

------------------------------------------------------------------------

# الفكرة الأساسية

بدلاً من بناء **Claude + Blender**، نبني:

-   AI Core (ملكنا)
-   AI Providers (Claude, GPT, Ollama...)
-   Tool System
-   Memory
-   RAG
-   Blender Plugin

Claude ليس هو النظام، بل مجرد Provider.

------------------------------------------------------------------------

# الهدف النهائي

منصة يمكن استخدامها داخلياً، ثم نشرها لاحقاً وبيعها كمنتج.

------------------------------------------------------------------------

# High-Level Architecture

``` text
User
 |
 v
Frontend (React + Three.js)
 |
 v
Node.js AI Core
 |
 +-- AI Provider
 |     +-- Claude Wrapper
 |     +-- Claude API
 |     +-- GPT
 |     +-- Ollama
 |
 +-- Prompt Manager
 +-- Planner
 +-- Context Manager
 +-- Memory Manager
 +-- Tool Registry
 +-- Workflow Engine
 |
 v
Blender Plugin
 |
 v
Blender (bpy)
 |
 v
Render / GLB / .blend
```

------------------------------------------------------------------------

# لماذا Node.js؟

-   خبرة JavaScript موجودة.
-   Backend وFrontend بنفس اللغة.
-   Python يبقى فقط داخل Blender.

------------------------------------------------------------------------

# Blender Integration

Node لا يتحكم مباشرة في Blender.

Node يرسل أوامر.

Blender ينفذ باستخدام bpy.

أمثلة:

-   create_object
-   apply_material
-   move_camera
-   render_scene
-   export_glb

يمكن تشغيل Blender:

``` bash
blender -b -P script.py
```

أو تشغيله كـ Worker يستقبل أوامر.

------------------------------------------------------------------------

# AI Core Modules

## 1. AI Provider

واجهة مجردة:

-   chat()
-   stream()
-   embed()

Implementations:

-   Claude Wrapper
-   Claude API
-   GPT
-   Gemini
-   Ollama

------------------------------------------------------------------------

## 2. Prompt Manager

يجمع:

-   System Prompt
-   User Prompt
-   Memory
-   Project Rules

ثم يرسلها للـ AI.

------------------------------------------------------------------------

## 3. Planner

لا ينفذ مباشرة.

يبني خطة.

مثال:

1.  Create room
2.  Add floor
3.  Add furniture
4.  Lighting
5.  Camera
6.  Render

------------------------------------------------------------------------

## 4. Tool Registry

Claude لا يعرف Blender.

يعرف فقط الأدوات.

أمثلة:

-   createObject()
-   deleteObject()
-   addMaterial()
-   renderScene()
-   exportGLB()

------------------------------------------------------------------------

## 5. Context Manager

يحفظ حالة المشروع الحالية:

-   Current Scene
-   Current Camera
-   Current Objects
-   Selected Object

------------------------------------------------------------------------

## 6. Memory Manager

### Session Memory

بيانات الجلسة الحالية.

### Project Memory

قرارات المشروع.

### Long-term Knowledge

أفضل الممارسات والدروس المستفادة.

------------------------------------------------------------------------

# RAG

RAG ليس هو النظام.

هو جزء منه.

يحفظ:

-   Design Rules
-   Materials
-   Asset Metadata
-   Previous Projects
-   Best Practices

لا نحفظ كل المحادثات.

نحفظ المعرفة المفيدة فقط.

------------------------------------------------------------------------

# لماذا RAG مهم؟

بعد فترة يصبح عندنا:

-   آلاف المشاريع
-   آلاف الـ Assets
-   آلاف القرارات

أي AI جديد يستطيع استخدام نفس المعرفة.

------------------------------------------------------------------------

# Plugin System

من البداية.

Plugins محتملة:

-   Blender
-   Maya
-   Unreal
-   Unity
-   Figma

------------------------------------------------------------------------

# Event Bus (لاحقاً)

Events مثل:

-   SceneCreated
-   ObjectAdded
-   RenderFinished
-   MemoryUpdated

لفصل الـ Modules عن بعضها.

------------------------------------------------------------------------

# MVP Roadmap

Sprint 1

-   AI Core
-   AI Provider Interface
-   Claude Wrapper
-   Prompt Manager

Sprint 2

-   Tool Registry
-   Mock Tools

Sprint 3

-   Blender الحقيقي
-   Create Cube

Sprint 4

-   Materials
-   Camera
-   Lighting

Sprint 5

-   RAG
-   Memory

Sprint 6

-   Critic Agent
-   Workflow Improvements

------------------------------------------------------------------------

# Tech Stack

Frontend

-   React
-   Three.js
-   React Three Fiber

Backend

-   Node.js
-   TypeScript
-   Express/Fastify

AI

-   Claude Wrapper (MVP)
-   Claude API (لاحقاً)
-   Ollama
-   GPT

Validation

-   Zod

RAG

-   Qdrant أو LanceDB

Storage

-   PostgreSQL
-   S3 Compatible Storage

------------------------------------------------------------------------

# المبادئ الأساسية

1.  لا نعتمد على AI واحد.
2.  AI Provider قابل للاستبدال.
3.  Blender Plugin وليس جزءاً من الـ Core.
4.  Memory ملك للنظام.
5.  RAG ملك للنظام.
6.  التصميم أولاً ثم البرمجة.
7.  TypeScript من البداية.
8.  بناء Platform وليس Script.

------------------------------------------------------------------------

# الرؤية النهائية

3D AI Core هو القلب.

Claude مجرد Plugin.

Blender مجرد Plugin.

RAG هو المعرفة.

Memory هي الخبرة.

الهدف النهائي: منصة AI 3D قابلة للنشر والبيع.
