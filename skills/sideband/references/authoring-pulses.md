# Authoring pulses

Draft first. Review with the user. Publish only on explicit approval.

## Design brief

This section is the only design guidance in this skill. The other sections
give the tool mechanics. `validate_pulse` is Sideband AI's review of a saved
draft: where the channel has it, run it on each draft, show its suggestions to
the user, and correct the draft.

### Start

- Start from what the team wants to learn: a decision, a gap in what they
  know about their users, or something they are about to build. Ask for it
  every time. Save it as `learning_objective` in the user's words, not as a
  restatement of the first question.
- If the team has no question yet, propose one or two. For each, give the
  moment, who to target and why those people can answer, and what the team
  would do with each likely answer. Draft only what they choose.
- Fill in the rest from the channel context and this brief. Ask the user only
  when two readings of the goal give different pulses.

### Moment and audience

- Trigger on a user-initiated event: a direct user action (opened create,
  saved, tapped), or an at-rest arrival that the event map in the channel
  context defines with its de-duplication rule. Ask when the experience is
  finished, not mid-task.
- Do not trigger on `system_*` events, app lifecycle events, or an event whose
  context row's `notes` start with `history only: not a pulse trigger`.
- Ask about the experience that the trigger marks, not about the product in
  general.
- A person who did not do something did not necessarily reject it. Do not
  ask them why they decided against it.
- A narrow audience is valid. Name what it leaves out in the summary; do not
  ask for a representative sample. Explicit audience or measurement
  requirements in the goal still apply.

### Entry

- Default: a sheet that opens on a `yes_no` question. It is a sentiment split:
  yes (`thumbs_up`) is a good experience, no (`thumbs_down`) is not.
- A sheet can open on `multiple_choice` when the first question is not a
  judgment of the experience. A `yes_no` first question likely gets more
  responses: tell the user. When the user chooses `multiple_choice`, keep it.
- When the channel has a FAB config, offer the user a sheet, a FAB or a
  snackbar, and a toolbar for a web audience. Let the user choose.
- A FAB opens on `multiple_choice`: the button label already asks, and the tap
  is the answer. A snackbar and a toolbar open on `yes_no`.
- The FAB label and the first question are one line: set `fab_title` and the
  first `prompt` to the same text. Write it about the moment of the trigger.
  Each person decides from the label alone whether to tap.
- Open on something each person can judge in the moment, not a check of a
  fact (`Did you know about X?`, `Are you subscribed?`).
- Never open on `free_text`.

### Wording

- Use a few words in every string that the respondent sees: each `prompt`,
  choice label, `fab_title`, `sentiment_sheet_eyebrow` and completion `title`.
  Prefer `What got in the way?` to `What was the main reason you did not save
  this countdown?`, and `Too many fields` to a sentence.
- Ask one thing in each question.
- Use neutral words. Do not lead, and do not blame the respondent.
- Use a real time window, not `lately` or `often`.

### Answers

- Give 2–5 choices, including a `system_other` catch-all. Each choice is a
  different reason that the team would act on.
- Keep positive and negative choices balanced.
- Do not add a choice for each finding that a review gives. Keep the choices
  that separate the reasons best.
- Keep the authored order (`shuffle_choices: false`) only for a scale.

### Flow

- Each path that a person sees has 1–3 questions. Other paths can add more
  questions to the pulse.
- Branch on the first answer when each side has something different to tell
  you: give that side its own short `multiple_choice` follow-up. After a
  `multiple_choice` first question, group the choices that lead to the same
  follow-up.
- Do not let a question steer the answer to the next one.
- An optional `free_text` question can end a path, for anything else. Never
  make it required.
- End every path on the thank-you screen, and say there what the feedback will
  improve. Leave it out only when the user asks.
- Never show the store rating prompt (`app_rating`) only after a positive
  answer, and never offer anything for a rating.

### Size

Tell the user each reach warning from `validate_pulse` ("Review") before they
publish.

- `low_response_volume`: widen the targeting or plan a longer run.
- `broad_audience`: make sure the user wants that. To narrow it, use conditions
  or `sampling`. Use `max_responses` only to stop a run, not to size it.
- `limited_history`: do not call the targeting too narrow from it.
- `language_not_delivered`: give the user both choices, a translation or
  `serve_untranslated`. A pulse can be for its translated languages only, on
  purpose.
- Reach or exposure that Sideband could not measure is a limit on the
  evidence, not a defect and not a pass.

## Create

Required to publish: `channel_id`, `name` (console identifier, not user-facing copy),
`questions`, `targeting_rulesets`.

Also set `sentiment_sheet_eyebrow`: user-visible copy above the first yes/no
question. Publication does not check it. A pulse with no yes/no question keeps
it, but the sheet does not show it.

`learning_objective`: the goal, at most 2,000 characters. Review uses it to
judge whether the questions answer the goal. Optional to save; if the user
declines, omit it.

### Test pulse and first real pulse

A new integration needs two different pulses. Say which one you are drafting.

- **Test pulse:** a moment a tester can trigger by hand, with a simple question.
  It proves that the integration delivers a pulse and records an answer. It
  is not a model for later pulses. Copying it to Production is the user's
  choice, not the default next step.
