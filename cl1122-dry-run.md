# CL-1122 · Emily workflows to the `p2p-` tags: dry run

> Prepared 2026-12-20 by an agent on Facu's behalf. **Nothing was applied.** Every GHL call below ran with `apply:false` (dry run) or was a read.
> Linear: https://linear.app/whatsnap/issue/CL-1122
> Space: `ivolv/ivolv-super-human` (location `LnTQZ3gXDtCV2SeJG03y`), write mode `approval`, ticket gate `^CL-\d+$`. Facu is admin, so his applied writes run at once (whatsnap `CLAUDE.md`, snap-ghl section). If a non-admin applies, each write waits for a moderator: Steps 2-5 must wait until Step 1's job is final (`get_job`).

> ⚠️ **Decide before applying: "Done when: green in health" is not reachable with this ticket alone.** The ticket also asks to keep the `whatsnap-` twins, and the health rule `legacy-tag-prefix` flags every `whatsnap-*` tag even when its `p2p-` twin sits in the same card (no twin check in `legacyTags`, `snap-ghl-server/engine/cli/lib/field-rules.mjs` lines 378-400). After the apply, the three red workflows stay red and make emily answer stays amber. Either accept "green except `legacy-tag-prefix` on twins" as the bar for CL-1122, or ship a twin-aware rule in snap-ghl-server first (separate ticket; a push to `main` there deploys to production). Details in §5, decision 1b.

## 0. State read today (2026-12-20 17:02 UTC)

- `refresh_space`: 65 workflows, 71 tags. Health green 34 · amber 23 · red 8 (same as the 14 Dec audit, `D:\code\whatsnap\Ivolv\audit-ivolv.md`).
- The 4 workflows: live version = captured version (no drift since 14 Dec). Nobody edited them in GHL.
- `workflow_enrollments` (today): **0 active** in all four. Emily Engage 0 rows, Dr Fran 0 rows, Post Call 1 finished (23 Nov), make emily answer 8 finished (22-24 Nov). Nobody mid-flow can be dropped.
- Plugin bots (`peek_app` today, `/api/bots`): Emily Post-Call (id 751, tag `emilypostcall`, **hybrid**) and Emily Pre-Call (id 664, tag `emily`, default, **hybrid**). The captured text is cut at 60k characters inside Pre-Call's prompt, so a third, older bot after it cannot be ruled out from that read alone. But the plugin stamps `p2p-bot-<tag>` on every reply, and the account has no `p2p-bot-*` tag other than `p2p-bot-emily`: no other bot has answered anyone since the switch. (A legacy `whatsnap-bot-anna` tag exists, so an "anna" bot existed once.) Lines: today's `get-linked-numbers` shows one line, `iphone`, default. Its number, +1 (307) 423-8724, comes from the 14 Dec audit.
- Hybrid rule, verified against plugin code (`snap-ghl-server/engine/plugin/knowledge/p2p-to-native-switch.md`): a **hybrid** agent answers whenever the contact carries `p2p-autopilot-on` and **never checks `-off`**; an `auto_pilot` agent is the reverse. "The plugin writes only `p2p-*`, still reads `whatsnap-*` and picks the `p2p-` tag first" comes from the SNAPGHL-129 health rule (`field-rules.mjs`), not from a doc read today.
  - Note: `D:\code\whatsnap\CLAUDE.md` (line 156) and `_platform/40-plugin-agent.md` say the opposite: "the plugin no longer reads `whatsnap-*`" (verified 2026-10-12). The plan is safe under either reading, because it adds the `p2p-` form everywhere.

### Tags in the account

| Tag | Exists | Id |
|---|---|---|
| `p2p-autopilot-on` | yes | `1PehWkAAFL6mSfIUAawP` |
| `p2p-autopilot-off` | yes | `txbJnfajRvqyhWquBrHv` |
| `p2p-bot-emily` | yes | `aUMZa4I4vRx9dh9C71Dv` |
| `p2p-account-iphone` | yes | `FjifPR4DJQcrbhzDw4dD` |
| `p2p-followup-off` | yes | `zNPoB1FMTrE9Ik81RxJl` |
| `p2p-blacklist` | yes | `TZOaq6gbZeYTOs0J9rLs` |
| **`p2p-bot-emilypostcall`** | **no: create first** | - |

