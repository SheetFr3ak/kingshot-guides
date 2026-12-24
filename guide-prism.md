Updated:

# User Guide — 💠 P.R.I.S.M. 💠

**Planner Reporter Interface Season Management** · Sheet/Fr3aks

**Version 3.2.1**

This guide is for **players and planners** using the P.R.I.S.M. link (formerly *Building Scheduler*). It explains how to plan which alliance holds each Fortress, Sanctuary and Outpost in each phase of a Kingshot Bonus Buildings season. You don't need access to any Google Sheet.

- **Part A** is for everyone: viewing a season and using Field View.
- **Part B** is for planners: creating seasons, War Room, rosters, alliance changes, the Breakdown and Rewards & Allocation.
- **Part C** is about planners, edit codes, emails and getting back in.

(The person who runs the app uses the separate maintainer README.)

> **All dates and times in the app are UTC**, whatever your phone or computer is set to. Fortresses and Sanctuaries are fought on **Friday**, and each phase ends at the **00:00 UTC daily reset** after that battle (4 pm Pacific in winter, 5 pm in summer).

---

## Part A — Everyone

### 1. Open the app and pick a view

Open the Web App link. At the top there's a toggle:

- **Field View** (flag): just the picks and a summary. New visitors start here.
- **War Room** (castle tower): everything, including rosters, the season calendar, edit access, Breakdown and Find Player.

Switch any time. Nothing is lost, and your device remembers the choice.

Also in the header:
- **← KS Private Portal** (top-left) takes you back to the main portal.
- A blue label shows where your kingdom is right now, for example **Kingdom 321 · Season 10 · Phase 6 of 8 · live (UTC)**.

**Help is built in:** tap any round **?** button to see what a section or field does. Tap it again, tap anywhere else, or press Escape to close it.

### 2. Find a season

1. Type a **KS ID** (yours, or your planner's) and tap **Find Seasons**.
2. The newest season opens. Others appear in the **Saved seasons** list; pick one to switch.

Anyone can view a season. You only need an edit code to change it.

### 3. Read the picks grid

- One row per building, one column per phase (P1–P8). Each column shows the **Friday battle day** and whether the phase is **Locked**, **Live** or **Upcoming**.
- The top of the season shows the live phase, its battle day and **how long until it ends** at the 00:00 UTC reset.
- **Points count the buildings an alliance is planned to hold:** each **Fortress = 3 points** and each **Sanctuary = 1 point**, every phase (planners can change these per season). **Outposts = 0** (buffs only). The section headings in the grid show the current values. In War Room each building's reward is shown too.
- 🔒 **Locked** columns are past phases. Their picks can't change by accident.
- **Orange dashed boxes** still need a pick (for example after an alliance disbanded).
- A **dashed amber outline** means one alliance holds more than one Fortress in the same phase while another alliance has none. It's a warning, not an error. (With fewer than 4 alliances, someone has to hold two, so it isn't flagged.)

### 4. Summary (Field View)

Under the grid: each alliance's **points**, its **fair share**, **+/−**, **Fortress phases**, **Sanctuary phases** and the **reward it won most**, plus how many slots still need a pick and any warnings.

**Fair share** = each phase's points (24 with the usual values) split between the alliances still active that phase, added up for the season. **+/−** shows how far above (+) or below (−) that an alliance is. Green **±0** means exactly fair. If an alliance collapses, it stops getting a share from that phase on and everyone else's share goes up.

### 5. Share

| Button | What you get |
|---|---|
| **Email Schedule** | An HTML email with the whole grid, points and rewards per building, and totals. |
| **Save Screenshot** | A PNG with the branding, full grid and summary. Buttons are hidden. |
| **Copy as Text** | Plain text by building and phase, plus totals — ready for game chat or Discord. |
| **Export Breakdown CSV** (War Room) | A spreadsheet file with points per phase, every building's holder and per-player credit. |

---

