# Translation Diff Check

Review changed `next-intl` JSON messages in Claude Code before you merge. Catch new missing translations and mismatched ICU arguments in the current branch.

## Run an audit

Open Claude Code in your Git repository and run the audit command.

```text
/translation-diff-check:check
```

The audit compares the committed `HEAD` snapshot with its merge base. By default it uses the local default branch reference, the `messages/` directory, and `en.json` as the source catalog. For a different base, source language, or catalog location, pass the corresponding option.

```text
/translation-diff-check:check --base origin/develop --source en-US --messages apps/storefront/messages
```

For a PR targeting a release branch, select its local remote-tracking ref.

```text
/translation-diff-check:check --base origin/release/2.x
```

To try a local copy, start Claude Code in the repository you want to inspect.

```sh
claude --plugin-dir "/path/to/Translation_Diff_Check"
```

For Claude Directory, point the submission at the GitHub repository root.

## Example report

| Locale | Key | File | New issue |
| --- | --- | --- | --- |
| `de` | `checkout.pay` | `messages/de.json` | Missing key added to the source catalog |
| `fr` | `cart.items` | `messages/fr.json` | Missing ICU argument `{count}` |

The audit checks nested JSON string messages and compares argument names across locales. A change in plural categories can be valid for the target language. Commit translation changes before auditing so they are included in the branch snapshot.

## Data and permissions

The skill reads committed translation catalogs through local Git commands and shows the report in the current Claude Code session. It performs a read-only review. See the [Privacy Policy](PRIVACY.md) for how audit data is handled.

## License

MIT. See [LICENSE](LICENSE).