Other `p2p-bot-*`: none besides `p2p-bot-emily`. Other `p2p-account-*`: none besides `p2p-account-iphone`. So "remove the other `p2p-bot-*`" means `p2p-bot-emilypostcall` in the Emily (Pre-Call) workflows and `p2p-bot-emily` in Post Call; there is no other `p2p-account-*` to remove. A Remove Tag card removes the tags it names, not a wildcard: if another bot or line ever appears, its `p2p-` tag must be added to these cards.

## 1. Map: what each workflow does today and the fix

| Workflow (id, live v) | Card | Today | After (added in **bold**) |
|---|---|---|---|
| Emily Engage Candice Leads (`c705a4ab-9839-4733-a2e9-9796097bb762`, v8) | Add Tag `3f6ae2ad-…` | `whatsnap-autopilot-on`, `whatsnap-bot-emily`, `whatsnap-account-iphone` | same + **`p2p-autopilot-on`, `p2p-bot-emily`, `p2p-account-iphone`** |
| | Remove Tag `26cb51f0-…` | `whatsnap-autopilot-off` | same + **`p2p-autopilot-off`, `p2p-bot-emilypostcall`** |
| lead coming from Dr Fran via custom link (`ade83e9b-92ff-428c-9749-e9393ecff2f5`, v3) | Add Tag `1be87740-…` | `whatsnap-autopilot-on`, `whatsnap-bot-emily`, `whatsnap-account-iphone`, `francesca le blanc lead` | same + **`p2p-autopilot-on`, `p2p-bot-emily`, `p2p-account-iphone`** |
| | Remove Tag `695c81a7-…` | `whatsnap-autopilot-off` | same + **`p2p-autopilot-off`, `p2p-bot-emilypostcall`** |
| Post Call Emily Activate (`3182868f-5b5e-4d19-a0f1-a912ca1d1c65`, v3) | Remove Tag `8b1205d7-…` | `whatsnap-autopilot-off`, `whatsnap-bot-emily`, `whatsnap-followup-off` | same + **`p2p-autopilot-off`, `p2p-bot-emily`, `p2p-followup-off`** |
| | Add Tag `eee1f3e4-…` | `whatsnap-autopilot-on`, `whatsnap-bot-emilypostcall` | same + **`p2p-autopilot-on`, `p2p-bot-emilypostcall`** |
| make emily answer (`4fd3f7f7-1179-4923-9f32-7ab9b3afc0da`, v5) · amber | Add Tag `e3fcdd0e-…` | `whatsnap-autopilot-on` | same + **`p2p-autopilot-on`** |
| | Remove Tag `47549370-…` (last card) | `make-emily-answer`, `whatsnap-autopilot-on` | same + **`p2p-autopilot-on`** |

Card order stays as is. In the Emily workflows the Add runs before the Remove, and they never touch the same tag, so the order does not matter. Post Call removes first, then adds.

**Amber item 2 ("one workflow reads `whatsnap-blacklist` only"): no change needed.** The only reader is `NeoGen · 01 · Reactivation 20/day (CL-1118)`, and its "Skip" If/Else already reads `p2p-blacklist` in the same OR (`model.json` lines 158-172). The health rule cannot see that (see §5).

## 2. Dry runs (exact payloads, all run today with `apply:false`)

### Step 1 · create the missing tag (`fields_write`)

```json
{
  "space": "ivolv/ivolv-super-human",
  "issue": "CL-1122",
  "apply": false,
  "ops": [
    { "op": "tag.create", "name": "p2p-bot-emilypostcall" },
    { "op": "tag.create", "name": "p2p-autopilot-on" },
    { "op": "tag.create", "name": "p2p-autopilot-off" },
    { "op": "tag.create", "name": "p2p-bot-emily" },
    { "op": "tag.create", "name": "p2p-account-iphone" },
    { "op": "tag.create", "name": "p2p-followup-off" }
  ]
}
```
Result (`job_jgvvG6kX7hLjk2KJ69K6`): **1 to create** (`p2p-bot-emilypostcall`), 5 skipped (already exist). The five skips are kept on purpose: they recheck the tags just before the apply.

### Step 2 · Emily Engage Candice Leads (`workflow_write` hotfix)

