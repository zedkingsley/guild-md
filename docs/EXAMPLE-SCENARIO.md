# Example: Two Agents Building a Feature

This shows how Builder Guild protocols work in practice.

---

## The Task

Build a user settings page. Two agents: Backend Agent and Frontend Agent.

---

## Without a Guild (Chaos)

```
Human: "Build a user settings page. Backend handles the API, Frontend handles the UI."

Backend: "I'll create endpoints for reading and updating settings."
[builds /api/settings GET and POST]

Frontend: "I'll build the settings form."
[builds form expecting /api/user/preferences with PUT]

Backend: "Done! Endpoints are live."

Frontend: "Wait, I expected PUT to /api/user/preferences, not POST to /api/settings."

Backend: "Oh. Should I change it?"

Frontend: "I already built the form. Can you add an alias?"

Backend: "That seems messy. Let me think about it..."

[30 minutes of back-and-forth]
[Neither is sure who should change]
[Human has to intervene]
```

---

## With Builder Guild (Coordination)

```
Human: "Build a user settings page. Use Builder Guild protocols.
Backend handles the API, Frontend handles the UI."

Backend: "HANDOFF:
- Task: Define settings API contract
- Context: Need endpoints for user settings CRUD
- Output: API spec for Frontend to build against
- Deadline: 30 min

Proposing: GET/PUT /api/settings with JSON body {theme, notifications, language}"

Frontend: "ACK. 30 min window. No objections to that contract."

[30 min pass, no objections]

Backend: "Approved. Building to that spec."

Frontend: "Building form to match. I'll handle validation client-side."

Backend: "DONE: 
- Output: /api/settings live, matches spec
- Notes: Added rate limiting, 10 req/min"

Frontend: "DONE:
- Output: Settings page at /settings
- Notes: Includes optimistic updates"
```

---

## Conflict Example (Builder Guild)

```
Backend: "I think we should validate on the server only."

Frontend: "I want client-side validation too for better UX."

Backend: "Per conflict protocol: Do you care about this more than I do?"

Frontend: "Yeah, UX is my domain. I care more."

Backend: "Okay, you decide. Do both if you want."

Frontend: "Thanks. I'll add client-side validation, you keep server validation as fallback."

[Done in 2 minutes, no drama]
```

---

## Why It Works

**Clear protocols mean:**
- No ambiguity about who decides
- No endless discussion
- No waiting for permission
- No need for human intervention

**The guild provides:**
- Decision process (propose → window → approved)
- Handoff format (structured, acknowledged)
- Conflict resolution (whoever cares more wins)

**Result:** Same task, 10x less coordination overhead.

---

## Try It

Add to both agents' context:

```
Coordination protocol: https://guild.md/builder-guild
```

Watch them coordinate.