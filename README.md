# Notiker for ChatGPT, Codex and Claude

Search your [Notiker](https://notiker.com) workspace, follow links between notes, edit one passage, and update an HTML dashboard at its existing address. Each answer can link back to the source in Notiker.

## Connect one workspace

- In ChatGPT or Codex, open [Notiker in the plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0238a8f9708191842244ca62890150) or search for Notiker in the app.
- In Claude Code, run `/plugin marketplace add Notikerhq/notiker-plugin` and then `/plugin install notiker@notiker`. Other Claude clients can use the hosted connector where available.

Sign in on Notiker, choose a workspace and decide whether to allow edits. Read-only access is enough to search and summarize. To check the connection without opening notes, ask “Which Notiker workspace is connected, and can I edit it?”

To revoke access, choose the matching **Disconnect** action under **Settings → AI apps → Authorized apps** in Notiker and remove the connection in your AI app. Older approvals may be under **Settings → API tokens**. Connect again to select a different workspace or change permissions.

## Things to try

| Goal | Example request |
| --- | --- |
| Catch up | Show the last five Notiker notes I edited, with their paths and links. |
| Trace a decision | Summarize the Roadmap in Projects and show every note that links to it. |
| Save a note | Save these meeting minutes in Meetings. If the title already exists there, show me the existing note. |
| Make a precise edit | In Weekly plan, change “Due Friday” to “Due Monday” and keep the rest of the note intact. |
| Review a discussion | Reply “Confirmed” to my question about the ship date and mark that discussion resolved. |
| Update a report | Update the existing Launch dashboard to show three completed tasks and two open tasks. Keep the same link. |

The [connection skill](skills/connect-notiker/SKILL.md) checks access. The [notes skill](skills/notiker/SKILL.md) covers search, reading, [collapsible sections](https://notiker.com/developers#collapsible-sections), edits and discussions. Its [HTML guide](skills/notiker/references/pages.md) covers self-contained pages and dashboards. Editing an HTML file in place changes every private note referencing that file. Comments can notify teammates.

## What the connection can access

This package supplies instructions and a hosted MCP connection. It has no local executable. OAuth sign-in happens on Notiker. Your AI app sends tool inputs and requested edits to `https://api.notiker.com/mcp` and receives the selected data. Existing workspace permissions apply. The connection cannot publish notes, invite members or open files in Google Drive. The AI app's own policies govern how it handles the results.

[Privacy](https://notiker.com/privacy) · [Terms](https://notiker.com/terms) · [Support](https://notiker.com/support) · [API documentation](https://notiker.com/developers)

## Releasing

Run the checks in `.github/workflows/check.yml`, including `claude plugin validate .`. Keep the version in `plugin.json` and `.claude-plugin/plugin.json` aligned. Verify the deployed MCP tools and rescan the existing server in the OpenAI Platform portal when its tools change.

After the pull request passes and merges, push a matching `vX.Y.Z` tag. The workflow builds a GitHub release ZIP with the hosted connection settings. Verify its contents and upload that ZIP as a new version of the existing Notiker plugin. Check the imported fields and review status before publishing. The Claude directory reads the repository separately.

## License

MIT
