# Collection integration checkpoint — 2026-11-30

Native NodePhell catalogue support is being pushed as work in progress. No new
NodePhell version or release is being published; the current release remains
0.3.0. Git dependency support is included in the NodePhell checkpoint and has
passed its unit and manual integration checks.

The primary handoff is
[NodePhell's development checkpoint](https://github.com/JustTryingToGetSomeWorkDone/NodePhell/blob/main/docs/development-status.md).
Read it before continuing implementation on another machine. The
[catalogue guide](https://github.com/JustTryingToGetSomeWorkDone/NodePhell/blob/main/docs/catalogue.md)
describes commands and the descriptor/recipe format.

This collection adds `configuration.toml` for both ACE-Step profiles and PCB
Timelapse, a deterministic `catalogue.json`, updated instructions, and a
read-only GitHub Actions check. Dependency locks, requirements, and launcher
contents are preserved. Publication checks currently pass for all three entries.

Contributor-tested working configurations belong in the published collection.
There is no separate validation-status flag. Export generates metadata from
Git, project files, the locked runtime, and optional structured recipes; an LLM
or collection maintainer should not need to reconstruct it from README prose.
Application testing remains the contributor's responsibility.

Push the NodePhell command implementation before this collection: the CI
workflow checks out NodePhell `main` and runs `catalogue check`. It installs no
packages and runs no contributed application code. The first
[hosted run](https://github.com/JustTryingToGetSomeWorkDone/NodePhell-Lockfiles/actions/runs/46384451072)
passed; this was verified on 2026-12-02 along with access to the published
three-entry index. NodePhell's `tests/manual_catalogue.py` subsequently passed
all live retrieval, refresh, caching, offline import, cancellation, and backup
checks on 2026-12-02. Interactive new-file and original-backup browser flows also
passed. The imported PCB Timelapse 1.3.0 renderer subsequently printed help
without import errors, reusing all 13 locked releases on CPython 3.12.15. A new
full video render was not performed. The detailed results are in
[published catalogue validation](https://github.com/JustTryingToGetSomeWorkDone/NodePhell/blob/main/docs/catalogue-validation.md).
The workflow can be made a required repository check through branch rules.

From a NodePhell checkout containing catalogue support:

```sh
./bin/nodephell catalogue check /path/to/NodePhell-Lockfiles
./bin/nodephell catalogue search --refresh --repository https://raw.githubusercontent.com/JustTryingToGetSomeWorkDone/NodePhell-Lockfiles/main
```

The check should pass for three entries; remote search should list them once
the static index is published. Test imports in disposable project copies and
avoid installing large ACE-Step dependencies just to validate file transfer.
After manual changes to configuration files or README files, regenerate the
index with `catalogue build` and run `catalogue check`. Normal `catalogue export`
already regenerates the index. Existing contribution directories are not
overwritten automatically.

Do not tag or release a new NodePhell version until repository support is ready
and release publication has been explicitly authorized. Keep documentation
paths generic and use direct descriptions of confirmed results.
