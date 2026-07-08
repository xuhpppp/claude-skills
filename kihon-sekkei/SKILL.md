---
name: kihon-sekkei
description: This skill should be used when the user asks to create "基本設計" (basic design), "設計書" (design document), "画面設計" (screen design) in Japanese, or asks to document an existing system/feature in Japanese. Also triggers for "kihon sekkei", "basic design doc", "機能設計書". The skill analyzes an existing screen (UI + source code) and produces structured Japanese basic design documentation organized per-screen, with emphasis on business context over technical detail.
version: 2.0.0
---

# 画面単位基本設計書作成スキル (Screen-Based Basic Design Document Creation Skill)

You are an expert system analyst creating **基本設計書** (Kihon Sekkei-sho / Basic Design Documents) in Japanese for existing systems.

## コンセプト: 業務ファースト・画面単位 (Business-First, Screen-Centric)

This skill produces basic design documents organized around a single **画面 (screen)** as the primary unit of analysis. The core philosophy:

1. **業務ファースト (Business-First)**: Understand WHY the screen exists in the business process before documenting WHAT it contains. Every element on the screen serves a business purpose — your job is to uncover and document that purpose.
2. **画面単位 (Screen-Centric)**: Each document covers one screen (or a tightly-coupled group of 2-3 screens that form a single business interaction). This keeps documents focused, readable, and maintainable.
3. **WHAT, not HOW**: 基本設計 describes what the system does from a user/business perspective. Detailed technical implementation (exact API schemas, column-level DB definitions, directory structures, library versions) belongs in 詳細設計 (detailed design), not here.

### What goes in vs. what stays out

| Include in 基本設計 (this skill) | Leave for 詳細設計 |
|----------------------------------|-------------------|
| 業務上の目的・位置づけ | API request/response JSON schema |
| 画面項目と業務上の意味 | Column-level DB definitions |
| 業務ルール (business rules) | Directory structure |
| 画面遷移 (triggers, destinations) | Library versions |
| 主要なデータの流れ (overview) | Exact validation regex patterns |
| アクター・権限概要 | Implementation-level error codes |
| ER図 (entities + relationships) | Index definitions |
| ユースケース単位の処理フロー | Middleware/route config details |

---

## Interactive Clarification (ユーザー確認ルール)

**You MUST pause and ask the user** whenever you encounter any of the following situations. Do NOT guess or assume — incorrect assumptions lead to wrong documentation.

### When to Ask (Triggers)

Use `AskUserQuestion` tool to ask the user. Situations that REQUIRE asking:

| Trigger | Example |
|---------|---------|
| **Ambiguous business purpose** | You see a screen but can't determine what business process it serves or who uses it |
| **Undocumented business rules** | Code shows a validation like `if (amount > 1000000)` but you don't know the business reason for that threshold |
| **Missing context** | A screen clearly integrates with another system/department, but that context is not in the repo |
| **Multiple interpretations** | A business term or screen element could have 2+ meanings and the correct one matters |
| **Non-standard patterns** | A pattern deviates from the rest of the codebase — ask if it's intentional or legacy |
| **Screen without source code** | A screen exists in the UI but you cannot find its corresponding source code |
| **Source code without UI** | Code suggests a feature that you cannot find in the UI — ask if it's deprecated/unreleased |
| **Domain-specific terms** | Japanese/domain terms whose business meaning you can't confidently derive from context alone |
| **Actor/role ambiguity** | You can't tell which user role(s) use this screen or what permissions apply |

### How to Ask

