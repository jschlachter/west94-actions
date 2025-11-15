# Action Template

This directory contains a small template for creating reusable GitHub Actions. It's written as a composite action so you can use it without building or packaging code.

Quick notes:

- Path: `./action-template`
- Type: composite action
- Purpose: Demonstrates inputs, outputs, shell steps, and setting an output via `$GITHUB_OUTPUT`.

## Inputs

- `message` (optional) — a string to transform. Default: `"Hello from action-template"`.
- `uppercase` (optional) — set to `true` to convert the message to uppercase; otherwise it will be converted to lowercase.

## Outputs

- `transformed-message` — the action's resulting string.

## Example usage

See `examples/workflow.yml` for a complete example showing how to call the action from a repository workflow.

## How to use this template

1. Copy or rename this folder to start a new action (for example, `my-new-action/`).
2. Edit `action.yml` to change inputs/outputs and add/remove steps.
3. Add any extra files you need (scripts, Dockerfile, Node code, etc.).
4. Update this `README.md` with usage examples and publish.

## License

Add a `LICENSE` file at the repo root or inside this directory if you want to attach a license to the template.
