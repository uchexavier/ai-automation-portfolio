# Uche Xavier
### AI Automation & Workflow Engineer

I build automation workflows that take repetitive work off a small team: sorting enquiries, sending reminders, keeping records tidy. I work mostly in n8n, with Google Sheets, AI models and messaging tools such as WhatsApp and email.

Everything here is a **working demo, built and tested with sample data**. None of it is a live client deployment, and I haven't measured business results. Each project's README says what it does, what I tested and what it can't do yet.

---

## Featured Projects

### 1. Real Estate Lead Automation

**Tools:** n8n, an AI model (Groq), Google Sheets, WhatsApp Business Cloud API

A visitor fills in a short form. The workflow saves the enquiry to a Google Sheet, and an AI model works out whether the person is a tenant, landlord, buyer or seller and picks out the property type, location, budget and timeline. The team then gets a WhatsApp alert with the details and a priority.

**Worth a look**
- Priority follows a simple rule based on the timeline, so in my tests the same message got the same priority every time.
- Two enquiries from the same phone number each get their own row, with no overwriting.
- Anything a person leaves out shows as "Not provided" instead of a guess.

[Read the project and watch the demo →](projects/real-estate-lead-automation/)

### 2. Tailoring Order Delivery Reminder

**Tools:** n8n, Google Sheets, Resend email API

Two workflows for a tailoring business. One takes new orders from a web form and saves them to a Google Sheet. The other runs every morning, finds orders close to their delivery date, and emails both the client and the tailor. Each order is reminded once, and again only if its delivery date changes.

I posted the first version publicly, got feedback about duplicate reminders, and rebuilt the logic to fix it. The README explains what changed.

[Read the project →](projects/tailoring-order-reminder/)

### 3. Order Classification and High-Value Alert

**Tools:** n8n, JavaScript, Google Sheets, Gmail

Orders arrive through a webhook, and a short script cleans amounts such as "75k" into numbers. Orders above ₦50,000 are saved to their own sheet and trigger an email to the owner. Smaller orders are saved without an alert.

[Read the project →](projects/automated-order-reminder/)

---

## More Workflows

Smaller workflows I've finished, and one still in progress.

- **Dollar Rate Monitor:** checks the dollar-to-naira rate every Monday morning and emails the owner when it is above a set level, recording the result in a Google Sheet. Tested with a few manual runs. [Read the project →](projects/dollar-rate-monitor/)
- **Inbox-to-Sheet Duplicate Checker:** checks an inbox every Monday for a CSV of customers, compares it with a Google Sheet by phone number, and adds only the new people. A practice project, tested with fake data. [Read the project →](projects/inbox-csv-duplicate-checker/)
- **Car Rental Messenger Automation (in progress):** an AI assistant that replies to customer Facebook messages about prices, available cars and common questions. The logic is built and tested, and it isn't live yet because it is waiting on Facebook's developer verification.

---

## Technical Skills & Tools

| Category | Tools and Technologies |
|---|---|
| Workflow Automation | n8n, Make.com |
| Data Management | Google Sheets |
| AI Integration | AI models, structured output parsing |
| Communication | Gmail, WhatsApp Business Cloud API |
| Workflow Development | Webhooks, JavaScript, JSON |
| Documentation & Version Control | Git, GitHub, Markdown |

## About Me

I'm building my skills in AI automation by designing, testing and documenting practical workflows. I care about automation that solves a real problem, behaves the same way every time, and is easy for a business to understand and manage.

## Certifications & Learning

These are all completed, and they can be verified on my [LinkedIn profile](https://www.linkedin.com/in/uchenna-francis-xavier-boniface/).

**OpenAI Academy**
- Applied AI Foundations (Dec 2026, valid to Jun 2027)
- AI Foundations (Dec 2026, valid to Jun 2027)

**n8n Academy**
- n8n101 - Essentials: Your First Workflows (Dec 2026)
- n8n Quickstart (Nov 2026)

**Claude Academy (Anthropic)**
- Claude 101 (Nov 2026)
- AI Fluency: Framework and Foundations (Nov 2026)
- AI Capabilities and Limitations (Nov 2026)
- Building Effective Human-Agent Teams, beta (Nov 2026)

**Make Academy**
- Make Foundation (Aug 2026)
- Make Basics (Sep 2026)

**Currently learning:** more courses on Claude Academy, OpenAI Academy and n8n Academy, plus advanced n8n workflows, API integrations and authentication, JavaScript for automation, and error handling and monitoring. I'm taking it one course at a time.

---

## Contact

- **Email:** [uchennabuilds@gmail.com](mailto:uchennabuilds@gmail.com)
- **LinkedIn:** [Uchenna Francis-Xavier Boniface](https://www.linkedin.com/in/uchenna-francis-xavier-boniface/)
- **GitHub:** [github.com/uchexavier](https://github.com/uchexavier)
