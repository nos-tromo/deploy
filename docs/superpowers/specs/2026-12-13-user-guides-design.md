# Design: a user guide in each app

Date: 2026-12-13
Status: approved by the owner as a plan

## 1. Why

None of the four apps (docint, Ghostwriter, Nextext, translator) explains to its users how to work with it. The
`docs/` of each repo are technical, in English, and written for operators and developers. The portal's `/info/help`
covers signing in, the password and one line per app.

**Goal.** A user of any app can find out, from inside that app and in plain language, what they can do there and in
which steps.

## 2. Decisions of the owner

1. **Place:** the text lives in each app's repo and ships in its image, so it matches the installed version and sits
   behind the login. The portal only links to it, from one tile.
2. **Presentation:** a modal dialog over the app. Nothing is unmounted, so a running job or a streaming answer goes on.
3. **Icon:** a question mark in a circle.

Approved with the plan, as proposals:

- German and English, chosen like the app's other strings (`useLang()`).
- The button and dialog are called "Anleitung" / "User guide", the tile "Anleitungen" / "User guides". "Hilfe" /
  "Help" stays the name of the portal's `/info/help`.
- Text only, with numbered steps. No screenshots: they age with every UI release, would be needed in both themes and
  both languages, and may show invented data only.
- No retention periods or size limits as numbers. They are settings of the host; the guide points at where the app
  shows them.

## 3. Goals, non-goals, anti-goals

### Goals

- One button, in the same place in the header of all four apps.
- `/<app>/#help` opens the guide directly. The portal's tile uses it.
- The guide names every control exactly as the UI does.

### Non-goals

- Search, a table of contents, help per screen, an onboarding tour.
- A guide for Grafana.
- Texts the operator can edit per host. That is what `/info/*` is for.

### Anti-goals

- A guide that describes another version of the app than the one running.
- Opening the guide ending or resetting anything the user was doing.

## 4. Approaches considered

| Approach | Trade-off |
|---|---|
| **In the apps, linked from the portal (chosen)** | Matches the app's version, behind the login, one overview. Costs an infra-ui release and a change in five repos. |
| Portal only, as `info/<name>.md` | No app change. But those pages are readable without login and are the operator's own texts per host, not product text; they age apart from the app, and reading them means leaving it. |
| In the apps, no tile | Saves the edge-plane change, and loses the one place that lists all guides. |

For the presentation, a side panel (read and work at once, but the shared shell gets more complex and the app
narrower) and a page in a new tab (simple, but leaves the context) were set aside for the dialog.

## 5. Design

### 5.1 infra-ui 0.31.0

- `HelpIcon`: drawn, per infra-ui's `docs/icon-policy.md`.
- `HelpDialog`, the button and its dialog. Props: `title` (also the button's name), `closeLabel`, `hash` (`#help`),
  `children`.
  - A native `<dialog>` opened with `showModal()`, as in `PurposeBar`. Unlike there, a click on the backdrop closes
    it too: nothing typed can be lost. Focus returns to what held it.
  - It is open exactly while the location's hash is `hash`, on load and after a `hashchange`. The button and Close set
    and remove the hash with `history.replaceState`, so the guide leaves no history entry.
  - `children` render only while it is open.
  - It styles the headings, lists, tables and links inside it with semantic tokens, so all four guides look the same
    and no app needs a typography plugin for this.
- `AppShell` gets a `help` slot between `headerActions` and the theme toggle.

### 5.2 Each app

- `frontend/src/help/de.md` and `en.md`, imported with Vite's `?raw`. No request, so no nginx or CSP change. Headings
  start at `##`; the dialog sets the title.
- `frontend/src/help/HelpContent.tsx` renders the file for the current language with plain `react-markdown` and
  `remark-gfm`. Not the app's own `MarkdownProse`: docint's turns `[1]` into a citation, Ghostwriter's blocks internal
  links. translator gains the two dependencies. It is part of the main bundle, not loaded lazily: after an update, a
  tab still open would ask for a chunk that is gone, and the error would take the app down with it.
- A test holds `de.md` and `en.md` to the same sequence of heading levels.
- The app's `CLAUDE.md` gets the rule that a change to visible behaviour updates the guide in the same PR.

Every guide follows one outline: what the app is for, first steps, one section per function, good to know (stating a
purpose, checking AI results, automatic deletion), getting help (the portal's "Problem melden" / "Report a problem").

### 5.3 edge-plane

- A tile "Anleitungen" / "User guides" beside the settings tiles, a `<details>` with a link per app and, when
  `info/help.md` exists, one to `/info/help`. The existing script turns it into a dialog; without JavaScript it
  expands in place.
- `info/help.example.md` mentions the question mark and the tile. `scripts/smoke.sh` checks the four links.
- No new route, and no change to the Caddyfile, compose or Authelia.

## 6. Order of work

1. infra-ui 0.31.0, merged first: the apps pin its commit.
2. The four apps, in any order.
3. edge-plane last. Before that, the tile would link to apps that ignore `#help`.

Each repo gets one PR that also bumps its version.

## 7. Verification

- infra-ui: unit tests, and the demo in both themes: click, `#help`, Escape, backdrop, focus return, long text, a
  narrow window.
- Each app: `make verify`, `make test`, and the guide in both languages in the running app. Nextext with a running
  job, Ghostwriter during a streaming answer, docint in an open chat: open and close the guide, nothing changes.
- edge-plane: its local CI checks, `make smoke`, and the tile with and without JavaScript.
