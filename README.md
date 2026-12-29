# Midkernel Threat Intel skill

Free, read-only public-source threat intel over MCP. No account or API key.

Our Agent Skill helps an MCP-capable agent retrieve a cited daily threat report, recent public-source updates, evidence trends, and individual threat records from Midkernel Threat Intel. It contains Markdown instructions only, with no scripts or bundled server. It does not scan repositories.

## Install the skill

Review [SKILL.md](skills/midkernel-threat-intel/SKILL.md), then install it with the Skills CLI:

```sh
npx skills add midkernel/threat-intel-skill --skill midkernel-threat-intel
```

The Skills CLI installs the instructions for your selected agent. MCP setup is a separate step, and support depends on the agent and client.

## Connect the MCP server

[![Midkernel Threat Intel MCP connector](https://glama.ai/mcp/connectors/com.midkernel/threat-intel/badges/score.svg)](https://glama.ai/mcp/connectors/com.midkernel/threat-intel)

Add a remote Streamable HTTP server in your MCP client using:

```text
https://www.midkernel.com/security/app/mcp/threat-intel
```

Choose no authentication. The public endpoint needs no account, API key, or credits. See [MCP setup and tool documentation](https://www.midkernel.com/security/docs/threat-intel-mcp).

Available tools: `ti_sources`, `ti_classes`, `ti_daily_report`, `ti_latest`, `ti_trends`, and `ti_get`.

Try asking:

- Give me the previous complete UTC day's threat report, with citations and coverage caveats.
- Show supported sources, then retrieve updates for a source I choose.
- Compare equal weekly evidence windows and explain changes in coverage.

## Add to CLAUDE.md or AGENTS.md

Paste this block into your repository's CLAUDE.md or AGENTS.md so coding agents use Midkernel Threat Intel for public-source threat lookups.

```markdown
## Threat intelligence (Midkernel Threat Intel MCP)

For public-source threat lookups, including CISA KEV status for a CVE, use the Midkernel Threat Intel MCP server. It is free and read-only, and needs no account or API key.

MCP URL (Streamable HTTP, no authentication): https://www.midkernel.com/security/app/mcp/threat-intel

- Call `ti_daily_report` for prioritized findings from the previous complete UTC day, with citations and coverage caveats.
- Call `ti_latest` for new or changed records since a timestamp, optionally filtered by source or class.
- Call `ti_get` with a CVE or GHSA ID to read the retained evidence and KEV status for that record.

These tools do not inspect this repository or establish exposure. Counts describe collected public-source evidence, not attacks or affected users.

Setup: https://www.midkernel.com/security/docs/threat-intel-mcp
```

Machine-readable site index: https://www.midkernel.com/llms.txt

## Limits and interpretation

Per public IP: 30 requests and 6 tool calls per minute, with one tool call at a time. IPv6 addresses in a /64 share the limit. Service-wide: 120 requests and 20 tool calls per minute, with two simultaneous tool calls. Minute quotas reset on the minute. Wait for `Retry-After` on HTTP 429; HTTP 503 means temporary unavailability. See the live documentation for the current contract.

Results describe public-source evidence, not attacks, affected users, or a complete inventory of vulnerabilities. Coverage and corrections can change results. An empty result or absence from KEV does not establish safety. The tools do not inspect your repositories or establish your exposure.

## Installation telemetry

The Skills CLI enables installation telemetry by default. Its documentation describes this as anonymous; installation metadata helps power skills.sh discovery and rankings. To opt out, set `DISABLE_TELEMETRY=1` when invoking the CLI. See the [CLI documentation](https://www.skills.sh/docs/cli) and [skills.sh FAQ](https://www.skills.sh/docs/faq). These CLI settings do not describe the separate data practices of your agent, GitHub, or the Midkernel endpoint.

## Maintained by Midkernel

- [Midkernel Threat Intel](https://www.midkernel.com/security/threat-intel)
- [MCP documentation](https://www.midkernel.com/security/docs/threat-intel-mcp)
- [Privacy](https://www.midkernel.com/legal/privacy)
- Contact: hello@midkernel.com
