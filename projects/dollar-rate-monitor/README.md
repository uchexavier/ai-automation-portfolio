# Dollar Rate Monitor

> A small workflow that checks the dollar-to-naira rate every Monday morning and emails the business owner when the rate is above a set level.

**Status:** working demo, tested with a few runs. It is not a client project.

## What it does

Some businesses price things in dollars, so the exchange rate matters to them. This workflow checks it for them. Every Monday at 8 AM it fetches the current US dollar to Nigerian naira rate. If the rate is above **1200**, it emails the owner the latest figure. If it isn't, it stays quiet.

It also keeps a simple record in a Google Sheet: a cell that says `TRUE` when the latest check was above the threshold and `FALSE` when it wasn't.

![Workflow overview](workflow-overview.png)

1. **Schedule Trigger** starts the workflow every Monday at 8 AM.
2. **Get current rate** calls a free exchange-rate API (`open.er-api.com`) and reads the naira rate.
3. **Get row(s) in sheet** reads the stored state from a small Google Sheet.
4. **An IF node** asks one question: is the rate greater than 1200?
5. **If yes,** a Gmail node emails the owner the latest rate, and the sheet's state is set to `TRUE`.
6. **If no,** nothing is sent, and the sheet's state is set to `FALSE`.

![The state cell in Google Sheets](sheet-state.png)

![The email alert](email-alert.png)

## How I tested it

The rate was about NGN 1387 on the day, so I moved the threshold to test both sides. Everything ran by hand.

| Run | Threshold | Result |
|---|---|---|
| 1 | 1500 (above the current rate) | No email, state set to `FALSE` |
| 2 | 1200 | Email received, state set to `TRUE` |
| 3 | 1200, nothing changed | Email received again, state stayed `TRUE` |

Run 3 is deliberate behaviour. The business wants a reminder whenever the rate is above 1200, so a rate that stays high keeps triggering an email each Monday.

## How the alert got built

Getting the notification working took three tries:

- **WhatsApp:** I started here, but the WhatsApp Business API needs business verification, which can take days.
- **Telegram:** I switched to it next, but a spam-related restriction on my account blocked creating the bot.
- **Gmail:** I used it to prove the logic works from start to finish. The core workflow doesn't change when the notification step is swapped, so I can move to WhatsApp or Telegram once access is sorted.

## What it can't do yet

- **It only checks once a week.** A rate that rises and falls between two Mondays would never be noticed.
- **It reminds every time the rate is above 1200.** The stored `TRUE` or `FALSE` is a record of the last check. It does not stop repeat emails. A version that alerts only when the rate first crosses the line would need one more check against that stored value.
- **The threshold is typed into the workflow.** Changing it means editing the IF node, and it could live in the sheet instead.
- **The email goes to my own address in the demo.** A real owner would need their own address, or WhatsApp or Telegram once I have access.
- **There is no error handling.** If the API is down on a Monday, nothing alerts me.
- **I haven't checked how often the free API refreshes its rate,** so I treat the figure as a reference rate, not a live trading price.
- **It was tested with a few manual runs,** not over several weeks of real Mondays.

## Built with

- n8n
- Schedule Trigger
- HTTP Request to a free exchange-rate API
- Google Sheets
- IF node
- Gmail

---

**Built by Uche Xavier**
AI Automation & Workflow Engineering
