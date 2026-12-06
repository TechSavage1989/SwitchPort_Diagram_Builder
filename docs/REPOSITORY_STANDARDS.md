# Repository standards

These rules apply to every TechSavage1989 app repository and to **every contributor, human or AI**: Claude, ChatGPT/Codex, Copilot, Cursor, Gemini or any other tool. The file is identical in every app repository so the projects stay organized the same way. This repository's `AGENTS.md` adds project-specific rules; where the two conflict, the project-specific rule wins, and an enforced check script (layout, root or docs check) wins over both.

Read first, in this order: `AGENTS.md`, `DEVELOPMENT_HANDOFF.md` (where present), then this file.

## 1. README

The README is the project's front page: concise, approachable and user-first. Explain what the app does, how to get it and how to use it before any developer detail. Keep each app's accurate features, limitations and safety cautions; never copy claims from another app or invent features, versions or results.

Every README uses the same **showcase layout**, so all the apps look like one family. NoCap's README is the reference example.

**Header**, centered:
- The app's real icon or logo at about 112 px wide (`docs/images/logo.png`), with alt text. Never invent branding or a placeholder; if the app has no icon yet, give it one first (a plain text header until then).
- Exactly one `<h1>` with the app name, then a one-sentence **bold** tagline.
- A badge row (shields.io, no tracking): *latest release* linked to `/releases/latest`, then only verified facts such as platform, runtime, price or license, and *code-signed* when releases are signed.
- A quick-link row in this order: **Download · Get started · Features · Screenshots · Updates · Development**. Each links to its section; drop a link only when its section genuinely doesn't apply. For a web app, *Open the app* may replace *Download*.
- The hero screenshot, `docs/images/hero.png`, at `width="900"`, with alt text.

