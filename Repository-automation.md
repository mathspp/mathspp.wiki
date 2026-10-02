# Repository automation

The repository includes authoring/validation tools that are part of the site's effective custom setup even though Grav does not run them for each request.

## Pre-commit workflow

`.pre-commit-config.yaml` is authoritative for automatic checks. Inspect and install it in the content-editing/deployment environment. It runs repository-local tools to validate metadata and update generated data when their inputs change. Generated outputs must be committed with the source changes that produced them.

## Tools

| Tool/file | Purpose |
| --- | --- |
| `tools/build_blog_graph.py` | Builds `pages/02.blog/graph/blog-graph.json` from article frontmatter, taxonomy, routes, and Markdown links. |
| `tools/validate_blog_metadata.py` | Checks blog metadata conventions. |
| `tools/compute_stats.py` | Computes content/site statistics using cache files. |
| `tools/update_main_stats.py` | Updates displayed main statistics. |
| `tools/render_thumbnails.py` | Renders content thumbnails using `thumbnail.template.png` and caches. |
| `tools/stats_cache.json`, `tags_cache.json`, `thumbnails_cache.json` | Cached/generated inputs or state used by tools; preserve until each script is understood/regenerated. |

Run Python tooling through `uv`, as the scripts use PEP 723 metadata or the repository's established uv workflow. Examples:

```sh
uv run tools/build_blog_graph.py --self-test
uv run tools/build_blog_graph.py
uv run tools/validate_blog_metadata.py
```

Use each script's `--help` before running mutation-oriented commands. The detailed graph contract is in [Blog graph](Blog-graph).

## Deployment coupling

Git Sync is configured to commit page, theme, plugin, and language changes made through Grav. That means production may be both a deployment target and a content-authoring source. Before replacing Git Sync, decide which direction is authoritative and ensure Admin edits/media cannot be lost during deploys.

The live server may also have cron, backup, cache-clear, or publishing jobs absent from the empty repository scheduler/backup YAML files. Inventory the server and hosting control panel separately.

## Files not part of the documented production workflow

At audit time the main repository had untracked crawl/replica experiments (`acrawl.py`, `crawl1.py`, `crawl2.py`, `full-site-graph.json`, `graph.html`, `mathspp-replica/`, `test.html`, and `tools/build_site_replica.py`). They may be useful for migration comparison, but they are not treated as established production automation until committed or explicitly adopted.