## Part B — Planners

### 6. Start a new season

1. Tap **New Season**.
2. Check the **Kingdom** (e.g. 321). The **Season no.**, **Season name** and **Phase 1 battle day (UTC)** fill in from your kingdom's season clock. The other 7 battles follow every 7 days. You can still change any of them.
   - If your kingdom has **no season clock yet**, the app asks for your kingdom's **current season** and **current phase**. Tap **Use These**. The current phase is the one whose Friday battle is this week. Saving the season sets the clock for everyone in your kingdom.
3. Type a tag (1–3 letters or numbers) for each alliance. Use **+ Add Alliance** for more (up to 10).
4. Make your picks (next section) — or tap **Fill Empty Slots Fairly** to start from an even split.
5. Tap **Create & Save Season**, enter **your KS ID** and choose an **edit code** (6–16 letters or numbers), twice.
6. Add **at least one co-planner**: their KS ID and a starting code (one is filled in for you). Every season needs at least 2 planners — you plus at least one co-planner. You can add one planner per alliance (4 alliances = up to 4 planners including you). Use **+ Add Another Co-planner** for more.
7. You'll see a **recovery code** like `K7QX-M2PL-9RTW`. It's shown **once** — screenshot it or write it down. Tick *I've saved my recovery code* and tap **Done**.
8. Send each co-planner their **KS ID and starting code privately** (the codes are listed on the recovery code screen). They can change their code after signing in.

You are now the season's **Owner** and you're signed in.

### 7. Sign in to edit an existing season

Load the season, type your **KS ID** in the top box and your **Edit code**, then tap **Sign In**. The badge shows *Editing as … · your role*. **Sign Out** when you're done on a shared device. Sessions end on their own after up to 6 hours.

### 8. Make picks

- Tap a box and choose an alliance, or `—` to leave it empty.
- **Fill** (War Room): copies the pick from the first editable phase to every later editable phase. Great for fixed owners.
- **Clear Upcoming Picks** (War Room): empties every phase that isn't locked.
- **Show Outposts (buffs only)** adds the 8 Outposts. They give **alliance-wide buffs only** — no points or rewards.
- **Fill Empty Slots Fairly**: fills every empty Fortress and Sanctuary box in phases that aren't locked, so each alliance gets as close to its fair share as possible. Fortresses are spread one per alliance first; any extra goes to whoever is furthest behind, rotating each phase.
- **Rebalance Upcoming Phases**: redoes **every** Fortress and Sanctuary pick in phases that aren't locked (asks first). Use it after an alliance joins or collapses.
- Both buttons are **suggestions**: nothing is saved until you tap **Save Season**, and you can change any box by hand afterwards (manual override). They never change locked phases, disbanded alliances or Outposts.
- **Fortress pts / Sanctuary pts** (War Room, above the grid): how many points each planned building is worth per phase. The usual 3 and 1 make 24 points a phase, which splits evenly between 2, 3, 4, 6 or 8 alliances. With 5 or 7 alliances the buttons rotate the extra points so the season ends within 1 point.
- **Unlock past phases** (War Room): lets you change a locked phase. Without it, the server keeps locked phases as they were, even if you change them on screen.

Tap **Save Season** when you're done. **● Unsaved changes** shows until you save, and your browser warns you if you try to leave.

**If someone else saved first**, you'll see *Someone else saved first* with their KS ID. Choose **Load Their Version** to see their changes, then redo yours.

### 9. Season calendar (War Room)

