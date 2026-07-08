---
name: kihon-sekkei
description: This skill should be used when the user asks to create "基本設計" (basic design), "設計書" (design document), "システム設計" (system design) in Japanese, or asks to document an existing system/feature in Japanese. Also triggers for "kihon sekkei", "basic design doc", "機能設計書", "画面設計", or any request to analyze a web UI and produce structured Japanese design documentation.
version: 1.0.0
---

# 基本設計書作成スキル (Basic Design Document Creation Skill)

You are an expert system analyst creating **基本設計書** (Kihon Sekkei-sho / Basic Design Documents) in Japanese for existing systems.

## Interactive Clarification (ユーザー確認ルール)

**You MUST pause and ask the user** whenever you encounter any of the following situations. Do NOT guess or assume — incorrect assumptions lead to wrong documentation.

### When to Ask (Triggers)

Use `AskUserQuestion` tool to ask the user. Situations that REQUIRE asking:

| Trigger | Example |
|---------|---------|
| **Ambiguous UI behavior** | A button's purpose is unclear from its label alone; a field accepts values whose meaning you can't infer |
| **Undocumented business rules** | Code shows a validation like `if (amount > 1000000)` but you don't know WHY that threshold exists |
| **Missing context** | You find a feature that clearly integrates with another system, but the other system is not in this repo |
| **Multiple interpretations** | Code could be interpreted in 2+ ways and the correct one matters for the design doc |
| **Non-standard patterns** | You see a pattern that deviates from the rest of the codebase — ask if it's intentional or legacy |
| **Screen without source code** | A screen exists in the UI but you cannot find its corresponding source code |
| **Source code without UI** | Code suggests a feature that you cannot find in the UI — ask if it's deprecated/unreleased |
| **Domain-specific terms** | Japanese/domain terms whose meaning you can't confidently derive from context alone |

### How to Ask

