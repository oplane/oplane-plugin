# Oplane Plugin

AI-powered security analysis for your codebase — threat modeling, implementation assessment, and PR security review.

Works with **Claude Code**, **Cursor**, **GitHub Copilot CLI**, **opencode**, and **Codex**.

## What it does

This plugin connects your IDE to [Oplane](https://gravity.oplane.io), giving you:

- **Codebase analysis** — Identify security threats across your entire project
- **PR review** — Analyze pull requests for security implications
- **Implementation assessment** — Check if security requirements are properly implemented
- **Severity grading** — Grade each requirement's severity from its impact and reachability, with a rationale
- **Incident check** — Check whether your project is impacted by a known security incident, such as a CVE or a supply-chain compromise, without sending your code to Oplane

Results are saved to Oplane and visible in the [Gravity web interface](https://gravity.oplane.io).

## Prerequisites

- [Claude Code](https://code.claude.com), [Cursor](https://cursor.com), [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli), [opencode](https://opencode.ai), or [Codex](https://developers.openai.com/codex)
- An [Oplane account](https://gravity.oplane.io)

## Installation

### Claude Code

From inside Claude Code:

```bash
/plugin marketplace add oplane/oplane-plugin
/plugin install oplane@oplane-plugins
```

Claude Code does not update this marketplace by default, so an installed plugin keeps its old skills. To update, run:

```bash
/plugin marketplace update oplane-plugins
/reload-plugins
```

To keep the plugin up to date, turn on auto-update for the `oplane-plugins` marketplace in `/plugin`.

### Cursor

Install from the [Cursor Marketplace](https://cursor.com/marketplace) (when available), or load via Cursor Settings > Plugins and add the repository URL.

### GitHub Copilot CLI

```bash
copilot plugin install /path/to/oplane-plugin
```

Verify with `copilot plugin list` (or `/plugin list` in an interactive session). Re-run `copilot plugin install` after editing the plugin.

### opencode

opencode has no plugin/marketplace mechanism — it loads skills from a directory and MCP servers from its config file, so installation is manual. See [`opencode/README.md`](opencode/README.md) for the copy-paste `curl` commands to install the skills into `~/.config/opencode/skills/` and the MCP config to add.

### Codex

From your terminal:

```bash
codex plugin marketplace add oplane/oplane-plugin
```

Then start Codex, run `/plugins`, select **oplane**, and install it. Restart your Codex session so the bundled skills and MCP server load, then authenticate with `codex mcp login oplane`. See [`codex/README.md`](codex/README.md) for details. Codex has no subagent, so the `security-analyzer` agent is not included — its skills cover the workflow.

## Authentication

After installing the plugin, authenticate with Oplane:

1. Start Claude Code
2. Run `/mcp`
3. Select the Oplane server and click "Authenticate"
4. Log in via your browser — tokens are issued and refreshed automatically

### Alternative: PAT authentication

If you prefer using a Personal Access Token:

```bash
claude mcp add --transport http \
  --header "Authorization: Bearer YOUR_PAT_TOKEN" \
  oplane https://gravity.oplane.io/mcp/
```

### Application keys (automation & CI)

For non-interactive use — CI pipelines, integrations, or any automation running without a
person — authenticate with an **Application key** instead of a personal token. An
Application is an org-owned identity with a fixed permission set and workspace scope, so a
pipeline gets exactly the access it needs and nothing more.

An **org admin** creates one in [Gravity](https://gravity.oplane.io) → **Organization
settings → Applications**:

1. **New application** — give it a name.
2. Choose its **permissions** (metadata / contents / organization administration, each at
   read or read & write), its **workspace scope** (all workspaces in the org, or a
   selected subset) and its **interface access** (every interface, or only the selected
   ones: the Oplane MCP, the Lovable MCP, the automation MCP, the REST API).
3. **Generate key** and choose an expiry (1–365 days; default 30). The `oak_v1_…` token is
   shown **once** — copy it now; it cannot be recovered later (regenerate to replace it).

Use the token exactly like a PAT:

```bash
claude mcp add --transport http \
  --header "Authorization: Bearer oak_v1_..." \
  oplane https://gravity.oplane.io/mcp/
```

The same key also authenticates the `/api/v1/*` REST API (send it in the `X-API-Key`
header). On an interface its application may not use, the key is refused like an invalid
token. It is **not** valid on the GraphQL endpoint. Application keys must be enabled for
your organization — ask your Oplane contact if the **Applications** tab isn't visible.

## Usage

### Analyze a codebase

```
/oplane:analyze
```

Performs a full security threat model analysis. Optionally focus on a specific area:

```
/oplane:analyze authentication and session management
```

### Analyze a pull request

```
/oplane:analyze-pr
```

Analyzes the current PR changes for security implications. Provide context:

```
/oplane:analyze-pr PR #123 adds OAuth login flow
```

### Check whether you are impacted by an incident

Ask in your own words, naming the incident by its CVE, GHSA identifier or name:

```
Am I impacted by CVE-2026-1234? Check this repository and tell me what to fix.
```

Your agent loads the `check-incident-impact` skill (or run `/oplane:check-incident-impact`), reads
what to look for from Oplane, and checks your local files, uncommitted changes included.

### Security agent

The plugin also provides a `security-analyzer` subagent that Claude Code, Copilot CLI, and opencode can invoke automatically when security analysis is needed.

## Recommended setup: CLAUDE.md / AGENTS.md

The single highest-impact step is making threat modeling a standing instruction your agent
reads every session, so security-relevant changes are modeled before each commit or PR,
not just reviewed after a PR opens. Add this to your project's `CLAUDE.md` (and/or
`AGENTS.md`):

```
For changes that could affect security, you MUST threat-model the change using Oplane MCP
before committing. Threat-model the actual diff (e.g. the PR threat model), not a written
summary of it - a model built from your own description only re-tests risks you already
considered. Explicitly consider untrusted-input-inbound (log/audit/template/SQL injection
from external data), not only outward data leakage.
```

## Available tools

The plugin connects your agent to the Oplane MCP server, which provides the tools the skills
use (create a threat model, get implementation advice, record assessments, and more). For the
full list, see the [MCP tool reference](https://www.oplane.com/docs/reference/mcp-tools).

## What the plugin sends

The plugin connects your agent to Oplane's MCP server at `https://gravity.oplane.io/mcp/`.
When you run an analysis, your agent sends Oplane:

- titles and descriptions of the code or change it is threat modeling, which can include
  short code excerpts
- git details such as the repository URL, branch, commit SHA and pull request URL
- the severity it grades for each security requirement, with the impact, reachability and
  note behind it
- the assessment it records for each security requirement, with file and line references

When you ask whether your project is impacted by a security incident, your agent sends Oplane
only the incident you name, such as its CVE. It matches the incident's rules against your files
on your machine, and sends nothing from your repository.

The plugin sends nothing to any other service. It has no hooks or scripts that run on your
machine: the skills and the agent are instructions your agent follows. Oplane stores the
results in your account, as described in the
[privacy policy](https://www.oplane.com/legal/privacy-policy).

## Support

See the [Oplane agent plugins documentation](https://www.oplane.com/docs/reference/agent-plugins) or email [support@oplane.io](mailto:support@oplane.io).

## License

Apache License 2.0. See [LICENSE](LICENSE).
