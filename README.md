# Community plugin hub

[FourFold](https://github.com/CodySimonds65/FourFoldAccountManager) and [Legacy](https://codysimonds65.github.io/LegacyAccountManager-Releases/#plugins) share this catalog. Maintainers review each plugin and every update.

## Install a plugin

Open **Plugins** in your account manager. On Windows, select **Plugin hub**. Find a plugin and choose **Install**. The manager checks for reviewed updates automatically.

## List a plugin

1. Start with the [plugin template](https://github.com/CodySimonds65/FourFoldAccountManager-plugin-template). Test the exact commit in developer mode and push it to a public GitHub repository.
2. Fork this hub. Add `plugins/<id>.json` using the `id` from your plugin’s `plugin.json`.

   ```json
   {
     "repository": "https://github.com/you/your-plugin",
     "commit": "0123456789abcdef0123456789abcdef01234567"
   }
   ```

3. Use the full commit ID from `git rev-parse HEAD`. If the plugin lives in a subfolder, add a `"path": "folder/plugin"` field.
4. Open a pull request that changes only that entry. A maintainer checks the package and reviews the code before merging.

## Update a plugin

Increase `version` in `plugin.json` (for example, `1.2.0` → `1.2.1`), test, commit and push. Open a hub pull request replacing the old `commit` with the new one. Once merged, the hub publishes the update automatically.

Keep `apiVersion` at the [lowest API your plugin needs](https://github.com/CodySimonds65/FourFoldAccountManager-plugin-template#apiversion). The public hub currently accepts versions 1–3.

[Submission rules](CONTRIBUTING.md) · [Maintainer checklist](REVIEWING.md) · [Published catalog](https://github.com/CodySimonds65/FourFoldAccountManager-plugin-hub/releases/tag/catalog)
