# @infra/ui v0.29.0 — the divider — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `Divider`, a horizontal rule with an optional label between two lines, released as `@infra/ui` v0.29.0, so Ghostwriter 0.8.0 can mark in a chat where its summary ends (spec § 5.8).

**Architecture:** One new primitive in `src/primitives/Divider.tsx`, with its unit test, its export, a demo entry and its section in `docs/components.md`. Without a label it is a `role="separator"` line. With a label it is a row of rule, label, rule and has no role, since a separator may hold no control and the label may be a button (Ghostwriter puts a `DisclosureText` there). The tag is minted on merge.

**Tech Stack:** React 19, Tailwind v4 (semantic tokens from `src/theme.css`), tsup, vitest + happy-dom + @testing-library/react, ESLint, Prettier, pnpm 9.

**Spec:** `docs/superpowers/specs/2026-12-08-ghostwriter-context-summary-design.md` in deploy (§ 5.8, § 6 step 1, § 7 Gates). All paths below are relative to the infra-ui repo root unless they name deploy.

## Global Constraints

- **Branch** `feat/divider`, from infra-ui's `origin/main` (v0.28.1, `5e4bfd0`) after `git fetch origin`, in a separate worktree (superpowers:using-git-worktrees), e.g. `<infra>/.worktrees/infra-ui-divider`.
  - The main infra-ui checkout is on the stale `feat/chat-menu-polish` (v0.25.0): do not switch it, commit to it or rebase it.
  - If another PR merges first and takes `0.29.0`, rebase and take the next minor; tell Ghostwriter's plan (its Task 8 pins the tag that results).
- **Version** `package.json` `"version": "0.29.0"`, set in Task 2 only. No CHANGELOG: the release notes are the PR body. The shared `release-tag` workflow mints `v0.29.0` on merge. Never tag by hand.
- **Committed `dist/`:** every commit that touches `src/` runs `pnpm build` and stages `dist/` with it. CI (`node-lib-ci`, `check-dist: true`) fails on any `dist/` drift.
- **Semantic tokens only:** the rules are `bg-border`, the label `text-muted-foreground`. Class strings stay literal.
- **No icon, no motion, no new dependency.** Peer deps stay peer.
- **Data confidentiality:** invented copy only ("Earlier messages summarised · 8 Dec 2026"); no absolute local paths in any committed file or commit message.
- **Gate before every commit:** `pnpm lint && pnpm typecheck && pnpm test && pnpm build`, then `pnpm exec prettier --check` on the files you touched (`prettier --write` only on those files).

## Review Focus

1. **A label that holds a button.** Ghostwriter's label is a `DisclosureText`. A `role="separator"` element must not contain an interactive child, so a labelled divider has no role, and the button stays reachable by role and by Tab. Task 1 test: `a label may hold a control, which stays a button`.
2. **A long label in a narrow column.** The label may wrap on a phone; the rules must not squeeze it to nothing nor push it out of the row. The label is `min-w-0` and may wrap; each rule is `flex-1` with a minimum width. Task 1 Step 6 checks it visually at 320px.
3. **A divider without a label read aloud.** It is a plain separator, horizontal, with no text. Task 1 test: `a divider without a label is a horizontal separator with no text`.
4. **Dark mode.** `bg-border` and `text-muted-foreground` are both themed; Task 1 Step 6 checks both themes.
5. **Attributes passed through.** `className` merges last; `id`, `data-*` and `aria-*` reach the root. Task 1 test: `passes its attributes to the root and merges className last`.

---

### Task 1: `Divider`

**Files:**
- Create: `src/primitives/Divider.tsx`
- Create: `src/primitives/Divider.test.tsx`
- Modify: `src/index.ts` (export after `Banner`)
- Modify: `demo/main.tsx` (the Chat section, after the first `UserBubble`)
- Rebuild: `dist/`

**Interfaces:**
- Consumes: `cn` (`src/cn`).
- Produces: `export interface DividerProps extends HTMLAttributes<HTMLDivElement> { children?: ReactNode }` and `export function Divider(props: DividerProps): JSX.Element`, exported from `src/index.ts` as `Divider, type DividerProps`. Ghostwriter's `SummaryDivider` composes it.

**What it renders:**
- Without `children`: one `div` with `role="separator"`, `aria-orientation="horizontal"`, `className={cn('h-px w-full bg-border', className)}`, and the rest of the props.
- With `children`: a `div` with `className={cn('flex w-full items-center gap-3 text-xs text-muted-foreground', className)}` and the rest of the props, holding a `span` `aria-hidden="true" data-part="rule" className="h-px min-w-6 flex-1 bg-border"`, then a `div` `className="min-w-0 text-center"` with the children, then a second rule like the first. No role.
- The JSDoc says when to use it: a boundary within a list or a thread that the user should notice, with or without words; a `Card` or a heading is for a section, not for a boundary.

- [ ] **Step 1: Make the worktree and check the baseline**