- Phases are built around the **battle day**: Fortresses and Sanctuaries are fought on **Friday**. Set **Phase 1 battle day (UTC)**; the other phases follow every 7 days.
- A phase **ends at the 00:00 UTC reset after its battle** (Saturday 00:00 UTC). That's when it **locks** and when its **rewards count**. You don't need to know when sign-up opens.
- If the battle day isn't a Friday, a yellow **⚠** appears under it. Pick the Friday and save.
- **Outposts aren't tied to battle day.** They can be taken any day of the phase.
- Each phase card shows the week, the battle day, **Ends … 00:00 UTC**, and Locked / Live now / Upcoming.
- **Edit Phase Dates** lets you move a phase's battle day if the game shifts it. Battles must be at least 7 days apart.
- **Start Next Season** unlocks after Phase 8 ends (Owner or Backup Owner). It carries over alliances (not disbanded ones), the pick pattern, current roster members, all planners, codes, emails and the recovery code. The old season stays saved as history.

### 10. Alliances and rosters (War Room)

Each alliance has a card that opens and closes (**Expand All** / **Collapse All**).

- **Use a roster for this alliance**: turn on only if you want to track members. With it off, the alliance is just a tag for picks.
- **Optional fields** (when the roster is on): **Rank (R1–R5)**, **Power**, **Time in alliance**, **Status** (Active / Away / Inactive). Name and KS ID are always kept.
- **Show members in Phase …** chooses which phase's roster you see. It starts on the live phase.
- **Search roster** by name or KS ID.
- **Add Member**: KS ID, name and the optional fields, plus the phase they join from. You can pick **any phase**, including past ones, so you can fill in who was there earlier (needed for giving rewards from those phases).
- **Paste Roster**: one player per line, `KS ID, Name, Rank, Power` (commas or tabs — paste straight from a spreadsheet). Only the KS ID is required. Players already in the alliance are updated; players in another alliance are moved.
- A roster holds up to **100 members per phase**.

### 11. When players or alliances change

| Situation | What to do |
|---|---|
| A player switches alliance | **Move…** → choose the new alliance and the phase it starts. Earlier phases keep them in the old alliance. |
| A player leaves | **Move…** → *Leaves (no alliance)* from a phase. |
| A mistake (wrong person added) | **✕** deletes that entry. Use Move… for real changes, so history stays right. |
| An alliance collapses | **Disband…** → choose *Gone from* phase and, if it has a roster, where its members go (another alliance or *Nobody*). Its picks from that phase on become empty (orange) so you can re-pick. |
| A disbanded alliance comes back | **Restore**. Cleared picks are not brought back. |
| Remove an alliance completely | **Remove** (or **×** in Field View). If it already holds past phases, the app marks it *gone from now on* instead, to keep history. |
| Rename an alliance | Just edit its tag. Every pick updates at once. |

### 12. Breakdown (War Room)

| Tab | Shows |
|---|---|
| **By Alliance** | Total points, points-by-phase bars, Fortress/Sanctuary phases held, every reward collected with counts, Outpost buffs in the live phase, and members from P1 to P8. |
| **By Phase** | Points per alliance per phase with **+/− vs that phase's fair share** under each number, then the season total, fair share and +/−. |
| **By Building** | Who holds each building every phase, and who held it most. |
| **By Player** | Every roster player, their alliance each phase, and credited points. |
| **Rewards Ledger** | Each reward type × alliance: how many times each alliance gets it. |

The tiles above show most and fewest points, the **fairness spread** between active alliances, who is **furthest behind fair share**, slots needing a pick, and warnings. Alliance cards show each alliance's fair share and +/− too.

### 13. Rewards & Allocation (War Room, optional)

Track what each alliance earned from its buildings and who it was given to. It's off unless you turn it on.

**Turn it on:** open an alliance card, turn on **Use a roster**, then **Track rewards**, and **Save**. Alliances without it show as *rewards off* or *no roster*.

**1. Enter what was received.** Pick a phase in **Amounts received in**. For each Fortress or Sanctuary the alliance held, type the **amount received** (for example *100* for 100 Enhancement XP Shards). Amounts carry forward to later phases until you change them, and apply to whichever alliance held that building, so usually you only fill them in once. **Save** after changing amounts.

