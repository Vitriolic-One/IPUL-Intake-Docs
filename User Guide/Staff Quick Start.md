# Staff Quick Start — IPUL Intake

> Get logged in and ready to take intakes in 60 seconds.

## Two commands to start

In any Slack channel or DM:

1. `/intake login` — log in for the day.
2. `/intake in` — you're ready to take intakes.

That's it. You're in the rotation.

## Daily commands

| When | Command |
|------|---------|
| Ready for intakes (normal rotation) | `/intake in` |
| Single-day or partial-day absence — sick, appointment, partial schedule, "out tomorrow" | `/intake out` |
| Out with a known return date | `/intake out until Tuesday` (date optional) |
| **Extended absence** — several days, vacation, multi-day travel, conference trip | `/intake logout` (nuclear option) |
| Want to be backup only (helps once everyone else is capped) | `/intake overflow` |
| Want higher caps (8 soft / 10 hard, DMs still come) | `/intake nobell` |
| Check who's on shift / what's pending | `/intake status` |
| Your recent assignments | `/intake history 7d` |

## When you get an intake

You'll see:

1. **A Slack DM** with contact name, phone number, email, and issue summary.
2. **A forwarded email** with the original message from the parent or provider.
3. A notification in `#intake-review` (auto-dispatched ones are tagged `:robot_face:`).

No Bell mode does **not** silence the DM — you still get notified on every intake. The only thing it changes is your caps (8/10 instead of 6/8).

## Where to look in Slack

| Channel | What you'll find |
|---------|------------------|
| `#intake-review` | All new intakes appear here as review cards. After someone takes action, the card collapses to a one-liner with an `ℹ️ Details` button. |
| `#intake-status` | Pinned status board — who's on shift, position numbers, pending counts. Click *Today's Activity* / *This Week* for full activity modals. |

## Daily caps

- **Available** tier: **6** soft cap (system tries others first), **8** hard cap (you're done for the day).
- **No Bell** tier: **8** soft / **10** hard.
- Caps reset at midnight Mountain time.

## End of day / end of shift

- Working today, back tomorrow? Just leave when you're done — no command needed.
- Single-day absence (sick, appointment, partial schedule, one day off)? `/intake out`. It's the regular tool — you keep your shift state and `/intake in` (or your auto-return date) puts you back.
- **Extended** absence — several days, vacation, multi-day travel, conference trip? `/intake logout`. This is the **nuclear option**: it clears your rotation tracking and sidekick pairings, and you'll `/intake login` again when you return.
- Whichever you use, if you know the absence ahead, **set your status before 8:30 AM Mountain** — preferably at the end of your previous shift. The morning batch fires at 8:30 and assigns to whoever is still set as available.

> Stay logged in by default. `/intake out` for most absences, `/intake logout` only for extended ones.

## Hours — two different windows

- **System dispatch hours:** M-F **8:30 AM – 5 PM Mountain**. Outside dispatch hours, intakes still arrive but queue — they dispatch at the next morning batch (8:30 AM the next business day).
- **IPUL business hours for outbound calls:** **9 AM – 5 PM Mountain.** Don't call families before 9 AM or after 5 PM. If you pick up an intake at 8:30 from the morning batch, do the prep work but wait until 9 AM to dial.

## Need more?

See the full **Staff Guide** for tiers, sidekick training mode, reprocessing misclassified emails, Gmail labels, reports, and the theory behind how the system thinks about intakes.
