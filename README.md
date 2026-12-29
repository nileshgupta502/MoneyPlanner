# Budget app: features, charts and development priorities

Prepared by Claude · 27 December 2026

This lists what the Money Planner demo does, rechecked against its video and the seller’s product page. The demo link couldn’t be run, so hands-on testing is still open. Amounts are sample data. Build your version with your own name, design, text and images.

## What to focus on

| Phase | Build | Done when |
| --- | --- | --- |
| 1. Core | Open decisions below, data model, settings, safe-to-spend, quick add, bills, payment list | The test values below come out right |
| 2. Planning | Budgets, savings goals, debts, forecasts and charts | Payoff and goal dates match the tests |
| 3. Insight and polish | Reports, CSV export, dark mode, tips, sliders | Works well on phone and desktop |
| 4. Beyond the demo | Logins, sync, backup, statement import, reminders | Real users can trust it with their data |

In the tables below, **P1** means build first, **P2** means needed to match the demo and **P3** means polish.

## How it fits together

Every page reads and changes the same data, so paying a bill or changing a goal updates the other pages.

```mermaid
flowchart LR
    A[Bank, pay, bills, budgets,<br>payments, goals, debts] --> B[Calculations]
    B --> C[Seven pages]
    C -->|add, edit, pay| A
```

## Features by page

### Across the app

| Feature | Details | Priority |
| --- | --- | --- |
| Navigation | Seven pages: Overview, Spending, Budgets, Bills, Goals, Debts, Reports | P1 |
| Shared data | One store feeds every page | P1 |
| Settings | Any currency; pay monthly or every few days | P1 |
| Responsive layout | Desktop, tablet and phone | P1 |
| Local saving | Entries stay in the browser | P1 |
| Page summary | A headline sentence with a short tip on each page | P2 |
| Date and countdown | Date, live clock and time left until payday | P2 |
| Status badges | Labels such as On track, Covered and Enough | P2 |
| Confirmations | Short pop-ups, for example after paying a bill | P2 |
| Chart tooltips | Date, amount and item on hover | P2 |
| Instant update | One entry updates totals, charts and lists at once, with a small +/− change label | P2 |
| Money display | Large figures drop cents; small ones show them | P2 |
| Sample data | Built around today’s date | P2 |
| Dark mode | One-click switch | P3 |
| Reset | Reset-style button, probably restores sample data | P3 |
| Reduced motion | Animation stops if the visitor asks for less motion | P3 |

### Overview

| Feature | Details | Priority |
| --- | --- | --- |
| Safe to spend card | Amount until payday, badge, percent-used ring, bank, bills, goals and debts breakdown | P1 |
| Daily allowance | “You can spend $42 a day” | P1 |
| Quick add | Type “coffee $4.50”; category buttons appear | P1 |
| Coming up | Upcoming bills, next one highlighted, tick to pay, payday row | P1 |
| Rotating notices | Next bill due, amount spent today | P2 |
| Bank chart | Week or pay-period view, past line, dotted forecast, lowest point | P2 |
| Budgets summary | Ring chart, spent of total, days left, category bars | P2 |
| Goals summary | Picture, saved of target, “Add $20”, amount still to save | P2 |
| Latest payments | Recent items with “View all” | P2 |
| Quick add result | New item tops Latest, today’s spending updates, pop-up confirms | P2 |
| Budget row controls | Hovering a category shows − and + and puts its figures in the ring | P3 |

### Spending

| Feature | Details | Priority |
| --- | --- | --- |
| Add a payment | Amount and category icons | P1 |
| Payment list | Listed by day with search and total | P1 |
| Edit and delete | Change a payment’s category or remove it | P1 |
| Category chart | Ring chart; tap a name to filter, then clear the filter | P2 |
| Summary | Spent so far, top category, average per day, start date | P2 |
| Day-by-day bars | Biggest day, days with no spending, payment count | P3 |
| Compared with usual | How far above or below your normal pace | P3 |

### Budgets

