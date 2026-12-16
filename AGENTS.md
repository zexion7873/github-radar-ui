<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Working on this repo

This UI's **server** talks to **Notion only**. It renders the archive tables the
[`ai-assistant`](../ai-assistant) routines write, and never calls GitHub / ecosyste.ms
itself. The one exception runs in the browser: `/ask`'s client code calls radar-rag's
public `POST /ask` directly. It holds no secret (the Turnstile site key is public), no
other page depends on it, and a radar-rag outage only breaks `/ask`. Its request and
response shape, plus the 403 / 429 / 502 / 503 codes, are a cross-repo contract that
radar-rag's AGENTS.md also records. So is the stream: the page sends
`Accept: text/event-stream, application/json` (JSON second, or the pre-stream
400/403/429 lose their JSON body) and reads `sources` → `delta` {text} → `done`
{answer, citations, usage} or `error` {status}. `done` is the only success: an
`error`, or a stream that ends without `done`, retracts every word already shown. The contract's
test is `lib/contract.test.ts` over `lib/__fixtures__/contract/`, verbatim copies of the bodies
radar-rag's `AskFlowIT` records and compares its own responses to: never edit them here; a
contract change arrives as radar-rag's new recording, copied over in the PR that adapts
`lib/answer.ts`. `/ask`'s example questions are built server-side
from Notion rows at least one radar-rag sync old (`askExamples`), so they assume
radar-rag re-indexes at least weekly. Its one write is the loot `Status` select (a password-gated Server Action), which
must `updateTag` that ledger's cache tag or the next read serves the old status for up
to 600s. New per-repo fields are added write-time in those routines (a new Notion
column), then read here. The signal set is documented in [`docs/signals.md`](docs/signals.md).

Gotchas that will bite you:

- **Reading a new Notion column?** It must already exist in the table. `assertProps`
  (`lib/data.ts`) throws if a key in `*_PROPS` is missing from row 1 — the routine must
  create + backfill the column before the UI can read it.
- **Verifying a Notion change on dev?** `unstable_cache` holds reads for 600s. Wipe
  `.next` (not just restart dev) or you'll test against stale data and think it failed.
- **A table read must stay under 2 MB as JSON.** Each table is one `unstable_cache`
  entry, and Vercel never stores an entry over 2 MB. Nothing logs it: every render just
  pages through all of Notion again. `next start` has no such limit, so only production
  shows it (compare `curl` total times). The limit appears to count bytes, and a Chinese
  character is 3. So the blog list leaves out `Summary`, and `/blog/[id]` reads it per
  post through `fetchBlogPost`, which checks the id is a blog post first: that route is
  public and the token also reads the private loot ledgers.
- **`lib/data.ts` is `server-only`.** Never import its values into a `"use client"`
  component (build poison) — compute server-side and pass as a prop, the way `series` /
  `momentum` reach `TrendingList`.
- **Changing `/trending/[id]` or `/blog/[id]`?** radar-rag cites sources by Notion page id
  (the dashed UUID in `row.id`), and both `/ask` here and radar-rag's own page link those
  citations to these two routes. So both must stay public,
  and `/trending/[id]` must keep resolving ANY week's row id to the repo's full history.
  Renaming, re-keying or gating either route breaks those links. Coordinate with radar-rag
  before deploying; its AGENTS.md records the same contract.
- **Changing `/api/latest-week`?** A daily Action in the `zexion7873/zexion7873` profile
  repo reads it and rewrites the README block between `radar:start` / `radar:end`.
  Its keys (`week`, `repos[].repo` / `link` / `starsPerWeek` / `momentum` / `summary` /
  `take`) are that script's contract, and it is public: add only fields the site already
  shows, never Notion ids. `momentum` is `repoMomentum`'s ratio (`docs/signals.md`), null
  when there is nothing to compare; the script draws its meter tick from it. A non-200 must stay a non-200 — the script fails on it instead of
  blanking the README.
- **CI skips docs-only PRs.** A PR that changes only `.md` files or `docs/` skips
  `build-test` through a job-level `if` (a skipped job reports success). `build-test`
  is a required check in the `main` ruleset, so never move this to a workflow-level
  `paths`/`paths-ignore` filter: the check would never report and the PR would wait
  forever. If the app ever imports or renders a `.md` file, take it out of the skip
  pattern.
- **CodeQL gates `main` too.** The ruleset's `code_scanning` rule blocks a PR that
  adds a CodeQL alert at security `high` or above (or an `error`), and blocks while
  the PR has no CodeQL analysis. Default setup analyzes every PR, docs-only included;
  switching to advanced setup with a `paths` filter would strand docs-only PRs the
  same way. A false positive must be dismissed with a reason before the PR merges.
- Next 16 specifics (incl. `middleware.ts` → `proxy.ts`) are distilled in
  [`NEXT16-BREAKING-CHANGES.md`](NEXT16-BREAKING-CHANGES.md).
