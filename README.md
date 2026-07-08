# Tenable User Health

A Claude Code skill that generates user management and authentication security health reports from Tenable Vulnerability Management.

## What it does

- Audits user activity and inactivity patterns via the Tenable audit log
- Analyzes authentication methods (password, API key, SSO, MFA)
- Detects failed authentication attempts and brute-force indicators
- Assesses least privilege and separation of duties
- Maps findings to compliance frameworks (NIST 800-53, CIS Controls v8, ISO 27001, SOC 2, PCI DSS, HIPAA)
- Produces a structured report with prioritized, actionable recommendations

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI or IDE extension
- [Tenable MCP server](https://github.com/tenable/mcp-server-tenable) connected and authenticated

## Installation

### Install directly from GitHub

```bash
mkdir -p ~/.claude/skills/tenable-user-health
curl -fsSL https://raw.githubusercontent.com/dstarks17/tenable-user-health/main/SKILL.md \
  -o ~/.claude/skills/tenable-user-health/SKILL.md
```

### Or clone the repo

```bash
git clone https://github.com/dstarks17/tenable-user-health.git ~/.claude/skills/tenable-user-health
```

## Usage

Invoke the skill in Claude Code:

```
/tenable-user-health
```

You can also trigger it naturally by asking for a "user health report", "user hygiene audit", or "authentication security audit".

### Options

- Specify a compliance framework upfront: "Run a user health report against PCI DSS"
- Specify a timeframe: "Audit user activity for the last 7 days"
- Request HTML output: "Generate the report as HTML"

## License

MIT
