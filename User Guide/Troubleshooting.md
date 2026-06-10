# Troubleshooting — IPUL Intake System

> Common problems and how to fix them.

## The System Isn't Processing Emails

**Symptoms:** No new intakes appearing in `#intake-review`.

**Check:**
1. Is the system paused? Run `/intake status` — it will say if processing is paused
2. If paused, run `/intake resume`
3. If not paused, check the activity modals on `#intake-status` and Docker logs for recent errors
4. If no recent activity at all, the container may be down — see [[Disaster Recovery]]

**Manual fallback:** Open Gmail directly and process intakes the old way. Nothing is lost — emails are safe in Gmail.

## I Got Assigned an Intake But I'm Unavailable

Run `/intake out` immediately. Contact an admin to reassign the specific intake using `/intake override @someone_else`.

## I'm Getting Too Many Intakes

The system has daily caps (soft cap: 6, hard cap: 8) that should prevent overload. If you're still getting too many:

- Check your tier with `/intake status` — if you're in **No Bell** mode, your caps are higher (soft 8 / hard 10 instead of the normal 6 / 8)
- Switch to **Overflow** (`/intake overflow`) if you only want to handle extras when others are full
- Use `/intake out` if you need a complete break

## An Intake Was Approved But Nobody Got Assigned

This can happen in two situations:

1. **Outside dispatch hours (after 5 PM or weekends):** The intake is queued and will be dispatched in the 8:30 AM morning batch on the next business day. This is normal. (Dispatch hours are M-F 8:30 AM – 5 PM Mountain; IPUL's separate outbound-call business hours are 9 AM – 5 PM.)
2. **All staff are at capacity:** Everyone hit their hard cap or is unavailable. Check admin DMs for an "all_capped" alert. An admin needs to either wait for the midnight reset or manually assign via `/intake override @person`.

## The Bot Isn't Responding to Commands

**Check:**
1. Is the Slack bot online? Look for the green dot on the bot user
2. Try the command in a DM to the bot instead of a channel
3. If the bot is offline, the container may be down

**Manual fallback:** Process intakes manually via Gmail until the system is restored.

## I'm an Admin But Commands Say I Don't Have Permission

Your admin status may not have been set. Ask the owner to run `/intake promote @you`.

## I Need to Go Back to Manual Processing

The system is purely additive. To fall back to manual:
1. Run `/intake pause` (if you have admin access)
2. Open Gmail and process intakes as before
3. When ready to resume, run `/intake resume`

Gmail accounts and Salesforce are completely unaffected by whether this system is running or not.

## My Daily Count Seems Wrong

Daily counters reset at **midnight Mountain time**. If you're checking late at night and it still shows yesterday's count, the reset may not have triggered yet (it runs on the next poll cycle after midnight). It will catch up within a few minutes.
