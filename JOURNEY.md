# Learning to Dev: My Journey Building Apps with Claude Code

An honest analysis of how I learned to build software using Claude Code from August 2025 to April 2026 — based on commit-by-commit analysis of 26 GitHub repos.

---

## Timeline Overview

| Metric | Aug '25 | Oct '25 | Dec '25 | Feb '26 | Apr '26 |
|--------|---------|---------|---------|---------|---------|
| Planning | None | Chunks | Tasks | Phases | Waves + specs |
| Branching | None | None | First PR | Feature branches | PR workflow |
| Commits | "fix stuff" | "CHUNK 3" | `feat:` convention | `[A1]` phases | Versioned releases |
| Testing | None | None | None | Playwright E2E | 226 tests, TDD |
| Deploy | None | Vercel chaos | Docker + DO | Railway | Neon branching + Railway |
| Architecture | None | None | CLAUDE.md | ADR docs | Full arch docs |

---

## Era 1: The Big Bang (Aug 2025) — "Let Claude Build Everything"

**conferenceRecorder** (5 commits, Aug 1-7) — First repo ever. The commit "Pre-Claude Code transfer" marks day zero with Claude Code.

**payMe/fitallowance** (27 commits, Aug 9-16) — Classic first week energy. Multiple commits per hour, one literally says `"Your commit message here"`. Full auth, Supabase migration, notifications, all in 7 days. Zero structure — just throwing features at the wall.

**conference-app** (80+ commits, Aug 12-Sep 3) — Most ambitious early project. Android + GCP backend + OCR + transcription + analytics. 10+ commits per day. Tons of `fix:` immediately after `feat:` — the classic "build then discover it's broken" cycle.

**CRO-dashboard** (11 commits, one day), **calculator-project** (7 commits, one day), **email-sequencer** (7 commits, one day) — Sprint-and-ship pattern. Build the whole thing in a sitting.

**What this era looks like:** Treated Claude like a vending machine. Put in a prompt, get a whole feature. No planning, no testing, no branching. Extremely productive but fragile.

**Time that could have been saved:** ~2-3 weeks. The conference-app alone has dozens of "fix the thing I just built" commits that a 10-minute plan would have prevented.

---

## Era 2: Finding My Problem Domain (Sep-Oct 2025) — "Sales Tools + First Deployment Pain"

**sales_transcript_analyzer** (18 commits, Sep 29-Oct 6) — First real business tool. Python CLI with Claude API + Google Sheets. A breakthrough: `"CHUNK 1"`, `"CHUNK 2"`, `"CHUNK 3"` — started planning before building. But `"FIX CHUNK 3"` right after shows still testing after, not before.

**sales-transcript-analyzer-saas** (43 commits, Oct 7-Nov 13) — The SaaS version on Next.js/Vercel. Hit the wall every new developer hits. Oct 9 alone has 15 commits just trying to make PDF extraction work on Vercel:
- `"Fix PDF extraction for Vercel production"`
- `"Diagnostic mode: test if function executes at all"`
- `"Empty commit to trigger deployment and CDN cache purge"`
- Tried `pdf-parse` -> `pdfjs-dist` -> `unpdf` -> back to `pdf-parse`

This was the "deployment hell" baptism — learning that local !== production.

**Time that could have been saved:** ~1 week. The PDF saga could have been 2 commits with a Docker-based dev workflow (which I later built a skill for).

---

## Era 3: Building a Workflow (Nov 2025) — "Branches, Conventions, Architecture"

**fathom-transcripts-extractor** (17 commits, Nov 10-14) — Cleaner. "Maintainable architecture" appears in commit messages. Thinking about structure.

**screenshot-task-manager** (14 commits, Nov 20-22) — First use of feature branches. TypeScript. Slowed down to two days and quality shows.

**reward-system** (33 commits, Nov 23-Dec 22) — The maturity jump. Conventional commits (`feat:`, `fix:`, `chore:`) for the first time. Feature branches. Supabase integration. EAS builds. Stopped coding like someone experimenting and started coding like someone shipping.

---

## Era 4: The Prospector Pattern (Dec 2025-Jan 2026) — "Architecture + Production"

**deep-research-prospector** (35 commits, Dec 12-Jan 8) — Proved I could build production software. SQLite, Apollo API, Docker, DigitalOcean deployment. Architecture docs. Modular refactoring. First PRs. First real production deployment.

**follow-up-manager** (23 commits, Jan 12-13) — Task-based development: `"Task 1"` through `"Task 10"`. Architecture docs (ADR).

**meddpic-sample** (84 commits, Jan 15-28) — The inflection point. Wave-based execution, task-ID commits `[A1]`-`[E1]`, architecture docs, security review PR, tests alongside features. Most disciplined project to date.

**placard** (3 commits, abandoned) — Over-planning trap: spent time on process for a project that didn't survive first contact.

**Time that could have been saved:** ~3-4 days on the placard false start and the meeting-follow-up -> follow-up-manager rebuild (same concept, two repos).

---

## Era 5: Mature Patterns (Feb-Mar 2026) — "Phase-Based, Test-Included"

**internal-meetings-intelligence** (7 commits, Feb 27) — Textbook GSD-style. `"Phase 0: scaffolding"` through `"Phase 5+6: tests + README"`. FastAPI + React + Playwright. Clean.

**ai-trainer-prospector** (17 commits, Mar 31-Apr 1) — Wave-based execution, cost tracking, Excel export. Reused prospector pattern efficiently.

**conf_microphone** (47 commits, Jan-Mar) — Collaboration project. Quality dropped when working with someone else — `"update"`, `"fixed issues"`. Solo discipline didn't fully transfer.

---

## Era 6: Professional Grade (Apr 2026) — "Everything Comes Together"

