# SaversGarden – project guide for Claude Code

SaversGarden is a weekly budget garden app built for the university module LUBS3151 Contemporary Issues in Banking. This file holds the agreed rules and decisions. Follow them exactly; if something here seems wrong or a rule is missing, ask before changing it.

**Name changes:** the app was first called *Savertree*. On 23 Nov 2026 it was renamed *Saver Garden* because a financial planning website already uses the name Savertree. On 26 Nov 2026 it was renamed **SaversGarden** (one word, capital S and G) on the professor's advice, to avoid copyright issues. Use "SaversGarden" in everything people see. The planning file names below still say Savertree, which is fine. **Don't rename the save key `savertree-data`** in `index.html`; changing it would wipe every existing user's garden.

Other files in this folder:
- `Savertree_planning_summary.md` – the full plan, decisions and reasons
- `Savertree_prototype.md` – what each prototype screen shows
- `Savertree_prototype.pdf` – pictures of every screen (the visual reference)
- `savertree_add_expense_flow.png` – the Add expense steps side by side

## The idea
- **Problem:** people who set a weekly spending limit often go over it, because a budget feels abstract and overspending has no immediate consequence.
- **User:** students and young adults who set a weekly budget but struggle to stick to it.
- **How it helps:** each week's result shows up in a virtual garden. A week at or under budget earns a plant; going over removes one.

## How to work with me
- I'm a student, not a professional developer. Explain what you're doing in plain language and keep the code readable, with short comments.
- Build only what's listed here. Don't add features from the Future development list unless I ask.
- Use git: commit after each working step with a clear message, so I can undo mistakes and show how the app developed.
- After building something, tell me how to open and test it, and which test figures below to check.

## Build tool
**Decided (19 Nov 2026):** a single web page – one HTML file (`index.html`) with HTML, CSS and JavaScript, opened directly in a browser, with no installs and no server. Saving uses the browser's built-in storage (localStorage).

**Other devices (decided 19 Nov 2026):** so people can use SaversGarden on their own phone or laptop, `index.html` is published on **GitHub Pages** (free static hosting). Each device keeps its own garden in its own browser storage – data does **not** move between devices. There are still **no logins or accounts**, and the app still sends no data anywhere. Only `index.html` is published; the planning files, PDF and essay plan stay private. Syncing a garden across devices (accounts + online database) stays in Future development.

## MVP – three features only
1. **Set a weekly budget and log spending**
   - The user enters a budget and presses **Start week**. The budget then locks until the week ends.
   - **Add expense** and **End week** are disabled until the week has started.
   - The app shows each expense (description and amount), the total spent and the amount remaining.
2. **End the week and update the garden**
   - After an "Are you sure?" check, the week is added to the history.
   - **Plant rule:** spending **at or under** budget (spent ≤ budget) earns a plant. Going over removes the most recent plant. The garden never drops below zero.
   - A week with £0 spent earns a plant.
3. **Over/under total and weekly history**
   - **Overall total = sum of budgets − sum of spending, across completed weeks only.**
   - Show "Under budget by £X", "Overspent by £X" or "On budget". Never say "saved".
   - The history lists every completed week: week number, budget, spent and result, newest first.
   - **No Plant column** (decided 1 Dec 2026): the Under/Over result already shows whether a plant was gained or lost, and removing it stops large amounts needing sideways scrolling. The result may wrap onto two lines ("Under" / "£8765.43").
   - **Colours:** Under budget and **On budget are green** (both earn a tree); Over is orange. This applies to the history and the End week pop-up.

## Rules and decisions (all agreed – don't change without asking)
- **Money is stored in whole pence** as integers (£3.40 → 340). Convert to £ only for display, always with 2 decimal places. Never add up decimal pounds – 0.1 + 0.2 must not become 0.30000000000000004.
- **Input rules** (for the budget and for each expense amount):
  - Must be a number above 0. Reject blank, 0, negative numbers and text.
  - Reject anything with more than 2 decimal places (e.g. 3.456).
  - Show a £ beside the box. Hints: weekly budget – "Please enter your budget for this week, e.g. £50" (decided 2 Dec 2026); expense amount – "e.g. 3.45".
  - **Weekly budget maximum: £9999.99** (decided 1 Dec 2026). SaversGarden is for students and young professionals, who won't budget more than this in a week, and the cap lets the locked budget display at a readable size. The cap is not shown as a hint; a budget over it is rejected with "Budget can't be over £9999.99."
  - **Expense amounts have no maximum**, because they record real spending.
  - Show a clear message when an entry is rejected; don't crash or silently ignore it.
  - **Budget box warnings replace the hint in the same space** (decided 2 Dec 2026), so the box never changes size. They use shorter wording to fit: "Please enter your budget, e.g. £50." / "Your budget must be above £0." / "Numbers only, please, e.g. £50." / "Up to 2 decimal places, e.g. £50.25." / "Budget can't be over £9999.99." The Add expense pop-up keeps its longer messages, shown under the box.