**Sections**, in this order, with these names (leave out any that don't apply; put project-specific sections after *How to use*):
`Features` · `Screenshots` · `Download` · `Requirements` · `Getting started` · `How to use` · `Updates and settings` · `Troubleshooting` · `Development` · `License`

- **Features:** one sentence on who the app is for, then a **feature-tile table**: an HTML `<table>` of six tiles (two rows of three, `width="33%"`, `valign="top"`), each an emoji, a short `<h3>` and one sentence. Fewer tiles (three or four) for a small app; never pad. After the tiles, the full feature list as short bullets with **bold lead-ins**, grouped under `###` headings.
- **Screenshots:** 2–4 real images in a **2×2 table** (`width="50%"` cells), each cell a bold one-line caption above its image with alt text. Show both light and dark themes when the app has them.
- **Download:** a bold **⬇️ Get the latest release** link to `/releases/latest` (never a version-numbered asset URL, so it never goes stale) and an *All releases* link, then a `File | What it is` table of the real release asset names. Link `/releases/latest` only when a stable release exists; for previews and prereleases link the releases index; if nothing is published, say so.
- **Getting started:** numbered steps from download to the first useful result, with the real file and control names.
- **How to use:** the main workflows as short bullets with the real control labels. Keyboard shortcuts go in a `Keys | What they do` table. Longer walkthroughs go in collapsible `<details><summary><b>Title</b></summary>` blocks, so the page stays short but nothing useful is lost.
- **Updates and settings:** the real update behavior, plus a `What | Where` table of settings, logs and output locations.
- **Troubleshooting:** **bold symptom:** then the fix, one bullet each.
- **Development:** link `AGENTS.md` and `DEVELOPMENT_HANDOFF.md`, then the build and test commands in fenced blocks with a language label; keep long architecture notes in `docs/`.
- **License:** only when the repository really has one.

Update the README in the same pull request whenever features, workflows, requirements, install steps, settings or update behavior change. Badges only for verified claims. Check the rendered page on GitHub (images, anchors, tables, collapsibles) before merging.

## 2. Screenshots and images

- All README imagery lives in **`docs/images/`**: `hero.png` plus `<short-kebab-name>.png` for the rest. PNG, ideally under 400 KB each.
- Screenshots must be **real captures of the current app**, never mockups or edited fakes. If the UI can't be captured honestly, show real output from the app's own code, or leave the image out.
- Use **fictional sample data** only. No real people, companies, accounts, hostnames or IPs (use `192.0.2.x`, `10.x`, `example.com`), no media titles or copyrighted artwork, no secrets.
- **When a change visibly alters the UI, update the affected screenshots in the same pull request.** A stale screenshot is a bug.
- Keep capture scripts and scratch files out of the repository unless the project already keeps them under `scripts/` or `tests/`.
- If a source-audit or binary allowlist check exists, it must allow `docs/images/*.png`.

### One look for every window

Every window and dialog of an app uses the same modern look as its main window. This is a standing rule from the owner (2026-12-03), not a preference:

- Build dialogs from the app's shared theme and components, never from bare default controls.
- Show plain words, never internal field names. The field name may go in a tooltip.
- On/off choices are chips or styled tick boxes; one-of-a-few choices are segmented buttons.
- The main buttons sit in a footer that is always visible. Nothing is cut off, and a window does not scroll as a whole page.
- A change to a window updates its screenshot and its window test in the same pull request.

## 3. Layout and root

- Keep the root compact: `README.md`, `AGENTS.md`, `DEVELOPMENT_HANDOFF.md`, `CLAUDE.md`, required manifests and build configuration, the license, and small build-entry wrappers only where the workflow needs them. Hidden configuration such as `.github/` stays where it conventionally lives.
- Group implementation in the platform's natural structure (`src/`, `cmd/` + `internal/`, `app/`, `web/`, …) and supporting material in `docs/`, `docs/releases/`, `docs/images/`, `scripts/`, `tests/`, `assets/` and `vendor/`, reusing sensible existing equivalents. Don't create empty folders to match this list.
- Where a tracked-root allowlist and CI check exist, keep them. A genuinely required new root file is added to the allowlist in the same reviewed change, with the reason recorded in `AGENTS.md`.
- **Never commit** build output, installers, binaries or archives you produced, source ZIPs, logs, caches, `node_modules`, virtual environments, secrets, `.env` files, dated temporary reports, old handoffs, or OS junk (`.DS_Store`, `Thumbs.db`). Extend `.gitignore` instead. Vendored files that the build depends on stay where the build expects them, with their notices.
- Before moving anything, map every reference to it (build commands, CI, embeds, resources, fixtures, tests, archive manifests, docs links, image paths) and update them together. Never move files that another developer or agent is actively changing.

## 4. Branches, pull requests and versions

- Never commit straight to `main`. Use a short-lived branch named for its purpose: `feat/…`, `fix/…`, `docs/…`, `chore/…`, `release/…`.
- One focused change per pull request. Say what changed and, for visible changes, what to look at.
- Merge only when the required checks are green; a pending or failed check is not success. **Delete the branch once it is merged**, and don't leave abandoned branches behind. Don't rewrite shared history or force-push.
- **Never re-run tests that already passed on the same code, data or files.** Reuse the earlier passing result when nothing it covered has changed (for example, a release built from a commit whose tree already passed CI skips the test suite). Re-test only what changed, plus the minimum checks on bytes that signing or packaging changed.
- **Ship releases, signed ones included, as fast as possible:** build, sign and publish in one pass, without waiting on checks that already passed for the same tree.
- Follow the project's own versioning and release rules in `AGENTS.md`. Unless those rules say otherwise, **documentation-only or organization-only changes don't bump the version, tag, rebuild or publish anything**. Never overwrite a published release.

## 5. Agent instruction files

- `AGENTS.md` is the read-first guide and holds this project's knowledge; it links to this file. `CLAUDE.md` imports `AGENTS.md` so Claude reads the same instructions. Don't keep separate, diverging rule sets per tool.
- Update `DEVELOPMENT_HANDOFF.md` after meaningful changes: current version, build and test commands, known limitations, and any documentation or layout exception.
- When you learn something future contributors need (a rule, a gotcha, a command), add it to `AGENTS.md` in the same pull request.
- Change this file only to change the shared standard, and make the identical change in every app repository.
