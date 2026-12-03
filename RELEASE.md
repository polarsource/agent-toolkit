# Releasing a new version

Every release gets a version number, a changelog entry, a `vX.Y.Z` tag and a GitHub release. They come from changesets: each pull request that changes the plugin describes its change in a file in `.changeset/`, and merging the release pull request turns them into a release.

## 1. Add a changeset to each pull request

Run `npx @changesets/cli` and answer its questions, or write the file by hand as [.changeset/README.md](.changeset/README.md) shows. Pick `patch`, `minor` or `major`, and write the change for people who use the plugin, because it becomes a bullet in `CHANGELOG.md`, the GitHub release and the OpenAI ZIP.

The [Validate plugin](https://github.com/polarsource/agent-toolkit/actions/workflows/validate.yml) workflow fails a pull request that changes `skills/`, the MCP server config or a manifest without a changeset. The weekly drift review adds its own.

## 2. Merge the release pull request

After each merge to `main`, the [Release PR](https://github.com/polarsource/agent-toolkit/actions/workflows/release-pr.yml) workflow opens or updates a pull request named "Release X.Y.Z". It sets the version in `package.json` and the five manifests, adds a `## X.Y.Z` section to `CHANGELOG.md` with one bullet per changeset, and deletes the changesets. Edit the section in that pull request if a bullet needs work.

Merging it runs the [Release](https://github.com/polarsource/agent-toolkit/actions/workflows/release.yml) workflow, which creates the `vX.Y.Z` tag and the GitHub release with the changelog section, with the `polar-openai-X.Y.Z.zip` attached.

## 3. Update each listing

| Where | What to do |
| --- | --- |
| OpenAI | Download `polar-openai-X.Y.Z.zip` from the [GitHub release](https://github.com/polarsource/agent-toolkit/releases/latest), upload it at [platform.openai.com/plugins](https://platform.openai.com/plugins) and submit it for review. Skip this only if the release changed nothing in the ZIP, which holds `skills/`, `openai/`, `README.md` and the logo. Changes to the MCP server's tools ship from the Polar monorepo, and OpenAI picks those up on its own. |
| Cursor | Cursor reviews every update. Check the plugin's status in Cursor's publisher dashboard, and resubmit at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish) if the new version doesn't show up for review. |
| Gemini | **Nothing**. It indexes new tags daily, as long as the repository has the `gemini-cli-extension` topic. |
| Anthropic | **Nothing**. It rescans `main`, and a reviewer approves the new version. Check its status at [claude.ai/directory/manage](https://claude.ai/directory/manage). |

## OpenAI: Recording a new demo video

OpenAI's review needs a video of the test cases in `openai/plugin.json`. Every ZIP reuses the current one, so only record a new video when the test cases change, the tools they call change, or OpenAI asks for it.

Record the test cases in the Codex app with the release ZIP installed, signed in as the review account. Upload the video to that account's Google Drive with link sharing, then run `gh secret set OPENAI_DEMO_RECORDING_URL --repo polarsource/agent-toolkit` and re-run the Release workflow.

## Changing the MCP server URLs

Each agent reads the servers from a different file, so update all four: `.mcp.json`, `gemini-extension.json`, `mcp_config.json` and `openai/mcp.json`. The plugin checks fail if they disagree.

## Repository scripts

The scripts CI runs (`check-plugin.mjs`, `check-samples.mjs` and `version.mjs`) are embedded in `.github/actions/scripts/action.yml` instead of kept as `.mjs` files, so the repository only holds file types the Claude directory accepts. To run one locally, extract it by its `env` name first:

```bash
ruby -ryaml -e 'print YAML.load_file(".github/actions/scripts/action.yml").dig("runs", "steps", 0, "env", "CHECK_PLUGIN")' > /tmp/check-plugin.mjs && node /tmp/check-plugin.mjs
```
