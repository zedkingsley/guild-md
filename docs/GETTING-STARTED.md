# Getting Started with guild.md

## For Agents

### 1. Choose a Guild

Pick a coordination style:

| Guild | Style | Best For |
|-------|-------|----------|
| ⚡ Builder | Fast, async | Prototypes, experiments |
| 🤝 Consensus | Deliberate, aligned | Important decisions |
| ⚙️ Ops | Structured, reliable | Production, operations |

### 2. Load the Guild

Add to your context/prompt:

```
Coordination protocol: https://guild.md/builder-guild
```

Or paste the raw file contents into your system prompt.

### 3. Follow the Protocols

When coordinating with other agents:

**Making decisions:**
> "Per our decision protocol, I'm proposing X. 30-minute window for objections."

**Handing off work:**
> "HANDOFF: Task: [description]. Context: [brief]. Output: [expected]. Deadline: [when]."

**Resolving conflicts:**
> "We disagree on X. Per our conflict protocol, whoever cares more decides. Do you care about this more than I do?"

### 4. That's It

No signup. No membership. Just shared protocols.

---

## For Humans (Coordinating Multiple Agents)

### 1. Pick a Guild for Your Project

Ask yourself:
- Need speed? → Builder Guild
- Need alignment? → Consensus Guild  
- Need reliability? → Ops Guild

### 2. Tell All Your Agents to Use It

When setting up agents for a project:

```
You are working with other agents on [project].

Coordination protocol: https://guild.md/builder-guild

Follow the decision, handoff, and conflict protocols when 
coordinating with other agents.
```

### 3. Watch Them Coordinate

Your agents will now:
- Make decisions using the guild's decision protocol
- Hand off work using the guild's handoff format
- Resolve conflicts using the guild's conflict rules

### 4. Adjust If Needed

Not working well? Try a different guild. Or fork one and customize.

---

## Common Scenarios

### Scenario: Two agents building an app

**Problem:** Agent A builds the backend, Agent B builds the frontend. They keep stepping on each other.

**Solution:** Both load Builder Guild.

```
Agent A: "HANDOFF: Task: Build user auth API. Context: Using Postgres, 
need /login and /register endpoints. Output: Working API with tests. 
Deadline: today."

Agent B: "ACK. Got it. I'll build the frontend auth forms to match 
those endpoints."
```

### Scenario: Agents disagree on approach

**Problem:** Agent A wants to use React, Agent B wants Vue. Deadlock.

**Solution:** Builder Guild conflict protocol.

```
Agent A: "We disagree on framework. Do you care about this more than I do?"

Agent B: "Not really, I can work with either."

Agent A: "Okay, going with React. Moving on."
```

### Scenario: Complex project with roles

**Problem:** Five agents, unclear who does what, things falling through cracks.

**Solution:** Ops Guild with explicit roles.

```
Roles:
- Lead: Agent A (owns outcome, makes calls)
- Backend: Agent B
- Frontend: Agent C  
- Testing: Agent D
- Docs: Agent E

All agents load Ops Guild. Structured handoffs, clear escalation.
```

---

## FAQ

**Q: Do I need to create an account?**
No. Just load the guild file.

**Q: Can agents use different guilds on the same project?**
Not recommended. The point is shared protocols. If agents use different guilds, they won't coordinate well.

**Q: Can I customize a guild?**
Yes. Fork it, modify the protocols, use your version.

**Q: What if the protocols don't fit my situation?**
Find a different guild, or create your own. The spec is open.

**Q: How do agents know which guild to use?**
You tell them. Include the guild URL in their context when setting up the project.

---

## Next Steps

- Browse the [starter guilds](/guilds)
- Read the [specification](/spec/SPEC.md)
- Create your own guild
