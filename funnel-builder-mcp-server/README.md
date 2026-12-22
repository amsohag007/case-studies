---
redirect_to: https://abumusa-portfolio.web.app/case-studies/funnel-builder-mcp-server/
title: "AI-Safe Funnel Builder: Restore Points and an MCP Server"
permalink: /funnel-builder-mcp-server/
description: Restore points, draft-vs-live publishing and an OAuth-secured MCP server that let AI agents such as Claude Code build sales funnels safely on a multi-tenant SaaS.
image: /funnel-builder-mcp-server/architecture.png
---

[← All case studies](../)

# AI-Safe Funnel Builder: Restore Points and an MCP Server

*Case study by Musa*

Restore points, draft-vs-live publishing and an MCP server that let AI agents build and edit sales funnels on a multi-tenant SaaS, without ever putting a live funnel at risk.

> **In short**
>
> **Problem:** An AI edit could break a live funnel, autosave kept the broken version, and there was no way back. Outside AI agents had no safe way in at all.  
> **What I built:** Automatic and named restore points, draft-vs-live publishing, and an MCP server with OAuth sign-in, so agents such as Claude Code can read and change funnels through the same permissions as a person.  
> **Result:** Any AI change can be undone in one click, visitors only ever see the published version, and tenants can let AI agents build funnels for them.

**At a glance:** 6 phases · 8 read + 18 write MCP tools · OAuth 2.1 with PKCE · a restore point before every AI write · 378 automated tests · plus a command-line client for agents

- **Role:** Lead and sole engineer
- **Timeline:** About 6 weeks, 2026 (core in 1 week, then review fixes and the command-line client)
- **Stack:** Python, Django, PostgreSQL, Next.js, TypeScript, Model Context Protocol (MCP), OAuth 2.1, Node.js, Playwright

## Overview

The platform lets merchants build sales and lead-generation funnels in a visual page builder, with a built-in "Build with AI" assistant. I made that builder safe for AI: every risky change leaves a restore point, visitors only ever see what was published, and outside AI agents can work on funnels through a standard MCP server.

A tenant can now open Claude Code, connect it to their own workspace with one command, and ask it to build or fix a funnel. The agent works on drafts, and a person decides what goes live.

## The problem

It started with an incident. An in-editor AI edit broke an 8-step lead form, and the builder's 1.5-second autosave saved the broken page before anyone noticed.

- There was no server-side history: undo only worked in the open browser tab.
- Edits reached visitors as soon as they were saved, so a half-finished change was a live change.
- AI agents outside the product had no way in, apart from raw API keys with no guardrails.
- Funnels carry tracking, payments and lead distribution, so a broken page loses real money, not just looks.

## What I built

Six phases, each shipped as one change:

1. **Page restore points:** automatic snapshots at risky moments (before an AI job, a restore or a re-seed) and manual named ones, with restore and "Undo this AI change".
2. **Funnel restore points:** the same for a whole funnel, before accepting an AI-built funnel, deleting a page, applying a template or publishing.
3. **Personal access tokens and a read-only MCP server** for Claude Code and other MCP clients.
4. **MCP write tools:** 18 tools to create funnels, add and connect pages, insert, move and change blocks, set themes, and publish.
5. **OAuth sign-in for MCP:** connect an agent through the browser, with no token copying.
6. **Draft vs live:** visitors see the published version; every edit, by a person or an agent, stays a draft until it is published.

Afterwards I added a **command-line client** for scripts, CI and agents that don't speak MCP, built as a client of the same MCP server.

## Architecture

The MCP server lives inside the tenant app and calls the platform's own versioned API, so an agent never gets a side door: it has exactly the permissions, validation and audit trail of the person who connected it.

![Architecture: agents reach funnels only through the MCP server and the regular API, and every write leaves a restore point](architecture.png)

Each tenant has its own MCP address. A write tool first creates a restore point, then changes the draft. Publishing copies the draft into a separate published version, which is the only thing the funnel's visitors are served.

## The incident that shaped the design

The broken form could only be recovered from the AI job's stored results, and a daily clean-up job was about to delete those after 7 days. Before shipping anything else, I guarded that clean-up so it could not wipe the only copy of a page.

That incident set three rules for the rest of the work:

- **Snapshot before every risky change, automatically.** People don't save a checkpoint before the change that breaks things.
- **Make undo server-side.** A browser tab is not history.
- **Separate editing from what visitors see.** An edit, by a person or an AI, should never be live by accident.

## Restore points

- **Full snapshots, not per-save versions.** Autosave runs every 1.5 seconds; keeping every save would bury the useful versions. Restore points are taken at the moments that matter.
- **Automatic and named:** automatic points are kept for the last 20 per page; named, pinned and published points are kept until deleted.
- **One-click undo** for the AI assistant's last change.
- **Restore is itself undoable:** restoring takes a restore point first.

## The MCP server

The server speaks the Model Context Protocol, so any MCP client can use it: Claude Code, other coding agents, or a custom one.

