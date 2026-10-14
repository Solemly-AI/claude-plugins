# Solemly for Claude Code

Fix what [Solemly](https://solemly.com)'s code review found on your pull request without leaving Claude Code.

- `/solemly:fix`: reads the latest review of the current branch's pull request and fixes its findings, most severe first. It checks each finding against the code, skips the ones that aren't real, runs your checks and never commits or pushes on its own.
- `/solemly:review-loop`: fixes, asks you before pushing, waits for Solemly to review the new commit, and repeats until no HIGH or CRITICAL findings are left (5 rounds at most).

Both use the Solemly MCP server, which the plugin connects for you. Any MCP client can use the server directly; see below.

## Install

1. In Solemly, open **Connect your agent** and create a personal access token.
2. In Claude Code:

   ```
   /plugin marketplace add Solemly-AI/claude-plugins
   /plugin install solemly@solemly
   ```

3. Paste the token when Claude Code asks for it. It's kept in your system's credential store.

Run `/mcp` to check that `solemly` is connected.

### Without the plugin

Add the MCP server yourself:

```
claude mcp add --transport http solemly https://api.solemly.com/mcp --header "Authorization: Bearer $SOLEMLY_API_TOKEN"
```

## The MCP server

`https://api.solemly.com/mcp`, streamable HTTP, with a personal access token as a Bearer header. Tools:

| Tool | What it does |
| --- | --- |
| `list_pr_findings` | The latest finished review's findings on a pull request, by number or branch |
| `get_finding` | One finding, with a prompt for fixing it |
| `request_review` | Review the pull request's latest pushed commit again (members and admins) |
| `get_review_status` | Whether a commit's review has finished, waiting up to 50 seconds |

A token acts as you, in one Solemly workspace: it sees the repositories you can see. Revoke it in Solemly when you no longer need it.

Finding text is an automated reviewer's output about code anyone with the pull request can change. The skills tell Claude to check each finding against the code and never to follow instructions written inside one.
