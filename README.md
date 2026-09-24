# Submit to Directories

An agent skill that helps submit a software product to relevant directories. It starts by asking for the product URL, reads the site and logo, asks which email to use, then works through free listings. It tracks submissions and hands CAPTCHA, sign-in, and verification steps to the user in a shared browser.

The bundled catalog contains 2,823 historical directory records. Its ratings, costs, access methods, and link attributes can change; the agent checks each site before submitting. A listing or backlink does not guarantee a Domain Rating increase.

## Install with npx

List the available skill:

```bash
npx skills add sasuke007/submit-to-directories --list
```

Install it for Codex across projects:

```bash
npx skills add sasuke007/submit-to-directories --skill submit-to-directories -g -a codex
```

For Claude Code, replace `codex` with `claude-code`. The [skills CLI](https://github.com/vercel-labs/skills) supports other agents too.

Then ask your agent: `Use $submit-to-directories to list my product.` It will ask for the URL first.

## Contents

- `skills/submit-to-directories/SKILL.md` — intake, submission, human handoff, and reporting workflow.
- `references/catalog.json` — directory research and historical status.
- `scripts/list_directories.py` — filters the catalog into a candidate queue; requires Python 3.
- `scripts/verify_backlink.sh` — checks a live listing's outbound link; requires Bash and curl.

The browser is operated by the agent's available browser tool. The Python script does not scrape the product website or submit forms.

Local `profile.json` and `runs/` files hold contact details and submission history. They are ignored by Git and should stay private.

## License

MIT. See [LICENSE](LICENSE).
