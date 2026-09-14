# Operating-cost review — 14 September 2026

This records the basis for the public website estimates. These are illustrative operating budgets, not supplier quotations, measured production bills, or Studio Dali implementation prices. The repository contains a static offer, not an implemented backend or a specified production stack.

## Decisions

| Option | Previous display | Revised display | Basis |
| --- | --- | --- | --- |
| E-mail rules/filter | €0 | €0 additional licence | Uses an existing mail account and its rules; the mail subscription itself is not free. |
| AI e-mail triage | €0–€45/month | €10–€30/month | One mailbox, around 2,000 short messages/month, economical paid API and basic automation. Avoids presenting free API usage as the normal production assumption. |
| Advanced e-mail triage | €90–€175/month | €30–€80/month | Several mailboxes, around 8,000 short messages/month. Original minimum was not supported by an itemised stack or workload. Larger workloads may exceed either range. |
| NotebookLM/case vault | €0/month | €0/month, free-plan limits | Free standard access exists. A suitable business account, higher limits and enterprise features may require paid licences. |
| Local archive | €80–€100 once | €0/month for free local software | The original document explicitly calls €80–€100 a setup cost. It is not evidence of a third-party licence charge and contradicts the later instruction to quote all implementation separately. Hardware, electricity, backups and setup remain separate. Model licensing must suit the intended use. |
| Cloud archive | €100–€120/month | €30–€70/month | Initial configuration for about 10 GB of digital documents and 1,000 short retrieval queries/month. Existing capabilities for larger archives remain; those workloads require their own estimate. Initial scanning, OCR and indexing are excluded from this steady-state budget. |
| Dashboard | Scope-based; image said €25–€100/month | Scope-based throughout | It can reuse hosting/database already paid for by another module; no justified universal extra subscription. |
| Private assistant | €25–€50/month | Retained, scope clarified | Plausible for one user, daily briefings and moderate interaction. Intensive research, paid data and messaging-channel charges are assessed separately. |

## Official reference rates

Checked on 14 September 2026. Rates below are in their published currencies, before any applicable taxes. No trials or temporary promotions are used.

- [Google Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing): Gemini 3.1 Flash-Lite standard paid text input $0.25/million tokens, output $1.50/million, including thinking output. The paid and free tiers have different data-use terms. This is a costing example, not an automatic choice for client data.
- [n8n pricing](https://n8n.io/pricing/): Starter €20/month with annual billing and 2,500 executions; Pro €50/month with annual billing and 10,000 executions. Multiple operations can occur within one execution. Polling, retries and follow-up workflows still need allowance. Monthly billing can be higher; the public site flags annual commitments.
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/): paid platform starts at $5/month, with included allowances and usage charges beyond them. This is an alternative custom automation runtime, not a claim that n8n itself runs on Workers.
- [Supabase pricing](https://supabase.com/pricing): Pro starts at $25/month, including one project with compute credit, 8 GB database and 100 GB file storage. File-storage allowance is separate from database/index size. Additional compute, storage and projects cost extra. No production budget relies on the pausing Free project tier.
- [Google standard notebook access and upgrades](https://support.google.com/notebooklm/answer/16213268?hl=en): free standard access, with per-notebook/source and usage limits; paid upgrades available. Existing product labels on the site are retained.
- [LM Studio pricing](https://lmstudio.ai/pricing) and [commercial-use announcement](https://lmstudio.ai/blog/free-for-work): local model execution is available free; optional cloud and enterprise services are separate. This establishes a possible free local software configuration, not that all hardware or every model licence is free.
- [Google Document AI pricing](https://cloud.google.com/products/document-ai/pricing): OCR is metered separately. Initial archive processing is therefore explicitly outside the recurring retrieval estimate. No blanket OCR price is asserted on the site.

## Illustrative calculations

For simple conservative budgeting only, the examples treat each published US dollar as one euro of budget allowance. This is not a quoted exchange rate or a conversion for invoicing; actual FX, VAT and billing terms must be checked when selecting services. The rounded ranges also allow modest overhead. They are not maximum bills.

### E-mail

Assume one AI pass per message, averaging 2,000 input and 400 output tokens (including reasoning), excluding large attachments and full-history reprocessing.

- 2,000 messages: 4 million input × $0.25 + 0.8 million output × $1.50 = **$2.20 API**. A $5 custom runtime gives roughly 7.20 budget units before overhead; n8n Starter instead gives roughly 22.20. A rounded €10–€30 initial budget is plausible under these assumptions.
- 8,000 messages: 16 million input × $0.25 + 3.2 million output × $1.50 = **$8.80 API**. n8n Pro plus this API usage is roughly 58.80 budget units before extra services. A custom runtime can cost less. The €30–€80 envelope includes a modest allowance for logs, storage and additional workflow activity. It is not a claim that all advanced deployments cost under €80.

### Cloud archive

Assume 1,000 queries averaging 16,000 retrieved input tokens and 600 output tokens: 16 million × $0.25 + 0.6 million × $1.50 = **$4.90 API**. A $25 database/storage plan plus these queries is about 29.90 budget units. Application hosting, optional automation and operating headroom can bring this toward €70. This assumes the index fits the selected database resources, not merely that the source files fit storage. Bulk ingestion, OCR, large indexes, stronger models and enterprise availability are separately assessed.

### Assistant

An example of 30 daily briefings (10,000 input/2,000 output tokens each) and 600 short interactions (4,000 input/800 output each) gives 2.7 million input and 0.54 million output tokens: **$1.485 API** on the example model. n8n Starter plus API usage is about 21.49 budget units before extra calls/storage. €25–€50 remains a reasonable limited-use planning envelope, not a complete concierge-service package. Independent document/e-mail modules and paid messaging/research are not silently included or double-counted.

## Assets and boundaries

Three infographics had obsolete numeric prices. Versioned images remove those figures and refer to usage/scope; HTML is the maintained source of detailed price estimates. Original PNGs and all five source PDFs remain untouched and are not linked as current pricing. The unchanged assistant illustration's €25–€50 agrees with its retained estimate; the conclusion illustration has no conflicting paid numeric amount. Homepage illustrations and the two assistant conversation images contain no prices to correct.

Image-editing method: built-in image generation, with prompts to preserve the original composition and content except the specified price bands/cells. Email bands become “Trošak prema korištenju”; the cloud archive cell becomes “PREMA KORIŠTENJU”; the dashboard monthly cell becomes “Prema opsegu”. New project assets: `email-triage-troskovi.png`, `dokumentna-baza-troskovi.png`, `dashboard-troskovi.png`.

No implementation fee, maintenance fee or service contract is invented. The public copy explains shared infrastructure, scope limits, VAT, currency and annual-billing qualifications. No production deployment, purchases, commits or pushes are part of this review.