- **First real pulse:** starts from what the team wants to learn ("Design
  brief", "Start").

`create_pulse_draft` saves a draft and needs write access. Only `channel_id` is
required; it returns `id`, `version`, generated defaults, graph warnings and
delivery warnings, or
`validation_errors` for content that cannot be built yet. Show those. The draft
delivers nothing until `publish_pulse`. Targeting may be omitted in a draft; it
is required to publish.

Pass a `request_key`: a unique value, such as a UUID, that you make for one
intended draft (letters, digits and `. _ : -`, 128 at most). If the result is
lost or your client rejects it, send the same call with the same `request_key`.
When the first call saved the draft, the repeat creates nothing and returns the
draft as it is now, with `already_existed: true`; `effect` says whether it is
published or archived since. The same key with different content returns
`conflict` with the `pulse_id` of the saved draft: change that draft with
`update_pulse`, or use a new key for another draft. A key counts for one user in
one channel and does not expire. If your client's tool definition has no
`request_key`, send it anyway, and look in `list_pulses` before a retry: some
clients remove a field that their copy of the definition does not have.

Its `readiness`, which `update_pulse` also returns for the draft it saves,
checks only the events the draft names (trigger events,
condition `event_name` / `event_names`, the anchor of an `event_relative`
window) and the metadata keys it filters them on, against the stored context:
a row exists, its firing moment is not `unknown`, it declares every platform a
ruleset that restricts platforms can target it on (a ruleset where all three
platforms are possible adds no platform check), and it lists the filtered
keys. The draft is saved whatever it says. Status `unavailable` means the
check could not run (the database was unavailable): it reports no gaps, and the next
`update_pulse` on the draft checks it again. For each gap, the app's
coding agent inspects the app's code for that event. If the row is wrong, it
updates that row (keeping unrelated content and recorded uncertainty) and
stores the whole document with `update_channel_context` and the given
`context_version`. If the row is right, the draft is wrong (for example it
targets a platform where the event does not fire, or filters on a key it does
not carry): no context write; fix the draft. Either way, the draft continues
with `update_pulse`. `format_migration_required` gives a `migration`
instruction instead. Catalog evidence is not proof of the code, and `ready`
does not judge the facts in `not_judged` (feature meaning, audience intent,
delivery surface, identity). Change the context only for the gaps it names.
Do not estimate reach from catalog counts: they show that events arrive, not
how many people a pulse will reach.

`publish_pulse` takes the exact saved `expected_version` and an `intent`:
`activate` (now; no start time), `schedule` (future `starts_at`), `inactive`
(saved as a draft, not delivering; `get_pulse` reports `published: false`; no start or
end time), `preserve` (keep the current delivery state) or `pause` (published, not
delivering). Call it only after the user explicitly says publish.

Optional: `base_locale`, `serve_untranslated`, `expires_at`, `max_responses`,
`redisplay_cooldown_days`, `sampling`.
`sampling` is `{ "value": N }` with an integer `N` from 0 through 99, or null
for everyone. Each person's identity goes into one of 100 buckets, with a salt
for each pulse. A person whose bucket is at or under `N` can get the pulse, so
0 admits nobody, and the same person is always in or always out. With
`sampling` set, a person with no identity never gets the pulse.
`max_responses` stops the pulse for everyone when its total responses reach
the number.
`completions`: `[{ "title", "body", "actions": [...] }]` (array; omit the field
for the default thank-you; `[]` for no thank-you screen). Each action needs `label` and `action.type`:
`dismiss` or `app_rating`. `app_rating` opens the store rating prompt. At
least one action on a custom completion.

## Review

`validate_pulse` reviews the saved working draft without changing or publishing it.
It requires the existing `mcp_il_tools` and `intelligence_layer` access gates.
A review usually takes longer than one call waits. The call waits up to about 40 seconds;
when the review is not done, the result has only `status` `queued` or `running`, the `run`
(`id`, `status`, `started_at`), `waited_seconds` and a `message`, and the review continues
on Sideband. The `run` of a completed review also has `completed_at` and `reused`. A `validate_pulse` call with the
same `channel_id`, `pulse_id` and `replaces_pulse_id` joins that review, and returns its
result when it is done (with `run.reused` true for an hour, while the saved draft and
the pulse's last Monitor read are unchanged). It does not start a second review. When the
review failed, the next such call returns the failure (`upstream_error` or
`upstream_busy`, with the `run`), and a later call runs the review again. While your
review of the pulse runs for another saved draft or another `replaces_pulse_id`, a call
returns `review_in_progress` with the `run`.
When the saved draft or the pulse's last Monitor read changes after a call and before its
review starts, the review does not run, and a call that waits for it returns
`review_inputs_changed`. For these rules, a change of the stored context counts as a change
of the saved draft. So does a change of the app summary (below) when there is no stored
context.
Each `validate_pulse` review and each `monitor_pulse` read that starts or runs again is a
model-backed run that counts toward hourly budgets for the channel, for the user and for
all of Sideband. Its model cost also counts toward daily spending limits for the channel and
for all of Sideband, which reset at 00:00 UTC. Over a budget or a limit the call returns
`rate_limited` with `retry_after_seconds`, `limit_scope` (`channel`, `user` or `deployment`)
and `limit_budget` (`runs_per_hour` or `model_spend_per_day`), and nothing runs. A join, a
reuse or a returned failure starts no run.
A `validate_pulse` review whose model input is over Sideband's size limit returns
`input_too_large` with `input_bytes` and `limit_bytes`, and makes no model request. When
the stored channel context and the saved draft are over the limit, the error names the
larger in `part` (`channel_context` or `pulse_draft`) with `part_bytes`, and the review
uses no budget: shorten that part with `update_channel_context` or `update_pulse`.
`monitor_pulse` needs a published pulse (`published: true` in `get_pulse`): active,
paused or archived. For a pulse with `published: false`, which includes a pulse published
with intent `inactive` and a pulse created in the console and not published (archived or
not), the call returns `not_published`, and nothing runs. To stop
delivery and still read results, publish with intent `pause`, not `inactive`.
A `monitor_pulse` read can take longer than one call waits. The call waits up to about 40
seconds; when the read is not done, the result has `status` `queued` or `running`, the
`run` and a `message`, and the read continues on Sideband. A `monitor_pulse` call with the
same `channel_id` and `pulse_id` joins that read while it runs, and returns its result
when the read completes during the call (`run.reused` false). After the read completed, such
a call returns that result for 10 minutes (`run.reused` true), while the pulse is not
published again, paused, resumed or archived; `as_of` gives the time of the measurements,
and later responses are not in it. A join or a reuse starts no second read. When the read failed, the next such
call returns the failure, and a later call runs the read again.
The channel's `pulse_editor_v2` flag selects the new review workflow when enabled
and the legacy review when disabled or absent. Both return the same result
format. This flag does not block draft creation, updates, or publication through MCP.
When the channel has no stored context, both reviews also read the app summary that
Sideband made from the product's public pages, if there is one, as unverified text. It does
not change `readiness`, which checks the stored context only.

The result gives what Sideband AI suggests, not the review's criteria:

- `summary`: the review of the draft, with the limits of the evidence, such as a
  measurement that was not available.
- `suggestions`: the changes to make to the draft, the most important first. It is empty
  when Sideband suggests no change. A suggestion holds `change` (an instruction),
  `optional`, `question_ids` (the ids of the affected questions and completions) and
  `ruleset_indexes` (the zero-based indexes of the affected `targeting_rulesets`).

Show the suggestions to the user. A suggestion with `optional` true is about a valid
choice with a likely cost, which `change` states: tell the user the cost, and change the
draft only if they want to. The suggestions include Sideband's fixed
checks of the draft's shape (questions, routes, path length, open text, the opening
question). `checklist` holds the `version` of the review.

A review can be incomplete: `complete` is `false` when the reviewer could not assess a
part of the draft, and `summary` says which. When Sideband's reach estimate was not
computed, `reach` has `status` `not_computed` and its `reason` says why. An incomplete
review is not a finding against the draft.

The result's `readiness` is the context readiness of the draft that was reviewed
(`draft_version`), in the form that `create_pulse_draft` and `update_pulse` return. It
is read when the review runs, and the reviewer gets the same readiness as evidence; a
reused result (`run.reused` true) has the readiness of that time. A `gaps` status names
each event that the stored context does not describe well enough (`missing_row`,
`unknown_moment`, `platform_not_declared`, `metadata_key_not_listed`), with an
instruction for the app's coding agent.

The result's `reach` is Sideband's estimate of the draft's audience from the
channel's last 21 days of events. It counts only people who can get the pulse:
an SDK version that shows its entry, a language it is delivered in, no opt-out,
and outside the channel's cooldown. When `status` is `computed`,
`outlook.summary` says how many people would see the pulse in a 3-week run,
which share of the channel's active people that is, and how many responses to
expect a week. The response rate is an assumption from other pulses with the
same entry (sheet, or FAB and snackbar), so the response numbers are a range.
When the draft has `max_responses`, `outlook.response_cap` gives the time
until the cap stops the pulse: `days` has `low`, `expected` and `high` (the
days at the highest, expected and lowest response rate), and the summary
states it. `responses` is what already counts toward the cap: the published
pulse's responses when the draft has no unpublished changes, otherwise 0,
because publishing a changed draft starts a new count. A rate that never reaches the cap
has `null`. When the cap is reached already, `reached` is true and `days` is null. A
draft with no `max_responses` has no `response_cap`. Tell the user this time with the
other outlook numbers.
`delivery` gives the people who fired a trigger and how many of them cannot
get the pulse. Tell the user each entry in `outlook.warnings` and in `warnings` before
they publish:

- `low_response_volume`: the expected responses a week are too few to act on.
  The limit is 5 a week, and lower for a channel with fewer than 5,000 active
  people.
- `broad_audience`: the pulse would reach a quarter or more of the active
  people, which is almost a survey of all users.
- `limited_history`: the channel's oldest stored event is fewer than 14 days old, so the
  estimate can be much too low.
- `language_not_delivered`: a tenth or more of the people who fire the trigger
  use a language that the pulse has no published translation for. They do not
  get the pulse. `languages` lists them by language, and the entry has the counts and
  `serve_untranslated` as fields. Two choices reach them: a
  translation (`create_pulse_translation`) in their language, or
  `serve_untranslated: true` (`update_pulse`), which shows them the pulse in its
  base language.
- `client_not_supported`: a tenth or more of the people who fire the trigger
  use a platform or an SDK version that cannot show the pulse's entry. They do
  not get the pulse. `delivery_warnings` says which clients those are.
- `cold_start` (in `warnings`): fewer than 50 people would have seen the pulse
  in the lookback (`funnel.lookback_reach`), or the trigger fired on too few
  days or too few times. The projection from so few people is not reliable.
- `audience_reached` (in `warnings`): a saved pulse whose reach is under 50
  only because it reached its qualifying people before. `previously_reached`
  is the people who qualified in the lookback but are not counted: they
  answered the pulse, dismissed it with never, or saw it inside its redisplay
  cooldown. With no redisplay cooldown, a person who saw the pulse never sees
  it again. Without that rule the replay would reach 50 or more, so this
  replaces the small-audience `cold_start`. The pulse has few people left to
  reach. A redisplay cooldown lets a person who only saw the pulse see it
  again after the cooldown ends. It never brings back a person who answered
  the pulse or dismissed it with never.
- `competing_pulses` (in `warnings`): live pulses with the same trigger also
  target part of the draft's audience. `pulses` gives each one's `pulse_id`
  and `name`, and `shared_people` the people of the current audience that one
  or more of them target, as measured from events. `assumed_competitors` gives
  the live pulses whose targeting the estimate cannot check from events, so it
  assumes that they target every person. Tell
  the user that this part is an assumption, not a measurement. Delivery shows
  one eligible pulse at random, so the estimate gives the draft 1 in 2 of the
  people it shares with one other pulse, 1 in 3 of those it shares with two,
  and so on; `funnel.conflict_rate` is the share of the current audience that
  they are expected to take, and the reach numbers are lowered by it. It is an
  approximation from the current audiences: per person, not per firing, and
  without the other pulses' delivery limits (language, SDK version, their own
  cooldowns). Name these pulses to the user. To give the draft all of
  that audience, the user can pause or end them; if the draft will take the
  place of one of them, estimate it with `replaces_pulse_id`.
