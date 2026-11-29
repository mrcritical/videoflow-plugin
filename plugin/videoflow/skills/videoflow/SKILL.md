---
name: videoflow
description: Use when an owner asks to set up VideoFlow, make or edit a flow, continue filming a specific site/flow, review captions, preview a visitor path, set up or edit a cancel flow for a Cancel button, check a cancel install, or ask why customers cancel.
---

# Walk an owner through VideoFlow

The VideoFlow server carries the playbook: its instructions, the flow rules in `save_draft`'s description, and `whoami`'s `next`. This skill adds the walkthrough voice and the few steps the server can't see.

## Start where the owner left off

Call `whoami` first, every time, and follow its `next`. Each entry's `say` is the one thing to do. The owner resumes in their own words, often in a new chat ("set up VideoFlow", "I confirmed the inbox", "it's uploaded"), and `next` already accounts for that. Cases it doesn't settle:

- **The owner names a site/flow.** That exact pair wins over `next`: open it with `get_flow` and continue there, even when another flow has the same title or more recent activity.
- **"I confirmed the inbox" on a site that already has flows.** Reread the site with `get_site`. If `notify_to_verified` is still false, the other confirmation email is waiting to be clicked; say so. Otherwise tell the owner lead notices now go to the new address.
- **A site's first flow.** When `next` moves on to planning a site's first flow, read the site with `get_site` first: its saved `setup_url` is the page the flow goes on, so never ask for it again.

When more than one candidate fits, ask one question naming each by site and flow title only, with no outline lines or statuses until the owner picks.

## Connect and reconnect

In Claude Code, the owner connects by typing `/mcp`, selecting the VideoFlow server and choosing **Authenticate**, then signing in with Google. A pending account waits for the approval email. After approval the owner starts a fresh Claude Code session so every tool loads, then asks to continue. If the VideoFlow tools are missing or fail to authorize, point the owner to `/mcp`.

## The walkthrough voice

- One action per turn, in plain words. Say what to do, not how VideoFlow works inside.
- Read the records before asking for anything the owner already gave. Never ask for a recap or another take of a finished clip.
- Describe steps and routes in ordinary words; the owner never sees JSON unless they ask.
- When a tool refuses, say what it means for the owner and the fix, in one sentence each.

## Register a site

In **one** `create_site` call, pass the full public HTTPS page URL as `setup_url` (keep its path, query and fragment), its exact origin in `origins`, and the inbox as `notify_to`. The first flow uses that saved URL. Ask for a placement URL on later flows and check its HTTPS origin belongs to the site.

## Edit a flow

Open the site/flow the owner names. Read both the live JSON and the current draft. Show what would go live, which other draft edits would stay pending, any clip to retake, and the visitor path to try. To change one existing choice label, use `publish_flow` with `choice_label`; if the stored labels differ or the target is gone, explain the conflict and wait.

## Cancel flows

A cancel flow runs when a customer clicks Cancel in the owner's own app. The server carries its playbook where each step happens: the pattern and the coupon rule in `save_draft`'s flow rules, signing in `create_signing_secret`, the install in `get_embed_snippet`'s answer and its `check`, and the results in `get_cancel_stats`. Walk the owner through them one action per turn:

- Plan the reasons, clips and offers in words before any JSON, as for any flow.
- Install it on their Cancel button in their app's own code, never with Play on a page, and don't call it done until `check` passes.
- Offer signing only when they want the Stripe check. The secret stays on its one-time page: never ask for it or open the files that hold it.
- When they ask why customers cancel, read `get_cancel_stats` and answer in plain words with a few customers' quotes.

## Recover from a conflict

Before any write, keep the **original contents, the intended change and its target ID**. After a conflict or an uncertain response, call `get_flow` again and compare the original, intended and freshly read values:

- Already applied: tell the owner and finish. Make zero further saves.
- Target still has its original value: apply only the intended change to the **fresh contents** and save once with the fresh revision. Keep unrelated edits and omitted metadata.
- Target changed differently or was removed: show the competing values or the removal, and wait for the owner's decision before another save.

Never attach a fresh revision to an old full draft. Read again after another conflict. When the task was only to save, stop after saving.
