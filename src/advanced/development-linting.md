# Advanced Competency 3: Development — Linting

**Artifact:** [`linting` branch](https://github.com/grinnell-csc324-fall-2026/recycling/tree/linting)

Key files:

- `recycle-api/grinncycleFrontEnd/.oxlintrc.json`
- `.github/workflows/ci.yml`
- `recycle-api/grinncycleFrontEnd/README.md` (Linting section)
- `semgrep-rules/` and `scripts/semgrep.sh` ([`ui-update-evaluation-feedback` branch](https://github.com/grinnell-csc324-fall-2026/recycling/tree/ui-update-evaluation-feedback/semgrep-rules))

## Context and purpose

The goal was to make linting part of the workflow:

- **Rules chosen for the problems this project actually has:** hook-dependency rules for our data loading in `useEffect`, list-key rules for our results and centers lists, accessibility rules for our screen-reader goal, `no-any` to protect our TypeScript conversion, and no `.only` so CI always runs every test.
- **Checks at every stage:** in the editor, on the command line, and in CI on every pull request.
- **Documentation** so teammates understand and trust the rules.

Because our project uses TypeScript, Python (FastAPI), and SQLAlchemy, I also wanted a linting tool that could check for semantic problems across all the languages we use. What I found particularly useful about **Semgrep** is that it not only supports multiple languages, but also lets us write our own rules based on the structure of our code. With the help of Claude, I created Semgrep rules for our code:

- **`hardcoded-password-default`:** Prevents developers from accidentally putting sensitive information, such as database passwords, directly in the code.
- **`sql-built-from-strings`:** Prevents unsafe ways of building SQL queries that could introduce security vulnerabilities.
- **`cors-allow-everyone`:** Prevents configuring the back end to allow requests from any website.
- **`visually-hidden-leading-space`:** Ensures visually hidden text is properly separated from visible text so screen readers read it correctly.

These were mostly made for security purposes.

## Evidence of advanced mastery

There were several rules I wanted for the project. AI helped me configure seven oxlint plugins, with rules selected by the risks in our code:

- **React:** Ensures hooks are used properly, dependencies are included, and components in lists have keys.
- **Accessibility:** Alt text, keyboard access for clickable elements, and valid ARIA. This supports our screen-reader work (Keely's), so people using screen readers get alt text for images they can't see.
- **TypeScript:** Prevents unused variables and unnecessary imports.
- **Basic grammar/syntax.**

I also configured different rules for test files, because some rules that apply to application code are not necessary for tests. I also implemented Semgrep as a second linting tool (see above).

## My contribution

With the help of AI, I implemented linting, and the new rules reported 19 problems in existing code that I had to fix:

- In `index.tsx`, we used `document.getElementById('root')!`, which assumes the root element always exists. I replaced this with an explicit check that gives a clear error message if the element cannot be found.
- In `FocusOnNavigate`, the linter flagged `pathname` as an unnecessary `useEffect` dependency. Keely included this dependency on purpose so screen-reader focus updates whenever the user navigates to a different page, so I disabled the rule there.
- The other 17 were fixed with linting rule changes, as AI said the errors conflicted with intentional implementation decisions in our project (mostly because we had to make it accessible for blind users).

The accessibility code the linter checks (e.g. `role="list"` and `FocusOnNavigate`) was written by Keely. I made sure the linter protected those decisions rather than undoing them.

## Reflection

One trade-off with Semgrep is that the custom rules depend on the patterns I define. For example, although my SQL rule can detect certain ways of building SQL queries from strings, it may not detect more complicated cases where a query is built across multiple variables.

One trade-off of using Oxlint was that not everything it flagged was a problem in our code. I had to go through each finding and decide whether it was an actual issue or whether the rule was appropriate for our project. This took initial effort, but it helped me find patterns and future issues.

Since I disabled or modified several rules based on the needs of our project, documenting my reasoning helps other developers understand these decisions.

Before this project, I thought of linting as a way to keep code consistent. Now I see how static analysis can also address security, accessibility, and other issues that traditional testing may not catch.
