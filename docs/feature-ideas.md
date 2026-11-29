# Feature and design ideas

A prioritized set of proposals for the Tax Strategy Statement site. Nothing here
changes site code; each item is a sketch to pick up as its own PR.

## How the site works today

- `website/_data/tax_strategy_statement.csv` holds 20 rows with three columns:
  `Company Name`, `Statement Name`, `Statement URL`.
- `website/.eleventy.js` parses the CSV with `csv-parse`, and `website/index.html`
  loops over it into a two-column `<table>`.
- `website/layouts/default.njk` is a bare HTML shell: no CSS, no meta description,
  no favicon, no header/footer.
- `.github/workflows/sort_data.yaml` sorts the CSV on PRs to `main` and pushes the
  result back to the PR branch.
- Dependabot updates npm and Actions quarterly.

## What the current page looks like

Checked in Chromium at 1280px (desktop) and 390px (phone). The page is unstyled
browser defaults:

- **Desktop:** the intro paragraph runs the full 1280px width (~200 characters
  per line, well past a comfortable 60–80). The table has no borders, zebra
  striping or padding, and sits in the left half of the screen.
- **Phone:** no horizontal scroll, which is good. But body text sits 8px from the
  screen edge, and long file-name links such as
  `2025-Alphabet-UK-TAX-Strategy-Google-Docs.pdf` wrap mid-word and dominate the
  table.
- **Link text is mostly file names** (`uk-tax-policy.pdf`, `UK-Tax_Strategy.pdf`).
  These don't tell a reader or a screen reader what the link is. They also don't
  say whether the link opens a PDF or a web page.
- There's no way to search, sort or filter the table. That's fine at 20 rows, but
  it won't scale.

## Priorities at a glance