- `growing_segment`, `shrinking_segment`, `new_competing_rule`: limits of the
  estimate itself.
- `audience_not_counted` (in `warnings`): the count of the current audience
  (`funnel.segment_size_now`: for a ruleset with no conditions, the people who
  fired its trigger in the last 21 days; for one with conditions, the people
  who meet them now) took too long, so `funnel` has no `segment_size_now` and
  no `conflict_rate`.
  The reach numbers come from the replay but are not lowered for live pulses
  that share a trigger, so they can be too high when such a pulse exists.

A live pulse that shares a trigger with the draft counts as a competitor and
lowers its reach by the share of the audience it is expected to take (see
`competing_pulses`); a pulse of the draft's own lineage does not. A draft that
copies a live pulse, or that will take its place, is a new lineage, so that
live pulse competes with it. To estimate the draft as its replacement, pass the
live pulse's id as `replaces_pulse_id`: no pulse of that pulse's lineage counts
as a competitor, and `reach.replaces` gives that `pulse_id` and
`left_out_pulse_ids`, the live pulses not counted. Without `replaces_pulse_id`,
`reach` has no `replaces` field and the estimate is of the draft beside the
live pulses.

When `status` is `not_computed`, `reason` says why (a draft with validation
errors, no targeting, or a user-property condition). Then no reach is known:
say so, and do not estimate it from event counts.

