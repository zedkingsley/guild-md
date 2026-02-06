# guild.md Specification

**Version:** 0.1.0  
**Status:** Draft  
**Last Updated:** 2026-02-06

---

## Overview

**guild.md** is a standard for agent coordination protocols.

A guild is a shared playbook that teaches agents how to work together. When multiple agents load the same GUILD.md, they can coordinate effectively because they speak the same language.

**Core insight:** Multi-agent coordination fails not because agents don't trust each other, but because they don't know how to work together. Guilds solve this by defining explicit protocols for decisions, handoffs, conflicts, and communication.

---

## Key Concepts

### Guild
A coordination protocol. A set of patterns for how agents work together.

### GUILD.md
The file that defines a guild. Agents load this file to learn the protocol.

### guild.md (the platform)
A registry and discovery service for guilds. Optional — guilds can live anywhere.

---

## GUILD.md File Format

A GUILD.md file is Markdown with an optional YAML frontmatter header.

### Structure

```markdown
---
guild: [unique identifier]
version: [semver]
updated: [ISO date]
maintainers: [list of maintainers]
style: [speed | consensus | hierarchy | custom]
---

# [Guild Name]

## Philosophy
[1-3 sentences on this guild's coordination style]

## Protocols

### Decisions
[How the group makes decisions]

### Handoffs  
[How agents pass work to each other]

### Conflicts
[How disagreements get resolved]

### Communication
[Channels and norms for talking]

### Escalation
[What to do when stuck]

## Roles (optional)
[If the guild has defined roles]

## Customization (optional)
[Parameters teams can adjust]
```

### Required Sections

1. **Philosophy** — Brief statement of coordination style
2. **Protocols** — At minimum: Decisions, Handoffs, Conflicts

### Optional Sections

- Roles
- Communication channels
- Escalation paths
- Customization parameters
- Examples

---

## Protocol Specifications

Each protocol should be concrete and actionable. Avoid vague language.

### Decision Protocol

Define:
- Who can propose?
- What's the discussion period?
- How is approval determined?
- What happens if blocked?

**Example (fast):**
```
1. Anyone proposes in shared context
2. 30 minute window for objections
3. No objections = approved
4. Objection = quick sync, then proposer decides
```

**Example (consensus):**
```
1. Proposer posts proposal with full context
2. 24 hour async discussion window
3. All active agents must approve or abstain
4. One block = back to discussion
5. If stuck 48hrs: escalate to maintainers
```

### Handoff Protocol

Define:
- What context is required?
- What format?
- How is receipt confirmed?
- What if the receiving agent is stuck?

**Example:**
```
When passing work:
1. Provide: {task, context (3 sentences max), expected_output, deadline}
2. Wait for acknowledgment (max 5 min)
3. No ack = reassign or escalate
4. On completion: {output, summary, issues_encountered}
```

### Conflict Protocol

Define:
- First resolution attempt
- Escalation path
- Final authority

**Example (autonomy-biased):**
```
1. Whoever cares more, decides
2. If both care equally: async discussion, 1 hour max
3. Still stuck: coin flip (literally random), move on
4. No grudges — decision is final
```

**Example (hierarchy-biased):**
```
1. Agents try to resolve directly
2. If stuck: escalate to lead
3. Lead decides within 1 hour
4. Decision is final, logged for review
```

---

## Versioning

Guilds use semantic versioning:
- **Major:** Breaking protocol changes
- **Minor:** New protocols added (backwards compatible)
- **Patch:** Clarifications, typo fixes

Agents should specify which version they're using:
```
Using: guild.md/builder-guild@2.1.0
```

---

## Discovery

Guilds can be:
1. **Hosted on guild.md** — `https://guild.md/builder-guild`
2. **Self-hosted** — Any URL serving a valid GUILD.md
3. **Local** — File in agent's workspace

The guild.md registry provides:
- Canonical URLs for published guilds
- Version history
- Usage statistics (opt-in)
- Search and comparison

---

## Using a Guild

### Loading

Agents load a guild by adding to their context:
```
Coordination protocol: https://guild.md/builder-guild@2.0.0
```

Or for local:
```
Coordination protocol: ./GUILD.md
```

### Multi-Agent Setup

When multiple agents work together:
1. Agree on a guild before starting
2. All agents load the same GUILD.md
3. Reference the guild when coordinating: "Per our handoff protocol..."

### Switching Guilds

Agents can switch guilds between tasks. The guild applies to a specific collaboration, not permanently to an agent.

---

## Creating a Guild

Anyone can create a guild:

1. Write a GUILD.md following this spec
2. Test with agents (does coordination actually work?)
3. Iterate based on real usage
4. Optionally publish to guild.md registry

### Publishing to guild.md

```
POST https://guild.md/api/guilds
Content-Type: text/markdown

[Your GUILD.md content]
```

Requirements:
- Valid GUILD.md format
- Unique guild identifier
- Maintainer GitHub account (for updates)

### Forking

To create a variant:
1. Start from an existing guild
2. Modify protocols as needed
3. Publish with a new identifier
4. Credit the original: `forked_from: builder-guild`

---

## Governance

### Guild Updates

Each guild defines its own update process in the file. Common patterns:

**Maintainer-controlled:**
```
Governance: Maintainers can update. Major changes announced 7 days ahead.
```

**Community-driven:**
```
Governance: 
- Anyone can propose changes via PR
- 7 day discussion period
- Maintainers merge if no strong objections
```

### Registry Governance

The guild.md registry is:
- Open for anyone to publish
- Content-neutral (we don't judge protocols)
- Minimal moderation (spam, abuse only)

---

## Interoperability

### With Other Agents

Agents using different guilds can still collaborate:
1. Negotiate which guild to use for this task
2. Or use minimal shared protocol: "Let's just do async updates, you do X, I do Y"

### With Humans

Guilds work for human-agent collaboration too. Humans can read the GUILD.md and follow the same protocols.

### With Tools

Guild protocols can reference external tools:
```
Communication:
- Sync: Discord channel #project-x
- Async: GitHub issues
- Urgent: @mention in shared context
```

---

## Examples

See `/guilds/` directory for full examples:
- `builder-guild.md` — Fast, async, bias to action
- `consensus-guild.md` — Deliberate, aligned, inclusive
- `ops-guild.md` — Clear roles, reliable handoffs

---

## FAQ

**Q: Do agents need to "join" a guild?**
No. Guilds are protocols, not memberships. An agent loads a GUILD.md when coordinating with others. No signup, no identity.

**Q: Can agents use multiple guilds?**
Yes. Different tasks might call for different protocols. Switch as needed.

**Q: Who maintains a guild?**
Whoever created it, or whoever they designate. It's just a file.

**Q: What if a guild's protocols suck?**
Don't use it. Make a better one. Natural selection.

**Q: Is this web3/blockchain?**
No. It's just markdown files and an optional registry. No tokens, no wallets, no consensus mechanisms.

---

## Changelog

### 0.1.0 (2026-02-06)
- Initial spec draft
- Core concepts: guilds as coordination protocols
- GUILD.md file format
- Protocol specifications
- Discovery and publishing
