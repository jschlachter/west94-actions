# get-checkout-ref

A small composite action to determine the correct Git ref to checkout for CI workflows.

What it does
- For pull request events:
  - If the PR is merged -> returns the target branch ref (e.g. `refs/heads/main`).
  - If the PR is not merged -> returns the PR head commit SHA (works even if branch was deleted).
- For non-PR events (push, manual, etc.) -> returns `github.ref`.

Outputs
- `ref` — the ref or commit SHA that downstream steps should checkout. Example values:
  - `refs/heads/main`
  - `refs/heads/feature/xyz`
  - `0123456789abcdef...` (a commit SHA)

Usage

Basic example (in a workflow that uses this action from the repository):

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Determine ref to checkout
        id: get-ref
        uses: ./get-checkout-ref

      - name: Checkout
        uses: actions/checkout@v4
        with:
          ref: ${{ steps.get-ref.outputs.ref }}

      - name: Show current commit
        run: git rev-parse --verify HEAD
```

Notes
- The action uses bash and only depends on built-in runner environment variables.