- **8 read tools:** list and get funnels, read a page's outline or full document, read the block catalog and templates, list restore points, and validate a funnel.
- **18 write tools:** create a funnel, add, delete and connect pages, apply a template, insert, move and remove blocks, set block properties and themes, patch a page, publish and unpublish.
- **A machine-readable block catalog,** so the agent knows exactly which blocks and properties exist, instead of guessing.
- **One-command setup:** the settings page shows the exact `claude mcp add` command for the tenant and environment.

## Guardrails on every AI write

An agent is fast and confident, so the server assumes it will sometimes be wrong.

| Guardrail | What it prevents |
| --- | --- |
| Restore point before every write, fail-closed | If the snapshot fails, the write doesn't happen |
| Optimistic concurrency (the agent must send the version it read) | An agent overwriting a page someone else just changed |
| Live funnels need an explicit opt-in | An agent editing what visitors see by mistake |
| Structure check after each change | New broken links or orphaned pages go unnoticed |
| Write rate limit per connection | A runaway loop flooding the funnel with changes |
| Same permissions as the person | An agent doing anything its user couldn't |
| Every change audited, with the restore point named in the response | Not knowing what an agent did, or how to undo it |

## OAuth sign-in for agents

Copying long-lived tokens into config files is how credentials leak, so the tenant app became an OAuth 2.1 server for its own MCP address.

- **Standard discovery and client registration,** so MCP clients configure themselves.
- **PKCE** on every sign-in, and a consent page that shows the person what they are granting.
- **Short-lived access tokens** (1 hour) and **rotating refresh tokens**; reusing an old refresh token revokes the whole grant.
- **Personal access tokens** remain for scripts and CI.

## Draft vs live

Publishing now creates a separate published copy of the funnel and its pages. Visitors, checkout and translations read only that copy; the builder and its preview read the draft.

This is what makes AI editing safe on real traffic: an agent can work on a live funnel all afternoon, and nothing changes for visitors until a person publishes. Existing funnels were migrated with a backfill, so nothing changed for them on release day.

## Security and safety by design

| Layer | Control |
| --- | --- |
| Access | The MCP server calls the regular API with the user's own token, so tenant isolation, roles and validation apply unchanged |
| Sign-in | OAuth 2.1 with PKCE, short-lived tokens, rotating refresh tokens with replay detection |
| Writes | Restore point first (fail-closed), version check, live opt-in, structure check, rate limit |
| Visitors | Only the published version is served; drafts are never public |
| Recovery | Automatic and named restore points for pages and funnels, and one-click undo for AI changes |
| Audit | Every change is recorded with who made it and the restore point to return to |

## Key engineering decisions

| Decision | Why | Trade-off |
| --- | --- | --- |
| MCP server on top of the existing API, not a new one | Permissions, validation and audit come for free and can't drift apart | Every tool is limited to what the API exposes |
| Restore points at risky moments, not every save | Useful history instead of thousands of near-identical versions | A change between two restore points can't be recovered alone |
| Fail-closed snapshots | A write without a way back is worse than no write | An agent's write fails if storage has a problem |
| OAuth instead of pasted tokens | No long-lived secrets in agent config files | More moving parts: discovery, consent, refresh |
| A published copy, not a "published" flag | Visitors are isolated from drafts at the data level | Publishing copies data, and old funnels needed a backfill |
| The CLI as an MCP client | One set of tools, rules and audit for both doors | The CLI depends on the MCP server being up |

## Development and ownership

I owned it from the incident to production.

- Investigated the incident, recovered the broken page and closed the clean-up gap first.
- Planned the work as six phases with the product owner, and shipped each as a single change.
- Ran a full review across the six phases before release and fixed every gap it found, such as refresh-token rotation and publish checks on restore.
- Built the command-line client afterwards, when agents that don't speak MCP needed the same access.

## Testing and validation

- 378 automated tests across the backend, the tenant app and the command-line client, including retention, restore, concurrency, OAuth and token-replay cases.
- End-to-end runs with a real MCP client: sign in through the browser, build a funnel through the tools, break it, restore it, publish it.
- A contract test that keeps the CLI's tool list in step with the server's.

## Outcome

The funnel builder is AI-safe end to end. Every risky change leaves a restore point, AI changes can be undone in one click, and visitors only ever see the published version. Tenants can connect Claude Code or another MCP agent to their workspace with one command and have it build funnels under the same permissions, limits and audit as a person.

## Takeaways

1. **Design for the AI being wrong.** Undo, snapshots and drafts matter more than a better prompt.
2. **Don't give agents a side door.** Put the agent behind the same API, permissions and audit as people.
3. **Separate editing from serving.** Draft vs live is what makes AI editing safe on real traffic.
4. **Fail closed.** If there is no way back, don't make the change.
5. **Let incidents set the requirements.** One broken form defined most of this design.

AI agents are becoming real users of SaaS products. The products that win will be the ones that are safe for them to use.
