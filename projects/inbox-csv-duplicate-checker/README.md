# Inbox-to-Sheet Duplicate Checker

> A practice workflow that watches an inbox for a CSV of customers and adds only the new ones to a Google Sheet, skipping people who are already there.

**Status:** practice project, tested with fake data. It is not a client project.

## What it does

A customer list arrives as a CSV attachment in an email. Someone has to open it, compare it with the customer sheet, and add only the new names, without typing anyone in twice. This workflow does that comparison automatically.

![Workflow overview](workflow-overview.png)

1. **A Gmail trigger** checks the inbox once a week, every Monday at 12 PM, for a new email with a CSV attached.
2. **Extract from File** reads the CSV and turns each row into a record.
3. **Get row(s) in sheet** reads everyone who is already in the Google Sheet.
4. **Compare Datasets** matches the two lists on **phone number** and sorts every person into one of four groups: in the sheet only, in both and identical, in both but different, or in the CSV only.
5. **Add the new unexisting names** appends only the people in the "in the CSV only" group to the sheet.

## How I tested it

All names and numbers below are made up.

The sheet already held three test people: Alice Reed, Ben Carter and Cara Doyle (plus some older sample rows).

![The sheet before the run](sheet-before.png)

I emailed a CSV with five people:

![The test CSV](csv-test-file.png)

| Person in the CSV | Already in the sheet? | What happened |
|---|---|---|
| Alice Reed | Yes, same number | Skipped, not added again |
| Cara Doyle | Yes, same number | Skipped, not added again |
| Dan Moore | No | Added |
| Ella Frost | No | Added |
| Ben Carter | Yes, but the number is written differently | **Added again as a duplicate** |

The four groups held these counts: **29** in the sheet only, **0** in both and identical, **2** in both but different, and **3** in the CSV only.

- Alice Reed and Cara Doyle landed in "in both but different". That is most likely because the rows read from the sheet carry a row number that the CSV rows don't have. It makes no difference here, because only the "in the CSV only" group continues to the append step.
- Dan Moore, Ella Frost and Ben Carter landed in "in the CSV only", so those three were added.
- Ben Carter also appears in "in the sheet only", with his old number. That is the limitation below.

![The sheet after the run](sheet-after.png)

## What I got wrong and fixed

My first test run added **all five** CSV rows, including the two people who were already in the sheet.

The append step was working correctly. The problem was earlier: in Compare Datasets, I had told it to match on a field called `Phone Number` on both sides. The sheet's column is called `Phone Number`, but the CSV's column is called `Phone`. The CSV rows therefore had nothing to match on, so every row looked new.

I found it by looking at the output of each node in turn instead of guessing. Changing the CSV side to `Phone` fixed it. After that, only the genuinely new people reached the append step.

One smaller thing I learned: reading the sheet ran once per CSV row, which repeated the same list five times. Turning on "Execute Once" for that node stopped it.

## What it can't do yet

- **It matches phone numbers exactly as written.** The sheet held `07700900102` with a hidden tab character at the start, and the CSV had `07700 900102` with a space in the middle. To the workflow those are different numbers, so Ben Carter was added a second time. Spaces, dashes, a `+44` prefix or hidden characters will all defeat it.
- **It matches on phone number only.** Two customers who share a number would be treated as the same person, and one customer with two numbers would count as two.
- **It only checks the inbox once a week.** A CSV that arrives on a Tuesday waits until the next Monday check before it is processed.
- **It only adds new people.** It does not update a person whose details changed.
- **It was tested with a handful of fake rows,** not a real customer list or a large file.

## Next improvement

Tidy each phone number before comparing: remove spaces, dashes and hidden characters, and use one format for the country code. Then `07700 900102` and `07700900102` would count as the same person.

## Built with

- n8n
- Gmail trigger
- Extract from File (CSV)
- Google Sheets (read and append)
- Compare Datasets

---

**Built by Uche Xavier**
AI Automation & Workflow Engineering
