# Changesets

Every pull request that changes the plugin adds a changeset: a Markdown file in this folder that says how big the change is and describes it for people who use the plugin. CI fails a pull request that changes `skills/`, the MCP server config or a manifest without one.

Run `npx @changesets/cli` and answer its questions, run `npx @changesets/cli --patch polar-agent-toolkit -m "<change>"`, or write the file by hand with any name:

```md
---
"polar-agent-toolkit": patch
---

`polar-config-ci` adds the `catalogs:read` scope to both CI tokens.
```

Use `patch` for fixes and updated instructions, `minor` for a new skill or a new capability, and `major` for a change that breaks how people set up or use the plugin. Each changeset becomes one bullet in `CHANGELOG.md`, so write one per change. For a change people won't notice, add an empty changeset with `npx @changesets/cli --empty`.

[RELEASE.md](../RELEASE.md) explains how the changesets become a release.
