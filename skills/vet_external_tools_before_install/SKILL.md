# Vet External Tools Before Installing

## Verify before installing anything

- Check that each named skill, tool or CLI actually exists at the source the user pasted, and read its own docs and file list before judging it.

- Extract the real conditions for each item, such as a required subscription tier, an API key, a pinned version range, an operating system limit or a session that expires.

- Read the instructions and scripts an external skill would add, and flag any author defaults that would change behavior here, such as a forced answer language, a regional dialogue style or a persona override.

- Judge fit against the work the user actually does, and name the specific current task each item would help or fail to help.

- Lead the report with the conclusion for each item, then the conditions, risks and fit that support it, before asking or proceeding.

## Separate the risky items from the blanket approval

- Treat a blanket instruction to install everything as approval for the clean items only.

- Hold back any item that fails an execution risk check, runs unreviewed scripts or carries behavior changing defaults, and ask for explicit approval naming that item and that risk.

- Offer the smallest safe variant when one exists, such as installing with the offending default lines removed, and say exactly what would be removed.

- Delete a rejected item immediately and do not propose it again in later rounds.

- Receive any API key or credential through the secure input flow only, never in chat, and never write it into a skill, note or script.

## Install and prove it works

- Pin the version you verified when the upstream tool changes fast, and record the installed version and path where a later session will find it.

- Prove each install with a harmless real run, such as a local search, a headless export or a dry run, and report what the run actually produced.

- State plainly which parts are verified, which are blocked and why, such as a browser mode stopped by the network proxy while the plain HTTP mode works.

- Run a third party CLI that reads its working folder from an empty folder, so it cannot pick up workspace memory files the user never meant to share with it.

## Handle a blocked feature without pushing a subscription

- Name the exact entitlement or condition that blocks the feature when a login succeeds but the needed tool or capability is absent.

- Price the alternatives before recommending one, including the certain subscription, any cheaper tier whose support is uncertain and a pay as you go route with its per use cost.

- Leave the choice with the user and do not re-ask while the decision is pending.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check whether an already installed skill or connector covers the same need before adding another tool that overlaps it.

- Prefer the variant that runs locally with no network calls when two items do the same job, and say so in the report.
