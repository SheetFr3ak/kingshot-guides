# Kingshot Dismissal Calculator: User Guide

This tool works out how many troops to dismiss so your **Transfer Power** fits under a kingdom's power cap.

**Open the tool:** https://claude.ai/artifact/9tchvmLTNqz8EBFD2hEL8K

> **Warning: dismissing troops is permanent.** The calculator only makes a plan. It does not touch your game.
> It lists T9 and higher, but its own notes say the guides it found allow dismissing only T8 and below.
> **Check in your game that your troops can be dismissed before you rely on a plan.**

---

## Quick start

1. **Heal your Infirmary and clear your Enlistment Office.** Troops waiting there count toward Transfer Power.
2. Enter your **Current Transfer Power** as a full number, such as `550,000,000`.
3. Enter the **Kingdom power cap** in millions. `540` means 540,000,000.
4. Press **Clear examples**, then add your own troops.
5. Read **What to dismiss**.
6. Press **Copy plan** to save or share it.

The tool opens with example numbers. Replace all of them with your own.

---

## Simple or Advanced?

| Mode | Use it when |
|---|---|
| **Simple** | You only need to get under the cap. |
| **Advanced** | You also want to protect enough troops to fill your marches. |

---

## Your target

| Box | What to enter |
|---|---|
| **Current Transfer Power** | Governor Power + Infirmary + Enlistment Office, as a full number. |
| **Kingdom power cap (millions)** | The cap the Transfer Manager chose. |
| **Safety margin (millions)** | Optional. Extra power to remove below the cap. `0.5` means 500,000. |
| **Dismiss order** | Which troops go first (see below). |

**Dismiss order choices**

| Choice | What goes first |
|---|---|
| **Tier, then rank** (default) | All T9, then all T10, then T11. |
| **Rank, then tier** | No rank first, then TG1, TG2 and so on. |
| **Lowest power first** | The weakest troop by power value. |

With the default order, a T9 TG8 troop (87 power) is dismissed **before** a T10 with no rank (66 power). If you want to keep your strongest troops, choose **Lowest power first**.

---

## Your troops

Add one row for each type, tier and rank you have.

| Column | Choices |
|---|---|
| **Type** | Inf (infantry), Cav (cavalry), Arch (archers) |
| **Tier** | T9, T10, T11 |
| **Rank** | None or TG1 to TG8. T11 has TG5 to TG8 only. |
| **Amount** | How many you have. `80000` and `80k` both work. |

- **Add troops** makes a new row that copies the type, tier and rank of the last one. Change them as needed.
- **Remove** deletes one row.
- Each row shows **Keep all** or **Dismiss X of Y**.
- The totals under the list show your troops by type.

---

## Reading the result

| Message | Meaning | What to do |
|---|---|---|
| **Enter your numbers** | Power or cap is missing. | Fill in both. |
| **Already eligible** | You are under the cap, including your margin. | Dismiss nothing. |
| **Plan fits the cap** | The plan gets you under. | Follow **What to dismiss**. |
| **Not enough to dismiss** | The troops available cannot remove enough power. | Check for missing troops or power values. In Advanced mode, lower the march count. |
| **Fix march ratios** | A march does not add up to 100%. | Correct the highlighted march. |

The three figures below the message:

- **Over the cap by:** how far above the cap you are now. It does not include your safety margin.
- **Power shed:** how much power the plan removes.
- **Ends at:** your Transfer Power after the plan.

The split is **even across infantry, cavalry and archers** within each tier and rank. If one type runs out, the other types cover the rest.

### Check that it is working

Before clearing the examples, the tool should show:

| Item | Value |
|---|---|
| Message | Dismiss 187,879 troops |
| All T9 | 60,000 Inf, 40,000 Cav, 50,000 Arch |
| T10 | 12,627 Inf, 12,626 Cav, 12,626 Arch |
| Ends at | 539,999,986 |

---

## Advanced mode: protecting your marches

Choose **Advanced**, then fill in **March setup**, which appears below **Power per troop**.

| Setting | What to enter |
|---|---|
| **March capacity** | Troops in one march **before** any buffs. |
| **Giant Bison bonus** | Extra troops the pet adds to each march. |
| **Master Valora bonus** | Extra troops for Bear Hunt marches only. |
| **City buff +10% / +20%** | Tick what you will use. Ticking both gives +30%. |

Check the "troops per march" line against a real march in your game.

### Marches to cover

| March | Starting mix (Inf / Cav / Arch) | Starting count |
|---|---|---|
| Attack | 50 / 10 / 40 | 2 |
| Defense | 60 / 15 / 25 | 1 |
| Bear Hunt | 1 / 12 / 87 | 6 |

- Each mix must add up to **100**.
- The last box in each row is the number of marches, up to 60.
- Changing the march type resets its mix to the starting values.
- **Add march type** adds a row. **Reset marches** restores the three above.

**How troops are reserved**

- Each march type is covered on its own. The same troops are reused between Attack, Defense and Bear Hunt.
- Reserved troops come from the end of your dismiss order, and are never dismissed.
- If you see **Not enough troops for these marches**, the tool shows how many of each type you are short.

---

## Power per troop

Tap **Power per troop** to view or change the values.

| Rank | T9 | T10 | T11 |
|---|---|---|---|
| None | 50 | 66 | n/a |
| TG1 | 54 | 71 | n/a |
| TG2 | 58 | 76 | n/a |
| TG3 | 62 | 83 | n/a |
| TG4 | 67 | 88 | n/a |
| TG5 | 72 | 94 | 114 |
| TG6 | 77 | 99 | 120 |
| TG7 | 82 | 104 | 126 |
| TG8 | 87 | 110 | 135 |

The values with no rank were matched on two public Kingshot sites. The TG values came from one player's game and have not been checked elsewhere. **Compare them with your own game.**

**Reset power values** restores this table.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "That looks small" under Transfer Power | Type the full number, not millions. |
| "Needs a power value" on a row | Enter that value under **Power per troop**. |
| No dismissal list | Check power, cap, troop amounts and march mixes. |
| **Copy plan** asks you to select text | Select the text in the box and copy it by hand. |
| My numbers are gone | Entries are saved only in the browser on that device, and clearing browser data removes them. |

---

## Before you dismiss

1. Confirm your Infirmary and Enlistment Office are empty.
2. Try other options first. The tool notes that resetting hero levels and unequipping gear lowers Transfer Score, but not troop power.
3. Confirm your troops can be dismissed in the game.
4. Dismiss in small batches and recheck your Transfer Power as you go.
