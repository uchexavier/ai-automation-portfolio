# Real Estate Lead Automation

> A working demo that reads property enquiries, sorts them into a Google Sheet, and alerts the team on WhatsApp.

**Status:** working demo, tested with sample messages. It is not a client project, and I haven't measured any business results.

## See it in action

<!-- In the GitHub editor, drag property-enquiry-demo.mp4 onto this line. GitHub uploads it and shows a player. -->

[Watch the one-minute demo](property-enquiry-demo.mp4)

A visitor fills in a short form. A few seconds later the enquiry is sorted into a row, and the team gets a message.

**1. The form.** The person writes a normal message and leaves the other boxes empty.

![Lead capture form](lead-form.png)

**2. The Google Sheet.** The workflow adds a row, and the AI fills in what the person wants, the property type, the location, the budget and the timeline.

![Google Sheet row](google-sheets-leads.png)

**3. The WhatsApp alert.** The team gets the details and a priority.

![WhatsApp notification](whatsapp-notification.png)

## The problem

Property enquiries often arrive as free-text messages. Someone has to read each one, work out whether the person is a tenant, landlord, buyer or seller, see what they are after, and decide which to answer first. When enquiries pile up, that first read takes time.

This workflow does that first read automatically. **A person still writes every reply.** The workflow only sorts and flags.

## How it works

![Workflow overview](workflow-overview.png)

1. **Someone submits the form.** It asks for a name, a phone number and a message. Property type, location, budget and timeline are optional.
2. **The enquiry is saved to a Google Sheet** straight away, so nothing is lost if a later step fails.
3. **An AI model reads the message.** It works out the intent (tenant, landlord, buyer or seller) and picks out the property type, location, budget and timeline.
4. **The same row is updated** with those details, mixed with anything the person typed into the form.
5. **The team gets a WhatsApp message** with the lead's details and a priority.

## One example, start to finish

This is a sample message I wrote for testing, not a real customer.

> "Hello, I need a 2-bedroom flat in Warrington. My budget is £900 per month and I'd like to move in towards the end of January."

| What the AI found | Result |
|---|---|
| Intent | Tenant |
| Property type | Flat |
| Location | Warrington |
| Budget | £900 per month |
| Timeline | 1-3 Months |
| Priority | Medium |

If the person leaves something out, the workflow says "Not provided". It does not guess.

## Design choices, and why

- **Priority follows the timeline.** The AI reads the timeline, and a fixed rule turns it into a priority: Immediate is High, 1-3 Months is Medium, 3-6 Months or Just Browsing is Low, and anything unclear is left unset. A message asking for a callback or quick feedback is always High. This is a default. What counts as urgent is the client's decision, so I would agree it with them first.
- **The AI is set to temperature 0.** That makes it answer the same way every time for the same message. At the default setting, the same message sometimes got a different priority.
- **The form can fill gaps the message leaves.** If someone types a location into the form but leaves it out of the message, the form value is used. For the budget, the AI's reading of the message is used first, and the form value fills in if the AI found nothing.
- **Each enquiry has its own ID.** Every row stores the form's submission timestamp, and the update step finds the row by that ID.
- **The AI is told not to guess.** If the message doesn't say whether someone is renting or buying, the intent stays "Unknown".

## What I tested

Everything used sample messages with made-up names and numbers. Where I ran a message more than once, the runs gave the same result.

| Test | Result |
|---|---|
| Rental enquiry with a monthly budget and a January move-in | Tenant, Flat, Warrington, £900 per month, 1-3 Months, Medium |
| Urgent enquiry, "please call me today", no budget | High, Immediate, budget shown as Not provided |
| Budget with no period ("900 pounds") | Kept as written, with no "per month" added |
| Vague message ("looking for something nice") | Every field Unknown, shown as Not provided |
| Buyer message with no budget | Buyer, House, budget Not provided |
| Landlord message ("rent it out") | Landlord |
| Seller message ("sell my house") | Seller |
| Form location filled in, message names no place | The form value was used |
| Form location empty, message names the place | The AI value was used |
| Same phone number submitted twice, different messages | Two separate, complete rows |

## Problems I found along the way

Testing turned up real problems, and fixing them changed the design:

- **The priority changed between runs** on the same message. Temperature 0, plus deriving priority from the timeline, fixed it.
- **The AI guessed Buyer or Tenant** when the message didn't say. The prompt now returns Unknown unless the message gives a clear sign.
- **"Per month" disappeared from a budget** in one run. The prompt now keeps the currency and period exactly as written.
- **Phone numbers lost their leading zero.** The form field and the sheet column are now text.
- **A second enquiry overwrote the first** when two came from the same phone number. Matching rows by a unique ID instead of the phone number fixed it.

## What it can't do yet

- It is a demo. It was tested on a small set of sample messages, not real customer data or a large volume.
- The WhatsApp messages were sent through the WhatsApp Business Cloud test environment. A real client would need their own WhatsApp Business setup.
- The AI can misread unusual wording. It is a first pass, and a person should check anything that matters.
- If the form and the message disagree, the form value wins for property type and location. A typo in the form beats a correct message.
- On my laptop a run took anywhere from about 20 seconds to a little over a minute. That is not a performance claim.
- There is no error handling or automatic retry yet.

## Built with

- **n8n** for the workflow
- **An AI chat model (Groq) with a structured output parser,** so the answer always comes back in the same format
- **Google Sheets** for storing the leads
- **WhatsApp Business Cloud API** for the team alerts
- **n8n Form Trigger** for the enquiry form

## A note on data

This repository describes how the workflow is built. API keys, access tokens, real phone numbers and real lead data are never included. Every name, number and message shown here is sample data.

---

**Built by Uche Xavier**
AI Automation & Workflow Engineering
