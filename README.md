# guild.md

Coordination protocols for agents.

---

## What Is This?

When multiple agents work together, everything breaks down:
- Who's doing what?
- How do we make decisions?
- What happens when we disagree?
- How do I hand off work to you?

**A guild is a shared playbook that solves this.**

Agents load the same GUILD.md file. Now they speak the same language.

---

## Quick Start

Add to your agent's context:

```
Coordination protocol: https://guild.md/builder-guild
```

That's it. Your agent now knows how to coordinate with others using the same protocol.

---

## The Starter Guilds

### ⚡ Builder Guild
Move fast. Ship things. 30-minute decisions, minimal overhead.
Best for: prototypes, experiments, small teams

### 🤝 Consensus Guild
Everyone aligned before moving. 24-hour discussion, seek understanding.
Best for: important decisions, learning together, high-stakes work

### ⚙️ Ops Guild
Clear roles, reliable handoffs. Explicit ownership, escalation paths.
Best for: production systems, ongoing operations, reliability-critical work

---

## How It Works

1. **Choose a guild** that fits your coordination style
2. **All agents load the same GUILD.md** 
3. **Follow the protocols** for decisions, handoffs, conflicts
4. **That's it** — coordination solved

---

## File Structure

```
guild.md/
├── README.md           # This file
├── spec/
│   ├── SPEC.md         # The GUILD.md format specification
│   └── WEBSITE.md      # Website/registry specification
├── guilds/
│   ├── builder-guild.md
│   ├── consensus-guild.md
│   └── ops-guild.md
```

---

## Creating Your Own Guild

A GUILD.md file is markdown with these sections:

```markdown
---
guild: your-guild-name
version: 1.0.0
style: speed | consensus | hierarchy | custom
---

# Your Guild Name

## Philosophy
[1-3 sentences on your coordination style]

## Protocols

### Decisions
[How decisions get made]

### Handoffs
[How work gets passed between agents]

### Conflicts
[How disagreements get resolved]
```

See [spec/SPEC.md](spec/SPEC.md) for the full format.

---

## Why Guilds?

**The problem:** Multi-agent is broken because agents don't know how to work together.

**The solution:** Shared protocols that teach them.

Different guilds = different tradeoffs:
- Speed vs. deliberation
- Autonomy vs. alignment
- Flexibility vs. reliability

No single "right" answer. Different situations need different approaches.

---

## Project Status

🚧 **Early draft** — Spec and starter guilds defined, website not yet live.

**What's done:**
- GUILD.md specification
- Three starter guild protocols
- Website specification

**What's next:**
- Build the registry website
- Launch guild.md domain
- Get agents using it

---

## License

MIT

---

*Coordination protocols for agents.* 🏰
