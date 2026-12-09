# Taicket MCP

[![Taicket MCP connector](https://glama.ai/mcp/connectors/xyz.taicket.mcp/taicket/badges/score.svg)](https://glama.ai/mcp/connectors/xyz.taicket.mcp/taicket)
[![mcptry](https://mcptry.com/badge/io.github.demondevx/taicket)](https://mcptry.com/servers/io.github.demondevx/taicket)

Connect your Discord servers to Claude, ChatGPT, Gemini, Antigravity, Cursor, or any remote MCP client without running local servers or handling bot tokens.

Taicket MCP is a hosted remote Model Context Protocol server at **`https://mcp.taicket.xyz/mcp`**. Sign in with Discord, pick which servers your assistant is allowed to see, choose the exact permissions it can use, and manage your server configuration from chat.

- **Remote MCP Endpoint:** `https://mcp.taicket.xyz/mcp`
- **Documentation:** https://mcp.taicket.xyz
- **Account & Tokens Portal:** https://mcp.taicket.xyz/account
- **Taicket Web Dashboard:** https://taicket.xyz
- **Taicket Plans & Pricing:** https://taicket.xyz/pricing
- **Taicket Bot Docs:** https://docs.taicket.xyz
- **Official Support Server:** https://discord.gg/App3mpbpUG
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 (Discord Sign-In) + Scoped Personal Access Tokens

---

## Before You Connect

You do not need to install any local packages or expose bot tokens. You only need:

1. **Discord server access:** You must be the Server Owner, hold Administrator or Manage Server, or have a delegated Taicket role on the server you want to manage.
2. **Taicket invited to your server:** Add Taicket from https://taicket.xyz and keep the Taicket role above any roles it needs to manage.
3. **A supported MCP client:** Claude (Web, Desktop, Mobile), ChatGPT, Gemini, Antigravity, Antigravity 2.0, Cursor, DeepSeek, GLM, Cherry Studio, Cline, or Open WebUI.

Taicket MCP works on all plans: **Free ($0/mo)**, **Pro ($4.99/mo)**, and **Enterprise ($20.00/mo)**. Your server's plan limits apply automatically.

---

## Quick Setup

### Claude (Web, Desktop, and Mobile)

1. Open **Settings -> Connectors** in Claude.
2. Click **Add custom connector**.
3. Set the name to **Taicket** and the server address to:
   ```text
   https://mcp.taicket.xyz/mcp
   ```
4. Click **Connect**, sign in with Discord, choose which servers to grant access to, pick your permission toggles, and approve.
5. Once connected on Web or Desktop, Taicket is automatically available in the Claude mobile app on the same account.

### ChatGPT

1. Open **Settings -> Connectors** in ChatGPT (enable Developer Mode under Advanced Settings if your workspace requires it for custom connectors).
2. Click **Create / Add Connector**, name it **Taicket**, and paste:
   ```text
   https://mcp.taicket.xyz/mcp
   ```
3. Complete the Discord sign-in window, pick your servers and permissions, and turn on **Taicket** from the Tools menu in any chat.

### DeepSeek, GLM, Cherry Studio, Cline, Open WebUI, or Custom Clients

For clients that do not run interactive browser OAuth discovery:

1. Sign in at https://mcp.taicket.xyz/account with Discord.
2. Create a **Personal Access Token** (`tmcp_...`), select your allowed servers, scopes, and expiry (7, 30, or 90 days).
3. Add the remote server with a Bearer header:
   ```json
   {
     "mcpServers": {
       "taicket": {
         "url": "https://mcp.taicket.xyz/mcp",
         "headers": {
           "Authorization": "Bearer tmcp_your_token_here"
         }
       }
     }
   }
   ```

Full client-by-client setup guides are available at https://mcp.taicket.xyz/docs/getting-started/quickstart.

---

## Permissions & Safety Controls

Every session is scoped by the choices you make during Discord sign-in (and can be revoked at any time from https://mcp.taicket.xyz/account):

| Scope | What It Allows |
| :--- | :--- |
| `mcp:read` | Inspect servers, channels, roles, module configs, readiness, logs, and analytics. |
| `mcp:write` | Preview and apply non-destructive configuration updates across Taicket modules. |
| `mcp:deploy` | Deploy or update Discord panels, send test messages, and sync rules channels. |
| `mcp:destructive` | Required together with browser confirmation for deletions and channel/role auto-setup. |
| `mcp:autosetup` | Opt-in Server Owner scope required for Auto Server Setup templates, cross-server backups, and Enterprise one-click Taicket Module & Panel Auto Setup (with live ownership and browser confirmation). |

### Built-In Guardrails

- **Preview before applying:** Multi-module changes go through `preview_setup` first so you can review exact changes before `apply_setup` runs.
- **Browser approval for sensitive steps:** Deleting panels or commands, or running Jail / Verification auto-setup that creates channels and roles, requires opening a private confirmation link in your browser and clicking Approve.
- **Live Discord permission checks:** Every request checks your real Discord server permissions and blocks unsafe role delegation (such as assigning admin or staff roles through auto-roles or rewards).
- **Dashboard-only boundaries:** High-risk actions stay locked to https://taicket.xyz and cannot be run over MCP. This includes Temporary Admin delegation, Anti-Nuke Trusted Staff, Emergency Lockdown, Backup Restore, billing/subscriptions, and live member moderation actions (unbans, appeals, wallet or XP edits, jail releases, or deleting transcripts).
- **OAuth 2.1 security:** Mandatory PKCE S256, RFC 9728 / RFC 8414 discovery, RFC 8707 resource binding, atomic refresh token rotation with replay protection, and SHA-256 hashed token storage.

---

## Available Tools (31 Tools Across 29 Modules + Auto Server Setup & Games)

### Discovery & Inspection
- `get_user` - View your authenticated Discord account, granted scopes, and allowed servers.
- `get_discord_servers` - List servers you can manage, bot install status, and permission tier.
- `get_server_topology` - Inspect live channels, categories, custom emojis, bot health, and delegation-safe roles.
- `get_available_features` - See all 29 Taicket modules with enabled status, access level, and plan availability.
- `get_server_configuration` - Read a full server overview or specific module settings plus plan quota usage.

### Planning & Setup Governance
- `preview_setup` - Dry-run a multi-module setup plan, validate channels/roles/plan limits, and generate a confirmation plan.
- `apply_setup` - Apply a validated setup plan after confirmation (and browser approval if required).
- `get_setup_status` - Check server readiness, deployed panel health, missing prerequisites, and recent MCP changes.

### Support & Server Assistance
- `configure_ticket_system` - Standard Tickets, panels, intake forms, and quick response snippets.
- `configure_ai_support` - Support Panels 1-3, escalation hubs, rules channels, knowledge base, and exceptions (Pro/Enterprise).
- `configure_chatbot` - Community ChatBot channels, custom personality (Pro), and server FAQ context (Enterprise).
- `configure_jarvis` - JARVIS Daily Server Auditor configuration and report summaries (Enterprise).

### Moderation & Security
- `configure_moderation` - Staff/protected roles, mod logs, evidence timers, reports, trial alerts, and appeals.
- `configure_automod` - Heat rules, spam/caps/mentions/links/bad-words/raid filters, whitelists, and Discord AutoMod sync.
- `configure_autoban` - Join and profile screening rules, log channel, and exemptions.
- `configure_ai_moderation` - Moderation channels, rules channels, action matrix, and exception phrases (Pro/Enterprise).
- `configure_antinuke` - 17 protection modules, presets (`standard`, `fortress`, `vault`), quarantine role, and backup schedule (Owner or Trusted User only).
- `configure_verification` - In-Discord Captcha or Web Turnstile gate, role bindings, account age rules, and auto-setup.
- `configure_jail` - Jail role, isolated channels, staff/immune roles, rehab tasks, and structural auto-setup.

### Staff & Operations
- `configure_interviews` - Interview settings, question bank, and scoring rubric templates.
- `configure_server_dashboard` - Leadership/staff roles, vanity slug, departments, AFK watchdog, and forms.
- `configure_server_settings` - Custom bot branding, linked main server, and delegated interviewers (Real Discord Admin only).

### Community & Engagement
- `configure_leveling` - Text/voice XP rates, multipliers, level role rewards, champion role, and rank card styles.
- `configure_economy` - Store items, craft recipes, role income rules, and custom replies.
- `configure_greetings` - Welcome/goodbye messages, welcome DMs, auto-roles, and join/leave logs.
- `configure_community_engagement` - Booster Perks, Starboard, Reaction Roles, Reaction Triggers, Activity Reward, Bump Reminder, Multiplayer Games, and Match Together.
- `configure_giveaways` - Default giveaway templates, host/bypass/required role presets, and Top.gg verification channel.

### Automation, Utility & Deployment
- `configure_music` - DJ role, voice/text channels, volume/queue limits, 24/7 mode, autoplay, and search provider.
- `configure_automation_and_utility` - Custom commands, Component Builder templates, and Utility command settings.
- `deploy_discord_panel` - Deploy or update live panels in Discord channels, run test messages, or sync rules channels.
- `read_server_logs_and_analytics` - Read-only inspection of ticket stats, transcripts, moderation/security logs, Anti-Nuke incidents, interviews, and analytics.

### Auto Server Setup & Cross-Server Backups (Server Owner Only)
- `manage_server_setup_and_backup` - Inspect owner readiness (`#1` role + Administrator), browse 8 full templates, preview and apply templates or cross-server backups, and run Enterprise one-click Taicket Module & Live Panel Auto Setup with website confirmation.

### Read-Only Resources & Guided Prompts
- **Resources:** `taicket://catalog/modules`, `taicket://catalog/tiers`
- **Guided Prompts:** `guided_server_setup`, `setup_support_desk`, `harden_server_security`, `setup_community_engagement`

---

## Example Prompts to Try

- *"List my Discord servers connected to Taicket and show which modules are enabled on my main server."*
- *"Inspect my server channels and roles, then preview a complete setup for Standard Tickets, AutoMod, and Verification."*
- *"Check my moderation configuration and tell me if any log channels or required roles are missing."*
- *"Set up welcome and goodbye messages in `#welcome` and send a safe test message so I can check how it looks."*

---

## Support & Links

- **Docs & Tool Reference:** https://mcp.taicket.xyz/docs
- **Manage Connected Apps & Tokens:** https://mcp.taicket.xyz/account
- **Taicket Dashboard:** https://taicket.xyz
- **Taicket Plans & Pricing:** https://taicket.xyz/pricing
- **Taicket Features:** https://taicket.xyz/features
- **Taicket Bot Documentation:** https://docs.taicket.xyz
- **Official Support Server:** https://discord.gg/App3mpbpUG
- **Taicket Bot GitHub:** https://github.com/ImGooner/Taicket
- **Top.gg Bot Page:** https://top.gg/bot/1543003911126913145
- **YouTube:** https://www.youtube.com/@taicket | **Instagram:** https://www.instagram.com/taicketbot
- **Support:** https://mcp.taicket.xyz/support
- **Privacy & Terms:** https://mcp.taicket.xyz/privacy | https://mcp.taicket.xyz/terms