| # | Idea | Impact | Effort | Main files |
|---|------|--------|--------|------------|
| 1 | Automated link checking in CI and on a schedule | High | Low | new `.github/workflows/check_links.yaml`, new `scripts/check-links.mjs` |
| 2 | Base stylesheet: readable width, styled table, mobile cards | High | Low | `website/layouts/default.njk`, new `website/assets/site.css`, `website/.eleventy.js` |
| 3 | Richer data columns (year, format, last checked, sector, HQ country) | High | Medium | CSV, `website/index.html`, workflows |
| 4 | Client-side search + sortable columns | Medium–High | Low | `website/index.html`, new `website/assets/table.js` |
| 5 | CSV validation in CI (schema, duplicates, URL format, sort order) | Medium–High | Low | new `scripts/validate-csv.mjs`, `.github/workflows/sort_data.yaml` |
| 6 | Accessible, descriptive link text and format badges | Medium | Low | `website/index.html` (+ CSV column from #3) |
| 7 | SEO and sharing metadata, plus a correct 404 | Medium | Low | `website/layouts/default.njk`, `website/404.md`, new `website/robots.txt`, sitemap template |
| 8 | Contributor workflow: CONTRIBUTING, PR template, issue form | Medium | Low | new `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/add-statement.yml`, `README.md` |
| 9 | Filters by sector / index membership / HQ country | Medium | Medium | `website/index.html`, `website/assets/table.js` |
| 10 | Archived copies (Wayback Machine) as a fallback link | Medium | Medium | CSV, link-check script |
| 11 | Downloadable data (CSV/JSON) and a "data last updated" stamp | Low–Medium | Low | new `website/data.json.njk`, passthrough copy in `.eleventy.js` |
| 12 | Per-company pages | Low–Medium | Medium | new `website/company.njk` (pagination) |
| 13 | Fix the sort workflow's edge cases | Low–Medium | Low | `.github/workflows/sort_data.yaml` |

Suggested order: start with **1, 2, 5, 6, 7 and 8**. They're all low effort,
need no new data, and make every later change safer. Then do **3**, which
unlocks **4, 9 and 10**.

---

## 1. Automated link checking (High impact / Low effort)

**Why:** Link rot is the site's main failure mode. PR #79 already had to "fix
broken/outdated links" by hand. Several URLs point at CDNs or IR platforms
(`q4cdn.com`, `gcs-web.com/static-files/<uuid>`) that change when companies
publish a new year's statement.

**Sketch:**
- `scripts/check-links.mjs` reads the CSV and sends a `HEAD` request to each URL,
  falling back to `GET` when a server rejects `HEAD`. It follows redirects, uses a
  short timeout and a normal User-Agent, and limits concurrency to about 4. It
  outputs a Markdown table of failures (status, final URL, redirect chain).
- `.github/workflows/check_links.yaml`:
  - `on: pull_request` with `paths: website/_data/**`. Check only the rows the PR
    changed (diff against the base branch) and fail the check on 4xx/5xx.
  - `on: schedule` (weekly) and `workflow_dispatch`: check every row, and open
    or update a single "Broken links" issue rather than failing a build.
- Treat 403 and 429 as warnings, not failures. Some corporate sites block
  datacentre IPs.
- Alternative with less custom code: run [`lychee`](https://github.com/lycheeverse/lychee-action)
  against the built `_site/index.html`. It gives less control over per-row
  reporting, but is very little to maintain.

**Files:** new `scripts/check-links.mjs`, new `.github/workflows/check_links.yaml`.

## 2. Base stylesheet and mobile layout (High / Low)

**Why:** The page is unstyled, so it reads as unfinished. A small stylesheet
fixes line length, table readability and phone layout, with no framework
needed.

**Sketch:**
- `website/assets/site.css` (~100 lines), added via
  `eleventyConfig.addPassthroughCopy("assets")` and linked from `default.njk`.
- `main { max-width: 72ch; margin-inline: auto; padding-inline: 1rem; }` and a
  system font stack with `line-height: 1.5`.
- Table: `border-collapse`, cell padding, header bottom border, zebra rows,
  `position: sticky` header, and `overflow-wrap: anywhere` on the link column.
- Below about 600px, turn each row into a card: hide the `thead` from view (keep
  it for screen readers) and show the company name in bold above its link. Or
  keep the table but drop the file-name text (see #6), so the two columns fit.
- Colour tokens on `:root` plus `@media (prefers-color-scheme: dark)`.
- Add a header (site title) and a footer: repo link, licence, "data last
  updated".

**Files:** `website/layouts/default.njk`, `website/.eleventy.js`, new
`website/assets/site.css`.

## 3. Richer data columns (High / Medium)

**Why:** Today the site only holds links. A few extra columns let it answer
questions like "which statements are current?", "which banks publish one?" and
"is this a UK-specific statement or a global tax policy?". Note that NVIDIA's
`global-tax-principles.pdf` and Eli Lilly's "Tax principles" may not be
Schedule 19 statements as such.

**Proposed columns** (keep existing column names so nothing breaks):

| Column | Example | How filled |
|--------|---------|-----------|
| `Statement Year` | `2025` | Manual: financial year the statement covers, if stated |
| `Format` | `PDF` / `HTML` | Auto-derived from URL or `Content-Type` by the link checker |
| `Scope` | `UK` / `Global` | Manual: UK-specific Schedule 19 statement vs. global policy |
| `Sector` | `Banking` | Manual: short fixed list (e.g. GICS sector names) |
| `HQ Country` | `US` | Manual: ISO code. Useful because the list is mostly non-UK multinationals |
| `Index` | `S&P 500; FTSE 100` | Manual, optional: semicolon-separated |
| `Last Checked` | `2026-11-01` | Written by the scheduled link-check job (#1) |
| `Archive URL` | `https://web.archive.org/...` | See #10 |

**Sketch:**
- Add the columns with blanks first, then fill them in over time. The template
  should show "—" for a blank cell.
- Keep `Last Checked` out of the CSV if you don't want bot commits. The
  scheduled job could write `website/_data/link_status.json` instead, which the
  template joins on `Statement URL`.
- Show `Year`, `Sector` and `Format` as table columns. Put the rest in
  `data-*` attributes for filtering (#9).

**Files:** `website/_data/tax_strategy_statement.csv`, `website/index.html`,
optionally new `website/_data/link_status.json`, `scripts/validate-csv.mjs` (#5).

## 4. Client-side search and sortable columns (Medium–High / Low)

**Why:** This matters once the list grows past one screen, and costs about 60
lines of plain JavaScript with no dependencies.

**Sketch:**
- Above the table, add `<label for="q">Search companies</label><input id="q" type="search">`.
  On `input`, hide rows whose text doesn't match, and update a live region with
  the count ("Showing 4 of 20").
- Make each column header a `<button>` inside the `<th>`. Clicking it sorts
  rows with `localeCompare` and sets `aria-sort` on the `<th>`.
- Progressive enhancement: the table renders fully without JS, and the script
  only adds behaviour.
- Optional: store the search in `?q=` so filtered views can be linked to.

**Files:** `website/index.html`, new `website/assets/table.js`,
`website/.eleventy.js` (passthrough).

## 5. CSV validation in CI (Medium–High / Low)

**Why:** The CSV is edited by hand in GitHub's web editor. A malformed row (an
unquoted comma, a missing URL, a duplicate company) currently fails silently,
or breaks the build after merge.

**Sketch:** `scripts/validate-csv.mjs`, using the `csv-parse` dependency the
project already has. It checks:
- The header matches exactly.
- Every row has all required fields, with no leading or trailing whitespace.
- `Statement URL` is `https://` and parses with `new URL()`.
- No duplicate URLs, and no duplicate company names (or allow duplicates
  explicitly, for groups with several UK entities).
- Rows are sorted case-insensitively by company name, so the separate sort
  workflow can just fail with a helpful message instead of pushing commits (see
  #13).
- Once #3 lands: `Statement Year` is a 4-digit year, and `Sector` and `Format`
  are from the allowed lists.

Run it as an `npm test` script (`"test": "node ../scripts/validate-csv.mjs"`,
replacing the current placeholder) and as a step in a PR workflow, together
with `npx @11ty/eleventy` so build failures show up before merge.

**Files:** new `scripts/validate-csv.mjs`, `website/package.json` (`test`
script), `.github/workflows/sort_data.yaml` (or a new `ci.yaml`).

## 6. Descriptive link text and format badges (Medium / Low)

**Why:** File names as link text fail WCAG 2.4.4 (Link Purpose) in spirit.
Near-identical names such as `uk-tax-strategy.pdf` (AtkinsRéalis) and `UK-Tax-Strategy.pdf` (Restaurant Brands International) say nothing about whose statement it is. Readers also can't
tell that a link opens a PDF.

**Sketch:**
- Link text becomes "`{Company}` UK tax strategy" (or "`{Company}` tax
  principles" when `Scope` is Global), plus the year when known.
- Show the original file name, if wanted, as small muted text, or drop it.
- Add a small `PDF` / `Web page` badge from the `Format` column, or infer it
  with a Nunjucks filter for now: `url.endsWith('.pdf')`.
- Add `<caption>` to the table, `scope="col"` on headers, and
  `rel="noopener"` on links. Don't add `target="_blank"`: let users choose.
- Add a "skip to table" link, and check the focus outline is visible once
  styles land.

**Files:** `website/index.html`, `website/.eleventy.js` (optional filter).

## 7. SEO, sharing metadata and a correct 404 (Medium / Low)

**Why:** Pages currently have only a `<title>`. Search results and link
previews get no description.

**Sketch:**
- In `default.njk`: `<meta name="description">`, a canonical link, Open Graph
  and Twitter tags (`og:title`, `og:description`, `og:type=website`), a favicon
  (an inline SVG data URI is enough) and `<meta name="theme-color">`. Read
  `description` from front matter with a site-wide default in
  `website/_data/site.json`.
- Optional JSON-LD `Dataset` markup describing the CSV, which helps Google
  Dataset Search.
- `website/404.md` has no `permalink`, so Eleventy writes it to
  `/404/index.html`. Most static hosts (GitHub Pages, Netlify, Cloudflare Pages)
  look for `/404.html`. Add `permalink: 404.html` and `eleventyExcludeFromCollections: true`.
- Add `sitemap.xml` (a small Nunjucks template) and `robots.txt`.
- Rename the "Sample Statements" heading to something more specific, such as
  "Published statements from large multinationals", and add a short "what this
  list is / isn't" note: not exhaustive, links go to company sites, and the
  date of the last check.

**Files:** `website/layouts/default.njk`, `website/404.md`, new
`website/_data/site.json`, new `website/sitemap.xml.njk`, new `website/robots.txt`,
`website/.eleventy.js` (passthrough for robots/favicon).

## 8. Contributor workflow (Medium / Low)

**Why:** Most changes are "add a company" PRs. Making that easy, and
consistent, is the main way the dataset grows.

**Sketch:**
- `CONTRIBUTING.md`: how to add a row (column meanings, quoting rules, sort
  order is automatic, prefer the most recent UK statement, prefer a stable
  landing page over a dated PDF when both exist) and how to build locally
  (`cd website && npm ci && npx @11ty/eleventy --serve`).
- `.github/ISSUE_TEMPLATE/add-statement.yml`: a GitHub issue form with fields
  for company, URL and year, so non-developers can suggest additions.
- `.github/PULL_REQUEST_TEMPLATE.md`: a checklist (link opens, statement is
  UK-specific, row sorted, CI green).
- Expand `README.md` with a link to the live site, the data licence and the
  build commands.
- Add `"scripts": { "build": "eleventy", "start": "eleventy --serve" }` to
  `website/package.json`, so contributors don't need to know the npx incantation.

**Files:** new `CONTRIBUTING.md`, new `.github/ISSUE_TEMPLATE/add-statement.yml`,
new `.github/PULL_REQUEST_TEMPLATE.md`, `README.md`, `website/package.json`.

## 9. Filters by sector, index or HQ country (Medium / Medium)

**Why:** This is useful once #3 exists, for comparing statements within an
industry (for example, all the banks).

**Sketch:** Render `<select>` filters (or chip toggles) from the distinct values
in the data at build time. Rows carry `data-sector`, `data-country` and
`data-index`. Reuse the #4 script to combine the filters with the text search.
Add counts per option ("Banking (4)"). This only depends on #3 and #4.

**Files:** `website/index.html`, `website/assets/table.js`.

## 10. Archived copies as a fallback (Medium / Medium)

**Why:** Statements are replaced yearly, and older ones disappear. That's a
loss for anyone comparing approaches over time.

**Sketch:** In the scheduled link-check job, call the Wayback Machine
"Save Page Now" endpoint for any URL without a recent snapshot. Write the
snapshot URL to `Archive URL` (or to `link_status.json`). Show a small
"archived copy" link next to each statement, prominently when the live link is
failing. Respect rate limits: a handful of saves per run.

**Files:** `scripts/check-links.mjs`, CSV or `website/_data/link_status.json`,
`website/index.html`.

## 11. Downloadable data and "last updated" (Low–Medium / Low)

**Sketch:**
- Passthrough-copy the CSV to `/tax_strategy_statement.csv`, and add
  `website/data.json.njk` with `permalink: data.json` that dumps the parsed rows
  (`{{ tax_strategy_statement | dump | safe }}`). Link both in the footer.
- "Data last updated": take the date of the CSV's last git commit in a JS data
  file (`website/_data/build.js` running `git log -1 --format=%cs -- _data/...`),
  falling back to the build date.

**Files:** `website/.eleventy.js`, new `website/data.json.njk`, new
`website/_data/build.js`, `website/layouts/default.njk`.

## 12. Per-company pages (Low–Medium / Medium)

**Why:** Gives each company its own linkable and indexable page. That's
mainly an SEO win, plus a place to hold history (several years of statements)
and notes later.

**Sketch:** Use Eleventy pagination over the CSV with `size: 1` and
`permalink: /company/{{ row["Company Name"] | slugify }}/`. Only worth doing
once rows carry more than a link, or when keeping several years per company
(the CSV would then need one row per company-year).

**Files:** new `website/company.njk`, `website/index.html` (link company
names).

## 13. Sort workflow edge cases (Low–Medium / Low)

Issues observed in `.github/workflows/sort_data.yaml`:

- **Fork PRs:** `ref: ${{ github.head_ref }}` with `git push` fails for PRs
  from forks. The `GITHUB_TOKEN` can't push to a fork, and the checkout may
  not even find the branch. Outside contributors get a red check they can't
  fix.
- **Locale and case:** `sort` output depends on the runner locale (`C` vs
  `en_US.UTF-8`), so lowercase-first or accented names (`AtkinsRéalis`)
  may sort differently locally and in CI. Use `LC_ALL=C sort -f`, or better,
  sort in Node with `localeCompare` inside the validation script (#5).
- **Quoted fields:** a line-based `sort` breaks if a field ever contains a
  newline inside quotes.
- **No permissions block:** add `permissions: contents: write` explicitly
  (and nothing more).

**Suggestion:** Replace "sort and push" with "validate and fail with a
copy-pasteable fix" from #5. Keep auto-sorting only for same-repo branches
(`if: github.event.pull_request.head.repo.full_name == github.repository`).

**Files:** `.github/workflows/sort_data.yaml`, `scripts/validate-csv.mjs`.

---

## Smaller polish items

- Expand "Read More" with HMRC's own guidance page, the legislation, and the
  UK government's consultation responses on tax transparency. Today it has
  one item, which is Australian.
- Add an "Edit this list on GitHub" link pointing at the CSV.
- Add `lang="en-GB"` instead of `en`, since the content is UK-specific.
- Pin Node in CI with `actions/setup-node` and a `.nvmrc`, so builds are
  reproducible.
- No deploy workflow is in the repo, so the host is configured outside
  GitHub. A short note in the README on where and how the site deploys
  would help maintainers.

## Notes on how this was researched

- I read every file in the repo, the git history of the workflows, and the
  CSV.
- I couldn't run `npm install` in the research environment because the npm
  registry was blocked by network policy. To capture screenshots, I rendered
  `index.html` into `default.njk` with a small stand-in script that does the
  same substitution as the templates, then viewed it in Chromium at 1280px
  and 390px. I didn't check the live site or the live links.
