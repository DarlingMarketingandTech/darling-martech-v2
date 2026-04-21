# MCP tool usage (Darling MarTech)

Canonical guidance for **which** Model Context Protocol (MCP) servers to use in this repo, **when** to use them, and **when to stop**. Cursor, Codex, Claude Code, and other agents should treat this file as the single MCP selection reference—**not** a reason to invoke every installed plugin on every task.

---

## 1. Purpose

MCPs extend the agent with live systems (GitHub, browsers, SaaS APIs). They are powerful and easy to overuse.

**Default posture:** use MCPs **intentionally**, not automatically. Before any MCP call, ask whether local repo inspection, `pnpm` commands, or existing docs already answer the question.

**Rule:** choose the **smallest effective tool chain** for the task—fewest calls, narrowest scope, clearest outcome.

---

## 2. Core rule

- **Do not** use tools just because they are installed or visible in the IDE.
- **Do** use **repo truth first**: read code, data files, `CLAUDE.md`, run `pnpm typecheck` / `pnpm build` when that is enough.
- **Do** use MCPs when they **materially improve** the task: live verification, authenticated APIs, external state you cannot see from the filesystem, or operations that would be unsafe or impractical to fake locally.

If skipping an MCP does not reduce quality or safety, skip it.

---

## 3. MCPs by priority (this repo)

### High-value (primary for day-to-day work)

| MCP | When to use | When not to use |
|-----|-------------|-----------------|
| **browser** | Verify UI in a real browser, clicks, forms, responsive checks, screenshots for QA. | Reading React/Tailwind source; tasks with no rendered surface. |
| **firecrawl** | Fetch or search the **public web** (docs, competitor pages, articles) with clean extraction when local files are insufficient. | Anything answerable from this repo or official docs already vendored; do not use for secrets or authenticated pages without an approved flow. |
| **github** | PRs, issues, checks, repo metadata, cross-repo refs on GitHub. | Pure local edits with no GitHub operation needed. |
| **figma** | Design-to-code alignment, tokens, components, **when the task is explicitly design-linked** or Jacob points to a Figma source of truth. | Tiny copy/class tweaks; backend-only work; “guess layout from memory.” |
| **visual-regression** | Baseline/compare UI after **meaningful** layout or component changes. | One-line text changes; non-visual refactors. |
| **cloudinary-asset-mgmt** | Upload, folder structure, organize, rename, or manage Cloudinary assets tied to the site. | Static `public/` images with no CDN workflow. |
| **cloudinary-smd** | Structured media delivery helpers / transformation workflows where this MCP is the agreed integration path. | Simple `CloudinaryImage` + known public IDs already in data files. |
| **vercel** | Deployments, env vars, project linkage, preview URLs, production issues on Vercel. | Local-only dev server debugging with no cloud symptom. |
| **supabase** | Schema, RLS, migrations, auth behavior, project data paths for this app’s Supabase usage. | Tasks that only touch static marketing pages with no data layer. |
| **resend** | Transactional email behavior, domains, templates, delivery debugging aligned with `src/lib/resend.ts` and API routes. | Pure UI with no email path. |
| **posthog** | Feature flags, product analytics, funnels, session/debug context for shipped behavior. | Speculative analytics on code never deployed. |
| **n8n-mcp** | Workflow inspection, webhook surfaces, automation tied to Railway-hosted n8n and contact/tool pipelines. | Replacing reading `N8N_*` env docs in repo when no live workflow change is needed. |

### Situational (medium priority)

Use when the task **clearly** touches that platform; otherwise omit.

| MCP | Typical trigger |
|-----|-----------------|
| **cloudflare-builds** | Cloudflare build pipeline, Workers/Pages build issues. |
| **cloudflare-observability** | Logs, traces, or production signals on Cloudflare stack. |
| **cloudflare-docs** | Workers, DNS, WAF, or platform behavior—prefer docs MCP over guessing. |
| **cloudflare-bindings** | KV, R2, D1, or binding configuration tied to Cloudflare Workers. |
| **linear** | Issue tracking, roadmap links, engineering workflow when Linear is the source of truth for the task. |
| **zapier** | Zapier MCP actions only when automating or debugging a configured Zapier integration. |
| **mcp-search** | Discovering **which** MCP capability or tool name fits an ambiguous integration task—use briefly, then switch to the target MCP. |

---

## 4. Tool usage by job type

Order is **preference**, not a mandatory checklist. Stop as soon as the task is resolved.

### UI / UX / design tasks

1. **browser** / **firecrawl** — verify or research live behavior and references.
2. **figma** — when design files are in scope.
3. **cloudinary-asset-mgmt** / **cloudinary-smd** — imagery and CDN-aligned delivery.
4. **github** — branch/PR/review when shipping or coordinating.
5. **visual-regression** — after substantive visual changes.
6. **vercel** — previews, deployment checks, env-related UI blockers.

### Asset / media tasks

1. **cloudinary-asset-mgmt** / **cloudinary-smd** — source of truth for production media.
2. **figma** — when exporting or matching design-spec assets.
3. **browser** / **firecrawl** — only if reference or live examples are required and not in repo.
4. **github** — when assets or LFS/docs live in Git history or PRs.

### Backend / forms / automation tasks

1. **github** — PRs, CI, code review across branches.
2. **supabase** — data model, auth, RLS, live DB concerns.
3. **resend** — email send paths, templates, domain health.
4. **n8n-mcp** — workflow and webhook debugging.
5. **vercel** — serverless routes, env, deployment wiring.
6. **posthog** — events, flags, or observability for shipped flows.

### Production QA / launch tasks

1. **browser** — manual pass on staging/production URLs.
2. **visual-regression** — diff coverage for UI-risk releases.
3. **vercel** — promote preview, env, domain, incident triage.
4. **posthog** — regressions, funnels, feature-flag state.
5. **github** — release branch, tags, checks.

---

## 5. Known cautions

- **cloudinary-analysis** — Currently appears **unreliable / erroring** in this environment. **Do not** depend on it for decisions until it is verified working again; prefer **cloudinary-asset-mgmt**, **cloudinary-smd**, repo helpers in `src/lib/cloudinary.ts`, and human confirmation for asset QA.
- **Figma** — Do not open Figma for trivial code-only edits (e.g., a class name or typo) with no design impact.
- **Reference sites** — Do not scrape or **copy competitor or reference sites literally** into production. Use external content for **facts and patterns**, not pixel-clone theft.
- **Browser / Firecrawl** — Do not use when **repo inspection alone** is sufficient (reading components, data files, or running local `pnpm dev`).
- **visual-regression** — Reserve for **meaningful** UI changes (layout, components, cross-browser risk). Skip for tiny text-only edits unless explicitly requested.

---

## 6. Prompt usage pattern (compact)

Paste and customize the priority line per task:

```text
MCP rule: Use only MCPs that materially improve this task. Prefer repo truth first.
Smallest effective tool chain; no exploratory tool spam.

Priority for this task: [e.g., browser → visual-regression → vercel → github]

Skip: [e.g., figma, firecrawl] unless the task explicitly requires them.
```

---

*Darling MarTech — agent MCP guidance. Update when the installed MCP set or reliability profile changes.*