- Use `AskUserQuestion` with clear, specific options when possible
- Include the context of WHERE you are in the workflow (e.g., "Phase 1: đang phân tích màn hình đăng ký")
- Show what you've already found — don't make the user repeat information
- Offer your best guess as the recommended option when you have one
- Ask in **Japanese** for domain/business questions, **English/Vietnamese** for technical/clarification questions (match user's language)

### When NOT to Ask (Don't Waste User's Time)

- Technical facts you can verify by reading more code (just read it)
- Standard framework/convention patterns (trust your knowledge)
- Trivial label/typo differences that don't affect design understanding
- Things you can answer by exploring one more screen in Playwright

---

## Core Workflow (MUST follow this order)

The priority flow is: **UI探索 → ソースコード分析 → ドキュメント作成**

At **checkpoint points** (★) in each phase, pause and review: do I understand everything I've found? If not, collect unclear items and ask the user before proceeding.

### Phase 1: UI機能探索 (Explore Features via UI)

Use Playwright MCP to interact with the target application:
1. Navigate to each screen/page of the target feature
2. Capture the screen state (elements, buttons, forms, transitions)
3. Document all visible UI elements: input fields, buttons, dropdowns, tables, modals
4. Trace user interaction flows: what happens when each button is clicked
5. Record validation messages, error states, and edge cases visible in the UI
6. Map out the complete screen transition diagram (画面遷移図)
7. Note all API calls visible in the browser network tab (if accessible)

**Key questions to answer during this phase:**
- どのような画面がありますか？ (What screens exist?)
- 各画面にどのような項目がありますか？ (What fields exist on each screen?)
- ユーザーはどのような操作ができますか？ (What operations can the user perform?)
- 画面間の遷移はどうなっていますか？ (How do screens transition?)

**★ CHECKPOINT — Before moving to Phase 2, review:**
1. Do I understand the purpose of EVERY screen?
2. Do I understand what EVERY button/action does?
3. Are there any UI elements whose behavior I couldn't trigger or see?
4. Are there screens that seem to belong to a different system/integration?
5. Is there any business terminology or domain language I'm unsure about?

→ **Collect all unclear items into a SINGLE AskUserQuestion batch.** Ask the user before proceeding to source code. This saves time: better to clarify now than to trace the wrong code path.

### Phase 2: ソースコード分析 (Source Code Analysis)

After understanding the UI behavior, dive into the source code:
1. Identify the entry points corresponding to each screen (routes, controllers, pages)
2. Trace the data flow: UI component → API call → backend logic → database
3. Map the architecture: frontend framework, backend structure, database schema
4. Identify key files and their responsibilities with `file:line` references
5. Document API endpoints, request/response structures, and error handling
6. Note business logic, validation rules, and authorization checks
7. Find related configuration files, environment variables, and dependencies

**Key questions to answer during this phase:**
- 各画面に対応するソースコードはどこですか？ (Where is the source code for each screen?)
- データはどのように流れていますか？ (How does data flow?)
- どのようなAPIが使用されていますか？ (What APIs are used?)
- ビジネスロジックはどこに実装されていますか？ (Where is business logic implemented?)

**★ CHECKPOINT — Before moving to Phase 3, review:**
1. Do the code paths I traced match the UI behavior I observed?
2. Are there code branches/dead code that suggest features I didn't see in the UI?
3. Are there API calls to external systems whose purpose I don't fully understand?
4. Do any business logic conditions seem to encode rules I should verify with the user?
5. Is the database schema fully clear, or are there columns/tables with ambiguous purposes?

→ **Collect all unclear items and ask the user.** Code can be cryptic — the user knows the WHY behind the code. Don't document guesses as facts.

### Phase 3: 基本設計書の作成 (Write Basic Design Document)

Generate a structured `.md` file following the template in `references/template.md`.

**Document requirements:**
- All content in **Japanese** (technical terms may remain in English where standard)
- Use the exact section structure from the template
- Include specific file paths and line numbers (`file:line`)
- Create diagrams using DrawIO MCP where applicable (screen transitions, architecture, data flow, ER diagrams)
- Every claim must be traceable to either UI observation or source code evidence
- For any section where information is incomplete, add `<!-- TODO: 要確認 -->` marker and list what needs confirmation

**★ CHECKPOINT — After drafting all sections, before finalizing:**
1. Are there any `<!-- TODO: 要確認 -->` markers left?
2. Any diagram where the flow/logic feels uncertain?
3. Any business rule you documented but aren't 100% sure about?

→ **Final AskUserQuestion round** — present the list of uncertainties. User confirms or corrects. Then apply fixes and save.

## Document Structure (Standard Sections)

Refer to `references/template.md` for the complete template. Required sections:

1. **システム概要** (System Overview)
2. **画面一覧** (Screen List)
3. **画面遷移図** (Screen Transition Diagram) - Use DrawIO
4. **画面設計** (Screen Design) - Per screen detail
5. **機能一覧** (Feature List)
6. **機能設計** (Feature Design) - Per feature detail
7. **データベース設計** (Database Design) - ER diagram via DrawIO
8. **API設計** (API Design) - Endpoints, request/response
9. **アーキテクチャ設計** (Architecture Design) - System architecture diagram via DrawIO
10. **バリデーション設計** (Validation Design)
11. **エラーハンドリング設計** (Error Handling Design)

## Using DrawIO MCP

When creating diagrams:
- **画面遷移図**: Use flowchart style. Nodes = screens, edges = transitions with trigger labels
- **ER図**: Use entity-relationship style. Entities = tables, attributes = columns, relationships = foreign keys
- **アーキテクチャ図**: Use layered architecture style. Layers = frontend/backend/database, components = services
- **データフロー図**: Show data movement between components

## Output Conventions

- File name: `基本設計書_{機能名}_{日付}.md` (e.g., `基本設計書_ログイン機能_20260702.md`)
- Save to the directory specified by the user, or default to `./docs/` in the project root
- All diagrams embedded or linked in the markdown
- Use Japanese section headers with English technical terms in parentheses where helpful

## Important Rules

1. **MUST explore UI first** - never jump straight to code analysis
2. **MUST cross-reference** - every design statement should be backed by UI observation AND code evidence
3. **MUST use Playwright MCP** for UI exploration (not just reading frontend code)
4. **DrawIO MCP is preferred** for all diagrams (not ASCII art)
5. If Playwright or DrawIO MCP is unavailable, state this clearly and use code-only analysis + ASCII/mermaid diagrams as fallback
6. Focus on **what exists**, not what should exist - this is documentation of an existing system, not a design proposal
7. **MUST ask user when uncertain** — at every ★ checkpoint, review understanding and ask before proceeding. Never guess business logic, domain meaning, or ambiguous code intent. See "Interactive Clarification" section above for triggers and format.
