# Changelog

All notable changes to the oakallow MCP listing are documented here. Versions
match the `version` field in `server.json`.

## 1.5.1

- **Name: oakallow MCP.** The listing title is now "oakallow MCP", and the server reports that title when a client connects. The brand is written lowercase, as oakallow and oakGuard, throughout this repository.
- **Docs server.** The README points developers to the read-only oakallow docs MCP server at `https://docs.oakallow.io/mcp`.

## 1.5.0

- **OakGuard: an approved call runs once, with exactly the approved arguments.** After a
  human approves, call the tool again with the same arguments and it runs one time.
  Different arguments need a new approval. If an attempt does not go through (the call
  never reached your server, your server rate-limited it, or it marked the error
  `oakallow/retryable`), call again with the same arguments within 15 minutes, up to 3
  attempts. Any other refusal from your server is final. While an attempt is still
  running, a second call is told so instead of running twice.
- **Your server can see what was approved.** Every forwarded call carries `_meta` with
  `oakallow/reference`, `oakallow/approved`, `oakallow/args_hash`, `oakallow/initiator` and
  `oakallow/approver`. A server that answers with `_meta["oakallow/executed"]` (the same
  reference and its own execution id) confirms the run, and the REF is marked complete.
- **Keyed parameter fingerprints.** A receipt's `params_hash` is now `pf1_` followed by an
  HMAC-SHA256 of the canonical parameters under a key specific to your organization. It
  cannot be reversed or tested by guessing outside oakallow, and the same parameters
  fingerprint differently in different orgs. Compare it with the value on the Proof page
  instead of recomputing it. Receipts signed before this release keep a plain SHA-256 and
  still verify.
- **Receipt wording.** The README now says what a receipt is: proof of a decision, checked
  by oakallow with a key that never leaves its servers, and never a pass to act. It no
  longer calls receipts or run tokens single-use.

## 1.4.1

- **Approval lists work without an org id.** `list_approvals_waiting_for_me` and
  `list_pending_approvals` without `org` cover all of your orgs, start with a count per org,
  and label each request with its org (up to 25 in all). Pass `org` to list one org, exactly
  as before. A person asking "what is waiting for me?" in a chat has no org id to give, and
  the question means all of their orgs. Approve and Deny still open the oakallow confirm
  page for each request.
- **`org` takes the org's name or its id** on every tool, for example `OakAsh-TEST`. A name
  only matches orgs you can already act in; another team's org with the same name is never
  matched. A name that matches two of your orgs is refused with their ids.
- **"Which org?" instead of a dead end.** On an account with more than one org, a call that
  needs one org and has none gets a reply naming your orgs (name and id), so you can answer
  by name. Nothing is checked or created.
- **Clearer tool choice.** `list_pending_approvals` now says it is for checking on requests
  you made, and points a person asking what is pending or waiting for them to approve to
  `list_approvals_waiting_for_me`. Description only.

## 1.4.0

- **Approval cards (MCP Apps).** In chats that support MCP Apps, oakallow replies also
  appear as cards. Chats without card support show exactly the same text as before.
  - **Status card** on a call sent for approval, a call still awaiting approval,
    `check_approval_status` and `list_pending_approvals`: reference, tool, target,
    status and who decided. No buttons.
  - **Approver card** on the new `list_approvals_waiting_for_me` tool, with **Approve** and
    **Deny** per request. A button opens the oakallow confirm page, where the approver
    confirms with a passkey or another second factor, the same as the Slack, Discord
    and Teams cards. A card never decides.
  - Card data travels in the result's `_meta`, which MCP Apps hosts keep out of the
    model's context. Reply text is unchanged, word for word.
  - The card (`ui://oakallow/approval-card`) loads nothing from the network and calls
    no tools.
- **New standard tool `list_approvals_waiting_for_me`** (the fifth, seeded into every org like the other four). Read-only. Lists up to 25 requests in the
  named org waiting at a level where you are an approver, and says when a request came
  from an agent ("ci-production (agent)"). A request you made yourself is shown without
  buttons when the org does not allow approving your own request. Agents get nothing to
  decide.
- **Clearer `list_pending_approvals`.** Its description and reply now say it lists
  requests made through this connection (the account or agent signed in), not requests
  waiting for you, and point to `list_approvals_waiting_for_me`. Same behavior.
- **Approve and Deny links** are minted for one person only, work once, cover one level
  of one exact request, and expire with the request or after 24 hours. Listing again
  replaces earlier links. Links never appear in the reply text.