- **Expense description:** required, maximum 30 characters.
- **No editing or deleting expenses** once confirmed. The "Are you sure?" step is the safeguard.
- **Saving:** save automatically after **every action** (Start week, each expense added, End week). Load when the app opens. Save both the completed weeks and the current week (budget, whether it has started, its expenses), so closing mid-week loses nothing. If there's no saved data, start with an empty garden and a short message – never crash. (The welcome message is shown inside the empty "Spent this week" box, so it doesn't make Home taller.) No save button.
- **The garden and all totals are rebuilt from the list of completed weeks** each time, using the plant rule. Don't store the plant count separately.
- **Pop-ups are custom, not the browser's built-in alert/confirm/prompt.** They sit in the middle of the screen with the rest of the app greyed out behind them, and use the app's own wording and buttons.
- **Layout:** phone width (390 px). On a laptop, show it as a phone-width column centred in the browser window.
- **Fits one phone screen** (decided 2 Dec 2026): on a standard iPhone (390 px wide, about 664 px visible in Safari) Home and Garden & History each fit without scrolling the page. Long lists scroll inside their own boxes instead (with the app's own slider). Smaller phones (360 px) may need a short scroll before a week starts.
- **Disclaimer on every screen:** "SaversGarden is a budgeting aid, not financial advice. Figures are based only on the spending you enter."

## Screens (see Savertree_prototype.pdf)
1. **Home – before Start week:** budget box with the input and Start week; "Spent this week" (empty); Add expense and End week greyed out; Over/under overall; Garden & History box; disclaimer.
2. **Home – during the week:** budget shown locked ("Locked until you end the week"); "Spent this week" lists each expense, with Spent and Remaining at the bottom; Add expense; End week; Over/under overall; Garden & History box; disclaimer. There is **no** "Over/under this week" row.
3. **Add expense pop-up – three steps in one box:**
   1. "What did you spend it on?" (30-character limit) – buttons Cancel / Next
   2. "How much did it cost?" (shows the description; £ box; hint "e.g. 3.45") – buttons Back / Next
   3. "Are you sure this is correct?" (shows description and amount) – buttons **Cancel expense** / **Yes**
   - Yes adds the expense and returns to Home. Cancel / Cancel expense returns to Home with nothing added.
4. **End week pop-up:** "Are you sure you want to end the week?", showing budget, spent and result. Buttons Cancel / Yes, end week. Yes ends the week, updates the garden and history, and returns to Home ready for next week's budget.
5. **Garden & History screen** (opened by tapping the Garden & History box; Back returns Home):
   - The garden shows only the plants earned, 6 per row, with no empty plots and no upper limit. The area is 3 rows tall (18 trees), then scrolls (changed from 4 rows on 2 Dec 2026 so the page fits a phone screen).
   - With 0 plants, show "No plants yet. Finish a week at or under budget to grow your first one."
   - The weekly history table scrolls with its headings fixed. The box shows 3 weeks; show "Scroll for earlier weeks" when there are more than 3 weeks (changed from 7 on 2 Dec 2026).
   - The overall total sits under the table.
- **The Garden & History box on Home** previews only the 5 most recent plants, plus the total (e.g. "14 plants · showing your 5 most recent").
- **Plants are drawn as a leafy tree** (agreed design – match the prototype PDF; don't use emoji). Use this inline SVG for every plant, resized with width/height (about 48 px wide in the full garden, 52 px in the home preview):

```html
<svg width="48" height="51" viewBox="0 0 60 64" role="img" aria-label="Tree">
  <ellipse cx="30" cy="61" rx="17" ry="2.5" fill="#BFAE91"/>
  <path d="M27 61 L28 38 L32 38 L33 61 Z" fill="#8A5A3B"/>
  <path d="M30 46 L24 39 M30 44 L37 37" stroke="#8A5A3B" stroke-width="2.5" stroke-linecap="round" fill="none"/>
  <circle cx="18" cy="32" r="12" fill="#3E7D4F"/>
  <circle cx="42" cy="32" r="12" fill="#3E7D4F"/>
  <circle cx="30" cy="21" r="16" fill="#4C8B5E"/>
  <circle cx="24" cy="16" r="7" fill="#6FA97C"/>
  <circle cx="40" cy="29" r="4.5" fill="#6FA97C"/>
</svg>
```
- All plants use this one tree. Different tree types are a Future development idea – don't add them.

## Test figures (the app must give exactly these)
- £50 budget, spend £12.50 + £20 → Remaining £17.50. Add a missed £5 → Remaining £12.50.
- Spend £50 of £50 → earns a plant. Spend £50.01 of £50 → loses a plant.
- Overspend with an empty garden → garden stays at 0.
- A week with £0 spent → earns a plant.
- Weeks of £50/£32.50, £50/£61, £40/£40 → Under budget by £6.50, garden of 1 plant.
- One week of £50/£70 → Overspent by £20.00.
- £0.10 + £0.20 against a £0.30 budget → earns a plant (checks the pence rule).
- Rejected entries: blank, 0, −5, "abc", 3.456, a 31-character description, and a weekly budget of £10000.
- A weekly budget of £9999.99 is accepted and fits in the budget box.
- Close and reopen (including mid-week) → same garden, totals, locked budget and expenses.
- No saved data → empty garden and a message, no crash.

## Session plan
| Session | Goal |
|---|---|
| 1 | Smallest working version from start to finish: Home (before and during the week), Add expense pop-up, End week pop-up, Garden & History, the plant rule and the overall total. **No saving yet.** |
| 2 | Input checks, saving after every action, weekly history |
| 3 | Testing (including close and reopen), checking totals by hand or in a spreadsheet, README |

The long-term-user screens in the prototype (14 plants, 16 weeks) are the same screens with more data, not extra screens to build.

## Out of scope (Future development – don't build)
Calendar/automatic end of week, wilting plants, Open Banking or bank connections, suggested budgets, "nothing logged" notifications, plant types or growth stages, yearly projection, CSV import, user accounts or logins. The app must not collect names, logins, bank details or location, and must not send data anywhere.
