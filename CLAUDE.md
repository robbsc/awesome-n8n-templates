# CLAUDE.md

Guidance for Claude Code (and similar AI assistants) working in this repository.

## Repository purpose

`awesome-n8n-templates` is a **content repository**, not a software project. It curates ready-to-import workflow templates for [n8n](https://n8n.io). Each template is a single `.json` file exported from n8n; users download it and import it into their own n8n instance.

There is no application to build, no package to install, and no runtime code in this repo. Almost all "work" here is content curation: adding/renaming/categorising JSON files and keeping the two README indexes in sync.

## Layout

```
.
├── README.md            # English index — table-of-contents for every template, grouped by category
├── README-zh.md         # Chinese mirror of README.md (must be kept in sync)
├── img/                 # Images used by the READMEs (e.g. n8n.png)
├── .github/workflows/
│   └── validate-workflows.yml   # CI: validates JSON workflows + builds visualizations
└── <Category>/          # One directory per category, each containing *.json templates
    └── *.json
```

### Categories (top-level directories)

Each top-level directory is a category. Approximate template counts as of this writing:

| Directory                              | Templates |
|----------------------------------------|-----------|
| `OpenAI_and_LLMs/`                     | ~81       |
| `AI_Research_RAG_and_Data_Analysis/`   | ~40       |
| `Other_Integrations_and_Use_Cases/`    | ~29       |
| `Telegram/`                            | ~21       |
| `Gmail_and_Email_Automation/`          | ~20       |
| `PDF_and_Document_Processing/`         | ~17       |
| `Google_Drive_and_Google_Sheets/`      | ~17       |
| `Notion/`                              | ~10       |
| `Instagram_Twitter_Social_Media/`      | ~10       |
| `Slack/`                               | ~9        |
| `WordPress/`                           | ~6        |
| `Database_and_Storage/`                | ~5        |
| `Airtable/`                            | ~5        |
| `WhatsApp/`                            | ~4        |
| `HR_and_Recruitment/`                  | ~4        |
| `Forms_and_Surveys/`                   | ~3        |
| `Discord/`                             | ~3        |
| `devops/`                              | ~2        |
| `Other/`                               | ~1        |

There is also one stray template at the repo root (`AI product imagines.json`); leave it where it is unless you are explicitly asked to move it.

## What a template file looks like

A template is the raw export of an n8n workflow — a JSON object with at minimum:

- `name` — workflow name shown in n8n
- `nodes` — array of node definitions (each with `id`, `name`, `type` like `n8n-nodes-base.webhook`, `position`, `parameters`, `typeVersion`)
- `connections` — graph edges between nodes
- usually also `meta`, `tags`, `pinData`, `settings`, `versionId`

Do **not** hand-author or restructure these JSON files. They are meant to round-trip through n8n's import/export. If a template needs fixing, the safe operations are:

- renaming the file
- moving it to a different category directory
- replacing it wholesale with a new export from n8n
- deleting it

Editing the JSON directly is reserved for surgical fixes (e.g. removing an obvious credential id) and should be done carefully — malformed JSON will fail CI.

## File naming conventions

- File extension is always `.json`.
- Filenames may contain spaces and most punctuation, but **avoid** characters that break shell tooling: `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|`. Apostrophes (`'`) are typically replaced with `_` (see e.g. `OpenAIs` instead of `OpenAI's`, `Children_s` instead of `Children's`).
- Emojis in filenames are tolerated (existing files use them) but make URL-encoding and grepping harder — prefer plain ASCII when adding new templates.
- The filename should match (or closely match) the workflow's `name` field inside the JSON.

## READMEs are the index — keep them in sync

`README.md` and `README-zh.md` each contain a section per category, formatted as a Markdown table:

```markdown
### <Category Name>

| Title | Description | Department | Link |
|-------|-------------|------------|------|
| <Workflow title> | <one-sentence description> | <Ops/Support/Marketing/...> | [Link to Template](<Category>/<URL-encoded filename>.json) |
```

When you add, rename, move, or delete a template, you **must** update both README files:

1. Add/update/remove the row in the matching category table.
2. The `Link` column points to the file with spaces URL-encoded as `%20` (and other special chars encoded similarly). Example: `Telegram/Chat%20with%20OpenAIs%20GPT%20via%20a%20simple%20Telegram%20Bot.json`.
3. The `Department` column is one of the loose tags already in use: `Ops`, `Support`, `Marketing`, `Sales`, `Engineering`, `HR`, `Security`, `Executive`, `Customer Support/Marketing`, `Marketing/Content`, etc. Reuse an existing tag instead of inventing new ones.
4. `README-zh.md` should mirror the structure exactly; translate the title and description to Chinese but keep the `Link` path identical.

If the user asks you to add a new template, the default workflow is: drop the `.json` into the right category dir, then add one row to each README.

## CI / validation

`.github/workflows/validate-workflows.yml` runs on push and pull request against `main`/`master`. It:

1. Sets up Python 3.10.
2. `cd lib && pip install -r requirements.txt && pip install -e .` — installs an external validator package that exposes `n8n-validate` and `n8n-visualize` CLIs.
3. Runs `n8n-validate ..` over every JSON in the repo; the job fails if any workflow is invalid.
4. On success, generates PNG visualizations for each workflow and uploads them as a `workflow-visualizations` artifact, then comments on the PR with the file/visualization counts.

⚠️ **Note for Claude:** the workflow expects a `./lib/` directory containing the validator's Python package, but **`lib/` does not exist in this repository**. CI is therefore expected to fail at the install step on a fresh clone. Do not try to "fix" this by inventing a `lib/` directory or rewriting the workflow unless the user explicitly asks — the workflow file is presumably authored against an upstream/fork that vendors the tool. If a user wants local validation, point them at any standard JSON linter (`python -m json.tool <file>`, `jq . <file>`) for a syntactic check.

## Local checks you can run

There is no test suite, no linter, no formatter configured for this repo. The only useful local checks are:

- **JSON syntactic validity** — `find . -name '*.json' -not -path './.git/*' -print0 | xargs -0 -I{} sh -c 'jq empty "{}" || echo "INVALID: {}"'`
- **Filename hygiene** — make sure new files end in `.json` and live under a category directory.
- **README sync** — grep both READMEs for the new filename to confirm it's been added in both places.

## Conventions when responding to common requests

- **"Add this template"** → place the JSON under the right category, then add a row to both `README.md` and `README-zh.md` (Chinese in the latter). Don't modify the JSON contents beyond removing obvious secrets/credentials.
- **"Categorise this"** → match against the existing top-level directory list above; only create a new category if no existing one fits and the user has agreed.
- **"Fix the README"** → the README is the source of truth users read first; treat it carefully and preserve the existing table structure, Markdown style (no extra columns, consistent capitalisation), and disclaimer block at the top.
- **"Run tests" / "build"** → there is nothing to build or test. Say so.
- **Don't generate `.md` documentation files** unless the user asks — see the global guidance above.

## Disclaimer (relevant context)

Per `README.md`, templates here were collected from the public internet and are **not** authored by this repo's maintainer. When asked about template provenance, copyright, or correctness, repeat that disclaimer rather than guessing — credit goes to the original n8n template authors.
