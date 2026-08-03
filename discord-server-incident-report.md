# Incident Report: "tubers93 hub" Discord Server

**Purpose of this document:** a factual, evidence-based summary for reporting to Discord Trust & Safety and/or warning others — not a public callout post. Framed this way so it's actually useful for enforcement, rather than reading as an unverified personal attack.

---

## 1. Server identification (public info only)

| Field | Value |
|---|---|
| Server name | tubers93 hub |
| Invite | `discord.gg/94CRECcZE` → resolves to `discord.com/invite/94CRECcZE` |
| Self-description | "Its about any roblox scripts, bypass key, trading and much more!" |
| Member count (at time of check) | 157 |

This is a small, self-described Roblox script-sharing/trading server — consistent with the channel log reviewed earlier in this conversation.

## 2. Evidence gathered

**A. Bulk exploit-script distribution.** A channel log from this community shows 40+ separate `loadstring(game:HttpGet(...))` links posted over roughly 10 days by accounts named "LaggyBot," "Dream," and "Mod," covering dozens of unrelated games. Several entries carried their own "not verified" disclaimers, one contained hidden/invisible Unicode characters stuffed through the listing text, and multiple entries were explicitly marketed as "freeze trade" scripts — tools designed to scam other players out of in-game items during trades, confirmed as a known scam category by independent sources.

**B. Confirmed credential/inventory stealer.** One script shared in this context (targeting Murder Mystery 2) was directly analyzed and shows the technical signature of a stealer, not a legitimate tool:
- A hardcoded Discord webhook ID (a one-way data pipe into an external Discord channel) with no legitimate reason to be there for a "trade" script
- Abuse of Roblox's `queue_on_teleport` API to make the payload silently re-execute every time the player's client teleports, maintaining persistence without re-injection
- A two-stage remote load (a "loading" file loaded alongside the real payload) — a common way to keep the target's attention elsewhere while the actual logic runs

**C. Role/staff application form.** A JotForm-hosted application (`form.jotform.com/260193532924053`) tied to this community asks for a Discord username, role justification, and directs applicants to open a support ticket afterward. On review, the form itself doesn't contain an obviously malicious embedded tracker in its visible content — but a static fetch can't rule out something in the underlying page script, and standard form-platform IP logging (visible to the form owner) applies regardless. The specific claim of deliberate IP harvesting beyond that hasn't been independently confirmed from the form alone; it may be occurring elsewhere in the follow-up ticket flow.

## 3. Scope and limits of this report

This report sticks to **documented technical behavior** — scripts shared, what that code does, and public server metadata. It does not identify or make claims about the real-world identity of anyone behind these accounts, since that isn't something I can verify. If you file a report, keeping it factual and evidence-based (screenshots, message links, the script content itself) will hold up far better than personal allegations — Discord's Trust & Safety review works off documented ToS violations, not accusations.

## 4. Screenshot evidence: moderation response after the script was flagged

Timestamps below are as shown in the screenshots (7/31/2026, server-local time).

**5:50–5:52 AM** — In chat, `kortezluv7.62` calls the script out directly: *"its a shitty ass stealer"* and *"this server is skidded asf"* (skidded = stolen/rebranded code). Another member (`BENTUKITTEN`, username partially obscured by a decorative font) responds *"i just checked"* / *"and its sad"* — corroborating the same read on the script.

![Script called out as a stealer](evidence/01_stealer_called_out.png)

**5:53–5:54 AM** — One to two minutes later, `Mod` (via the `Koya` bot) times out a second user, `MasonOfficixl`, for 2 hours, reason: *"spam and staff disrespect"*, then issues a warning, reason: *"spamming"*.

![MasonOfficixl timed out and warned](evidence/02_mason_timeout_warn.png)

**5:54–5:56 AM** — `MasonOfficixl` is warned again for *"staff disrespect"*. `kortezluv7.62` — the user who called out the stealer script two minutes earlier — is timed out for 1 day, reason: *"spamming pings"*, then warned, same reason.

![kortezluv7.62 timed out and warned](evidence/03_kortezluv_timeout_warn.png)

**7:33 AM** — About 90 minutes later, `LaggyBot` bans `kortezluv7.62` outright.

![kortezluv7.62 banned](evidence/04_kortezluv_banned.png)

**How to read this fairly:** the moderation reasons given are generic ones ("spam," "staff disrespect," "spamming pings") rather than anything referencing the stealer callout directly, and I can't see the full channel context — there may be messages between these that genuinely were spam or ping abuse. What *is* notable, and worth including as-is in a report, is the tight timing: the two people who flagged the script were both moderated within 1–4 minutes of doing so, and the one who was most direct about it (`kortezluv7.62`) was banned within the same conversation window. That correlation is suggestive of retaliation rather than proof of it — present it that way rather than as a settled conclusion, since Discord's own review process will weigh it more credibly if it isn't overstated.

## 5. Second site: script-database.netlify.app

This site, also tied to server staff per the reporter, presents as a Roblox script listing but its entire visible content is a prompt: **"Input discord username and allow location for custom ui (IMPORTANT)"**, with a Discord username field and an "Enter" button — followed by "no scripts available at the time" once submitted.

There is no legitimate reason a static script-listing page needs a visitor's precise device location, and pairing that with a self-entered Discord username is a materially more invasive combination than ordinary IP logging discussed earlier in this report. The page appears to exist to collect that pairing rather than to actually serve scripts.

**Screen recording (attached: `evidence/05_script-database_site_demo.mp4`, ~107 seconds):** shows the site being used directly — the Discord username field being filled in, the browser's location-permission prompt appearing, and a subsequent network request tied to Discord failing with an error. Per the reporter, that request errors out because they had already removed the Discord-side endpoint (e.g., a webhook) it was trying to reach before recording — not because the site doesn't attempt to send the data. I can't independently verify that specific explanation (I can't inspect the site's backend), but it's included here attributed accurately as the reporter's own account, and it's consistent with what the video shows: the site attempting to relay the submitted username/location data to Discord, and only failing at the delivery step.

## 6. Recommended next steps

- **Report to Discord directly:** [dis.gd/report](https://dis.gd/report) — categories to select: malware/harmful links, and non-consensual data collection if you pursue the IP-grabbing angle further. Attach message screenshots/links as evidence; specific evidence speeds up review far more than a general complaint.
- **Preserve evidence before reporting** — screenshot the script-sharing messages and the application flow now, since channels/messages can be deleted.
- **Warn people in your own community** who might get pointed toward this server or its scripts.
- **Don't engage directly or try to confront the operators** — official reporting channels are safer and more effective than direct confrontation, which can escalate into harassment in either direction.
- If any of the shared scripts were run on a device you use, follow the cleanup steps from the earlier report (rotate Roblox password/session, rotate Discord tokens, run a malware scan).

