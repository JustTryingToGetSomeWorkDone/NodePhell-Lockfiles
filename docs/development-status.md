# Collection integration checkpoint — 2026-11-30

## Published checkpoint — 2026-12-02

NodePhell's implementation was pushed as `861bcbd`; the collection policy and
workflow were pushed as `81c9203`. All 324 unit tests passed before publication,
and the actual export command generated the packet successfully in a temporary
collection. Existing application profiles and dependency locks were preserved.
No new release or tag was created.

The [first updated hosted run](https://github.com/JustTryingToGetSomeWorkDone/NodePhell-Lockfiles/actions/runs/46810226768)
passed the three checkout steps and catalogue validation. The audit step exited
2, leaving the overall job red for the unresolved review queue; this is not an
application-compatibility failure. Its summary step completed successfully.
The follow-up reporting change makes missing reports fail explicitly and adds
result counts to check annotations. Its local shell smoke check passed both
report-present and report-missing cases.

Public GitHub metadata confirms `main` is currently unprotected. Changing its
merge rules requires authenticated GitHub settings access, which is not
configured in this environment. See the [settings checklist](source-review.md#merge-rule-settings).
Current hosted details are also recorded in
[NodePhell's handoff](https://github.com/JustTryingToGetSomeWorkDone/NodePhell/blob/main/docs/development-status.md).
Do not clear this queue with automatic approvals, change upstream dependency
chains, or publish a release merely to turn the check green.

## Local source-review additions — 2026-12-02

The collection now has an empty maintainer-controlled `source-policy.toml`,
CODEOWNERS, and a source-audit CI step using the pull request base policy.
Every merge still requires human review. Exact external sources, source
builds, and supplied support files are queued rather than automatically
trusted. See [source review](source-review.md).

NodePhell's 319 unit tests pass. An offline audit of these three configurations
returned 22 needs-review and 127 verification-pending findings; no source was
approved and no package was downloaded. A subsequent live metadata audit
verified all 127 PyPI artifacts and returned 27 needs-review findings, including
five package release advisory reports. No pending verifications or rejected
sources were reported. Applicability of those advisories, external source
review remained outstanding at this stage; the hosted result is recorded above. Existing external sources will
need review before the new CI can pass. Repository rules enforcing owner
review have not been configured by this change. Publication was authorized
on 2026-12-02. Publish the NodePhell command before this CI; unresolved source
findings must remain visible rather than being automatically approved.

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

## ACE-Step advisory inspection — 2026-12-02

The five package-level findings group 62 distinct advisory identities after
alias merging. A static review records platform-specific conditions and
remaining uncertainties, with no approvals granted. Gradio 6.2.0 excludes
fixed Pillow/Starlette versions, and ACE-Step caps Transformers below the
reported fixes. Latest Transformers also conflicts with the locked Diffusers
Hub requirement. A concrete metadata-only candidate and all advisory IDs are
recorded in the [review](reviews/ace-step-advisories-2026-12-02.md).
Existing locks and application files remain unchanged. Subsequent direction
is to preserve the confirmed working profiles and stop researching ACE-Step
migration. Do not resume the proposed compatibility experiment without a new
request; maintaining upstream dependency chains is outside this work.

## Offline export review packets — 2026-12-02

NodePhell now generates contribution-review.json and contribution-review.md
with each export. These gather project metadata, a manifest, exact source
identities, and review findings offline for that configuration. No approvals,
verification cache, or online records are consulted. The reports are
contributor evidence and are not imported as dependency files. Maintainer CI
must regenerate its own audit with the trusted policy. Automatic PR submission
is not implemented. All 324 unit tests pass; temporary exports of JPG_to_PDF
and PCB Timelapse also passed catalogue checks without downloads or changes
to their original metadata and locks. Publication of this checkpoint was
authorized on 2026-12-02; no new release or tag is included. GitHub merge rules
require authenticated account access, which is not currently configured here.