| Feature | Details | Priority |
| --- | --- | --- |
| Add a budget | Button seen; the form isn’t shown | P2 |
| All budgets | Raise or lower limits with − and +; amount left in each | P2 |
| Move money | From and To lists, amount slider, confirm button | P2 |
| Pace forecast | Spending by payday at this pace, against the plan | P2 |
| Pay split | Pay across bills, budgets, goals, debts and what is free; edit pay | P2 |
| Summary | Left to spend, percent used, percent of time gone | P2 |
| Move limit | Shows how much can be moved; amounts appear to step by $5 | P2 |
| Daily card | Amount per day and a grid of days left | P3 |
| Category focus | One category’s remaining amount, percent used, quick “+$10” | P3 |

### Bills

| Feature | Details | Priority |
| --- | --- | --- |
| Add a bill | Button seen; form not shown (likely name, amount, date) | P1 |
| All bills | Split into before and after payday, each with a tick | P1 |
| Paid and undo | Paid history; undo a payment | P1 |
| Summary | Bills left, next bill, amount left after bills | P2 |
| Next bill card | “Mark paid” and a seven-day view | P2 |
| Paid progress | For example 4 of 9 paid | P2 |
| Bank after bills | Step chart down to payday | P2 |
| After marking paid | Next bill takes its place; seven-day total and bank figures update | P2 |
| Monthly total | All bills per month and share of pay | P3 |

### Goals

| Feature | Details | Priority |
| --- | --- | --- |
| Goal list | Name, picture, target, saved and ready date | P2 |
| Put money in | Quick add to a goal | P2 |
| Per-payday plan | Amount for each goal and share of pay | P2 |
| Progress | Total saved and percent complete | P2 |
| Timeline chart | Savings over time with a marker when each goal finishes | P2 |
| Summary | Left to save, which goal finishes first, final date | P2 |
| Save a bit more | Slider showing how many paydays sooner, with apply button | P3 |

### Debts

| Feature | Details | Priority |
| --- | --- | --- |
| Debt list | Name, interest rate, balance, original amount, finish month | P1 |
| Payment control | Raise or lower the amount per payday; dates update | P2 |
| Pay now | Button seen; likely records this period’s payments | P2 |
| Payoff chart | Total debt falling to zero, a dot for each finished debt | P2 |
| Interest to come | Total, split by debt, share on top of what you owe | P2 |
| Summary | Left to pay, which ends first, debt-free date | P2 |
| Paid off so far | Amount and percent | P3 |
| Payment schedule | Bars for upcoming payments | P3 |
| Pay a bit more | Slider showing interest saved, such as $45 less on the credit card | P3 |

### Reports

| Feature | Details | Priority |
| --- | --- | --- |
| Money in and out | Six-month chart and total kept | P2 |
| Monthly table | Income, bills, spending and kept; select a month | P2 |
| Where it went | Ring chart for the selected month | P2 |
| CSV download | Export spending | P2 |
| Linked selection | Picking a month highlights its bars and redraws the ring | P2 |
| Summary | Kept this month, best month, change from last month | P3 |
| Share kept | Percent of pay kept | P3 |
| Own and owe | Bank plus goal savings, minus debts | P3 |

### Beyond the demo

- Add logins, cloud sync, and backup and restore.
- Import bank statements and send bill reminders.
- Support irregular income.
- Move a finished debt’s payment to the next debt. The demo’s dates suggest it doesn’t do this.

## UI and behaviour

These notes cover layout and behaviour. Colours, fonts, pictures and visual style are yours to design.

### Screen structure

| Area | What it holds |
| --- | --- |
| Left menu | Icon and label for seven pages; theme and reset buttons at the bottom |
| Page header | Date and clock, headline sentence, supporting line, main action button where needed |
| Card grid | Cards of different sizes, each with a title, icon and often a status label |
| Phone and tablet | The seller says they’re supported, but the video shows desktop only |

### What each page shows first

| Page | First | Then |
| --- | --- | --- |
| Overview | Daily amount, quick add, safe to spend | Bills, bank chart, budgets, goals, latest |
| Spending | Spent so far, add form | Daily bars, comparison, list, category ring |
| Budgets | Left to spend, pace | Pay split, budget list, move money |
| Bills | Bills left, next bill | Bank after bills, all bills, monthly total, paid |
| Goals | Left to save, timeline | Saved so far, payday plan, slider, goal list |
| Debts | Left to pay, payoff chart | Paid off, schedule, extra payment, interest, debt list |
| Reports | Amount kept, in and out | Share kept, monthly table, ring, own and owe |

