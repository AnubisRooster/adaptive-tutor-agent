# Graph Report - adaptive-tutor-agent  (2026-11-30)

## Corpus Check
- 132 files · ~123,766 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: .example 1, (none) 1, .jsonl 1)

## Summary
- 757 nodes · 1773 edges · 33 communities (28 shown, 5 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- data.ts
- launch.mjs
- getActiveStudent()
- text/route.ts
- gamify.ts
- admin/page.tsx
- llm.ts
- package.json
- admin.ts
- prompts.ts
- compilerOptions
- react
- LearnPage()
- scripts
- requireAdmin()
- MarkdownLite.tsx
- ContentModals.tsx
- ModelPicker()
- learn/page.tsx
- AddSubjectModal()
- dependencies
- getAllTopics()
- schemas.ts
- subtopic-nav.test.ts
- chunks/route.ts
- topics/[id]/route.ts
- tailwindcss
- run-e2e.ts
- next.config.mjs
- engines
- postcss.config.mjs

## God Nodes (most connected - your core abstractions)
1. `getActiveStudent()` - 46 edges
2. `next` - 35 edges
3. `getTopic()` - 26 edges
4. `LearnPage()` - 24 edges
5. `requireAdmin()` - 23 edges
6. `getSubject()` - 20 edges
7. `AddSubjectModal()` - 17 edges
8. `resolveLlmConfig()` - 17 edges
9. `vitest` - 17 edges
10. `scripts` - 16 edges

## Surprising Connections (you probably didn't know these)
- `POST()` --calls--> `createStudent()`  [EXTRACTED]
  app/api/profiles/route.ts → lib/data.ts
- `GET()` --calls--> `requireAdmin()`  [EXTRACTED]
  app/api/admin/chunks/route.ts → lib/admin.ts
- `DELETE()` --calls--> `requireAdmin()`  [EXTRACTED]
  app/api/admin/chunks/route.ts → lib/admin.ts
- `POST()` --calls--> `getActiveStudent()`  [EXTRACTED]
  app/api/admin/models/pull/route.ts → lib/session.ts
- `GET()` --calls--> `activeTutorModel()`  [EXTRACTED]
  app/api/admin/models/route.ts → lib/ollama.ts

## Import Cycles
- None detected.

## Communities (33 total, 5 thin omitted)

### Community 0 - "data.ts"
Cohesion: 0.06
Nodes (88): Body, dynamic, POST(), Body, dynamic, FALLBACK, POST(), POST() (+80 more)

### Community 1 - "launch.mjs"
Cohesion: 0.05
Nodes (54): BLOOM_LEVELS, SeedSubject, SeedTopic, SUBJECTS, TOPICS, applySchema(), ensureColumn(), SCHEMA_SQL (+46 more)

### Community 2 - "getActiveStudent()"
Cohesion: 0.05
Nodes (57): dynamic, maxDuration, POST(), DELETE(), dynamic, GET(), POST(), dynamic (+49 more)

### Community 3 - "text/route.ts"
Cohesion: 0.07
Nodes (51): DELETE(), dynamic, GET(), maxDuration, POST(), dynamic, maxDuration, POST() (+43 more)

### Community 4 - "gamify.ts"
Cohesion: 0.08
Nodes (24): dynamic, GET(), AchievementsModal(), Badge, GamifyData, LeaderEntry, Props, xpProgressPct() (+16 more)

### Community 5 - "admin/page.tsx"
Cohesion: 0.07
Nodes (21): AdminPage(), ChatBubble(), ChatHistory(), ChatMessage, ChatSession, Chunk, CurriculumSubject, CurriculumTab() (+13 more)

### Community 6 - "llm.ts"
Cohesion: 0.13
Nodes (29): dynamic, maxDuration, POST(), dynamic, GET(), embedModel(), numCtx(), numPredict() (+21 more)

### Community 7 - "package.json"
Cohesion: 0.11
Nodes (24): description, devDependencies, autoprefixer@^10.4.20, postcss@^8.4.49, tsx@^4.19.2, @types/better-sqlite3@^7.6.12, @types/katex@^0.16.7, @types/node@^22.10.5 (+16 more)

### Community 8 - "admin.ts"
Cohesion: 0.13
Nodes (19): db, gaps, knowledgeChunks, Message, messages, Session, sessions, Source (+11 more)

### Community 9 - "prompts.ts"
Cohesion: 0.14
Nodes (18): bloomName(), Gap, mastery, Mastery, Student, Subject, Topic, buildGradeMessages() (+10 more)

### Community 11 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 12 - "react"
Cohesion: 0.16
Nodes (13): COLORS, Modal(), Profile, ProfilesPage(), Health, HealthBadge(), applyTheme(), LABELS (+5 more)

### Community 13 - "LearnPage()"
Cohesion: 0.18
Nodes (13): ActionBtn(), LearnPage(), askQuiz(), gradeAnswer(), historyForApi(), loadMessages(), onSelectSubject(), onSend() (+5 more)

### Community 14 - "scripts"
Cohesion: 0.12
Nodes (16): scripts, admin:grant, app:install, bootstrap, build, db:migrate, dev, launch (+8 more)

### Community 15 - "requireAdmin()"
Cohesion: 0.21
Nodes (12): dynamic, GET(), dynamic, GET(), DELETE(), dynamic, PATCH(), adminCurriculum() (+4 more)

### Community 16 - "MarkdownLite.tsx"
Cohesion: 0.23
Nodes (13): Bubble(), MarkdownLite(), mathHtml(), MathToken, normalizeMath(), renderCodeAndMath(), renderInline(), renderMathTokens() (+5 more)

### Community 17 - "ContentModals.tsx"
Cohesion: 0.16
Nodes (10): ACTIVE_STATUSES, AddMaterialModal(), Chapter, ChapterBuilder(), Draft, DraftTopic, Modal(), Source (+2 more)

### Community 18 - "ModelPicker()"
Cohesion: 0.16
Nodes (7): Filter, fmt(), fmtCtx(), ModelPicker(), OpenRouterModel, ProfileLlm, Props

### Community 19 - "learn/page.tsx"
Cohesion: 0.15
Nodes (12): BLOOM, ChatMsg, Focus, Gap, NextStep, PHASE_LABELS, StateData, Subject (+4 more)

### Community 20 - "AddSubjectModal()"
Cohesion: 0.17
Nodes (3): AddSubjectModal(), onChapterFile(), prettifyFileName()

### Community 21 - "dependencies"
Cohesion: 0.15
Nodes (13): dependencies, better-sqlite3@^11.8.1, katex@^0.16.11, next@^15.1.4, ollama@^0.5.12, react@^19.0.0, react-dom@^19.0.0, unpdf@^1.6.2 (+5 more)

### Community 22 - "getAllTopics()"
Cohesion: 0.23
Nodes (9): dynamic, GET(), dynamic, GET(), AdminProfileChats, adminProfileChats(), AdminProfileDetail, adminProfileDetail() (+1 more)

### Community 23 - "schemas.ts"
Cohesion: 0.25
Nodes (9): CurriculumDraft, CurriculumDraftSchema, GradeSchema, QuizQuestion, QuizQuestionSchema, SubtopicsDraft, SubtopicsSchema, zod@^3.24.1 (+1 more)

### Community 24 - "subtopic-nav.test.ts"
Cohesion: 0.39
Nodes (6): allQuizzed(), findNextSubtopic(), ProgressMap, SubtopicItem, SubtopicProgressEntry, items

### Community 25 - "chunks/route.ts"
Cohesion: 0.43
Nodes (6): DELETE(), dynamic, GET(), deleteChunk(), getChunk(), listChunks()

### Community 26 - "topics/[id]/route.ts"
Cohesion: 0.47
Nodes (5): DELETE(), dynamic, PATCH(), deleteTopic(), updateTopic()

### Community 27 - "tailwindcss"
Cohesion: 0.50
Nodes (3): tailwindcss@^3.4.17, tailwindcss, config

### Community 28 - "run-e2e.ts"
Cohesion: 0.83
Nodes (3): check(), cookieFrom(), main()

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `next` connect `getActiveStudent()` to `data.ts`, `text/route.ts`, `gamify.ts`, `admin/page.tsx`, `llm.ts`, `package.json`, `react`, `requireAdmin()`, `learn/page.tsx`, `dependencies`, `getAllTopics()`, `chunks/route.ts`, `topics/[id]/route.ts`?**
  _High betweenness centrality (0.294) - this node is a cross-community bridge._
- **Should `data.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05819079527420208 - nodes in this community are weakly interconnected._
- **Why does `vitest` connect `prompts.ts` to `data.ts`, `launch.mjs`, `getActiveStudent()`, `text/route.ts`, `gamify.ts`, `llm.ts`, `package.json`, `admin.ts`, `MarkdownLite.tsx`, `schemas.ts`, `subtopic-nav.test.ts`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Should `launch.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.05263157894736842 - nodes in this community are weakly interconnected._
- **Why does `react` connect `react` to `gamify.ts`, `admin/page.tsx`, `package.json`, `MarkdownLite.tsx`, `ContentModals.tsx`, `ModelPicker()`, `learn/page.tsx`, `dependencies`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._
- **Should `getActiveStudent()` be split into smaller, more focused modules?**
  _Cohesion score 0.05225225225225225 - nodes in this community are weakly interconnected._
- **Should `text/route.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06603346901854365 - nodes in this community are weakly interconnected._