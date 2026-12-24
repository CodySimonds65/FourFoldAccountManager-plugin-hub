# Plugin submission rules

Follow the [listing steps](README.md#list-a-plugin) or [update steps](README.md#update-a-plugin). Each pull request must change only your plugin’s entry. The automated check runs after maintainer approval. See its summary for errors.

## Hub entry

- Name the file `plugins/<id>.json`. Match the `id` in `plugin.json` exactly.
- Use `https://github.com/owner/repo` for `repository`. Omit trailing slashes, `.git` and branch paths.
- Pin `commit` to the full 40-character lowercase commit ID. Branches and tags can move.
- Omit `path` for a plugin at the repository root. For a subfolder, use up to 200 characters with forward slashes between folders. Each folder name can contain letters, digits, dots, underscores and hyphens. Avoid trailing slashes and `.` or `..` components.
- Use three numeric parts for `version`, each at most 2147483647. Updates must increase it. For example, `1.10.0` follows `1.9.0`.

## Package limits

| Scope | Limit |
| --- | --- |
| Whole public repository | 50 MB compressed, 200 MB unpacked, 20,000 files |
| Path depth | 63 components including the file name |
| Plugin package | 5 MB total, 500 files |

The hub packages `plugin.json` and all supported files in the plugin folder and its subfolders, even unused files. Supported extensions are `.html .js .mjs .css .json .txt .png .jpg .jpeg .gif .svg .webp .woff2`.

Keep tests and screenshots outside the plugin folder or in a dot-prefixed folder. The hub skips dot-prefixed files and folders, symlinks and paths containing a backslash or colon.

Match the case of every file name in `panel`, `icon`, `path` and page references. Checks run on Linux. For Windows compatibility, avoid names that differ only by case, end in a space or dot, contain control characters or `< > " | ? *`, or use device names like `con`, `prn`, `aux`, `nul`, `com0`–`com9` or `lpt0`–`lpt9`, even before an extension.

## Permissions and secrets

Declare only the sites your plugin needs in `plugin.json`. For unrestricted web access, declare `"anySite": true` there and explain why in your pull request. Only maintainers can grant it in the hub entry.

The secret scan covers the entire repository at the submitted commit. Revoke any exposed key and remove it from the code. For a confirmed false positive, add a `gitleaks:allow` comment on that line and explain it in the pull request.

## After review

A merge publishes the package and [catalog](https://github.com/CodySimonds65/FourFoldAccountManager-plugin-hub/releases/tag/catalog). The manager verifies the package size and SHA-256 before installing. If maintainers withdraw a plugin, they record the reason in [removed.json](removed.json) so the manager can disable it and explain why.
