# AI App Foundry

AI-powered development toolkit for iOS apps and backends, with reusable agents, skills, and workflows for planning, coding, review, testing, and releases.

## Included in 0.3.0

- **[publish-app-release](skills/publish-app-release/SKILL.md)**: prepare App Store Description and What's New in the app's requested locales; manage authorized versioning and GitHub release stages; create and verify signed archives; export IPAs; upload to App Store Connect.
- **[add-app-release-on-review](skills/add-app-release-on-review/SKILL.md)**: create or reuse an App Store Connect version, attach the intended uploaded build, save localized release notes, and submit it to App Review. Confirms the actual submission status and also supports explicit draft-only requests.
- A standard-library Python CLI with signing, identity, provenance, dSYM, and duplicate-upload checks.
- Offline tests that use fake external tools and never build, sign, or upload a real app.
- Client packaging for Codex, Claude Code, and DeepSeek Harness: the DSH plugin bundle in `package.json`, `cordis.patch.yml`, and [`dsh/index.mjs`](dsh/index.mjs) serves the same `skills/` directory in DSH sessions.

The release skill supports iOS app repositories with `.xcodeproj` or `.xcworkspace` containers, explicit or unambiguous scheme selection, independent scheme/target names, and custom build configurations. The review skill works with the selected app's existing uploaded builds. Both resolve the application from the user's release context, without hardcoded app identifiers. Backend skills are planned; none are included in this version.

## Install in Codex

Add this repository as a plugin marketplace:

```bash
codex plugin marketplace add TeleginS/ai-app-foundry
```

Then open the plugin browser, find **AI App Foundry**, and install it. Adding a marketplace makes its plugin discoverable; it does not itself install or activate the plugin. Available installation controls depend on the Codex client and workspace policy.

The repository includes a portable `plugin.json`, a Codex compatibility manifest at `.codex-plugin/plugin.json`, and a marketplace catalog at `.agents/plugins/marketplace.json`. No MCP server or service connection is bundled.