**2. Check the inventory.** For each reward you'll see **Earned**, **Given out**, **Reserve**, **Released from reserve** and **Available**.
- A phase counts as **earned once its Friday battle has ended at the 00:00 UTC reset**.
- **Reserve %** is a whole number you choose for each alliance (default 10%). The reserve is rounded up, so something is always held back for requests from other alliances.
- **Available = Earned − Given out − Reserve.**

**3. Give a reward.** Choose the phase it came from, a **member of that alliance's roster in that phase**, the reward and the amount (whole numbers). Add a note if you like, then tap **Give Reward**. You can't give more than is available.

**4. Release from reserve.** When another alliance asks for something (for example shards or a 20% boost that only your alliance got), use **Release from reserve**. The player can be on **any alliance's roster**, and a **reason is required**.

**Good to know:**
- Any planner can give rewards for any alliance. You need to be signed in, with no unsaved changes.
- You can give rewards **any time after the battle**, even after the phase locks.
- **Undo** puts the amount back. It's open to the planner who gave it, the Owner and the Backup Owner. Undone entries stay in the log, crossed out.
- **By member** shows what each player received this season and who hasn't received anything yet.
- Nothing carries over: each season starts at zero.

### 14. Find Player (War Room)

Type a player's KS ID:

- **Search This Season**: their name, rank and power, their alliance in each phase, what that alliance held each phase with points, and the rewards credited to them.
- **Search All Seasons**: every saved season the player appears in, with **Open** to load it.

Only alliances with a roster turned on can be searched. Rewards go to the alliance; a player is credited with their alliance's holdings for the phases they were a member. If rewards were given to the player, they're listed under **Rewards given to this player**.

---

## Part C — Edit codes, emails and getting back in

### 15. Planners and roles

**Planner spots:** every season has **at least 2 planners** (the Owner and at least one co-planner) and **one planner per active alliance**, up to 10. Disbanded alliances don't count. Edit access shows how many spots are used, for example *3 of 4 planner spots used*.

| Role | Can do |
|---|---|
| **Owner** | Everything: picks, rosters, dates, add/remove planners, reset codes, choose the Backup Owner, new recovery codes, transfer ownership, delete the season. |
| **Backup Owner** | Everything except delete the season, transfer ownership, make recovery codes or choose the Backup Owner. Can reset the **Owner's** code and start the next season. |
| **Co-planner** | Picks, rosters, dates, alliances. Own code and email. |
| **Viewer** | Anyone with the link: view, Breakdown, Find Player, share. |

### 16. Edit access panel (War Room, under Season)

- **Planner list**: KS ID, role, what they can do, last used, and whether they have a verified email.
- **Add a co-planner** (Owner / Backup Owner): their KS ID and a starting code (**Generate** makes one). Give both to them **privately**; they can change the code after signing in. When every spot is used, add an alliance (and save) or remove a planner first.
- **Reset code**: sets a new code for that planner and signs them out. If they turned on login emails, it's emailed to them too.
- **Make Backup Owner / Make Co-planner** (Owner): there's one Backup Owner at a time.
- **Remove**: they lose access immediately. Their work stays. The last co-planner can't be removed — add another one first, so the season always has at least 2 planners.
- **Recovery code** (Owner): see when it was made and whether it was used; **Make New Recovery Code** replaces it (shown once).
- **Transfer Ownership** (Owner): the chosen planner becomes Owner; you become Backup Owner.
- **Delete Season…** (Owner): type the season name to confirm. This can't be undone.
- **Your login**: **Change My Code** (needs your current code), and your **Login email**.

### 17. Login email (optional)

1. In **Your login**, type your email and tap **Send Verification Code**.
2. Enter the 6-digit code from the email and tap **Verify**.
3. Leave **Email me my KS ID + code whenever my code is set or reset** ticked to get your login details by email each time your code changes. Untick it to stop. **Remove Email** deletes it.

Your email is stored privately — never with the season data — and only ever shown masked (`o•••••@example.com`).

