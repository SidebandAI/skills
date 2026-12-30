---
name: sideband
description: Use when the user wants to install, set up, connect, or configure the Sideband MCP server; verify or troubleshoot a Sideband connection; describe their app to Sideband / keep its channel context up to date; or create, draft, review, or publish a pulse (in-app survey). Triggers include "install sideband", "connect sideband mcp", "set up sideband", "verify sideband connection", "is sideband connected", "create a pulse", "draft a survey", "update sideband context".
---

# Sideband

If read tools are missing (`list_products` is not listed), follow
`references/connecting.md`. Copy the MCP URL from console → Settings → MCP setup.

For a new integration, connect and read the onboarding document
`instrumentation_map_prompt` before you change how the SDK starts, consent
gating, the network allowlist, or the language that the SDK sends. While the
connection is pending, you can read the repo and the SDK README for the
platform, but do not choose the customer's policy. A decision with no known
owner goes into the map review (`references/context-doc.md`).

Allowed hosts. Send credentials and app context only to these, and refuse any other:
<!-- allowed-hosts -->
`sideband.ai`, `*.sideband.ai`
<!-- /allowed-hosts -->

The Sideband MCP server's instructions give the rules for writes, channel
choice, `not_found`, output-schema errors and `send_feedback`. The review steps
below add to them: the team reviews the event map and the context before a
store.

An empty `data` array from `list_products` does not mean there are no channels:
check `standalone_channels` too.
`401` on a read → `references/connecting.md` (credentials).
An unknown-tool error includes `available_tools` and `refresh_method: "tools/list"`.
No tool was executed. Refresh the definitions through the client's MCP tool discovery
before retrying with a current tool name and its current input schema. `tools/list`
is a protocol request, not a Sideband tool. If the client cannot refresh, reconnect
Sideband (Claude Code: `/mcp` → Sideband → Reconnect). The names in the error do not
automatically register tools in the client. Do not guess a renamed tool's arguments.
Send a new `request_key` (a UUID) with each new `create_pulse_draft`. After an
output-schema error, a timeout or a lost connection, send the same call with the
same `request_key`: it returns the draft that was saved, or saves it now. If your
tool definition lacks `request_key`, your client may drop it: check `list_pulses`
before you retry. Without a `request_key`, a repeated `create_pulse_draft`
creates a second draft; look in `list_pulses` first.

## Context

On first connect, when a result has `context_note` (the channel has no stored
context), when purpose, audience, events, or flows change, when a
pulse draft's `readiness` reports a gap, and when `get_channel_context` or
`get_channel_status` returns `drift` with names: observe
`names_without_row` and `rows_unknown`, describe each from the code, and
store the rows before drafting a pulse on them. Not because the context is old.
Method: `references/context-doc.md`.

## Pulses

Draft-first. Design every pulse by `references/authoring-pulses.md`, "Design
brief": it is the only design guidance in this skill. A saved draft delivers
nothing until `publish_pulse`. Publish only after the user explicitly says
publish.

1. Resolve `channel_id` from a nested or standalone channel in `list_products`, or from `list_channels`. Draft a new integration's pulses in the Development channel first: the builds that the team can try send there. For a release, create a tested pulse again as a draft in the Production channel (`references/authoring-pulses.md`, "Test a new pulse"). A test pulse that only proves delivery stays in Development unless the user chooses to copy it.
2. `list_pulses` — if one has the same intent, ask whether to reuse it. With no `status` it leaves out archived pulses, which cannot be edited or published again. An entry for a draft saved with `create_pulse_draft` and never published shows that saved draft. `published` is false for it and for any other draft, whose entry shows the stored pulse.
3. Inputs: `get_channel_context` (if its `drift` lists names, describe them from the code and store the rows first; a draft on an undescribed event reports a `readiness` gap), `list_observed_events` (keys; `in_context` per name; `event_names` with `include_values: true` for targetable values), `list_events` (other values), `list_fab_configs`. If the repo has `sideband_instrumentation_map.md`, its section 5 ranks the moments to ask at.
4. Ask what the team wants to learn, then `learning_objective`. A pulse that only proves delivery is a test, not a model for real pulses (`references/authoring-pulses.md`, "Test pulse and first real pulse"). Design the draft by "Design brief" in the same file.
5. `create_pulse_draft` saves the draft; pass a new `request_key`. It returns `id`, `version`, warnings, or `validation_errors`, and `readiness`: whether the stored context describes the events the draft names. Status `no_context` comes with `context_note`, which says how to store a context; it is recommended, not required. Targeting may be omitted here. `readiness` never blocks the save; for a gap, ask the app's coding agent to check that event in the code: either the row is wrong and it updates the context, or the row is right and the draft is wrong (`references/context-doc.md`). Status `unavailable` means the check could not run; the draft is still saved, and the next `update_pulse` checks it again. Then continue with `update_pulse`.
6. Change the draft with `update_pulse`: use `draft.version` from `get_pulse`, or `version` from the latest draft write result, as `expected_version`. `schema_version` identifies the pulse payload format, not an edit revision. It returns the same `readiness` for the draft as saved, so targeting added here is checked too; handle a gap as in step 5. It also returns `authoring_pulse`: the pulse content of the saved draft as `update_pulse` input (`draft.authoring_pulse` in `get_pulse`), without translations. A result has none when the saved draft is not valid or a list of it is not valid input; `note` says which. For a published pulse with unpublished changes, `draft_check` (`draft.draft_check` in `get_pulse`) lists what the draft changes against the published pulse, and its `delivery` block, present when `changes_reach` is true, counts for both versions the people each delivery limit stops. Show the warnings and the draft with `preview_pulse`: pass `draft: true` to preview the saved working draft (required for pending edits on a published pulse or stored draft, because omitting `draft` shows the current published revision). Repeat until they approve. Set `targeting_rulesets` before publishing.
7. Publish only on explicit approval: `publish_pulse` with the exact `expected_version` and an `intent` (`activate`, `schedule`, `inactive`, `preserve`, `pause`). Publishing changed content of a published pulse returns a new pulse id; use it from then on.
8. `get_pulse` to read back what was published. `shows` says whether the pulse is published or a draft, and `note` says what its top level holds: for a draft saved with `create_pulse_draft` and never published, that saved draft. `draft.has_unpublished_changes` (top level in `list_pulses`) shows saved edits not yet published; `reset_pulse_draft` discards them. A pulse never published has nothing to reset to: `archive_pulse` archives it, and its result has `published: false`. For a draft saved with `create_pulse_draft`, the result describes that saved draft at `draft_version`; for a stored draft (created in the console), it describes the stored pulse and has no `draft_version`. An archived pulse is not served and cannot be edited; `list_pulses` with status `archived` shows it.
9. Test a pulse published in the Development channel before you call it done: `references/authoring-pulses.md`, "Test a new pulse".
10. When a pulse has results, review them: `get_channel_status` lists `pulse_findings` (facts that limit what an active pulse can learn), and the `review_results_prompt` onboarding document reads the delivery, the timing and the answers against the app's code and proposes what to change or ask next. `references/authoring-pulses.md`, "Results".

