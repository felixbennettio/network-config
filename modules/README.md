# Surge modules

This directory mirrors the 20 remote modules installed in the owner's Surge and their 28 declared script resources. Surge's built-in modules and the unconfigured built-in UniFi plugin are not redistributed.

`SOURCES.json` identifies public module/script origins and records the provenance of the initial copies. The initial module files came from the owner's installed modules; initial scripts came from the owner's successful Surge cache. The original `Oranjekop/Surge-Module` repository currently returns 404 and `kelee.one` script downloads fail in the owner's network. These copies are explicitly cached versions, not a claim that upstream was freshly fetched.

- `upstream/*.sgmodule`: original module snapshots, with original metadata preserved.
- `*.sgmodule`: generated modules whose declared `script-path` dependencies point to the public static mirror (`https://rules.routeforge.zone/`).
- `scripts/*.js`: verified script files, deduplicated by source URL.
- `STATUS.json`: per-source freshness, last successful content timestamp, checksum, and cache fallback reason.

GitHub Actions runs `tools/sync_modules.py` every day at 04:47 UTC+8. It downloads public sources, validates non-empty UTF-8 content, and preserves a verified previous copy when a source is unavailable. A newly introduced dependency without a valid download or existing copy aborts publication. An unavailable source is reported as cached, with a warning in the workflow summary. Unused generated modules and script dependencies are removed. This workflow does not change rule-upstream failure handling.

The VPS periodically pulls `main` from GitHub and publishes the repository files under `https://rules.routeforge.zone/` without authentication.

## Static mirror installation

A module URL has this form:

```text
https://rules.routeforge.zone/modules/Script-Hub.sgmodule
```

Nested script dependencies are rewritten to direct static URLs under `https://rules.routeforge.zone/modules/scripts/`, so no `GitLabToken` or query credentials are required. Existing module arguments such as weather-provider options are retained.

Original module behavior, service API endpoints, and original author/license notices are preserved. Only the declared script download locations change.
