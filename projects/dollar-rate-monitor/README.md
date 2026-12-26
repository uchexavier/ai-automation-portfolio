# Dollar Rate Monitor

> A small workflow that checks the dollar-to-naira rate every Monday morning and emails the business owner when the rate newly goes above a set level.

**Status:** working demo, tested with a few runs. It is not a client project.

## What it does

Some businesses price things in dollars, so the exchange rate matters to them. This workflow checks it for them. Every Monday at 8 AM it fetches the current US dollar to Nigerian naira rate. It emails the owner only when the rate is above **1200** and was not above it at the last check. While the rate stays high, it stays quiet.

It remembers the last result in a Google Sheet: `TRUE` when the latest check was above the threshold and `FALSE` when it wasn't.

![Workflow overview](workflow-overview.png)

1. **Schedule Trigger** starts the workflow every Monday at 8 AM.
2. **Get current rate** calls a free exchange-rate API (`open.er-api.com`) and reads the naira rate.
3. **Get row(s) in sheet** reads the stored state from a small Google Sheet.
4. **An IF node** checks two things: is the rate greater than 1200 now, **and** was the stored value `FALSE` at the last check?
5. **If both are true,** a Gmail node emails the owner the latest rate, and the sheet's value is set to `TRUE`.
6. **Otherwise,** nothing is sent, and the sheet records whether the rate is currently above 1200.

![The state cell in Google Sheets](sheet-state.png)

![The email alert](email-alert.png)

## How I tested it

The rate was above 1200 on the day. I ran the workflow by hand twice.

| Run | Stored value before | Result |
|---|---|---|
| 1 | `FALSE` | Email received, value set to `TRUE` |
| 2 | `TRUE`, nothing else changed | No email, value stayed `TRUE` |

## What changed

The first version emailed every Monday while the rate stayed above 1200, because the IF node never read the stored value. I added a second condition that reads it, and changed the other branch so a rate that stays high keeps the value at `TRUE`.

## How the alert got built

Getting the notification working took three tries:

- **WhatsApp:** I started here, but the WhatsApp Business API needs business verification, which can take days.
- **Telegram:** I switched to it next, but a spam-related restriction on my account blocked creating the bot.
- **Gmail:** I used it to prove the logic works from start to finish. The core workflow doesn't change when the notification step is swapped, so I can move to WhatsApp or Telegram once access is sorted.

## What it can't do yet

- **It only checks once a week.** A rate that rises and falls between two Mondays would never be noticed.
- **I haven't tested a rate falling below 1200 and rising again** with the new logic.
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
