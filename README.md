# Commera docs

Developer docs for [Commera](https://github.com/bwhtech/commera), published at [docs.bwh.tech/commera](https://docs.bwh.tech/commera).

## How it works

- Each page is a Markdown file in `docs/<section>/<page>.md`. The file path sets the page URL.
- `docs/.wiki.yml` sets the sidebar: the order of the sections and pages, and the section titles.
- Images go in `docs/images/`. Link to them with a relative path, such as `../images/example.png`.
- Link to another page with a relative path to its file, such as `../plugin-reference/hooks.md`.

When a pull request merges to `main`, the wiki syncs the `docs/` folder. Pages can't be edited in the wiki itself.