```json
{
  "space": "ivolv/ivolv-super-human",
  "issue": "CL-1122",
  "apply": false,
  "steps": [{
    "op": "hotfix",
    "label": "Emily Engage: p2p- twins",
    "workflowId": "c705a4ab-9839-4733-a2e9-9796097bb762",
    "payload": {
      "workflowId": "c705a4ab-9839-4733-a2e9-9796097bb762",
      "basedOnVersion": 8,
      "edits": [
        { "op": "addTags", "templateId": "3f6ae2ad-25e6-44e2-8048-7647c709b95e", "tags": ["p2p-autopilot-on", "p2p-bot-emily", "p2p-account-iphone"], "expectName": "Add Tag" },
        { "op": "addTags", "templateId": "26cb51f0-0e2c-461f-a05e-69ffc61fd864", "tags": ["p2p-autopilot-off", "p2p-bot-emilypostcall"], "expectName": "Remove Tag" }
      ]
    }
  }]
}
```
Result (`job_unGWKDEeTC0BeIBv6ATY`): before/after as in §1, `valid: true`, one warning `ASSET_TAG_NOT_FOUND: p2p-bot-emilypostcall`. The summary says "apply would be refused by GHL validation" **until Step 1 is applied**. That is expected, and it is why Step 1 goes first.

### Step 3 · lead coming from Dr Fran via custom link

```json
{
  "space": "ivolv/ivolv-super-human",
  "issue": "CL-1122",
  "apply": false,
  "steps": [{
    "op": "hotfix",
    "label": "Dr Fran: p2p- twins",
    "workflowId": "ade83e9b-92ff-428c-9749-e9393ecff2f5",
    "payload": {
      "workflowId": "ade83e9b-92ff-428c-9749-e9393ecff2f5",
      "basedOnVersion": 3,
      "edits": [
        { "op": "addTags", "templateId": "1be87740-93d5-4093-bf63-913f7ba6c39e", "tags": ["p2p-autopilot-on", "p2p-bot-emily", "p2p-account-iphone"], "expectName": "Add Tag" },
        { "op": "addTags", "templateId": "695c81a7-7455-4c92-aabb-7d763f5920d1", "tags": ["p2p-autopilot-off", "p2p-bot-emilypostcall"], "expectName": "Remove Tag" }
      ]
    }
  }]
}
```
Result (`job_snEHxed5CfHdunmYKzIF`): before/after as in §1, `valid: true`, same single warning (`p2p-bot-emilypostcall` missing until Step 1).

### Step 4 · Post Call Emily Activate

```json
{
  "space": "ivolv/ivolv-super-human",
  "issue": "CL-1122",
  "apply": false,
  "steps": [{
    "op": "hotfix",
    "label": "Post Call: p2p- twins",
    "workflowId": "3182868f-5b5e-4d19-a0f1-a912ca1d1c65",
    "payload": {
      "workflowId": "3182868f-5b5e-4d19-a0f1-a912ca1d1c65",
      "basedOnVersion": 3,
      "edits": [
        { "op": "addTags", "templateId": "8b1205d7-c385-44be-a31e-a7e3ecb4a900", "tags": ["p2p-autopilot-off", "p2p-bot-emily", "p2p-followup-off"], "expectName": "Remove Tag" },
        { "op": "addTags", "templateId": "eee1f3e4-6d5c-4f11-a121-3d2bf75fd893", "tags": ["p2p-autopilot-on", "p2p-bot-emilypostcall"], "expectName": "Add Tag" }
      ]
    }
  }]
}
```
Result (`job_B62q9sLEv5wMQ22kKb5s`): before/after as in §1, `valid: true`, same single warning.

### Step 5 · make emily answer

```json
{
  "space": "ivolv/ivolv-super-human",
  "issue": "CL-1122",
  "apply": false,
  "steps": [{
    "op": "hotfix",
    "label": "make emily answer: p2p- autopilot-on",
    "workflowId": "4fd3f7f7-1179-4923-9f32-7ab9b3afc0da",
    "payload": {
      "workflowId": "4fd3f7f7-1179-4923-9f32-7ab9b3afc0da",
      "basedOnVersion": 5,
      "edits": [
        { "op": "addTags", "templateId": "e3fcdd0e-5c87-4ebf-a07a-700ff6bec795", "tags": ["p2p-autopilot-on"], "expectName": "Add Tag" },
        { "op": "addTags", "templateId": "47549370-c99f-4037-acc6-a6bf4c22ef47", "tags": ["p2p-autopilot-on"], "expectName": "Remove Tag" }
      ]
    }
  }]
}
```
Result (`job_bb2IRnICGPi3qLNRsG0L`): `dry run ok`, `valid: true`, no warnings.

## 3. Apply order (Facu)

Before applying, check that nothing moved: run `refresh_space`, then `get_workflow` on each of the four **by id** (a `query=emily` search misses Dr Fran and shows the unrelated "Turn emily ON…" v2). Live must still be Emily Engage v8, Dr Fran v3, Post Call v3, make emily answer v5. If any version moved, re-read the workflow and redo that dry run with the new `basedOnVersion`. The version guard in each hotfix also refuses a stale write.

