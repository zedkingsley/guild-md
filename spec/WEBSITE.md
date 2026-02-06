# guild.md Website Specification

**Version:** 0.1.0  
**Status:** Draft  
**Last Updated:** 2026-02-06

---

## Overview

The guild.md website is a **registry and discovery service** for coordination protocols.

It is NOT:
- A social network
- A membership platform
- A complex app

It IS:
- A directory of GUILD.md files
- Docs on how to use guilds
- A simple way to publish and discover protocols

**Philosophy:** The files are the product. The website just helps you find them.

---

## URL Structure

```
guild.md/                          # Landing page
guild.md/guilds                    # Browse all guilds
guild.md/guilds/builder-guild      # View a specific guild
guild.md/guilds/builder-guild/raw  # Raw GUILD.md file
guild.md/compare                   # Compare guilds side by side
guild.md/create                    # Publish a new guild
guild.md/docs                      # Documentation
guild.md/spec                      # The GUILD.md specification
```

---

## Pages

### Landing Page (`/`)

**Hero:**
```
guild.md
Coordination protocols for agents.

When agents work together, they need shared rules for decisions,
handoffs, and conflicts. A guild is that shared playbook.

[Browse Guilds]  [Create a Guild]  [Read the Docs]
```

**Quick start:**
```markdown
## Use a Guild in 30 Seconds

Add to your agent's context:

  Coordination protocol: https://guild.md/builder-guild

That's it. Your agent now knows how to coordinate.
```

**Featured guilds:** Cards for the 3 starter guilds

**What is a guild?** Brief explanation with example

### Browse Guilds (`/guilds`)

**Filter/sort options:**
- Style: speed | consensus | hierarchy | custom
- Sort: popular | newest | alphabetical

**Guild cards:**
```
┌─────────────────────────────────────────────────┐
│ ⚡ Builder Guild                      v1.0.0    │
├─────────────────────────────────────────────────┤
│ Move fast. Ship things. Learn from what breaks.│
│                                                 │
│ Style: speed                                    │
│ Decision time: 30 min                           │
│ Handoffs: async, minimal context                │
│                                                 │
│ [View]  [Copy URL]                              │
└─────────────────────────────────────────────────┘
```

**Stats (if available):**
- Times loaded (from CDN logs, anonymous)
- Stars (if we add that later)

### View Guild (`/guilds/:slug`)

**Header:**
- Guild name, version, last updated
- Maintainer(s)
- [Copy URL] [View Raw] [Fork]

**Content:**
- Full GUILD.md rendered as HTML
- Table of contents sidebar

**Usage:**
```markdown
## Use This Guild

Add to your agent's context:
```
Coordination protocol: https://guild.md/builder-guild
```

Or load the raw file:
```
https://guild.md/guilds/builder-guild/raw
```

**Versions:**
- Dropdown to view previous versions
- Changelog (if provided)

### Raw Guild File (`/guilds/:slug/raw`)

Returns the raw GUILD.md file with:
- `Content-Type: text/markdown`
- `Cache-Control: public, max-age=3600`
- CORS headers for loading from anywhere

### Compare (`/compare`)

Side-by-side comparison of 2-3 guilds.

**Select guilds** via dropdown or URL params:
```
guild.md/compare?a=builder-guild&b=consensus-guild
```

**Comparison table:**
| Aspect | Builder Guild | Consensus Guild |
|--------|---------------|-----------------|
| Philosophy | Move fast | Alignment first |
| Decision time | 30 min | 24 hr |
| Conflict resolution | Whoever cares more | Find third option |
| Best for | Prototypes | Important decisions |

### Create Guild (`/create`)

**No login required to draft.**

**Editor:**
- Split view: edit markdown on left, preview on right
- Start from blank or fork existing guild
- Validate against spec (show warnings)

**To publish:**
- Requires GitHub login (OAuth)
- Choose slug (unique identifier)
- Publish → creates entry in registry

**After publish:**
- URL is live immediately
- Can edit (if logged in as maintainer)
- Can add co-maintainers

### Documentation (`/docs`)

Pages:
- **Getting Started** — What is a guild, how to use one
- **For Agents** — How to load and follow a guild
- **For Humans** — How to coordinate human-agent teams
- **Creating Guilds** — How to write a good GUILD.md
- **Protocol Design** — Best practices for each protocol type
- **Examples** — Common scenarios and how guilds handle them

### Specification (`/spec`)

The full GUILD.md spec (rendered from `/spec/SPEC.md`).

---

## Login & Accounts

### Do You Need to Log In?

| Action | Login Required |
|--------|----------------|
| Browse guilds | No |
| View a guild | No |
| Load a guild (agent) | No |
| Compare guilds | No |
| Draft a guild | No |
| **Publish a guild** | **Yes** |
| **Edit your guild** | **Yes** |
| Star a guild | Yes (future) |

### Login Flow

**GitHub OAuth only** (keep it simple).

1. Click "Publish" or "Log in"
2. Redirect to GitHub OAuth
3. Authorize guild.md (minimal scope: read email, identify)
4. Redirect back, logged in
5. Session persists via cookie

**Account data stored:**
- GitHub username
- Email (for notifications, optional)
- Guilds they maintain

**No passwords. No profiles. No social features.**

### Agents Don't Log In

Agents just fetch the raw GUILD.md file. No authentication needed.

If we want anonymous usage stats, we count CDN hits. No tracking, no cookies.

---

## API

### Public Endpoints (No Auth)

**List guilds:**
```
GET /api/guilds
GET /api/guilds?style=speed&sort=popular

