# Digital Plumber (digitalplumber.ca)

A daily AI-curated intelligence briefing for network and IT operations practitioners. A GitHub Action runs `build.js` every morning; it asks Claude to search and write up the news, renders static pages from `template.html`, commits them to `main`, and Netlify deploys the push. The same build creates the day's email in Buttondown.

Full setup, accounts, DNS and disaster recovery: `docs/RECOVERY.md`.

## How the code fits together

- `build.js` is the whole pipeline: topic searches (`TOPICS`), dedupe, editor picks and headlines (`editStories`), the homepage and dated archive page (from `template.html`), the week page, vendor and topic pages, archive and methodology pages, RSS, sitemap, and the email.
- `template.html` holds all CSS and the homepage markup; every other page reuses its `<style>` block through `pageShell()` in build.js.
- Generated files are committed: `index.html`, `week.html`, `feed.xml`, `about.html`, `sitemap.xml`, `archive/`, `vendors/`, `topics/`, `archives/`. Change build.js or template.html, not these; they're overwritten on the next build. Only patch a generated file to fix the live site immediately, and make the same change in the source.
- `archives/search-index.json` is the story database (every edition since June 11, 2026); vendor, topic and trend pages are computed from it. `archives/index.json` lists editions. `archives/emails.json` records which dates already had an email.
- Topics renamed later keep their history through `aliases` in `TOPICS`; look labels up with `topicFor()`, not by comparing strings.
- Tracked vendors are `VENDORS` in build.js. Each matches its name or any of its `aliases` as a whole word, case-sensitively unless the name is all lowercase. A new vendor's page and counts are computed from the whole archive on the next build.

## Working rules

- Always `git pull --rebase origin main` before pushing: the daily bot commits to `main` every day, often more than once.
- The workflow is scheduled twice an hour overnight because GitHub starts scheduled runs late; its `check` job lets only the first one after 5 AM Toronto time build. Many short skipped runs a day are normal. A failed build isn't retried automatically: check `archives/emails.json` and Buttondown, then start one by hand.
- Every build (scheduled or manual) calls the Anthropic API and costs money, replaces today's edition with a fresh fetch, and, with `BUTTONDOWN_MODE=send`, sends today's email if it hasn't gone out yet. Check `archives/emails.json` before starting a build by hand.
- Test changes offline first: `node tools/offline-build.js` builds a throwaway copy with all network calls stubbed. On a computer without Node, use VS Code's: `ELECTRON_RUN_AS_NODE=1 "/Applications/Visual Studio Code.app/Contents/MacOS/Code" tools/offline-build.js`.
- Workflow runs on branches other than `main` build fine but fail at the commit step (shallow checkout), so their pages are lost; use them only to read real API output in the logs.
- The repo is public: never commit secret values, API keys or subscriber data.
- People Moves must stay within Canadian privacy law (PIPEDA): only leadership changes made public in company press releases, newsrooms or the press; VP level and above, board appointments and founders; no personal details. LinkedIn and other social media are never used as sources, and the topic's `blockedHosts` drops any such link. Keep these guardrails when editing that topic.
- Claude API calls use raw `fetch`; the curator uses `claude-haiku-4-5` with web search, the editor uses `claude-opus-5` with structured output and `fallbacks: "default"`.

## How we work

This project uses the Superpowers skills. Before any non-trivial request, check whether one applies and use it:

- `brainstorming` before a new feature or design, then `writing-plans`. Get my OK on the plan before touching code.
- `executing-plans` to build a plan; `subagent-driven-development` for bigger work with independent parts.
- `systematic-debugging` before fixing a bug: find the root cause first.
- `test-driven-development` before writing code.
- `verification-before-completion` before saying anything is done.
- `frontend-design` (a separate plugin) before new pages, layout or styling, if it's installed.

Tiny changes (a word, a colour, a vendor alias) don't need the process: make them, then run the offline build. Stay in scope: no extra features or clean-ups beyond the task.

### Tests first

- Write a failing test, watch it fail for the right reason, then write the least code that passes. This includes fixes found mid-debugging; if code came first, revert it and redo it test-first.
- There is no test suite yet. Put new tests in `tests/*.test.js` using Node's built-in runner (`node --test`, no new dependencies) and test the functions `build.js` exports. Tests must never call the network.
- For pure CSS or markup changes, the check is the offline build plus looking at the page.

### Ask first

Ask before pushing, opening PRs, starting a workflow run, changing GitHub secrets or variables, deleting files or branches, `git reset --hard`, force-pushing, or discarding uncommitted work. A push to `main` deploys the live site. One approval is not a standing approval.

### Done means

- New tests were written first and pass, including at least one edge case, and the offline build passes, with the output shown.
- Features and bug fixes have a short write-up in `docs/dev-projects/YYYY-MM-DD_short-name.md`: what was asked and why, what changed, bugs hit, how it was tested. Notes on how an existing part works go in `docs/how-it-works/`. Both are public.
- The work is committed locally with a message saying what changed and why.
