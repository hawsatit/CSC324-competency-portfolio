# Advanced Competency 3: Development — Linting

**Artifact:** [`linting` branch](https://github.com/grinnell-csc324-fall-2026/recycling/tree/linting)

Key files:

- `recycle-api/grinncycleFrontEnd/.oxlintrc.json`
- `.github/workflows/ci.yml`
- `recycle-api/grinncycleFrontEnd/README.md` (Linting section)

## Context and purpose

The goal was to make linting part of the workflow:

- **Rules chosen for the problems this project actually has:** hook-dependency rules for our data loading in `useEffect`, list-key rules for our results and centers lists, accessibility rules for our screen-reader goal, `no-any` to protect our TypeScript conversion, and no `.only` so CI always runs every test.
- **Checks at every stage:** in the editor, on the command line, and in CI on every pull request.
- **Documentation** so teammates understand and trust the rules.

## Evidence of advanced mastery

There were several rules I wanted for the project. AI helped me configure seven oxlint plugins, with rules selected by the risks in our code:

- **React:** Ensures hooks are used properly, dependencies are included, and components in lists have keys.
- **Accessibility:** Alt text, keyboard access for clickable elements, and valid ARIA. This supports our screen-reader work (Keely's), so people using screen readers get alt text for images they can't see.
- **TypeScript:** Prevents unused variables and unnecessary imports.
- **Basic grammar/syntax.**

I also configured different rules for test files, because some rules that apply to application code are not necessary for tests.

## My contribution

With the help of AI, I implemented linting, and the new rules reported 19 problems in existing code that I had to address:

- In `index.tsx`, we used `document.getElementById('root')!`, which assumes the root element always exists. I replaced this with an explicit check that gives a clear error message if the element cannot be found.
- In `FocusOnNavigate`, the linter flagged `pathname` as an unnecessary `useEffect` dependency. Keely included this dependency on purpose so screen-reader focus updates whenever the user navigates to a different page, so I disabled the rule there.
- The other 17 were resolved with linting rule changes, as the errors conflicted with intentional implementation decisions in our project (mostly accessibility for blind users).

The accessibility code the linter checks (e.g. `role="list"` and `FocusOnNavigate`) was written by Keely. I made sure the linter protected those decisions rather than undoing them.

## Reflection