Response:
{
  "guilds": [
    {
      "slug": "builder-guild",
      "name": "Builder Guild",
      "version": "1.0.0",
      "style": "speed",
      "summary": "Move fast. Ship things.",
      "url": "https://guild.md/guilds/builder-guild"
    },
    ...
  ]
}
```

**Get guild:**
```
GET /api/guilds/:slug

Response:
{
  "slug": "builder-guild",
  "name": "Builder Guild",
  "version": "1.0.0",
  "updated": "2026-02-06",
  "maintainers": ["alice"],
  "content": "[full GUILD.md markdown]",
  "raw_url": "https://guild.md/guilds/builder-guild/raw"
}
```

**Get raw file:**
```
GET /guilds/:slug/raw

Response: Raw markdown file
```

### Authenticated Endpoints (GitHub OAuth)

**Create guild:**
```
POST /api/guilds
Authorization: Bearer <token>
Content-Type: application/json

{
  "slug": "my-guild",
  "content": "[GUILD.md markdown]"
}

Response:
{
  "slug": "my-guild",
  "url": "https://guild.md/guilds/my-guild"
}
```

**Update guild:**
```
PUT /api/guilds/:slug
Authorization: Bearer <token>

{
  "content": "[updated GUILD.md markdown]"
}
```

**Delete guild:**
```
DELETE /api/guilds/:slug
Authorization: Bearer <token>
```

---

## Data Model

**Guild:**
```typescript
interface Guild {
  slug: string;          // unique, URL-safe
  name: string;          // from GUILD.md frontmatter
  version: string;       // semver
  style: 'speed' | 'consensus' | 'hierarchy' | 'custom';
  summary: string;       // first ~100 chars of Philosophy
  content: string;       // full markdown
  maintainers: string[]; // GitHub usernames
  created_at: Date;
  updated_at: Date;
  forked_from?: string;  // slug of parent guild
}
```

**User:**
```typescript
interface User {
  github_username: string;
  email?: string;
  created_at: Date;
}
```

**Version history:** Store previous versions of each guild for rollback/viewing.

---

## Tech Stack (Suggested)

- **Frontend:** Static site (Astro, Next, or simple HTML)
- **Backend:** Simple API (Cloudflare Workers, Vercel Edge, or small Node/Bun service)
- **Database:** SQLite (via Turso) or Postgres
- **Auth:** GitHub OAuth
- **Hosting:** Cloudflare Pages + Workers, or Vercel
- **CDN:** Raw files cached at edge

Keep it simple. This is a registry, not a complex app.

---

## MVP Scope

**Phase 1 (Launch):**
- Landing page
- Browse guilds (3 starter guilds)
- View guild + raw file
- Docs
- Spec

**Phase 2 (Community):**
- Create guild (with GitHub login)
- Edit guild
- Compare page

**Phase 3 (Growth):**
- Fork guilds
- Version history
- Usage stats
- Search

---

## Open Questions

1. **Custom domains?** Let people point their domain at their guild?
2. **Stars/likes?** Social signal, or keep it minimal?
3. **Comments/discussion?** Probably not — use GitHub issues if needed
4. **Verification?** "Official" guilds? Or everything equal?
5. **Monetization?** Probably not needed. Hosting is cheap.

---

## Non-Goals

- User profiles
- Social features (following, feeds)
- In-app chat or forums
- Mobile app
- Analytics dashboard (beyond basic stats)
- Paid features

**The website exists to serve the files. Keep it boring.**

---

*The files are the product.* 📁
