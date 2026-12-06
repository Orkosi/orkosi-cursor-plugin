# Orkosi for Cursor

A [Cursor](https://cursor.com) plugin that connects the agent to [Orkosi](https://orkosi.com), the platform that plans, builds, tests, deploys and hosts a product from plain-language tasks.

What is in it:

- `mcp.json` adds the Orkosi MCP server (`https://orkosi.com/api/v1/public/mcp`, Streamable HTTP, sign-in with OAuth).
- `orkosi.mdc` is a rule the agent reads when Orkosi comes up (`alwaysApply: false`): the workflow, the tools, and the rules for anything that publishes or spends.
- `.cursor-plugin/plugin.json` is the plugin manifest, so Cursor can load the two as one plugin.

## Install

### As a plugin

Cursor loads plugins from `~/.cursor/plugins/local`. Clone this repository there:

```bash
git clone https://github.com/Orkosi/orkosi-cursor-plugin ~/.cursor/plugins/local/orkosi
```

Restart Cursor (or run **Developer: Reload Window**), open **Customize** and check that the `orkosi` MCP server and the Orkosi rule are listed. Update later with `git pull` in that folder. On an Enterprise plan an admin has to allow local plugin imports first. On Teams and Enterprise plans a team admin can instead add this repository to a team marketplace under **Dashboard > Plugins & MCPs**.

### In one project, without the plugin

Copy the two files into the project (from a clone of this repository, or downloaded from [orkosi.com/build-with/cursor](https://orkosi.com/build-with/cursor)):

```bash
mkdir -p .cursor/rules
cp mcp.json .cursor/mcp.json
cp orkosi.mdc .cursor/rules/orkosi.mdc
```

If the project already has a `.cursor/mcp.json`, merge the `orkosi` entry into it. For every project on your machine, use `~/.cursor/mcp.json` instead.

## Sign in

Open **Customize** (the MCP section of Cursor Settings in older versions), find the `orkosi` server and choose **Connect** (or the login action): the browser opens the Orkosi sign-in, and you choose **Approve**. You need an Orkosi account; create one at [orkosi.com](https://orkosi.com).

To use an API key instead of the sign-in (CI, a shared machine), create one in the Orkosi app under **Integrations, API**, export it as `ORKOSI_API_KEY`, and add the header to the server entry in your own `.cursor/mcp.json` or `~/.cursor/mcp.json`. Cursor reads `${env:ORKOSI_API_KEY}` from your environment, so the key itself is never written down:

```json
{
  "mcpServers": {
    "orkosi": {
      "url": "https://orkosi.com/api/v1/public/mcp",
      "headers": { "Authorization": "Bearer ${env:ORKOSI_API_KEY}" }
    }
  }
}
```

## What the agent can then do

Ask in plain words:

- "List my Orkosi products."
- "Create a task on my notes app to add a contact page."
- "What is my newest task doing?"
- "Approve the task that is waiting, then give me its report."
- "How many credits do I have left?"

The agent can create and follow products and tasks, answer or approve what a task waits on, read reports, costs and credits, and run the free tools. A connection approved with workspace access can also read deployments, logs, analytics, social posts, ads and e-mail. Anything that publishes, spends or deletes is proposed first: the agent shows you exactly what would happen and acts only after you say yes. Creating a product or a task is real, and tasks spend credits when they run. `orkosi.mdc` lists every tool.

Sign-in, API keys, billing and team members stay in the Orkosi app.

The same `mcp.json` works in other clients that take a remote MCP server; see [orkosi.com/build-with/mcp](https://orkosi.com/build-with/mcp).

## Links

- All assistants and packages: https://orkosi.com/build-with
- Documentation: https://orkosi.com/docs/ai-agents
- Support: https://orkosi.com/support

## License

MIT. See [LICENSE](LICENSE).
