# Version bump composite action

Detects semantic version bumps from commit messages, creates an annotated git tag (vMAJOR.MINOR.PATCH), pushes it (optional), and adds a CI job summary.

This repository-local composite action wraps the version detection, tagging, and summary steps so your workflows can reuse the logic.

## Requirements
- The workflow using this action must checkout the repository with full history (fetch-depth: 0) so tags and commit history are available.
- The workflow token needs `contents: write` permission to push tags. If your organization restricts the default GITHUB_TOKEN from pushing, use a PAT with push rights.

## Inputs
- `push` (string) — Whether to push the created tag to `origin`.
  - default: `true`
  - accepted values: `'true'`, `'false'`
- `include_summary` (string) — Whether to write a job summary to the Actions step summary.
  - default: `true`
  - accepted values: `'true'`, `'false'`
- `git_user_name` (string) — git user.name used to create the tag.
  - default: `github-actions[bot]`
- `git_user_email` (string) — git user.email used to create the tag.
  - default: `github-actions[bot]@users.noreply.github.com`

## Outputs
- `should_tag` — `true` if a version increment was detected and a tag was (or would be) created.
- `new_version` — the computed new tag (e.g. `v1.2.3`).
- `increment_type` — `major`, `minor`, or `patch`.
- `latest_tag` — the latest semantic tag found before the bump.

## Usage
Add the action to your workflow after checking out the repository. The action is a composite action and uses plain shell scripts internally.

Example (recommended):

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
  with:
    fetch-depth: 0

- name: Version bump (composite)
  id: version
  uses: ./.github/actions/version-bump
  with:
    # only push tags from main (example)
    push: ${{ github.ref == 'refs/heads/main' && 'true' || 'false' }}
```

You can read results from the `version` step outputs:

```yaml
- name: Use version outputs
  run: |
    echo "Should tag: ${{ steps.version.outputs.should_tag }}"
    echo "New version: ${{ steps.version.outputs.new_version }}"
```

## Notes
- The action detects version bumps by scanning commit messages since the last semantic `vX.Y.Z` tag for keywords:
  - major: `breaking`, `break`, `major`
  - minor: `feat`, `feature`, `minor`
  - patch: `fix`, `bugfix`, `patch`
- It's safe to override `push: 'false'` for PR runs or other contexts where you don't want to modify the repo.
- The action creates an annotated tag with a message and attempts to `git push origin <tag>` when `push` is enabled. Ensure branch protections / required checks don't prevent the push.

If you want help adding examples for release branches (e.g. `release/*`) or using a PAT for pushing tags, tell me which branch names or scopes you prefer and I can add examples or a small snippet to set that up.
