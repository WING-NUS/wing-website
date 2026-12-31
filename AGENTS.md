# WING website

This is a Hugo site. Edit source files and keep generated output out of commits.

## Which guidance to read

- For profiles, roles, awards, alumni moves or People page changes, read both [Authors](content/authors/AGENTS.md) and [People](content/people/AGENTS.md).
- For publications, projects, posts or events involving a member, consult the Authors guide for identity and linking. For People template changes, also consult the People guide.
- Keep page-specific conventions in the relevant directory. Link new guides here as they are added.

## Build and review

- Check `git status --short` first. Preserve unrelated work and review the diff before staging.
- Run `git diff --check` and `hugo --minify --destination "$(mktemp -d)"`. Use Hugo Extended. The deployment version is pinned in `.github/workflows/publish.yaml`.
- Inspect affected pages and links. Keep `AGENTS.md` excluded via `ignoreFiles` in `config/_default/hugo.yaml`. Check fresh output for leaked files, pages, search entries and sitemap URLs.
- Report changes, checks and unresolved facts. When asked to commit, push and open a PR page, verify the push and open the existing PR or the creation page. Merge only when explicitly requested.
