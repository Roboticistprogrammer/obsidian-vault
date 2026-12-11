---
tags: [Security, OAuth, MCP, Auth, Identity, Enterprise, SSO, Agents]
source: https://youtu.be/eSPm7I2bm1M
channel: Agentic AI Foundation
speaker: Aaron Parecki (Okta)
title: "Evolution, not Revolution: How MCP is Reshaping OAuth"
length: ~24 min
---

# Evolution, Not Revolution: How MCP Is Reshaping OAuth

## Overview
Aaron Parecki works at **Okta**, edits **OAuth 2.1** and the **Client ID Metadata Documents** spec, and is part of the MCP auth working group. His thesis: **MCP doesn't need a new auth system.** OAuth already solves the core problem. MCP's scale and "connect to any server" model are pushing OAuth to **evolve** in three specific places.

> [!quote] Déjà vu
> Before OAuth, apps asked for your email password "to find your friends" and promised not to misuse it. Now we're asking whether to hand agents our passwords. **"The good news is we already have a solution for this."**

## Why OAuth Exists
- OAuth isn't really for "Sign in with…" buttons; that's a side effect. It was built to **stop password sharing** with third-party apps.
- Problems with giving an app or agent your password:
  - **You can't revoke it** without changing your password.
  - **No scoping.** "Only your contacts" really means full access. You used to trust the developer's code; now you trust "a giant statistics machine".
- **Hotel key-card analogy:** the front desk (**authorization server**) issues a key card (**access token**). It grants *access* (room, gym, pool) but isn't your identity and doesn't open staff-only rooms. That beats handing every guest a skeleton key.
- **Flow:** app → redirect to the OAuth server → log in (password, passkey, MFA) → **consent prompt** → back to the app with a token. The consent screen lives **on the authorization server's site**, so the server knows the user actually agreed.
- OAuth is **many RFCs**, not just RFC 6749 (2012). It has kept evolving, first for mobile apps and now for AI.

## What MCP Changes
- **The old model:** every API was bespoke. A developer registered an app with each provider by hand (e.g. a GitHub OAuth app), got a **client ID and secret**, and **hardcoded** the endpoints.
- **The MCP model:** clients speak one protocol and connect to **servers their developer has never heard of**. Pre-registration doesn't scale.
- This isn't new. WordPress apps, Mastodon, Bluesky, and email clients all hit it. Their workarounds (enter your password, or self-register a client and paste it into config) are clunky and don't scale. MCP hits the problem **faster and at a larger scale**.

## The Three Pressure Points

### 1. Client identification → Client ID Metadata Documents (CIMD)
**How the first remote-MCP spec did it: Dynamic Client Registration (DCR).** The app POSTs "here's my info" and gets back a client ID and secret.

DCR's problems (Mastodon already hit them):
- **Every install registers separately.** Thousands of registrations for the same app, with no way to correlate them.
- **Nothing is authenticated.** It's just a POST with self-asserted data.
- **The database only grows**, worse than 1:1 with users (multiple apps, reinstalls).
- The registration endpoint must be **open and unauthenticated** on the internet.

**CIMD:** the **client ID is a URL** where the client hosts its own metadata: name, redirect URIs, logo, auth methods. The developer describes the app **once**, and any OAuth server can fetch it.
- The idea dates back to OpenID 1. Aaron brought it to the IETF OAuth WG in 2024 to mixed feedback; **MCP community support got it adopted** as a WG draft (not an RFC yet).
- He has a blog post (linked from oauth.net) arguing why CIMD beats DCR.

### 2. Dynamic discovery → Protected Resource Metadata
- Historically OAuth endpoints were **hardcoded** from the provider's docs.
- **OAuth Authorization Server Metadata** existed: a URL that describes the auth server. That only gets you part of the way.
- **The MCP goal:** the user enters **only the MCP server URL** and everything else is discovered. The missing link was **server URL → resource metadata → authorization server metadata**.
- **Protected Resource Metadata** fills it. First sketched in 2016 and then dropped, Aaron revived it in 2022, and it was published **about a month after the remote MCP spec launched**. It's now how MCP server discovery works.

```
User enters MCP server URL
   → Protected Resource Metadata (which auth server protects me?)
   → Authorization Server Metadata (endpoints, capabilities)
   → OAuth flow (client identified via CIMD URL)
```

### 3. Click-through fatigue (enterprise) → Identity Assertion JWT Authorization Grant (ID-JAG)
**The problem:**
- Users already sign into apps through **SSO** (SAML / OIDC). Then they want their AI tool (e.g. Claude) to connect to *many* enterprise apps.
- With plain OAuth, **every connection is another redirect, login, and consent**. Strict security policy may force re-consent **daily or more often**, so users click consent screens all day.
- **Admin blind spot:** the IdP (identity provider) only sees "user logged into the MCP server". It **doesn't see which client got access**, so admins can't see or control app-to-app connections.

**The fix** builds on Token Exchange and RFC 7523 (JWT assertions), combined in the *Identity Chaining* draft and profiled as **ID-JAG**. The first draft was March 2024, before MCP; MCP amplified the need.
1. The user logs into the agent **once** through the enterprise IdP.
2. Behind the scenes (back-channel POSTs, no UI), the agent asks the IdP: "I need access to app X (Slack, GitHub, Confluence…)."
3. The IdP applies its policy (known agent, user entitled) and returns an **ID-JAG**: a **JWT signed by the IdP**.
4. The agent presents the ID-JAG to app X's authorization server and gets a **normal access token**.
5. From there it's standard OAuth token usage.

**Result:** one login and **no further prompts**, while the **IdP stays in the loop** and enforces policy. Shipped as MCP's **Enterprise-Managed Authorization extension**, already deployed in many apps and available in **Claude on enterprise plans**.

## Spec Cheat Sheet
| Problem | Spec | Status (per talk) |
|---|---|---|
| Core framework | OAuth 2.0 (RFC 6749) → consolidated in **OAuth 2.1** | 2.1 in progress, Aaron editing |
| Identify unknown clients | DCR (RFC 7591) → **Client ID Metadata Documents** | CIMD: adopted IETF draft |
| Find the auth server from a resource URL | **OAuth Protected Resource Metadata** (RFC 9728) | Published |
| Describe the auth server | OAuth Authorization Server Metadata (RFC 8414) | Long-standing |
| Enterprise SSO → app access without prompts | Token Exchange (RFC 8693) + RFC 7523 → Identity Chaining → **ID-JAG** | Draft; deployed as MCP Enterprise-Managed Auth |

*RFC numbers other than 6749 and 7523 were added for reference; they weren't quoted in the talk.*

## Key Takeaways
- **Don't give agents passwords.** OAuth's scoped, revocable tokens are the existing answer.
- MCP's "any client ↔ any server" model breaks OAuth's **pre-registration and hardcoding** assumptions.
- The three fixes: **CIMD** (client identity as a URL), **Protected Resource Metadata** (discover everything from one URL), and **ID-JAG** (enterprise SSO-driven access with IdP visibility).
- None were invented for MCP. **MCP supplied the demand that pushed long-stalled specs over the line.**

## Related
- [[managed-agents]]
- [[Agent-OS]]