The new review uses the saved appearance, configured cooldowns and sampling.
It interprets a short learning objective using product context and observed events.
Do not ask the user to restate these facts or supply a detailed research brief.
Try to make the suggested changes within the available review budget.
Always propose the editable draft when suggestions remain. Show the
suggestions. The user can correct the draft manually.
Suggestions do not block saving. Invalid documents and unauthorized targeting
remain errors. Saving does not publish the pulse.
Console AI generation and refinement retain their review with the saved draft.
The result page and editor show unresolved findings without another model call.
Verification retains the full result. Manual changes mark the previous review stale.

## Questions

### Entry

The first thing the respondent sees is **one of**:

1. **Sheet** — `appearance` sheet (default). For a `yes_no` root, omit
   `choices`; the server fills thumbs. `sentiment_sheet_eyebrow` sits above it.
2. **FAB** — `appearance: fab` plus `fab_config_id` and `fab_title`. The
   console review flags a FAB pulse whose root is not `multiple_choice`.
3. **Snackbar** — `appearance: snackbar` plus `fab_config_id` (the same images
   as a FAB). The server sets `entry_settings.kind: snackbar`; `entry_settings`
   can also set `position`, `anchor` and `offset`. The root must be a `yes_no`
   question; the server rejects a snackbar pulse with another root. An app on
   an SDK older than 1.4.0 never shows a snackbar pulse; Sideband does not send
   it there.

The console review warns on a sheet whose first question is not `yes_no`.

**Toolbar** (`appearance: "toolbar"`): a full-width bar pinned to the page edge.
It needs no `fab_config_id`; the server sets `entry_settings.kind: toolbar`.
- Only the web SDK 1.4.7 and later shows a toolbar pulse. Sideband never sends
  it to the iOS or Android SDK or to an older web SDK, so those users never see
  the pulse.
- The root must be a `yes_no` question. With any other root, the web SDK shows a
  sheet.
- After the `yes_no` answer, the pulse follows its route, as a sheet does: the
  next question opens in a card, or the pulse completes. Author follow-up
  questions as for a sheet. A person who closes the card after the root answer
  gives a partial response.

The pulse tools return a `delivery_warnings` entry for each of the first two
points (`toolbar_web_only`, `toolbar_first_question_not_yes_no`), beside the
routing `warnings`. Other codes can occur; each entry's `message` says what it
means. They never block publish; tell the user what each one means before
publishing.

`debug_evaluate` and preview payloads include
`pending_pulse.sentimentPresentation: "toolbar"` for a toolbar pulse.
`debug_evaluate` does not check the SDK platform or version.

### Tree

Question order is not the route. Set `branching.rules` and
`default_next_node_id`.

If the pulse has a thank-you screen, every path ends on it. Route the last
question on each path, for every answer, to the completion's `node_id` (the
default one is `draft_completion` unless a question already uses that id; the
`create_pulse_draft` result shows it). An answer with no route closes the sheet
without a thank-you screen. A rule for one answer does not route the others:
set `default_next_node_id` too. An optional question can be submitted with no
answer, which follows `default_next_node_id`. `create_pulse_draft` connects a
question that has no route at all to the completion. The
`paths_without_completion` warning from `create_pulse_draft`, `update_pulse` and
`preview_pulse` names each answer that has no route. Fix them before publish.

To leave the thank-you screen out, send `completions: []`. The sheet then
closes after the last answer. To remove it from a draft, send
`completions: []` and the questions without routes to it in the same
`update_pulse` call; a route to a removed screen makes preview and publish fail.

Each question: `type` (`yes_no` | `multiple_choice` | `free_text`), `prompt`,
optional `choices` (`{ "id", "label", "value" }`), `required`,
`free_text_placeholder`, `branching`
(`{ "default_next_node_id", "rules": [{ "choice_id"|"value", "next_node_id" }] }`).

`shuffle_choices` defaults to true: multiple-choice answers are shown in a
per-user random order, not the order you authored. `yes_no` never shuffles.