### Controls and charts to build

| Item | Used for |
| --- | --- |
| Two-way switch | Week or pay-period view |
| − and + buttons | Budget limits and debt payments |
| Sliders | Moving money, saving more, paying more |
| Drop-down lists | Move from and to, payment category |
| Chips, tick circles, search | Categories, paying bills, finding payments |
| Line and step charts | Bank balance, bills, budget pace, goals, debts |
| Ring charts | Budgets, spending, goals, interest, reports |
| Bar charts | Daily spending, next seven days, money in and out |
| Progress bars | Budgets and debts |

### Usability to build in

- Make every action work by touch, without hover.
- Keep text readable in light and dark mode.
- Support keyboard and screen readers.
- Reduce motion for people who ask for it.

## Not shown: decide before coding

- [ ] What goes in the add and edit forms for bills, budgets, goals and debts?
- [ ] Where do people set bank balance, pay, payday and currency?
- [ ] What does a new user see with no data?
- [ ] What happens on payday when the period rolls over?
- [ ] What shows when money runs short?
- [ ] What if quick add can’t tell the category?
- [ ] How is the phone layout arranged?
- [ ] Which number is the headline? Safe to spend and budget left both equal $594 in the sample, but real data can differ. Suggested: show the smaller.

## Calculations and tests

These rules are worked out from the sample numbers, not taken from the demo’s code.

| Result | Rule | Test with sample data |
| --- | --- | --- |
| Safe to spend | Bank − bills, goals and debt payments still due this period | $1,294 − $250 − $200 − $250 = $594 |
| Per day | Safe to spend ÷ days to payday, rounded down | $594 ÷ 14 = $42 |
| Budget used | Spent ÷ total budgets | $526 ÷ $1,120 = 47% |
| Pace forecast | Spent ÷ days so far × days in period | $526 ÷ 18 × 31 = $906 |
| Goal date | Amount left ÷ payment per payday, rounded up | $360 ÷ $100 = 4 paydays |
| Debt each month | Balance + balance × yearly rate ÷ 12 − payment | $3,600 at 6%, paying $150: ends Feb 2029 |
| Own and owe | Bank + goal savings − debts | $1,294 + $1,470 − $5,080 = −$2,316 |

Action tests, each starting from the sample data:

| Do this | Expect |
| --- | --- |
| Add “coffee $4.50” | Safe to spend $589.50 (shown as $589), bank $1,289.50, Food spent $243.50 |
| Mark the $28 phone bill paid | Bank $1,266, bills left $222, safe to spend still $594 |
| Move $60 from Food to Gifts | Food $360, Gifts $160, total still $1,120 |
| Raise the trip saving from $30 to $100 | Ready date moves from Dec 2027 to Apr 2027 |
| Raise the car payment from $150 to $160 | Debt-free date for the car moves from Feb 2029 to Dec 2028 |

## Charts

These use the demo’s sample figures with neutral names. Monthly pay is $3,000 on the 5th.

### Safe to spend breakdown

| Item | Amount |
| --- | --- |
| In the bank | $1,294 |
| Bills | −$250 |
| Goals | −$200 |
| Debts | −$250 |
| **Safe to spend** | **$594** |

### Bank balance until payday

Bills bring the balance down to $1,044 before pay arrives on 5 January.

```mermaid
xychart-beta
    title "Bank balance, bills only"
    x-axis ["Dec 22", "Dec 23", "Dec 24", "Dec 25", "Dec 28", "Dec 31", "Jan 3"]
    y-axis "Balance ($)" 0 --> 1400
    line [1294, 1266, 1255, 1191, 1151, 1119, 1044]
```

| Date | Bill | Balance |
| --- | --- | --- |
| Dec 22 | Today | $1,294 |
| Dec 23 | Phone $28 | $1,266 |
| Dec 24 | Music $11 | $1,255 |
| Dec 25 | Electricity $64 | $1,191 |
| Dec 28 | Internet $40 | $1,151 |
| Dec 31 | Gym $32 | $1,119 |
| Jan 3 | Insurance $75 | $1,044 |

### Loan and debt payoff