**BOS-brokerage-OS** (90 commits, Apr 3-22) — Everything converges:
- PRs with feature branches (#1-#5)
- Architecture docs, versioned releases (V1.0-V1.3)
- TDD with 226 passing tests
- Neon branching for dev/prod isolation
- Railway deployment
- Security review
- Docker dev container
- AI matching with Claude Sonnet/Haiku scoring
- Slack notifications with deep linking

**universal-prospector** (6 commits, Apr 10-16) — Prospector pattern fully abstracted. Third generation, each cleaner than the last.

**enrichment-hubspot** (1 commit, Apr 22) — Confident enough to ship in one shot.

---

## Where I Could Have Saved the Most Time

| Issue | Time Lost | What Would Have Helped |
|-------|-----------|----------------------|
| PDF/Vercel deployment saga | ~1 week | Docker-based dev from day one |
| Duplicate repos for same idea | ~1 week | Evolving existing repos instead of rebuilding |
| "Fix after feat" cycle (Era 1-2) | ~2 weeks | Testing before committing |
| Over-planning abandoned projects | ~3 days | Quick prototypes before investing in process |
| Not reusing code across projects | ~1 week | Shared modules / monorepo |
| **Total** | **~5-6 weeks** | |

---

## Skills and Understanding Still Missing

### 1. Understanding My Own Code

The biggest gap. Claude writes 80-90% of the code. The question isn't whether I can build with Claude — I clearly can. It's whether I can:
- Read a stack trace and know where to look without asking Claude
- Refactor a function Claude wrote without regenerating it
- Explain why BOS uses SQL hard-constraints then LLM soft-scoring
- Debug a production issue at 2am when Claude is slow

The tell: "fix" commits are almost always Claude fixing Claude's own bugs. When something breaks, I describe the symptom and Claude fixes it.

**The gap:** Mental models of how my own code works. Not syntax — architectural understanding.

### 2. No CI/CD Anywhere

Across 26 repos, zero GitHub Actions, zero automated pipelines. Every deployment is manual. This means:
- No automated tests on PR (226 tests only run when I remember)
- No lint/type-check gates
- No automated deployments
- No rollback strategy beyond `git revert`

### 3. No Observability

No production apps have:
- Error tracking (Sentry, LogRocket)
- Structured logging
- Uptime monitoring
- Performance metrics

The prospector runs 24/7 on a droplet. If it crashes at 3am, I don't know.

### 4. Shallow Database Understanding

Migrations are ad-hoc. Missing:
- Migration tooling (Prisma, Drizzle, or versioned SQL files)
- Indexing strategy (no commits mention indexes)
- Query performance awareness (no EXPLAIN ANALYZE)
- Backup strategy for production databases

### 5. No Shared Code / Package Thinking

The prospector pattern exists in 4 repos, each a fork-and-modify. If I fix a bug in one, the others don't get it. Missing:
- Extracting shared modules into packages
- Monorepo awareness
- Platform vs one-off tool thinking

### 6. Security Is Reactive, Not Proactive

BOS security fixes happened after deployment (tokens were being logged in production). Missing:
- Threat modeling before building auth
- Secret management beyond `.env`
- Input validation at API boundaries from day one
- Rate limiting
- CORS configured correctly from the start

### 7. Frontend Is "Whatever Claude Generates"

No evidence of understanding beyond accepting Claude's output. Missing:
- Accessibility (no aria-*, no keyboard navigation)
- Responsive design testing
- Performance budgets (no Lighthouse, no bundle analysis)
- Ability to fix a layout issue manually

### 8. No Collaboration Workflow

Everything is optimized for solo Claude-assisted development. Missing:
- Code review culture (PRs are self-merged)
- Shared conventions another developer could follow
- Documentation aimed at people, not Claude session resumption

### 9. No Rollback / Disaster Recovery

No project has a backup strategy, rollback plan, or health check endpoint.

### 10. Skipped Fundamentals

Because Claude handles implementation:
- How async/await actually works (event loop, promise chains, error propagation)
- HTTP fundamentals (status codes, caching headers, content negotiation)
- How Node.js handles memory and concurrency
- SQL beyond basic CRUD (joins, window functions, CTEs, transaction isolation)
- TypeScript's type system depth (generics, mapped types, conditional types)

---

## Priority Learning Roadmap

### Immediate (Next Month)
1. **Add CI/CD to BOS** — GitHub Actions with test + typecheck + deploy. Learn it once, copy the pattern.
2. **Add Sentry + uptime monitoring** to BOS and the prospector. Discover bugs I don't know exist.
3. **Read my own code without Claude.** Open BOS's matching engine, JWT auth, Neon connection layer. Can I explain every line?

### Short-term (Next 3 Months)
4. Add database migration tooling (Drizzle or Prisma) to BOS
5. Build one feature in BOS without Claude — even a small one
6. Add rate limiting and input validation to all API endpoints
7. Extract the prospector core into a shared package

### Medium-term (Next 6 Months)
8. Learn SQL deeply — window functions, CTEs, query optimization
9. Learn TypeScript's type system — build something with generics
10. Add accessibility auditing to frontend projects
11. Set up proper backup/restore for production databases

---

## The Honest Summary

I'm an excellent director of AI-assisted development. What I'm not yet is a developer who happens to use AI. The difference matters when things break in ways Claude hasn't seen before.

**Total recoverable time across 9 months:** ~5-6 weeks, which is honestly not bad for someone who went from zero to building production full-stack apps with AI matching engines, PR workflows, TDD, and cloud deployment.

The messy path is how I actually internalized the *why* behind each practice. I now use Docker, TDD, and phased planning not because someone told me to, but because I felt the pain of not having them.

---

*Analysis generated April 2026 by reviewing commit histories of all 26 GitHub repos.*