For the catch-all, on `multiple_choice` only, set at most one choice
`id` to exactly `system_other`. The `label` is whatever the user wants
("Something else…", "Other", or other copy) — the reserved behavior is the
id, not the label. It is still a chip, with a different style. Selecting it
replaces the other choices with a follow-up text field (`answer_key:
system_other` plus the typed `value`). Any other id does not open that field.
It pins to the authored slot — put it last in the array if you want it last.
Do not set `pinned` on it.

Pin any other choice with `pinned: true`. `shuffle_choices: false` keeps the
authored order.

## FAB

`list_fab_configs` first: a FAB and a snackbar need a config on the channel.

`fab` requires both `fab_config_id` and `fab_title` (user-visible FAB label,
max 120). Omitting either fails publication. Do not invent an id.
`create_fab_config` needs a `logoKey` — no logo, no FAB.

## Update

Draft status reports `get_pulse.shows: draft` and `published: false` (`draft.published` in `get_pulse`).

`update_pulse` changes the saved draft, never the delivered pulse. Pass
`expected_version` from `get_pulse.data.draft.version`, or `data.version` from
the latest draft write result. `schema_version` identifies the pulse payload
format, not an edit revision. A stale draft version returns `conflict`.
Omitted fields stay as they are. `questions`, `completions`
and `translations` each replace the whole array: send every item, not only the
edited one. A pulse that has not been published takes translations only in
`update_pulse`'s `translations`; the pulse translation tools return `conflict`.

Retain existing IDs. Every question needs its `id`. Every `yes_no` /
`multiple_choice` choice needs its existing `id`, `label`, and `value`. New
questions and choices need explicit ids too. Omitting required identities
makes the update invalid. Sending only the edited question deletes the others.

`thumbs_up` and `thumbs_down` are the answers of a `yes_no` question. When a
question changes to another type, the saved draft gives those choices new ids
(from the choice value or label) and moves their routes and translations with
them. Use the ids in the result's `authoring_pulse`. A question that is
already published keeps them, because its results join revisions by choice id.

To change one question, one route or one choice, start from the saved draft's
list and change only that part. `authoring_pulse` is the pulse content of the
saved draft as `update_pulse` input: the results of `create_pulse_draft` and
`update_pulse` have it, and `get_pulse` has it as `draft.authoring_pulse`. It
is the content that `publish_pulse` stores for the draft, for example the
entry settings that the selected FAB config gives. Each of its fields is valid
`update_pulse` input as it is.

`update_pulse` applies a call as a whole and saves nothing when the call gives
the same pulse content as the saved draft. So the whole of `authoring_pulse`
sent back unchanged saves nothing, and you can send the whole of it back with
the fields that you change. The fields of one call work together: send
`appearance` with the `fab_config_id` and `entry_settings` that go with it.
`appearance` with no `entry_settings` in the call gives default entry settings
of that kind, and `sentiment_sheet_eyebrow` with no `questions` in the call
sets the eyebrow of the first yes/no question. A call that changes only values
that the pulse content does not use saves nothing: for example `entry_settings`
equal to the settings that the FAB config gives, or a `fab_title` or
`entry_settings` for a sheet pulse. When the call also changes pulse content, the whole call is saved, those
values with it.

One exception to "the whole of it sent back unchanged saves nothing": the draft
also records the appearance mode that the console editor shows, and it can
differ from `appearance` in `authoring_pulse`. After `appearance: "fab"` with no
`fab_config_id`, the content is a sheet and the editor shows a FAB. A call whose
`appearance` differs from that mode sets the mode and is saved, also when
nothing else changes.

A question sent with no route has no route, also when it had one. A question's
`eyebrow` is saved when its key is present; with `null` the question shows no
eyebrow of its own, and the first yes/no question then shows
`sentiment_sheet_eyebrow`. A question sent with no `eyebrow` key keeps its saved
eyebrow. A call that changes `sentiment_sheet_eyebrow` sets the eyebrow of the first
yes/no question to it, also over an `eyebrow` in the call's `questions`. The canvas
positions of questions and completions stay as saved.

`authoring_pulse` has no translations and no canvas layout. The draft's
translations are in `document` (`draft.document` in `get_pulse`), at
`pulse.translations`; a call without `translations` does not change them.

A `get_pulse` or `update_pulse` result has no `authoring_pulse` in two cases,
and its `note` says which. The saved draft is not valid: `validation_errors` in
the `update_pulse` result says why. Or a list of the draft is not valid input,
for example a question that has no `id`: `note` names the place, and a
`questions` write that gives each question an `id` corrects it. A
`create_pulse_draft` result has no `authoring_pulse` when it has
`validation_errors`; it has no `note`. The field does not mean that
`publish_pulse` accepts the draft: publication also needs `targeting_rulesets`,
and checks the schedule and the translations.

The top-level `questions`, `completions` and `targeting_rulesets` that
`get_pulse` returns are also valid `update_pulse` input for valid pulse
content, such as a published pulse: an empty `choices` list on a `free_text`
question and a `null` route mean the same as an absent key.

A draft is saved also when it is incomplete or not valid, and its lists can
need repair before you send them. The empty `questions` and
`targeting_rulesets` lists of an incomplete draft are refused: omit an empty
list. A field that is not valid is refused at its place until you correct it:
for example, a question saved with a blank prompt comes back with `prompt:
null`, and `update_pulse` refuses it at `#/questions/0/prompt`.

For a published pulse, that top level is the published content, not the saved
draft. If `draft.has_unpublished_changes` is true, the draft's edits are not in
the top-level lists, and a top-level list sent to `update_pulse` replaces the
draft's list and removes those edits. `draft.authoring_pulse` has them: a
second change to the draft starts from its lists. Use `reset_pulse_draft` first
if the user does not want the edits. `draft.document` shows the saved draft in
its stored form, which is not tool input.

