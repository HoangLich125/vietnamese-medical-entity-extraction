# Change and review workflow

Use a separate branch for each change and open a pull request targeting `main`.

1. Start from the latest `main` and create a descriptive branch, for example `docs/readme-update` or `fix/span-alignment`.
2. Make a focused change and check the affected files.
3. Commit and push to that branch. Do not commit directly to `main` or rewrite its history.
4. Open a pull request explaining the change, validation, and limitations.
5. Leave the pull request open for the repository owner to inspect under **Files changed**. An assistant must not merge it without a separate, explicit owner instruction.
6. The owner decides whether to merge or request changes.

## Review and merge are different actions

When an assistant uses the owner's signed-in GitHub account, the resulting pull request is authored by that same account. GitHub does not allow authors to approve their own pull requests. The owner can still inspect the diff and merge manually.

For a single-owner workflow, require a pull request with zero mandatory external approvals. Requiring one approval would need another authorized collaborator. Branch rules do not distinguish an assistant from the owner when both use the same account; the manual-merge convention above is an operating rule, not an identity-based technical restriction.

## Validation scope

- Documentation-only changes do not require a GPU rerun.
- Changes to prompts, model settings, extraction, assertion mapping, or span matching need appropriate validation. Do not present historical outputs as results of changed inference code.
- Keep patient records, credentials, model weights, and private competition data out of commits.
- Mark synthetic examples and historical logs clearly; report only measured quality metrics.

The existing initial publication commits remain in `main`. This workflow applies to subsequent changes and does not retroactively unpublish those commits.
