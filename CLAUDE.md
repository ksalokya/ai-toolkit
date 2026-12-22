# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

**Production:** The app is live in PROD. All changes must be backward compatible and non-breaking - existing clients, stored data, and API contracts must keep working.

**No access to PROD without explicit permission - not even reads.** Never query, read, write, deploy to or run scripts against `jyotica-prod` (Firestore, Auth, Cloud Run, logs, anything) unless the user has said yes to that specific action. Work in DEV (`jyotica-ai-490707`) by default.
- On this machine the default Google credentials point at `jyotica-prod`. Any backend script run without `envs/dev` loaded (e.g. no `backend/.env`) silently talks to PROD.
- Before running any backend script, set `FIREBASE_PROJECT_ID=jyotica-ai-490707` and `GOOGLE_APPLICATION_CREDENTIALS=envs/dev/firebase-adminsdk.json`, and have the script assert `db.project == "jyotica-ai-490707"` before touching data.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Explain Simply

**When asked a question, answer in plain terms with a small example.**

- Skip jargon. If a technical term is needed, define it in one line.
- Lead with the direct answer, then the reason.
- Show a short, concrete example instead of describing it abstractly.
  - "What does `useMemo` do?" → "It remembers a computed value between renders. Example: `const total = useMemo(() => items.reduce(...), [items])` - the sum is recalculated only when `items` changes."
- Keep it short. Add depth only if asked.

## 6. Log Every Change

**Update `changelogfile.md` as part of the change, not after.**

- Every code change gets an entry under `## [Unreleased]`, in the right section (Breaking / compatibility, Added, Changed, Fixed).
- Write what changed and why it matters to a user or a client - not the file names.
- Call out anything backward-incompatible explicitly, under Breaking / compatibility.
- Match the existing prose style: full sentences, bold lead for the entries that matter most.
- A change isn't done until its changelog entry exists.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
