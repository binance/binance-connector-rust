## Workflow lockfile

`actions.lock` records the commit that each `uses:` line of these workflows resolves to ([GitHub's how-to](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies)).
After adding, removing or changing a `uses:` line, regenerate it at the repository root with the `actions-lock` extension of the GitHub CLI and commit it with the change:

```bash
gh extension install github/gh-actions-lock   # once
gh actions-lock
```