For a published pulse with unpublished changes, `draft_check` in the
`update_pulse` result (`draft.draft_check` in `get_pulse`) lists what the saved
draft changes against the published pulse, matched by id, and `changes_reach`
says whether a change is one that reach depends on. When it is true,
`draft_check.delivery` gives, for the published pulse and the draft, the people
who fired a trigger and how many of them each delivery limit (SDK version,
language, opt-out) stops; it is not a reach estimate. When it is true,
`validate_pulse` also returns `published_reach`, the estimate of the published pulse
in the shape of `reach`, from the same moment and with the same `replaces_pulse_id`, so
the two can be compared. Other pulses get no `published_reach`.
For such a pulse, `validate_pulse` also returns `recommendation_check`: with
`status` `compared`, each recommendation of the pulse's last `monitor_pulse` read
(by its `id`) has an `outcome` (`carried_out`, `partly`, `not_carried_out`) and the
ids of the `changes` that carry it out (`change_ids`), with its `kind`, its `change` and a
one-sentence `summary`. `changes` lists the draft's changes, with ids `c1`, `c2` and so on,
and `beyond` the changes that no recommendation asked for. `read` gives the `read_at`,
`source` and `responses_covered` of that read. Another `status` (known: `no_read`,
`no_changes`, `invalid_draft`) has a `reason`. A new pulse and a pulse never published get
no `recommendation_check`.

Publishing changed content of a published pulse creates a replacement pulse id
and archives the old one. Follow the returned id. A superseded id returns
`conflict` with `replacement_pulse_id`.

A status change is `publish_pulse` with that `intent` (`pause`, `activate`). It
also publishes any saved edits: check `draft.has_unpublished_changes` in
`get_pulse` (top level in `list_pulses`) first, and `reset_pulse_draft` to discard edits the user does not want live.

## Targeting

Required to publish. Argument on `create_pulse_draft` / `update_pulse`, not a
separate resource. Array of rulesets; at least one. Eligible if **any** ruleset matches.

A pulse can target only platform, language, app version, days since first
seen, and the events a user sent.

A ruleset:

- `trigger_events` — at least one event ("Design brief", "Moment and
  audience", says which). Check names with `list_observed_events` first
  (`system_*` are in `meta.system_names` unless `include_system: true`). A trigger the app
  never sends never fires (no error). Counts are exact through `meta.coverage_to`.
  A name with `in_context: false` has no row in the stored context: describe it
  from the code and store the row before you draft on it, or the draft's
  `readiness` reports a gap.
- `trigger_metadata_filters` — optional `{key, operator, value}` on the
  **activating event** (all AND-ed). Not history.
- `conditions` — optional, evaluated in order. Each needs `kind`:
  - `attribute` — `field`, `operator`, `value`. Fields: `platform`, `locale`,
    `app_version`, `first_seen_days_ago`. No dormancy field. No session counter.
  - `event` — `event_name`, `operator`, required `window`, `count` (optional
    for `occurred`, required for `at_most`), `metadata_filters`
  - `event_set` — `event_names`, `operator`, required `window`, `count` (as for
    `event`), `metadata_filters`. `occurred` = any-of (counts summed).
    `not_occurred` = none-of. `at_most` = the summed count is `count` or fewer.
    Prefer this over one `event` condition per name.
  - `event_sequence` — `event_names`, `ordered`, required time `window`. No
    metadata filters.

A ruleset, condition, window or filter takes only the fields named here. Any
other key (for example `metadata_filters` on the ruleset) is refused with
`invalid_request`, not ignored.

Operators:

- `event` / `event_set`: `occurred`, `not_occurred`, `at_most` only.
- `attribute`: `eq`, `neq`. `first_seen_days_ago` also `gt`, `gte`, `lt`, `lte`.
- Metadata: `eq` / `neq` on string keys; all six on numeric keys.

Two different `count`s:

- Condition `count` = how many times the event occurred in the window.
  `occurred` + `count: 3` means **at least** three (default 1). `at_most` +
  `count: 1` means one **or fewer**, zero included: `count` is required, and
  `0` gives the same people as `not_occurred`. `not_occurred` takes no `count`.
  For exactly N (N from 1), use `occurred` and `at_most` with the same `count`
  on the same names, `window` and `metadata_filters`, joined with `and`.
- Metadata key `count` = a number on the event. `eq` works.

`not_occurred` and `at_most` include the current batch. "Has not done X" is
false if X arrives with the trigger, and that X also counts toward `at_most`.
Anchor the window so it ends before the trigger, or target a different moment.
With an event-relative window, a person with no anchor event does not match,
whatever the operator.

`metadata_filters` on `event` / `event_set`: every filter must match. Allowed
keys only: `source`, `item_type`, `mode`, `variant` (lowercase strings,
`eq`/`neq`) and `count`, `duration` (numbers, all six). The key must be present,
`neq` included.

Before any metadata filter: `list_observed_events` (`metadata_keys`, per
platform and overall) — the key must arrive. Then the **values**: the same tool
with `event_names` (at most 10) and `include_values: true` gives each string
key's values with counts from a bounded recent sample (`meta.values` states it;
counts are events, not people; a rare or old value can be missing from it;
`meta.values.status` `deferred` means not read, not no values;
`metadata_values_not_sampled` names observed keys with no values read), or
`list_events` (`event_name`) for single events and those keys. `list_events`
`since` / `until` compare the device timestamp, not the arrival time. A missing key or a value the app never sends
matches nothing, with no warning.

An `event` condition on the trigger's own name with e.g. `source eq search` is
also satisfied by a matching occurrence earlier in its window.

