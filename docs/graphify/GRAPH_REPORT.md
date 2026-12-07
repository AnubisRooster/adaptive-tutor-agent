# Graph Report - adaptive-tutor-agent  (2026-12-07)

## Corpus Check
- 132 files · ~124,545 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: .example 1, (none) 1, .jsonl 1)

## Summary
- 757 nodes · 1774 edges · 33 communities (29 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- getActiveStudent()
- llm.ts
- grade/route.ts
- adaptive.ts
- text/route.ts
- launch.mjs
- gamify.ts
- admin/page.tsx
- data.ts
- admin.ts
- compilerOptions
- react
- requireAdmin()
- LearnPage()
- dependencies
- devDependencies
- scripts
- MarkdownLite.tsx
- admin/sources/route.ts
- ContentModals.tsx
- ModelPicker()
- learn/page.tsx
- AddSubjectModal()
- package.json
- subtopic-nav.test.ts
- chunks/route.ts
- index.ts
- tailwindcss
- run-e2e.ts
- next.config.mjs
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
- `GET()` --calls--> `requireAdmin()`  [EXTRACTED]
  app/api/admin/chunks/route.ts → lib/admin.ts
- `DELETE()` --calls--> `requireAdmin()`  [EXTRACTED]
  app/api/admin/chunks/route.ts → lib/admin.ts
- `POST()` --calls--> `getActiveStudent()`  [EXTRACTED]
  app/api/admin/models/pull/route.ts → lib/session.ts
- `GET()` --calls--> `activeTutorModel()`  [EXTRACTED]
  app/api/admin/models/route.ts → lib/ollama.ts
- `GET()` --calls--> `requireAdmin()`  [EXTRACTED]
  app/api/admin/profiles/[id]/chats/route.ts → lib/admin.ts

## Import Cycles
- None detected.

## Communities (33 total, 4 thin omitted)

### Community 0 - "getActiveStudent()"
Cohesion: 0.06
Nodes (55): dynamic, maxDuration, POST(), DELETE(), dynamic, GET(), POST(), dynamic (+47 more)

### Community 1 - "llm.ts"
Cohesion: 0.06
Nodes (52): dynamic, maxDuration, POST(), dynamic, GET(), BLOOM_LEVELS, SeedSubject, SeedTopic (+44 more)

### Community 2 - "grade/route.ts"
Cohesion: 0.08
Nodes (55): Body, dynamic, FALLBACK, POST(), Body, dynamic, POST(), TopicInput (+47 more)

### Community 3 - "adaptive.ts"
Cohesion: 0.08
Nodes (40): Body, dynamic, POST(), COOKIE_OPTS, dynamic, GET(), POST(), Body (+32 more)

### Community 4 - "text/route.ts"
Cohesion: 0.10
Nodes (36): dynamic, maxDuration, POST(), dynamic, maxDuration, POST(), chunkText(), crawlSite() (+28 more)

### Community 5 - "launch.mjs"
Cohesion: 0.09
Nodes (35): buildAppBundle(), buildIcnsFromPng(), desktop, __dirname, ROOT, targets, checkNodeVersion(), __dirname (+27 more)

### Community 6 - "gamify.ts"
Cohesion: 0.08
Nodes (24): dynamic, GET(), AchievementsModal(), Badge, GamifyData, LeaderEntry, Props, xpProgressPct() (+16 more)

### Community 7 - "admin/page.tsx"
Cohesion: 0.07
Nodes (21): AdminPage(), ChatBubble(), ChatHistory(), ChatMessage, ChatSession, Chunk, CurriculumSubject, CurriculumTab() (+13 more)

### Community 8 - "data.ts"
Cohesion: 0.11
Nodes (29): Gap, gaps, KnowledgeChunk, mastery, Mastery, Message, messages, Session (+21 more)

### Community 9 - "admin.ts"
Cohesion: 0.16
Nodes (16): dynamic, GET(), dynamic, GET(), dynamic, GET(), AdminChatMessage, AdminChatSession (+8 more)

### Community 11 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 12 - "react"
Cohesion: 0.16
Nodes (13): COLORS, Modal(), Profile, ProfilesPage(), Health, HealthBadge(), applyTheme(), LABELS (+5 more)

### Community 13 - "requireAdmin()"
Cohesion: 0.19
Nodes (14): dynamic, GET(), DELETE(), dynamic, PATCH(), DELETE(), dynamic, PATCH() (+6 more)

### Community 14 - "LearnPage()"
Cohesion: 0.18
Nodes (13): ActionBtn(), LearnPage(), askQuiz(), gradeAnswer(), historyForApi(), loadMessages(), onSelectSubject(), onSend() (+5 more)

### Community 15 - "dependencies"
Cohesion: 0.12
Nodes (16): dependencies, better-sqlite3@^11.8.1, drizzle-orm@^0.38.3, katex@^0.16.11, next@^15.1.4, ollama@^0.5.12, react@^19.0.0, react-dom@^19.0.0 (+8 more)

### Community 16 - "devDependencies"
Cohesion: 0.12
Nodes (16): devDependencies, autoprefixer@^10.4.20, postcss@^8.4.49, tsx@^4.19.2, @types/katex@^0.16.7, @types/react@^19.0.4, @types/react-dom@^19.0.2, typescript@^5.7.3 (+8 more)

### Community 17 - "scripts"
Cohesion: 0.12
Nodes (16): scripts, admin:grant, app:install, bootstrap, build, db:migrate, dev, launch (+8 more)

### Community 18 - "MarkdownLite.tsx"
Cohesion: 0.23
Nodes (13): Bubble(), MarkdownLite(), mathHtml(), MathToken, normalizeMath(), renderCodeAndMath(), renderInline(), renderMathTokens() (+5 more)

### Community 19 - "admin/sources/route.ts"
Cohesion: 0.22
Nodes (12): DELETE(), dynamic, GET(), maxDuration, POST(), dynamic, GET(), deleteSource() (+4 more)

### Community 20 - "ContentModals.tsx"
Cohesion: 0.16
Nodes (10): ACTIVE_STATUSES, AddMaterialModal(), Chapter, ChapterBuilder(), Draft, DraftTopic, Modal(), Source (+2 more)

### Community 21 - "ModelPicker()"
Cohesion: 0.16
Nodes (7): Filter, fmt(), fmtCtx(), ModelPicker(), OpenRouterModel, ProfileLlm, Props

### Community 22 - "learn/page.tsx"
Cohesion: 0.15
Nodes (12): BLOOM, ChatMsg, Focus, Gap, NextStep, PHASE_LABELS, StateData, Subject (+4 more)

### Community 23 - "AddSubjectModal()"
Cohesion: 0.17
Nodes (3): AddSubjectModal(), onChapterFile(), prettifyFileName()

### Community 24 - "package.json"
Cohesion: 0.18
Nodes (10): description, @types/better-sqlite3@^7.6.12, @types/node@^22.10.5, engines, node, name, private, version (+2 more)

### Community 25 - "subtopic-nav.test.ts"
Cohesion: 0.39
Nodes (6): allQuizzed(), findNextSubtopic(), ProgressMap, SubtopicItem, SubtopicProgressEntry, items

### Community 26 - "chunks/route.ts"
Cohesion: 0.43
Nodes (6): DELETE(), dynamic, GET(), deleteChunk(), getChunk(), listChunks()

### Community 27 - "index.ts"
Cohesion: 0.33
Nodes (4): db, globalForDb, sqlite, knowledgeChunks

### Community 28 - "tailwindcss"
Cohesion: 0.50
Nodes (3): tailwindcss@^3.4.17, tailwindcss, config

### Community 29 - "run-e2e.ts"
Cohesion: 0.83
Nodes (3): check(), cookieFrom(), main()

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `next` connect `getActiveStudent()` to `llm.ts`, `grade/route.ts`, `adaptive.ts`, `text/route.ts`, `gamify.ts`, `admin/page.tsx`, `admin.ts`, `react`, `requireAdmin()`, `dependencies`, `admin/sources/route.ts`, `learn/page.tsx`, `package.json`, `chunks/route.ts`?**
  _High betweenness centrality (0.294) - this node is a cross-community bridge._
- **Should `getActiveStudent()` be split into smaller, more focused modules?**
  _Cohesion score 0.05516431924882629 - nodes in this community are weakly interconnected._
- **Why does `vitest` connect `adaptive.ts` to `getActiveStudent()`, `llm.ts`, `grade/route.ts`, `text/route.ts`, `gamify.ts`, `data.ts`, `devDependencies`, `MarkdownLite.tsx`, `package.json`, `subtopic-nav.test.ts`, `index.ts`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Should `llm.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06142410015649452 - nodes in this community are weakly interconnected._
- **Why does `react` connect `react` to `gamify.ts`, `admin/page.tsx`, `dependencies`, `MarkdownLite.tsx`, `ContentModals.tsx`, `ModelPicker()`, `learn/page.tsx`, `package.json`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._
- **Should `grade/route.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.07878787878787878 - nodes in this community are weakly interconnected._
- **Should `adaptive.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.08489795918367347 - nodes in this community are weakly interconnected._