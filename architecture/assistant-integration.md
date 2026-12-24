# Cross-repository AI instruction integration

Instruction files are discovered in the repository or workspace supported by
each assistant; a central file in `project` is not automatically inherited
when an assistant is opened in another repository.

## Supported mechanisms

- **GitHub Copilot:** GitHub documents root or nested `AGENTS.md` files as
  agent instructions. Repository-wide Copilot instructions for GitHub
  surfaces use `.github/copilot-instructions.md`; feature support varies by
  client and surface. See
  [GitHub's repository-instructions documentation](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions).
- **Google Antigravity:** `AGENTS.md` or `GEMINI.md` can be discovered at the
  workspace folder and parent directories up to the repository root.
  Separate repository checkouts do not inherit this project's file. See
  [Antigravity Rules](https://antigravity.google/docs/rules).
- **Claude Code:** Current Claude Code versions read `AGENTS.md` as project
  instructions when no `CLAUDE.md` is present (if a `CLAUDE.md` exists, it
  takes precedence by default; older versions require `CLAUDE.md`). The file
  must be in the repository/workspace Claude is using; another repository's
  instructions are not implicitly loaded. See
  [Claude Code memory](https://code.claude.com/docs/en/memory).

## Recommended rollout

1. Keep this repository's root `AGENTS.md` as the concise, canonical
   cross-project instruction set.
2. If adopting it in another repository, add a small root `AGENTS.md` there
   with that repository's local rules and a link to this central guide. Do
   not assume a link is automatically fetched; agents must be able to access
   the central repository.
3. Add a short `.github/copilot-instructions.md` adapter where Copilot
   repository-wide instructions on GitHub surfaces are needed. Point it to
   the local `AGENTS.md` for all work in that repository (not only
   architectural tasks), inline any non-negotiable safety or confidentiality
   guardrails for link-blind surfaces, and avoid maintaining a second copy of
   the architecture.
4. Add or update repository-specific guidance with that repository's
   maintainers. Skip extra files where local instructions add no value; do not
   create organization-wide templates unless they provide a clear maintenance
   benefit.

Do not use symlinks or assume a parent directory shared by local checkouts:
contributors and hosted assistants may open a single repository in isolation.
When working inside a local multi-repository workspace where sibling checkouts
exist, an assistant may read the matching local sibling repository for
`https://github.com/spintheweb/<repo>` references instead of fetching over the
network.
Review provider documentation when changing this integration, since discovery
and feature support can vary by surface and evolve over time.