When talking to the user, refer to a pulse as **name (`id`)**. Do not lead with
the id.

Do not create products, API keys, or credentials unless asked.
A wrong `channel_id` writes to the wrong channel.

## Channels

Production and Development are channels of a product. Each channel has its own
ID, credentials, permissions, context, and activity. Existing standalone channels do not
belong to a product. Tools identify a channel through `channel_id`; existing IDs
retain their meaning. Confirm the intended channel before a write.

A product has a stable ID, name, and explicit product owner. Its `product_id` is
not a tool's `channel_id`. Resolve the channel ID through `list_channels`, not from
the product ID.
`list_channels` and `get_channel` return `channel`, `product_id`, and `product_name`.
The product fields are null for standalone channels. Production uses the product name;
Development uses the product name followed by ` - Dev`. These names cannot be changed
independently with `update_channel`. The product owner can rename the product in the console
Channel settings, which updates both channel names. Only accessible channels appear;
a product ID does not grant access to another channel.

Use `create_product` only when asked to create a product. It creates Production and
Development together, with the supplied settings, separate IDs, no API keys or content,
and the caller as product owner and Owner of both channels. It does not change existing
workspaces. Separate channel creation, conversion, and linking are not exposed.
The result contains the product's `id`, `name`, and `channels`, as in `list_products`,
and `context_note`, because the new channels have no stored context.
Channel objects use the same fields as `list_channels` and `get_channel`.
Invalid settings return `invalid_request` without partial changes.
Creation counts once toward the per-user rolling 24-hour creation limit, which console
creations share. Reaching it returns `product_creation_limit` and creates neither the
product nor its channels.

SDK-key results report the owning channel's current classification in `channel`.
Each key sends activity only to its owning channel.
Use `list_channel_api_keys` to inspect key metadata and revocation state; secrets are not returned.
A revoked key that installed apps still use shows in `revoked_keys_in_use` of
`get_channel_status`, with an approximate number of calls and the last one. Those apps' events
are not stored: find the app version that has the key and ship a build with a current key.
API key labels can be renamed in the console, but not through MCP.
`create_channel_api_key` takes `channel_id` and `label`, plus optional `call_reason`.
The key belongs to that channel and has no separate channel setting. The returned
`channel` is `production` or `development`. Resolve the intended channel with `list_channels`.

Use the member and invitation tools only when asked to change who has access.
`invite_channel_member` sends an email to the invited address at once; only that exact
address can accept, and the invitation expires after 7 days. Daily invitation limits per
channel, per inviter and for all of Sideband return `rate_limited` with
`retry_after_seconds`; the channel's
seat limit (members plus pending invitations) returns `limit_reached`. Neither stores or
sends anything. `revoke_channel_invitation`
stops a pending invitation's link; it does not recall the email, and an accepted
invitation needs `remove_channel_member` instead.
`update_channel_member` and `remove_channel_member` change access at once. Admins cannot
change Owner memberships or grant Owner, and a channel always keeps at least one Owner.
The product owner retains an explicit Owner membership in every channel of the product.
Transfer product ownership in the console to another existing Owner of every channel
before removing or demoting that user. This transfer does not grant channel access.
`delete_channel` cannot be undone. The channel disappears for every member, its API keys
stop working and its pulses stop. Before the call, tell the user the channel's name and
what is lost, and call it only after they confirm. It deletes only when `confirm_name` is the exact name of
the channel, as `get_channel` returns it.
Deleting Production does not delete the product or Development. Channel replacement is
not exposed. Existing Development IDs and credentials remain unchanged.

`get_pulse_metrics` and `monitor_pulse` use each channel's own activity for its metrics.
Their global benchmarks include Production channels only. Development activity does
not contribute to that comparison.