`window` is required on `event`, `event_set`, and `event_sequence`.
Time: `{ "type": "time", "count": 7, "unit": "day" }`.
Event-relative: `{ "type": "event_relative", "event_name": "anchor", "count": 7, "unit": "day" }`.
Units: `second`, `minute`, `day`, `week`, `month`. Always set the window.

Each condition after the first has `connector`: `"and"` (default) or `"or"`.
They fold left to right. No parentheses. `A or B and C` is `(A or B) and C`.
For real grouping, use multiple rulesets.
No "any of these attributes" primitive — separate rulesets.

## Delivery

- **Channel cooldown** (`pulse_cooldown_days`): after any pulse is shown to a
  person, no pulse in that channel is shown again until that cooldown elapses.
  Keyed to the person the app identifies to Sideband as the signed-in user, not
  the device — reinstall and switching devices do not reset it for that user.
  `get_channel`; `null` means disabled.
- **Per-pulse redisplay** (`redisplay_cooldown_days`): how often that pulse can
  show again. On create, omit = shown at most once, ever; omit `max_responses` =
  no cap. On `update_pulse`, omit it to keep the current value; send `null`
  only when intentionally clearing it.
- **Delivery language**: a pulse shows when the language that the SDK sends
  matches one of its published translations or the pulse's language. A person
  with no match gets no pulse, also when the pulse has no language rule, unless
  the pulse has `serve_untranslated: true`: then that person, and a client that
  sends no language, gets the pulse in its base language. A matching published
  translation always wins. A new pulse starts with the channel's
  `serve_untranslated_default` (`get_channel`; `update_channel` changes it for
  new pulses only). By default the SDK sends the device's language; the SDK
  README for the platform says whether and how the app can send a different
  one.

Test in the Development channel, with a build that uses its key. A different
account in the Production channel does not keep the test out of it. Turn off
cooldown only in the Development channel.

For repeat tests with the same user, an owner or admin can enable **Always
redisplay** in **Development → Channel settings → General Settings → Edit**.
Save the channel. The setting applies immediately to all testers and all
pulses in that channel, including new revisions. It bypasses both cooldowns,
previous answers, dismissals and opt-outs. Targeting, sampling, language,
schedule and response limits still apply.

Each fresh trigger can select the pulse again. If several pulses qualify,
Sideband selects one at random. A retry reuses the original impression.
Sideband keeps the first response and the user's history. Disable **Always
redisplay** to apply that history and the configured cooldowns again.

`debug_evaluate` reports `debug_redisplay: true` when it selects a pulse with
this option. `opted_out` still reports the stored preference. Reach estimates
use the normal delivery rules.

`update_channel` is a mutation. Before changing `pulse_cooldown_days`: read and
report the current value, make sure the channel is not serving real users, say
how to put it back. Never leave cooldown disabled on a channel serving real users.

### Test a new pulse

A published pulse is not done until someone sees it in a build. In the
Development channel, after the user says publish:

1. Use a build with the Development channel's key. Use a new eligible user
   to test normal delivery and response storage. To test display again with
   the same user, use **Always redisplay**.
2. Do something that should not show it (another action, or a user outside its
   targeting): nothing appears.
3. Do the trigger action: the pulse appears after the app's next sync, usually
   a few seconds later, because the server sets a minimum wait between syncs.
   Note when the trigger happened and when the pulse appeared, and report that
   delay. Answer it with a known answer. When the app's language and the
   device's language can differ, also test the team's language choice with a
   second eligible user who has not seen this pulse, on a device set to a
   language that does not match. Record the language that the build sends in
   each test. If it sends the app's language, the pulse shows. If it sends the
   device's language and the pulse has no matching translation, the pulse shows
   in its base language when `serve_untranslated` is true, and no pulse shows
   when it is false. Both are expected results. When the trigger can fire with a host dialog
   open, test with the dialog open, with mouse and with keyboard. Report each
   input mode you did not test as not tested.
4. Read the answer back with `list_responses`, and the delivery with
   `get_pulse_delivery`. Repeat the trigger with the same user. After an
   answer, the pulse can appear again only with **Always redisplay**.
5. Restore any test setting you changed, or pause the pulse, as
   agreed with the user.

If you cannot run the app, give the user these steps and report the pulse as
not tested until the answer is read back.

For the release, create the tested real pulse again as a draft in the
Production channel (a test pulse only if the user chooses): same questions,
targeting and learning objective, with that channel's FAB configuration. Do not
copy test settings. Show the draft, and publish it only when the user says
publish.

## Results

To review a live pulse (does it reach people, does its moment suit its question,
what do the answers mean in the app, what to propose next), fetch
`get_onboarding_document` with name `review_results_prompt` and follow it in the
app's repository. It is read-only.

- `get_channel_status` — `pulse_findings`: each active pulse that has a condition
  that limits what it can learn, with the fact and its counts
  (`response_cap_reached`, `schedule_ended`, `not_started`, `never_selected`, `never_shown`,
  `not_shown_recently`, `selected_not_shown`, `low_response_volume`). An active
  pulse with no finding is not listed. A finding is a fact, not a verdict on
  the question or its timing. `low_response_volume` uses the same limit as the
  warning of that code in `validate_pulse`, on the responses the pulse got in
  the last 21 days. Accept a code that is not in this list: its `message` says what it
  means. A listed pulse also has `delivery_warnings`, the limits its
  configuration gives, which can be the cause of a finding. Findings are read
  on each call; `pulse_findings_computed_at` is the time of the read. A paused
  pulse has no findings and is not listed, also when it is at its response cap
  or past its end time. Resumed with no content change, such a pulse is not
  shown. Before you resume a paused pulse, compare its `funnel.responses` from
  `get_pulse_metrics` (without `since` and `until`) with `max_responses`, and its
  `expires_at` with the current time (both from `get_pulse`)