Credit card: $1,240 at 19%, paying $90. Car loan: $3,600 at 6%, paying $150. Sofa: $240 interest-free, paying $40.

Lines from top to bottom: car loan, credit card, sofa.

```mermaid
xychart-beta
    title "Balance left on each debt"
    x-axis ["Now", "Mar 27", "Jun 27", "Sep 27", "Dec 27", "Mar 28", "Jun 28", "Sep 28", "Dec 28", "Feb 29"]
    y-axis "Balance ($)" 0 --> 3600
    line [3600, 3202, 2798, 2388, 1972, 1549, 1120, 685, 243, 0]
    line [1240, 1026, 801, 565, 318, 59, 0, 0, 0, 0]
    line [240, 120, 0, 0, 0, 0, 0, 0, 0, 0]
```

| Month | Car loan | Credit card | Sofa |
| --- | --- | --- | --- |
| Now | $3,600 | $1,240 | $240 |
| Mar 2027 | $3,202 | $1,026 | $120 |
| Jun 2027 | $2,798 | $801 | $0 |
| Sep 2027 | $2,388 | $565 | $0 |
| Dec 2027 | $1,972 | $318 | $0 |
| Mar 2028 | $1,549 | $59 | $0 |
| Jun 2028 | $1,120 | $0 | $0 |
| Sep 2028 | $685 | $0 | $0 |
| Dec 2028 | $243 | $0 | $0 |
| Feb 2029 | $0 | $0 | $0 |

Paying more on the car loan changes the result:

| Payment per month | Paid off | Interest |
| --- | --- | --- |
| $120 | Sep 2029 | $310 |
| $150 | Feb 2029 | $245 |
| $170 | Nov 2028 | $215 |

### Savings goals

Paying $100 to the trip (target $900), $150 to the laptop ($1,400) and $40 to the rainy-day fund ($600).

At the right-hand end, the lines from top to bottom are laptop, trip, rainy day.

```mermaid
xychart-beta
    title "Saved toward each goal"
    x-axis ["Now", "Jan 27", "Feb 27", "Mar 27", "Apr 27", "May 27", "Jun 27", "Jul 27"]
    y-axis "Saved ($)" 0 --> 1400
    line [420, 570, 720, 870, 1020, 1170, 1320, 1400]
    line [540, 640, 740, 840, 900, 900, 900, 900]
    line [510, 550, 590, 600, 600, 600, 600, 600]
```

| Goal | Saved now | Target | Per payday | Reached |
| --- | --- | --- | --- | --- |
| Laptop | $420 | $1,400 | $150 | Jul 2027 |
| Trip | $540 | $900 | $100 | Apr 2027 |
| Rainy day | $510 | $600 | $40 | Mar 2027 |

### Money in and out

Six months of $3,000 pay, split into bills, spending and what was kept.

```mermaid
xychart-beta
    title "Money kept each month, 2026"
    x-axis [Jun, Jul, Aug, Sep, Oct, Nov]
    y-axis "Kept ($)" 0 --> 800
    bar [483, 582, 295, 470, 524, 706]
```

| Month | Bills | Spending | Kept |
| --- | --- | --- | --- |
| Jun | $1,302 | $1,215 | $483 |
| Jul | $1,288 | $1,130 | $582 |
| Aug | $1,310 | $1,395 | $295 |
| Sep | $1,290 | $1,240 | $470 |
| Oct | $1,296 | $1,180 | $524 |
| Nov | $1,284 | $1,010 | $706 |

### Budgets: limit and spent

Each category’s limit against spending so far. In the chart, the full bar is the limit and the inner colour is the amount spent.

```mermaid
xychart-beta
    title "Budget limit and amount spent"
    x-axis [Food, Home, Fun, Transport, Clothes, Gifts]
    y-axis "Amount ($)" 0 --> 450
    bar [420, 190, 150, 140, 120, 100]
    bar [239, 54, 68, 67, 18, 80]
```

| Category | Limit | Spent | Used |
| --- | --- | --- | --- |
| Food | $420 | $239 | 57% |
| Home | $190 | $54 | 28% |
| Fun | $150 | $68 | 45% |
| Transport | $140 | $67 | 48% |
| Clothes | $120 | $18 | 15% |
| Gifts | $100 | $80 | 80% |