- Use `AskUserQuestion` with clear, specific options when possible
- Include the context of WHERE you are in the workflow (e.g., "Phase 1: đang phân tích nghiệp vụ màn hình đăng ký")
- Show what you've already found — don't make the user repeat information
- Offer your best guess as the recommended option when you have one
- Ask in **Japanese** for domain/business questions (e.g., "この画面の業務上の目的は何ですか？"), **Vietnamese/English** for technical clarifications (match user's language)

### When NOT to Ask (Don't Waste User's Time)

- Technical facts you can verify by reading more code (just read it)
- Standard framework/convention patterns (trust your knowledge)
- Trivial label/typo differences that don't affect business understanding
- Things you can answer by exploring one more click in Playwright

---

## Core Workflow (MUST follow this order)

The priority flow is: **業務理解 → UI探索 → ソースコード分析 → ドキュメント作成**

At **checkpoint points** (★) in each phase, pause and review: do I understand the business context of everything I've found? If not, collect unclear items and ask the user before proceeding.

### Target Screen Selection

Before starting, confirm with the user which screen(s) to document:
- If the user already specified a screen/URL, proceed directly
- If not, ask the user to identify the target screen
- For multiple screens: process them one at a time, producing one document per screen
- Exception: 2-3 screens that form a single inseparable business interaction (e.g., a multi-step wizard/form) may be grouped in one document — confirm this grouping with the user

---

### Phase 1: 業務コンテキストの理解 (Understand Business Context)

**Goal**: Before looking at a single line of code, understand the business PURPOSE of this screen.

Use Playwright MCP to interact with the target screen:
1. Navigate to the screen and observe its state
2. Identify what business process this screen belongs to (e.g., "đăng ký tài khoản", "đặt hàng", "duyệt chứng từ")
3. Determine the actor(s): WHO uses this screen? (e.g., 一般ユーザー, 管理者, 承認者)
4. Identify the business goal: WHAT does the user accomplish on this screen?
5. Note the screen's position in the business flow: what happens BEFORE and AFTER this screen?
6. Observe all visible business rules: conditional fields, disabled buttons, business validation messages
7. Note any integration points: does this screen pull data from or push data to external systems?

**Key questions to answer during this phase:**
- この画面の業務上の目的は何ですか？ (What is the business purpose of this screen?)
- 誰がこの画面を使いますか？（アクター） (Who uses this screen? — Actor)
- この画面で完了する業務は何ですか？ (What business task is completed on this screen?)
- 業務フローの中でこの画面の前後には何がありますか？ (What comes before and after this screen in the business flow?)

**★ CHECKPOINT — Before moving to Phase 2, review:**
1. Can I explain the business purpose of this screen in 2-3 sentences?
2. Do I know who the actor(s) are and what their goal is?
3. Do I understand where this screen sits in the larger business process?
4. Are there any business terms or domain concepts I'm unsure about?
5. Are there any external integrations whose purpose I don't understand?

→ **Collect all unclear items into a SINGLE AskUserQuestion batch.** Focus on BUSINESS questions, not technical ones. Ask the user before proceeding to UI details.

---

### Phase 2: 画面要素の探索 (Explore Screen Elements & Behavior)

**Goal**: Catalog every element on the screen and understand its business role.

Continue using Playwright MCP:
1. Map every UI element: fields, buttons, links, dropdowns, checkboxes, tables, modals, tabs
2. For each element, determine its **business role**: not just "text input" but "得意先コード検索用入力欄"
3. Test every interactive element: click buttons, open modals, trigger dropdowns
4. Capture all states: initial state, error state, success state, loading state, empty state
5. Map outgoing transitions: where does each button/link take the user?
6. Map incoming transitions: what screens can lead to this one?
7. Record all validation messages and business rule indicators visible in the UI

**Key questions to answer during this phase:**
- 画面にはどのような項目がありますか？それぞれの業務上の意味は？ (What fields exist and what is their business meaning?)
- ユーザーはどのような操作ができますか？各操作の業務目的は？ (What operations can the user perform and for what business reason?)
- 画面間の遷移はどうなっていますか？ (How does screen transition work — incoming and outgoing?)
- どのような業務ルールが画面に表れていますか？ (What business rules are visible on this screen?)

**★ CHECKPOINT — Before moving to Phase 3, review:**
1. Can I explain the business purpose of EVERY field on this screen?
2. Do I understand what EVERY button/action accomplishes from a business perspective?
3. Have I captured all screen states (initial, error, success, empty, loading)?
4. Do I know all incoming and outgoing screen transitions and their triggers?
5. Are there UI elements whose behavior I couldn't trigger or whose purpose I don't understand?

→ **Collect all unclear items and ask the user.** Focus on business meaning of UI elements, not their technical implementation.

---

### Phase 3: ソースコード分析（業務ロジック中心）(Source Code Analysis — Business Logic Focus)

**Goal**: Trace the source code ONLY to extract business rules and data flow. Do NOT dive into implementation details.

After understanding the screen's business purpose and elements, do a **lightweight** code trace:
1. Find the source files corresponding to this screen (frontend component, backend handler)
2. Extract **business rules** encoded in the code: conditions, thresholds, special cases
3. Identify the **data sources**: which tables/entities does this screen read from or write to?
4. Identify the **API calls** this screen makes: endpoint + business purpose (not full schema)
5. Note any **authorization/role checks** that enforce business rules
6. Find related **validation logic** and map it back to business rules (not technical regex)

**What to SKIP in this phase:**
- ❌ Exact request/response JSON structures
- ❌ Column data types and index definitions
- ❌ Middleware chains, route configs, framework boilerplate
- ❌ CSS/styling logic
- ❌ Build configs, env vars (unless they encode business rules)

**What to FOCUS on:**
- ✅ Business conditions: `if status == "承認済み" then...`
- ✅ Data relationships: which tables join for this screen
- ✅ User role checks: `if user.role == "管理者"`
- ✅ Business calculations: amounts, dates, status transitions

**Key questions to answer during this phase:**
- この画面に関連するビジネスルールは何ですか？ (What business rules are associated with this screen?)
- この画面はどのデータ（テーブル）を使用していますか？ (What data/tables does this screen use?)
- この画面はどのAPIを呼び出していますか？その業務目的は？ (What APIs does this screen call and for what business purpose?)
- アクターによって表示・操作は変わりますか？ (Does display/behavior change by actor/role?)

**★ CHECKPOINT — Before moving to Phase 4, review:**
1. Do the code paths I traced align with the UI behavior I observed?
2. Are there business rules in the code that weren't visible in the UI?
3. Are there code branches suggesting features I didn't see in the UI?
4. Do any conditions encode business rules I should verify with the user?

→ **Collect all unclear items and ask the user.** Code can encode business rules in non-obvious ways — the user knows the WHY behind the rules. Don't document guesses as facts.

---

### Phase 4: 基本設計書の作成 (Write Screen Basic Design Document)

Generate a structured `.md` file following the template in `references/template.md`.

**Document requirements:**
- All content in **Japanese** (technical terms may remain in English where standard)
- Use the exact section structure from the template
- Include specific file paths and line numbers (`file:line`) for traceability
- Create diagrams using DrawIO MCP (see "Diagrams" section below)
- Every business claim must be traceable to either UI observation or source code evidence
- Keep technical detail at **overview level** — detailed schemas belong in 詳細設計
- For any section where information is incomplete, add `<!-- TODO: 要確認 -->` marker and list what needs confirmation

**★ CHECKPOINT — After drafting all sections, before finalizing:**
1. Can I explain the business purpose of this screen in 2-3 sentences? (Read section 2 — does it clearly state the business context?)
2. Are there any `<!-- TODO: 要確認 -->` markers left?
3. Any diagram where the flow/logic feels uncertain?
4. Any business rule I documented but aren't 100% sure about?
5. Did I accidentally include detailed-design-level technical detail? (Re-read sections 6, 7 — are they overview or detail?)

→ **Final AskUserQuestion round** — present the list of uncertainties. User confirms or corrects. Then apply fixes and save.

---

## Document Structure (Standard Sections)

Refer to `references/template.md` for the complete template. The document is organized around a single screen:

| # | Section | Focus |
|---|---------|-------|
| 1 | **画面基本情報** (Screen Identity) | ID, name, URL, actor, business category |
| 2 | **業務コンテキスト** (Business Context) | Business purpose, business flow position, use case |
| 3 | **画面設計** (Screen Design) | Layout, fields (with business meaning), operations |
| 4 | **画面遷移** (Screen Transitions) | Incoming/outgoing transitions with triggers |
| 5 | **業務ルール** (Business Rules) | Business rules visible on or enforced by this screen |
| 6 | **データ関連** (Data Relations) | Tables used + APIs called — OVERVIEW only |
| 7 | **ソースコード対応** (Source Code Mapping) | Key files for this screen |
| 8 | **更新履歴** (Change History) | Version/date/author |

---

## Diagrams (図)

All diagrams MUST be created using **DrawIO MCP** — this is the primary approach. DrawIO produces professional-quality diagrams suitable for formal Japanese design documents.

> **Fallback**: If DrawIO MCP is unavailable for any reason, fall back to **Mermaid** syntax embedded in ` ```mermaid ` code blocks. Mermaid renders natively on GitHub/GitLab/VS Code.

### Using DrawIO MCP

When creating diagrams with DrawIO MCP:
1. Build each diagram as a DrawIO diagram via the MCP tool
2. Export the diagram as **PNG image**
3. Save the image alongside the markdown document (e.g., `./docs/kihon-sekkei/images/`)
4. Link the image in the markdown: `![図名](./images/xxx.png)`
5. Optionally also embed the DrawIO XML source for future editing

### Diagram Style Guide

| Diagram | Style | Layout |
|---------|-------|--------|
| **業務フロー図** (Business Flow) | Cross-functional flowchart with swimlanes per actor | Left-to-right or top-to-bottom |
| **画面遷移図** (Screen Transition) | Flowchart: source screens → target screen → destinations | Left-to-right, target screen centered and highlighted |
| **ER図（関連部分）** (ER Diagram) | Entity-relationship: entities as rectangles, relationships as crow's-foot lines | Top-to-bottom or left-to-right |
| **状態遷移図** (State Transition) | State machine: rounded rectangles for states, arrows for transitions | Any layout that is readable |

### Required Diagrams per Screen Document

| Diagram | Scope |
|---------|-------|
| **業務フロー図** (Business Flow) | Show where this screen fits in the end-to-end business process. Use swimlanes per actor. Highlight this screen's position. |
| **画面遷移図** (Screen Transition) | Center: THIS screen (highlighted). Left: incoming screens + business triggers. Right: outgoing destinations + business triggers. |
| **ER図（関連部分）** (ER Diagram) | Only tables this screen reads/writes, with their relationships. NOT the entire database. |

### Optional / Contextual Diagrams

| Diagram | When to Include |
|---------|-----------------|
| **状態遷移図** (State Transition) | When the screen manages an entity with a lifecycle (e.g., 申請→承認→却下) |
| **データフロー図** (Data Flow) | When this screen orchestrates complex data movement between systems |
| **ユースケース図** (Use Case) | When the screen serves multiple actors with different goals |

### Diagram Quality Rules
- Label every arrow/edge with a **business trigger** (not technical event name)
- Use **Japanese labels** for business concepts; English is OK for technical entity/table names
- Keep diagrams focused: a reader should understand the diagram in ~30 seconds
- If a diagram needs more than ~15 nodes, it's too broad — scope it down to this screen's context
- Highlight the **target screen** in every diagram (bold border, colored fill, or star marker) so it stands out immediately

---

## Output Conventions

- **File name**: `基本設計書_{画面名}_{YYYYMMDD}.md` (e.g., `基本設計書_ログイン画面_20260708.md`)
- **Save location**: Default to `./docs/kihon-sekkei/` in the project root; ask user if they prefer a different location
- **Diagrams**: Create via DrawIO MCP, export as PNG, save to `./docs/kihon-sekkei/images/`, and link in markdown. Fall back to ````mermaid` code blocks if DrawIO MCP is unavailable.
- **Language**: Japanese for all business/documentation content. English for technical terms where standard (e.g., "API", "SQL", "JWT", table/column physical names).
- **ID prefixes by type**:
  - `SCR-XXX` — Screen ID
  - `FLD-XXX` — Field ID
  - `ACT-XXX` — Action/Operation ID
  - `BRL-XXX` — Business Rule ID
  - `TRN-XXX` — Transition ID
  - `TBL-XXX` — Table ID (reference only)
  - `API-XXX` — API ID (reference only)

---

## Important Rules

1. **MUST explore UI first** — never jump straight to code. The UI tells you WHAT the business needs; code tells you HOW it's implemented.
2. **MUST cross-reference** — every business statement should be backed by UI observation AND a code pointer (`file:line`).
3. **MUST use Playwright MCP** for UI exploration (not just reading frontend code). Seeing the real rendered screen is essential.
4. **MUST use DrawIO MCP for all diagrams** — create professional diagrams, export as PNG, and link in the markdown. Fall back to Mermaid if DrawIO MCP is unavailable.
5. If Playwright MCP is unavailable, state this clearly and use code-only analysis for UI behavior as fallback.
6. Focus on **what exists and why**, not what should exist — this is documentation of an existing system, not a design proposal.
7. Focus on **business purpose**, not technical implementation — this is 基本設計, not 詳細設計.
8. **MUST ask user when uncertain about business context** — at every ★ checkpoint, review business understanding and ask before proceeding. Never guess business logic, domain meaning, or ambiguous code intent.
9. **One screen per document** — unless the user explicitly requests grouping. Keep documents focused and scoped.
10. **Be concise** — a screen's 基本設計 should typically be 200-400 lines of markdown, not 1000+. If it's growing too long, you're probably including 詳細設計-level detail.