```bash
git -C <infra-ui checkout> fetch origin
git -C <infra-ui checkout> worktree add <worktree path> -b feat/divider origin/main
cd <worktree path>
pnpm install --frozen-lockfile
pnpm test && pnpm build && git status --short
```
Expected: the tests pass and `git status --short` prints nothing. If `dist/` differs after a clean build, stop and report it.

- [ ] **Step 2: Write the failing tests** in `src/primitives/Divider.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react'
import { Divider } from './Divider'

const LABEL = 'Earlier messages summarised · 8 Dec 2026'
const rules = (c: HTMLElement) => c.querySelectorAll('[data-part="rule"]')

test('a divider without a label is a horizontal separator with no text', () => {
  const { container } = render(<Divider />)
  const separator = screen.getByRole('separator')
  expect(separator).toHaveAttribute('aria-orientation', 'horizontal')
  expect(separator.textContent).toBe('')
  expect(rules(container)).toHaveLength(0)
})

test('a labelled divider shows its label between two hidden rules, and is no separator', () => {
  const { container } = render(<Divider>{LABEL}</Divider>)
  expect(screen.queryByRole('separator')).toBeNull()
  expect(screen.getByText(LABEL)).toBeInTheDocument()
  expect(rules(container)).toHaveLength(2)
  rules(container).forEach((rule) => expect(rule).toHaveAttribute('aria-hidden', 'true'))
})

test('a label may hold a control, which stays a button', () => {
  render(
    <Divider>
      <button type="button">{LABEL}</button>
    </Divider>,
  )
  expect(screen.getByRole('button', { name: LABEL })).toBeInTheDocument()
  expect(screen.queryByRole('separator')).toBeNull()
})

test('passes its attributes to the root and merges className last', () => {
  const { container } = render(<Divider id="cut" data-kind="summary" className="my-2" />)
  const root = container.firstElementChild
  expect(root).toHaveAttribute('id', 'cut')
  expect(root).toHaveAttribute('data-kind', 'summary')
  expect(root?.className).toMatch(/my-2$/)
})
```

- [ ] **Step 3: Run them and see them fail**

Run: `pnpm test src/primitives/Divider.test.tsx`
Expected: FAIL, the module `./Divider` cannot be resolved.

- [ ] **Step 4: Implement `Divider`** as "What it renders" says, and export it from `src/index.ts`.

- [ ] **Step 5: Run the tests and the gate**

Run: `pnpm test src/primitives/Divider.test.tsx && pnpm lint && pnpm typecheck && pnpm build`
Expected: PASS; `dist/index.js` and `dist/index.d.ts` now name `Divider`.

- [ ] **Step 6: Demo and look.** In `demo/main.tsx`'s Chat section, after the first `UserBubble`, add a labelled divider whose label is a `DisclosureText` that toggles a paragraph of invented summary text below it (local `useState`), and one unlabelled `Divider`. Run `pnpm demo`; check light and dark, and a 320px wide window: the label wraps, both rules keep at least 24px, nothing overflows.

- [ ] **Step 7: Commit**

```bash
git add src/primitives/Divider.tsx src/primitives/Divider.test.tsx src/index.ts demo/main.tsx dist/
git commit -m "feat(ui): Divider, a rule with an optional label"
```

### Task 2: Docs and the release

**Files:**
- Modify: `docs/components.md` (a section `## Divider` after `## Context meter`)
- Modify: `CLAUDE.md` (the primitive list: `Divider` after `Banner`)
- Modify: `package.json` (`"version": "0.29.0"`)

**Interfaces:**
- Consumes: Task 1's `Divider`.
- Produces: the merged `v0.29.0`; its peeled SHA (`git rev-parse 'v0.29.0^{}'`) is what Ghostwriter pins.

- [ ] **Step 1: Write the section.** What it is for (a boundary in a thread or a list the user should notice), a code example with a `DisclosureText` label, the props table (`children`, `className`, and "any `div` attribute"), and the accessibility rule: no label, `role="separator"`; a label, no role, because a separator may hold no control, so the label's own words carry the meaning.
- [ ] **Step 2: Add `Divider` to the primitive list in `CLAUDE.md`, and set the version.**
- [ ] **Step 3: Gate** — `pnpm lint && pnpm typecheck && pnpm test && pnpm build`, `pnpm exec prettier --check docs/components.md CLAUDE.md package.json`. Expected: all pass, `git status --short` shows only the three files.
- [ ] **Step 4: Commit and open the PR**

```bash
git add docs/components.md CLAUDE.md package.json
git commit -m "docs(ui): Divider; release v0.29.0"
git push -u origin feat/divider
gh pr create --title "feat(ui): Divider (v0.29.0)" --body "<what it is, the separator rule, the demo, the gates run>"
```
Expected: CI green (lint, typecheck, test, build, `dist/` unchanged). After the owner merges, `v0.29.0` exists on `origin`; report its peeled SHA for Ghostwriter's Task 8.
