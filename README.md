# `voxora-web`

Web frontend for the multi-tenant, white-label AI Call Assistant platform (**Vite + React.js + TypeScript**).

## Responsibilities
- **Tenant Workspace:** Auth/MFA, workspace switcher, dashboard & analytics, 8-section AI Agent Builder (with sandbox test UI), Knowledge Base & tool toggles, phone numbers & routing, live calls, call history & exports, contacts/tickets/handoff, integrations, team, billing, and settings.
- **Super Admin Console:** Distinct platform-scope administration shell for tenant lifecycle, plans/entitlements, provider health, feature flags, and audited break-glass support access.
- **Security:** Calls `voxora-backend` (`/api/v1`) only — never holds provider credentials, LLM keys, or internal service secrets in browser bundles.

## Development Setup

*Stack:* Node.js (LTS), Vite, React.js, TypeScript.

```powershell
# Once package.json is scaffolded:
npm install
Copy-Item .env.example .env.local
npm run dev
```

## Git & Branching Rules
- Branch from **`develop`** only using **`feat_`**, **`fix_`**, or **`chore_`** prefixes.
- Never commit secrets or `.env` files (only public `VITE_*` config belongs in client env).
- See outer workspace `AGENTS.md` / `CLAUDE.md` for mandatory branch, commit, and push approval rules.
