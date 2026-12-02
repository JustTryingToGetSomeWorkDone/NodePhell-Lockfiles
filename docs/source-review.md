# Source review before inclusion

Export now prepares contribution-review.json and contribution-review.md beside
the README automatically. These contain project metadata, file hashes, and
source findings for the exported configuration. They work offline, grant no
approvals, and are not imported as dependency files. Keep them with the
contribution, but regenerate the maintainer audit independently.

Review findings do not assign responsibility for repairing upstream dependency
chains. Existing application compatibility evidence remains intact; decisions
about publication and source approval are separate from maintaining that
application's dependencies.

Every contribution needs human review before merging. A working application
does not establish that its dependencies are safe to distribute. The source
report helps organize that review; it does not replace it or automatically
merge anything.

From a NodePhell checkout containing the source-review command:

```sh
./bin/nodephell catalogue check /path/to/NodePhell-Lockfiles
./bin/nodephell catalogue audit /path/to/NodePhell-Lockfiles \
  --policy /path/to/trusted/source-policy.toml \
  --report /tmp/source-review.json --markdown /tmp/source-review.md
```

Use a trusted maintainer copy of the policy when inspecting contributions.
The audit checks official PyPI release records against exact artifact names,
URLs, and hashes. Installing through pip is not evidence of PyPI origin.
External indexes, Git sources, runtime downloads, support scripts, source
builds, and unavailable upstream inputs need inspection. No submitted package,
build, script, or Git repository is fetched or executed. Only fixed-origin
PyPI metadata may be retrieved. Offline mode uses fresh cached metadata and
leaves missing evidence pending.

The initial [policy](../source-policy.toml) contains **no approvals**. This also
leaves existing external sources awaiting review. Record an exact report ID
and a reason only after inspection; do not approve an entire hosting service.
Changed commits, artifacts, and supplied file content require new decisions.
Rejected and verification-pending findings cannot be approved away. Status 2
means unresolved findings remain. Status 0 still requires human merge review.

CI uses the pull request's base revision for the approval policy, so the
contribution cannot approve itself. Policy updates need separate review and
acceptance on the base branch before updating and rechecking a contribution.
The outstanding queue appears in the Actions job summary. The workflow runs
with read-only permissions and does not execute contributed application code.

The [owner file](../.github/CODEOWNERS) must be paired with repository rules
requiring owner approval and successful checks, including approval after new
changes. The file alone does not enforce this. Policy, workflow, and owner
changes also require review. These repository settings have not been changed
as part of this local implementation.

Origin checks cannot prove the absence of malware or whether each dependency
is needed. Inspect names, upstream identity, the diff, and all support code.
Do not run unreviewed builds just to validate a contribution. There is no
promise of immediate acceptance or a queue-processing deadline.

The [full command and policy guide](https://github.com/JustTryingToGetSomeWorkDone/NodePhell/blob/main/docs/source-review.md)
documents exact identities, limits, caching, and the review workflow. The
implementation has local unit and offline validation. A live metadata audit
on 2026-12-02 verified 127 PyPI artifacts and left 27 review findings: 14 external
package artifacts, two interpreters, three source declarations, two support
files, one retained upstream input, and five package release advisory reports.
No pending verifications or rejected sources were reported, and no approvals
were granted. The [updated hosted run](https://github.com/JustTryingToGetSomeWorkDone/NodePhell-Lockfiles/actions/runs/46810226768)
passed checkout and catalogue checks; the audit exited 2 for the unresolved
review queue. Approvals remain outstanding. The reporting follow-up adds the
counts to check annotations and fails explicitly if report files are missing.

The [ACE-Step advisory review](reviews/ace-step-advisories-2026-12-02.md)
records the initial static applicability assessment, all advisory identities,
and version conflicts. It grants no approvals or application-compatibility claims.

## Merge-rule settings

At publication on 2026-12-02, GitHub reported that main was unprotected. Open
[branch settings](https://github.com/JustTryingToGetSomeWorkDone/NodePhell-Lockfiles/settings/branches)
and create a protection rule for `main` with:

- Require a pull request before merging and one approving review.
- Require review from code owners.
- Dismiss stale approvals when new changes are pushed.
- Require the `check` status from GitHub Actions before merging.

These settings are not enabled by committing CODEOWNERS. Enabling them needs
owner/admin account access. With one maintainer, plan a maintenance route or a
second reviewer before disabling administrator bypass; authors cannot approve
their own pull requests. See [GitHub's branch protection guide](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