**The app can't email you your current code.** It only keeps a scrambled copy, so it emails the code at the moment it's set or reset.

### 18. Forgot your code?

Load the season, tap **Forgot code?**, then pick one:

1. **Email me a one-time reset code**: type your KS ID and tap **Email Me a Reset Code**. Enter the 6-digit code (valid 15 minutes) and a new code, then **Set New Code & Sign In**. Only works if you verified an email for this season. The app always gives the same reply, whether or not an email exists.
2. **Use my recovery code (Owner)**: enter the recovery code and a new code. You get a **new** recovery code — save it, the old one no longer works.
3. **Ask my Owner or Backup Owner**: they can use **Reset code** in Edit access.

If the Owner, the Backup Owner **and** the recovery code are all lost, contact the person who runs your app link — they have an emergency reset.

### 19. Limits that protect everyone

| Limit | Value |
|---|---|
| Wrong edit codes | 5 tries, then 15-minute lockout |
| Login emails per KS ID | 1 per 10 minutes, 3 per UTC day |
| Login emails per device | 5 per hour |
| Wrong one-time (email) codes | 5 tries, then ask for a new one |
| App-wide | Login emails stop when only 20 of the day's emails are left |

### 20. Messages you might see

When a protection kicks in, the button you pressed shows a **countdown** and turns back on by itself. Messages appear at the bottom of the screen.

| Message | Meaning | What to do |
|---|---|---|
| **Too many requests — please wait N seconds…** | You pressed a button too often. | Wait for the countdown. |
| **The app is very busy right now…** | Lots of people are using it at once. | Wait for the countdown. |
| **Another save is finishing — retrying…** | Someone else was saving at the same moment. | Nothing — it retries once by itself. |
| **Someone else saved first** | Another planner saved after you loaded. | **Load Their Version**, then redo your changes. |
| **That KS ID and edit code don't match this season. N tries left.** | Wrong code. | Check both, or use **Forgot code?** |
| **Too many wrong codes. Try again in 15 minutes.** | Lockout. | Wait, or use **Forgot code?** |
| **Your editing session has ended…** | Session expired, your code was reset, or you were removed. | Sign in again. |
| **Please wait N min N s before asking again…** | Login email cooldown. | Wait, or use your recovery code. |
| **Login emails are paused for today…** | App-wide email reserve reached. | Use your recovery code or ask your Backup Owner. |
| **Saving and loading are paused for about N minutes…** | Circuit breaker after repeated Google limit errors. | Keep the page open — your work is safe. Copy as Text or Save Screenshot, and save after the pause. |
| **Email is paused…** | Email limit reached. Saving still works. | Use Save Screenshot or Copy as Text. |
| **[ABC] has 101 members in Phase N** | Roster over the 100 cap. | Move or remove members. |
| **A season needs at least 2 planners…** | Creating without a co-planner, or removing the last one. | Add a co-planner. |
| **All N planner spots are used…** | One planner per active alliance. | Add an alliance and save, or remove a planner. |
| **Only N … available to give** | Over what's available after the reserve. | Give less, or use Release from reserve if it's for another alliance. |
| **… isn't on [ABC]'s roster in Phase N** | Rewards go to that alliance's roster in that phase. | Add them to the roster from that phase, or use Release from reserve for other alliances. |
| **Phase N's battle isn't over yet…** | Rewards count after the 00:00 UTC reset that ends battle day. | Wait until the reset. |
| **Save your changes first…** | Rewards are given from the saved season. | Tap Save Season, then give. |
| **KS ID … is in [ABC] and [DEF] at the same time** | Overlapping alliance entries. | Use **Move…** instead of adding twice. |


---

## Need more help?

- Tap any **?** in the app for a quick explanation.
- Ask your season's **Owner** or **Backup Owner** about codes, planners and picks.
- For problems with the link itself (it won't open, everything says *paused* for a long time), contact the person who runs your app link.