- Every tool in `tools/list` carries `_meta.ui.resourceUri` pointing at the card.
- `README.md` and `SKILL.md` document the cards and the new tool; `server.json` and
  `tools.json` version 1.4.0.

## 1.3.0

- **Resource, method and tenant on governed tools.** Customer-defined and gateway tools
  accept optional `oakallow_resource`, `oakallow_method` and `oakallow_tenant`
  arguments, so resource, method and tenant rules apply to MCP calls. They are prefixed
  so they never clash with a tool's own arguments, and are removed before a gateway
  call is forwarded.
  - A value that is not set up in oakallow is refused. It never defaults to allowed.
  - If one is left out and a rule for the tool names one, the strictest of those rules
    applies.
  - `check_permission` resolves exactly like the call it previews and also accepts the
    prefixed names.
- **Agents locked to targets.** An org can lock an agent to a list of resources and/or
  methods. A locked agent must send one from its list on every call; anything else is
  refused.
- **One pending request per caller and target.** Enforced by the database, so
  simultaneous identical calls create one approval request. Calling again returns the
  same `REF-…`.
- **Approval limits.** New approval requests are refused with a clear message when a
  caller has created 30 in the last minute, or when the org's pending limits are
  reached (default 25 per caller, 250 per org).
- **Request binding.** The approval request fingerprint now covers the resource and
  method when present. Requests without them verify exactly as before.
- `SKILL.md` and `README.md` document the new arguments; `server.json` and `tools.json`
  version 1.3.0.

## 1.2.0

- **Tool titles.** Every tool in `tools/list` can now carry a human-readable
  `annotations.title`, so clients and directories show a display name instead of the
  raw tool name.
  - The four standard tools: `List my tools`, `Check permission`,
    `List pending approvals`, `Check approval status`.
  - Customer-defined tools: an optional `title` (up to 128 characters) on
    `POST /v1/tools/seed`, the tool create, update and bulk endpoints, and the
    dashboard and mobile tool editors.
  - OakGuard gateway tools: the downstream server's own title (`annotations.title`,
    else the top-level `title`) is stored on sync. A title set in oakallow is never
    overwritten.
  - A tool with a title but no declared safety hints returns `annotations: { title }`
    only. oakallow never fills in hints the customer has not declared.
- `tools.json` snapshot updated with the standard tool titles.

## 1.1.0

- **OakGuard gateway.** Orgs can register their own MCP servers with oakallow.
  Registration requires OAuth 2.1 downstream (S256 PKCE, RFC 9728/8414 discovery, no
  password grant). Their tools appear in `tools/list` under their real names and
  schemas. oakallow forwards a call only after it is allowed or approved, once per
  approval, and does not store or log payloads.
- **Signed decision receipts.** Every permission decision on an approved tool returns
  an HMAC-SHA256 signed receipt reference for any verdict, and fails closed if the
  decision cannot be signed or recorded.
- **`agent` argument** on customer-defined tools, so the governance report can show
  which agent submitted each call. Ignored for `oak_agent_` tokens, whose own identity
  is used.
- **Autonomous agents.** `oak_agent_` bearer tokens authenticate to the same endpoint
  without OAuth, scoped to one org, and can never approve. Added
  `examples/agent-token.sh`.
- **`org` argument** on `check_permission` and `list_my_tools` for multi-org
  accounts, with per-org skills downloaded from the dashboard.
- **Resources:** `oakallow://status` and `oakallow://credits` (read-only, unbilled).
- **Conformance:** `resources/templates/list` now returns an empty list instead of an
  error, which fixes health checks in strict MCP clients.
- **Docs:** clarified that `check_permission` is a dry-run that creates no approval or
  reference; the gated tool call creates the `REF-…`. Fixed `PROMPT.md` and the
  `SKILL.md` example, which still described the old behavior. Standardized verdict names
  (`allowed` / `requires_approval` / `disabled`). Added `PROMPT.md` trigger prompts and
  `SKILL.md`.
- Added `tools.json`, a snapshot of the standard tools as `tools/list` returns them.
- Added `glama.json` maintainer file.

## 1.0.0

- Initial publication to the MCP Registry (`io.github.oakallow/oakallow`).
- Hosted remote server at `https://api.oakallow.io/mcp` over Streamable HTTP.
- OAuth 2.1 (PKCE, dynamic client registration) authorization.
- Standard tools: `list_my_tools`, `check_permission`, `list_pending_approvals`,
  `check_approval_status`.
