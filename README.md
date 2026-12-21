![Praxis Messenger Assistant](project-banner.png.png)

---
# Praxis Messenger Assistant

A Bengali study enquiry assistant for Praxis Uposhahar, Sylhet. Built by Farad Ismoth Arabi in Make.com.

A student types “Canada te IELTS koto lage?” and follows up with just “masters” and “business”. The assistant uses recent messages to understand what those short replies mean. This was demonstrated in a Messenger conversation. The examples below are illustrative and contain no customer records.
## Automation Workflow

![AI Messenger Automation Workflow](automation-workflow.webp.png)

The complete automation workflow built using Make.com,
integrating AI-powered responses, conversation memory,
knowledge retrieval and intelligent human handover.

### Core Integrations

| Technology | Purpose |
|---|---|
| Facebook Messenger | Customer interaction |
| Make.com | Workflow orchestration |
| Make AI Toolkit | AI-powered responses |
| Google Sheets | Centralized knowledge base |
| Data Store | Conversation memory |
| Meta Graph API | Message delivery |
| Gmail | Staff notifications |

---
## How it works

```mermaid
flowchart TD
  A[Messenger] --> B[Read sender memory]
  B -->|AI enabled| C[Google Sheets reference]
  C --> D[Make AI Toolkit]
  D --> E{Handover requested?}
  E -->|No| F[Send Bengali answer via Graph API]
  F --> G[Update conversation memory]
  E -->|Yes| H[Pause AI for this sender]
  H --> I[Acknowledge in Messenger]
  I --> J[Log request in Sheets]
  J --> K[Notify staff via Gmail]
```
## Live Demonstration

### Context-Aware AI Conversation

The assistant understands informal Banglish enquiries and
responds naturally in Bengali while maintaining conversation
context across multiple messages.

![AI Conversation Memory Demonstration](conversation-memory.png)

### Capabilities Demonstrated

| User Input | AI Capability |
|---|---|
| Canada te IELTS a koto lage | Natural language understanding |
| Masters | Conversational memory |
| Business | Context-aware follow-up |
| Bengali responses | Multilingual communication |

The assistant retains the student's previous enquiries,
allowing short follow-up messages without requiring
the user to repeat the country, study level or original question.

### Business Value

- Automates repetitive student enquiries
- Supports Bengali-speaking customers
- Reduces the need for repeated questions
- Enables personalized follow-up conversations
- Supports human counsellor escalation

---
## Example exchange

**Student** — Canada te IELTS koto lage?

**Assistant** — IELTS স্কোর বিশ্ববিদ্যালয় ও প্রোগ্রামভেদে আলাদা হয়। আপনি Bachelor’s নাকি Master’s করতে চান?

**Student** — masters

**Assistant** — Master’s-এর জন্য কোন বিষয়ে পড়তে চান?

**Student** — business

**Assistant** — Business-এ Master’s করার জন্য কোনো নির্দিষ্ট বিশ্ববিদ্যালয় ঠিক করেছেন?

## Repository contents

This public portfolio edition includes a reconstruction guide, an adapted prompt, sample reference data and a test checklist. Download [praxis.blueprint.json](praxis.blueprint.json) for the sanitized Make template. Import into a new scenario and reconnect your own resources before testing. The staff notification flow is configured but end-to-end delivery is unconfirmed.

- [Build guide](SETUP.md)
- [Adapted prompt](prompt.txt)
- [Sample reference](reference.csv)
- [Test checklist](TESTS.md)

## A routing bug I fixed

A normal study question triggered the counsellor response and subsequent messages went unanswered. Both router branches compared the AI answer to a stored Boolean. I separated the two decisions. The Boolean controls whether the assistant may reply. The exact text HUMAN_HANDOVER controls which route runs. I reset the affected conversation and confirmed that follow-up questions received relevant replies.

## Limits

The assistant uses curated information and cannot decide individual visa outcomes. Review dated information before use. A staff member must resume paused conversations manually. Access to public Messenger traffic depends on the connected Meta app and its permissions.