See the official [plugin packaging and installation documentation](https://developers.openai.com/plugins/build/plugins).

## Install in Claude Code

Install the plugin from this repository's marketplace (Claude Code 2.1.275 or later):

```text
/plugin install ai-app-foundry --marketplace TeleginS/ai-app-foundry
```

On older versions, add the marketplace first and then install:

```text
/plugin marketplace add TeleginS/ai-app-foundry
/plugin install ai-app-foundry@ai-app-foundry
```

The Claude Code manifests live in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`; they share the same `skills/` directory with Codex. See the [Claude Code plugin documentation](https://code.claude.com/docs/en/plugins).

## Install in DeepSeek Harness

DSH installs skills through plugin bundles. This repository is also one: the root `package.json` declares `dsh.bundle.patch`, and [`dsh/index.mjs`](dsh/index.mjs) registers a bundled skill provider, so every skill under `skills/` appears in the DSH session catalog. Add the repository to the profile your DSH app boots (for example `web`):

```bash
dsh plugin --profile web add github:TeleginS/ai-app-foundry
```

To install from a local checkout instead, pass its absolute path to the same command, for example `dsh plugin --profile web add /absolute/path/to/ai-app-foundry`.

The bundle needs a profile that mounts the skill registry; profiles built from `@deepseek-ai/dsh-base`, including the shipped `web`, `headless`, `acp`, and `sdk` profiles, do. It contributes only a skill provider: no tools, MCP servers, network connections, credentials, or dsh peer dependencies. Installed bundles are listed on DSH's **Plugins** page and can be disabled, removed, or installed from there as well. Remove it with:

```bash
dsh plugin --profile web remove ai-app-foundry
```

DSH also discovers local skills without a bundle: link the skill directory into `~/.agents/skills/` (shared agent configuration) or into a project's `.agents/skills/` or `.dsh/skills/`, and DSH picks it up on the next step. That is the quickest way to try the skill from a checkout before installing the bundle.

## Use

Open the application checkout and invoke the installed **Publish App Release** skill. For example, in Codex:

```text
Use $publish-app-release to prepare App Store metadata for the current version in English and Spanish.
```

```text
Use $publish-app-release to create a signed archive of the current version. Archive only.
```

After uploading a build, invoke the App Review skill with the version and, when needed, the build number:

```text
Use $add-app-release-on-review to submit version X.Y.Z (build N) of the selected app to App Review.
```

The plugin-qualified form is `ai-app-foundry:add-app-release-on-review`. With a version alone it sends the submission through **Submit for Review**; use an explicit draft-only request to stop before sending. **Ready for Review** is a draft state, while **Waiting for Review** confirms the submission is queued. A repeat invocation checks the existing submission instead of creating a duplicate. The review workflow preserves an existing release policy and defaults to manual release for a new version without one.

In Claude Code, invoke it as `/ai-app-foundry:publish-app-release` or describe the task and Claude loads the skill automatically:

```text
/ai-app-foundry:publish-app-release prepare App Store metadata for the current version in English and Spanish
```

Use `/ai-app-foundry:add-app-release-on-review` for App Review submissions.

In DSH, describe the task and the agent loads the skill from its catalog, or invoke it explicitly by name:

```text
/publish-app-release prepare App Store metadata for the current version in English and Spanish
```

Use `/add-app-release-on-review` for the same submission workflow in DSH.

Only requested stages run. Installing this plugin does not publish a release, upload a build, change App Store metadata, or submit an app for review.

For direct CLI use, resolve `SKILL_DIR` to the installed `skills/publish-app-release` directory and pass the application checkout explicitly:

```bash
python3 "$SKILL_DIR/scripts/app_store_build.py" inspect \
  --repo /absolute/path/to/application-repo
```

For a workspace or an ambiguous checkout, pass its selection explicitly:

```bash
python3 "$SKILL_DIR/scripts/app_store_build.py" inspect \
  --repo /absolute/path/to/application-repo \
  --workspace 'Client Workspace.xcworkspace' --scheme 'Store Scheme'
```

Use the resolved bundle ID as `--bundle-id com.example.app` for `archive`, `verify-archive`, `export`, `verify-ipa`, and `upload`. These commands reject a different app identity; they never rewrite it. `--target` selects among multiple native app targets; `--configuration` and `--validation-configuration` support custom configuration names. Source provenance covers the entire Git checkout so shared code and configuration changes are included. See the [CLI contract and examples](skills/publish-app-release/references/app-store-build.md).

The CLI defaults to the current working directory when `--repo` is omitted. It never derives the app repository from the plugin cache path. Use absolute paths for installed scripts; do not assume they exist inside the application checkout.

Archive/export/upload requires macOS, Xcode, Python 3.9+, and an appropriate signing account. GitHub publication requires Git and authenticated GitHub CLI access. App Store Connect uploads require the existing app record and appropriate Apple access. Credentials and signing artifacts are not included. Codebase Memory can assist source inspection when installed; it is optional for this package.

## Develop and validate

The **PR tests** GitHub Actions workflow runs all offline Python and DSH tests, JavaScript syntax checks, and plugin version consistency checks when a pull request is opened, updated, or reopened. It uses Ubuntu, Python 3.12, and Node.js 22; no Apple credentials or signing tools are needed.

From the repository root:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover \
  -s skills/publish-app-release/tests -v
```

The DSH plugin has its own offline tests; they mount the plugin with a fake skill registry and check the bundled catalog:

```bash
node --test
```

The version script has offline tests that edit temporary copies of the manifests:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v
```

Validate the Claude Code manifests with:

```bash
claude plugin validate .
```

Add further skills as `skills/<skill-name>/SKILL.md`, with supporting resources inside that skill's directory. Codex, Claude Code, and the DSH provider discover them automatically; no manifest edit is needed beyond the version bump.

## Release a new version

Every release that changes the plugin needs a new version. Claude Code caches installed plugins by version, so changes pushed under an unchanged version never reach existing installations. This repository is both the marketplace and the plugin (`"source": "./"`), so one push updates both.

1. Make the change and run all checks from [Develop and validate](#develop-and-validate). To try it in an application checkout before publishing, start Claude Code there with the local plugin directory; disable an installed copy of the plugin for that session so the two do not mix:

   ```bash
   claude --plugin-dir /absolute/path/to/ai-app-foundry
   ```

2. Bump the version everywhere at once:

   ```bash
   python3 scripts/plugin_version.py bump 0.3.0
   ```

   The script updates the `version` in `plugin.json`, `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, the `ai-app-foundry` entry of `.claude-plugin/marketplace.json`, and `package.json`, plus the version in the `longDescription` of `plugin.json` and the **Included in** heading above. It requires a semantic version greater than the current one and refuses to run while the locations disagree. Update the wording of **Included in** and `longDescription` by hand when the contents change. `python3 scripts/plugin_version.py check` verifies that all locations agree.

3. Commit and push to `master`.

4. Tag the release commit and publish a GitHub Release, following the existing `v0.1.0` convention:

   ```bash
   git tag -a v0.3.0 -m "Version 0.3.0"
   git push origin v0.3.0
   gh release create v0.3.0 --title "Release v0.3.0" --notes "..."
   ```

## Update an installed plugin

Claude Code: refresh the marketplace, update the plugin, then restart Claude Code. The same actions are available in `/plugin`.

```bash
claude plugin marketplace update ai-app-foundry
claude plugin update ai-app-foundry@ai-app-foundry
```

Codex: refresh the marketplace snapshot with `codex plugin marketplace upgrade`. If the new version does not appear, reinstall the plugin with `codex plugin remove` and `codex plugin add`.

DSH: reinstall the bundle with `dsh plugin --profile web remove ai-app-foundry` followed by `dsh plugin --profile web add github:TeleginS/ai-app-foundry`.

## Origin

The release skill was imported from [TrafficRulesApp at e873cd6](https://github.com/TeleginS/TrafficRulesApp/tree/e873cd640058a75d29b8d9ab37fdfcf4b6787d7b/.agents/skills/publish-app-release), including its bullet-formatting rules, references, CLI, and offline tests. Version 0.2.0 generalizes app identity, project/workspace selection, source provenance, metadata locales, and release conventions for reuse across iOS apps. The original repository skill remains in place.