- `get_pulse_metrics` — completion/response counts, and `findings`,
  `findings_computed_at` and `delivery_warnings` for that pulse. `objective_check`
  is the last completed automatic objective check of that revision, or null:
  Sideband can run the `monitor_pulse` read by itself at set response counts (by
  default 10, 20, 40 and so on, or 3 once the revision has been live for 21 days).
  It counts toward no hourly budget and no spending limit of the channel or a user. It carries
  `checked_at`, `responses_covered`, `responses_now`, the `objective` and
  `recommendations` of that read (the shapes `monitor_pulse` returns) and
  `next_check_at_responses`. A failed check is not shown. Compare
  `responses_covered` with `responses_now` before you act on it; run
  `monitor_pulse` for a read of the answers now
- `get_pulse_delivery` — delivery health (presentations by the pulse's entry kind,
  FAB drawn vs opened for a FAB pulse, selections never presented, `not_now` vs `never` dismissals),
  `delivery_limits` (of the people who fired a trigger in the last 21 days, how
  many cannot get the pulse because of their platform or SDK version, their
  language, or an opt-out; the server selects none of them, so no impression
  shows them), `delivery_limits_warnings` and serve timing (gap from app
  foreground, tenure, gap from each condition event, which trigger fired, seconds
  to answer). `delivery_limits_warnings` has the `language_not_delivered` and
  `client_not_supported` warnings of `validate_pulse` ("Review"), by the same rule
  (a tenth or more of the people who fired a trigger, when 20 or more did), for the
  measured counts. Tell the user each one, with the choices that "Review" gives. An empty
  list means that no limit is that large, that fewer than 20 people fired a trigger, or that
  `delivery_limits` was not computed (`status`). The other values are counts and
  ratios only; read them against what the pulse was meant
  to ask about before calling a moment wrong. A report on a published pulse is
  cached for up to five minutes, and `computed_at` gives its age: activity after
  the report was built can be missing from it until the cache expires. Check
  answers with `list_responses`
- For a draft saved with `create_pulse_draft` and never published,
  `get_pulse_metrics` and `get_pulse_delivery` return `pulse.published: false` and
  describe the saved draft (`pulse.draft_version`): its name, entry kind, `delivery_warnings`,
  `delivery_limits` and `delivery_limits_warnings`. The counts are zero, because no app has received it, and the
  report is not cached. For a pulse that is a draft with stored content (created in
  the console, or published with intent `inactive`), `pulse.published` is also false
  and the report describes the stored pulse; its counts include activity from any
  time when it was live
- `list_responses` — filter by sentiment, completion, time
- `monitor_pulse` — results with benchmarks, delivery and timing, and a read of the
  newest typed answers (free text, and text typed for a "Something else" choice)
  against the learning objective, the questions' branching and the stored context's
  `fires at exactly` for each targeted event (the objective check, takeaways, themes by response
  id, hero responses). The measurements include, for each question, its reach, its answers
  and the time to answer. The read quotes supplied answers only. `objective` splits the learning objective into parts, each with
  the question ids that measure it. `design.answers_objective` says whether the pulse can
  answer the objective at any response count: it is false when a part has no question, or
  when a route keeps the part's people from its questions. A part's `answered` is the
  largest answered count of its questions. `evidence.verdict` comes from counts, not
  from the read: a part whose questions have fewer than `evidence.min_part_answers`
  answers is `too_few_answers`. More responses fix a count; only a changed pulse fixes
  a design. The first read stores the parts; later reads keep them until the objective
  or the questions change. `qualitative.objective_progress` is derived from the two verdicts. `free_text` gives how many typed answers the read covered (`included`) of how many
  exist (`total`). Both count one answer for each question of a response; a blank answer is
  unanswered and never counts. Delivery counts selections and presentations, not people;
  `selected_identities` and `presented_identities` count identities.
  `stopped` is the `response_cap_reached`, `schedule_ended` or `not_started` finding
  when an active pulse is not selected: the finding that `get_pulse_metrics` returns. It is null otherwise, also for a paused or
  archived pulse, which is never selected, and for a paused pulse at its cap or
  past its end time. The read states the pulse's lifecycle status. When the read is
  missing, `qualitative` is null and `qualitative_error` names why; the measurements stand
  on their own. `input_too_large` means the read's model input was over Sideband's size
  limit and no model request was made; the read still counts toward the budgets.
  `input_size` then gives `input_bytes`, `limit_bytes` and the `largest_part` with its
  `part_bytes`. For `event_context`, shorten the stored
  context rows of the events the targeting names (`update_channel_context`); for `pulse`, a
  shorter pulse needs `update_pulse` and `publish_pulse`. `typed_answers` and
  `measurements` are not yours to shorten: only a higher Sideband limit fits them. `recommendations` lists
  the read's proposed changes (null when the read is missing): `id` (`r1`, `r2`, …
  in the read's order; Sideband stores every read), `kind` (known:
  `question`, `audience`, `trigger`, `timing`, `format`, `follow_up_pulse`, `missing_event`;
  accept others), `change`, `evidence` with a `source` path the server checked and the
  `value` that the read saw there, and `apply_with` (`update_pulse`, `create_pulse_draft`,
  `create_pulse_translation` or the `change_events_prompt` document). A recommendation states the change in words only and carries no tool
  input. Nothing is applied, and the read did not see the app's code
- `list_events` / `list_observed_events` — names, exact counts, per-platform
  breakdown, metadata keys, first/last seen. `system_*` names are in
  `meta.system_names` unless `include_system: true`. `event_names` reads
  exact names outside the count-ranked shortlist; `include_values: true` with
  them adds targetable string-key values from a bounded sample. Counts are events, not
  people or a pulse's audience
