# Business Agent Setup (Hermes)

This repository is the Hermes Agent source fork. GitHub repository access does not provide a remote Codespaces terminal, so the initial install and interactive setup must be run in the Codespaces terminal.

## Install Hermes in the active Codespace

From the repository root, run the official Linux installer:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Then reload the shell and verify the CLI:

```bash
source ~/.bashrc 2>/dev/null || true
hermes --version
hermes doctor
```

If the installer reports that the command is not on PATH, reopen the terminal or follow the PATH instruction printed by the installer.

## Configure a model

Run the interactive provider setup:

```bash
hermes model
```

Choose a provider for which you have a valid key. Never commit API keys into this repository. Store secrets in the Codespaces secret store or the Hermes private environment file at `~/.hermes/.env`.

## Enable this repository's business skills

The four custom skills are project skills under `.agents/skills/`. From this repository root:

```bash
hermes skills trust .
```

Start Hermes from this repository directory so it can discover the trusted project skills. Check the skill list:

```bash
hermes skills list
```

Expected custom skills:
- `business-prospect-research`
- `website-conversion-audit`
- `client-proposal-builder`
- `social-content-package`

## First safe test

Ask Hermes to find five public businesses in one niche and one geography, with source URLs and a specific observable website/content opportunity for each. Have it draft (not send) one sample audit and proposal.

## Safety and cost rules

- Use free API tiers only unless the owner explicitly approves a paid provider.
- Free API quotas are finite and can rate-limit or change; do not run infinite retry loops.
- Do not send outreach, submit forms, publish content, accept orders, or make purchases without explicit owner approval.
- Do not invent prospects, contact details, credentials, testimonials, prices, or performance results.
- Keep all API keys, OAuth tokens, customer data, and private configuration out of Git.
- Codespaces can stop or hit included compute limits; a six-hour run is not guaranteed by the repository setup.