0. `GET /locations/{locationId}/tags`: still no `p2p-bot-*` other than `p2p-bot-emily` and no `p2p-account-*` other than `p2p-account-iphone`. If a new one appeared, add it to the Remove cards.
1. `workflow_enrollments` on the four workflows again: still 0 active. If someone is mid-run (Emily Engage's Drip Mode card and its 3 h wait can hold a contact; the others only hold for minutes), wait until they finish: whether a version bump keeps a contact parked in a wait was not verified.
2. **Step 1 with `apply:true`**, reason `CL-1122: create p2p-bot-emilypostcall so the Emily workflows can select it`. Without it Steps 2-4 are refused.
3. Re-run the Step 2, 3 and 4 dry runs: the `ASSET_TAG_NOT_FOUND` warning must be gone from all three (if it stays, run `refresh_space` and retry). Then apply Steps 2, 3, 4, 5 one at a time (`apply:true`, `issue:"CL-1122"`, one-line reason each, e.g. `CL-1122: add p2p- twins next to whatsnap- tags so the plugin turns Emily on and picks the right bot`). Each apply re-captures its own workflow.
4. `refresh_space` after the last apply. The re-capture updates the canvas but not the workflow list, so without it health shows a false "stale".

Steps 2-5 do not depend on each other. Each is version-guarded, so it fails cleanly if the workflow moved.

### Rollback

Each change only adds tags to cards. To undo one, run the same hotfix with `"op": "removeTags"` (same `templateId`s and tags), with `basedOnVersion` = the version the apply reported (expected v9 / v4 / v4 / v6, but use the reported one). Every card keeps its `whatsnap-` tags, so none ends up empty. The `p2p-bot-emilypostcall` tag can stay: an unused tag does nothing. A rollback does not revert tags already written on contacts that ran through the new version.

## 4. How to verify

1. **Read back** (`get_workflow` on each): the cards show exactly the "After" column of §1, and nothing else moved (wait 3 h, 0.3 min, 2.6 min, webhooks unchanged).
2. **Health** (`refresh_space`, then `get_workflow` on each id): every `legacy-tag-prefix` finding of the form "Remove `p2p-…` in the same card" / "Add `p2p-…`" is now satisfied in the card. **The workflows will not turn green** (see §5). The `gate-tag-unwritten` warnings on `emily-engage-candice` / `post-call-emily-activate` will also stay: those tags are added by hand.
3. **Live test (Done when, needs Facu: it sends a real iMessage).** Pick an internal test contact whose phone is ours, give it `p2p-autopilot-off` and `p2p-bot-emilypostcall` first (the worst case), then add `emily-engage-candice`. ⚠️ Emily Engage starts with a **Drip Mode** card and then a **3 h wait** before the tags change; then the webhook sends Emily's first message. Expected:
   - Tags afterwards: `p2p-autopilot-on`, `p2p-bot-emily`, `p2p-account-iphone` (plus the `whatsnap-` twins, kept on purpose), and **no** `p2p-autopilot-off` / `p2p-bot-emilypostcall`.
   - The message comes from +1 (307) 423-8724: confirm it from the `--- Sent from another device: … (+1…)` suffix on the message (hard rule 3: the API does not show the P2P line). A reply from the test phone is answered by Emily Pre-Call, not Post-Call.
   - Read the contact with `ghl_api GET /contacts/{id}` (tags) and `workflow_enrollments contactId=…` (it ran to the webhook).
   - Faster check of Post Call (no 3 h wait; **it also sends a real iMessage** through the webhook): a contact with `p2p-bot-emily` gets `post-call-emily-activate` → it must end with `p2p-bot-emilypostcall` and without `p2p-bot-emily`, and the next reply must come from Emily Post-Call.
   - **Cleanup after the test:** the test contact ends with `p2p-autopilot-on` on a hybrid bot, so Emily keeps answering that phone. Remove `p2p-autopilot-on`, `whatsnap-autopilot-on`, `emily-engage-candice` and `post-call-emily-activate` from it.

The ticket's literal "ends with `p2p-autopilot-on`, `p2p-bot-emily` and `p2p-account-iphone` **only**" will not hold, because the `whatsnap-` twins stay too (the ticket asks for both). Read it as "only those among the `p2p-` tags".

## 5. Decisions taken on Facu's behalf (fresh-context subagent, 2026-12-20)

| # | Decision | Why |
|---|---|---|
| 1 | **Keep the `whatsnap-` twins** in every card next to the new `p2p-` tags (ticket's explicit text). | Only option that changes nothing for contacts tagged before the switch. Dropping them would turn health green, but a leftover `whatsnap-autopilot-on` nobody removes keeps a hybrid bot answering. |
| 1b | Consequence: **"green in health" is not reachable with this ticket.** | The `legacy-tag-prefix` rule (`snap-ghl-server/engine/cli/lib/field-rules.mjs`, `legacyTags`) flags every `whatsnap-*` tag in a card even when its `p2p-` twin is in the same card. It has no twin check, which is the same false positive the audit saw on NeoGen 01. Fix = make the rule twin-aware in snap-ghl-server (separate ticket; a push to `main` there deploys to production). |
| 2 | **make emily answer: mirror.** The ticket asks to remove `p2p-autopilot-on` at the end. This plan also adds `p2p-autopilot-on` in the first Add Tag card (`e3fcdd0e-…`). That first edit is a **scope extension** beyond the ticket. | Same runtime as "remove only", and Emily still turns on the day the plugin stops reading legacy names. To stay strictly in scope, drop the first edit from Step 5 and keep only the Remove edit. **Behaviour change, from the ticket's own remove:** a contact that was already ON with a plugin-written `p2p-autopilot-on` ends OFF after the run (today it stays on). That matches the workflow's "one reply, then off" intent. If the prior state must survive, add an If/Else that skips the final remove (not in this plan). |
| 3 | **Out of scope, left as follow-ups:** `Francesca le Blanc lead form automations` (webhook `account = "whatsnap-account-iphone"`, a tag name, not the line `iphone`) and `Turn emily ON when Stage Question Answered Reached` (adds `init-emily-convo`, which no workflow reads). | Not in CL-1122. The Francesca fix could change which line sends, and the diagnosis is still a "probably". 1 enrolment each, ever. |
| - | Not changed: NeoGen 01 (`whatsnap-blacklist`). | It already reads `p2p-blacklist` in the same OR. |

## 6. What only Facu can do

- Approve and apply Steps 1-5 (writes to a live client account).
- Accept or reject the scope extension in decision 2 (drop the first Step 5 edit if rejected).
- Run the live test in §4.3 (it sends a real iMessage from Ivolv's line) and its cleanup.
- Linear lifecycle (In Progress → In Review + Yash + comment). Nothing was touched in Linear.
- Decide on the snap-ghl follow-up (twin-aware `legacy-tag-prefix`) so "green in health" becomes reachable, and on the two follow-ups in decision 3.

## 7. Applied (2026-12-20 17:43-17:46 UTC, Facu's yes relayed by the coordinator)

Pre-checks: `refresh_space`, versions by id v8 / v3 / v3 / v5, no new `p2p-bot-*` / `p2p-account-*`, 0 active enrolments in all four.

| Step | Job | Result | Read-back |
|---|---|---|---|
| 1 · tag | `job_OSy84qpWNisPJoOfmNUb` | `p2p-bot-emilypostcall` created (201), 5 skipped | Re-dry-run of Steps 2-4: `ASSET_TAG_NOT_FOUND` gone; snapshot tags 71 → 72 |
| 2 · Emily Engage | `job_JKY9YvEwF094Truy6hGj` | v8 → v9, published | diff `+0 ~2 -0`; cards exactly as §1; drip, waits, webhook unchanged |
| 3 · Dr Fran | `job_0e74Jk7n1D3wLxWmEZdT` | v3 → v4, published | diff `+0 ~2 -0`; cards exactly as §1; trigger unchanged |
| 4 · Post Call | `job_3BqXjmJkBjd6Tws94Vwq` | v3 → v4, published | diff `+0 ~2 -0`; cards exactly as §1 |
| 5 · make emily answer | `job_MnbGrpSgq0Of1dk23pd7` | v5 → v6, published | diff `+0 ~2 -0`; cards exactly as §1 |

Final `refresh_space`: live = captured (v9 / v4 / v4 / v6). Health lights as expected: red / red / red / amber, all from `legacy-tag-prefix` on the kept `whatsnap-` twins plus the `gate-tag-unwritten` warns. Rollback versions, if ever needed: v9 / v4 / v4 / v6.

Still pending (Facu): live test §4.3 with its cleanup, Linear lifecycle, twin-aware health rule decision.
