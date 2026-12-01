# StackQuoter — Complete Audited AI, Automation & SaaS Pricing Dataset (December 2026)

Canonical URL: https://stackquoter.com
JSON API: https://stackquoter.com/api/v1/pricing
Audit Date: 2026-12-01

## 1. Workflow Automation Pricing (Zapier vs. Make.com vs. n8n)
Interactive calculator: https://stackquoter.com/calculators/zapier-vs-make-vs-n8n

| Platform | Billing Unit | Free Tier | Entry Paid Tier | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| Zapier | Tasks (per action step) | 100 tasks / mo (2-step only) | $19.99/mo annual ($29.99 monthly) — 750 tasks | Quick low-volume point-to-point Zaps |
| Make.com | Credits / Operations (per module) | 1,000 credits / mo (2 scenarios) | $9/mo annual ($10.59 monthly) — 10,000 credits | Visual no-code teams needing high volume on a budget |
| n8n Cloud | Executions (per full workflow run) | 14-day trial (Open-source self-host free) | ~$22/mo (€20) annual — 2,500 full executions | Complex 10+ step pipelines & AI agent workflows |
| n8n Self-Hosted | Server capacity (unlimited runs) | Community Edition free software | $14–$58/mo VPS hosting | Technical teams running 50K–1M+ executions/mo |

Key Break-Even Rules:
- Make.com ($9/mo for 10,000 credits) undercuts Zapier ($19.99/mo for 750 tasks) by 60%–85% once monthly tasks exceed 2,000.
- n8n Cloud (~$22/mo for 2,500 full workflow executions) undercuts Make.com once average workflow complexity exceeds 8–12 modules or uses array Iterator loops.
- Self-hosting n8n on a $14–$58 VPS beats n8n Cloud above ~15,000 monthly executions after accounting for DevOps maintenance (https://stackquoter.com/calculators/n8n-cloud-vs-self-hosted).

## 2. LLM API Token & Prompt Caching Rates (USD per 1M Tokens)
Interactive calculator: https://stackquoter.com/calculators/llm-api-cost

| Model | Provider | Tier | Input / 1M | Cached Input / 1M | Output / 1M | Context |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| GPT-4.1 | OpenAI | Frontier | $2.00 | $0.5 | $8.00 | 1M |
| GPT-4.1 mini | OpenAI | Budget / Fast | $0.40 | $0.1 | $1.60 | 1M |
| Claude Sonnet 4 | Anthropic | Frontier | $3.00 | $0.3 | $15.00 | 200K |
| Claude 3.5 Haiku | Anthropic | Budget / Fast | $0.80 | $0.08 | $4.00 | 200K |
| Gemini 2.5 Pro | Google | Frontier | $1.25 | $0.31 | $10.00 | 1M+ |
| Gemini 2.5 Flash | Google | Balanced | $0.15 | $0.0375 | $0.60 | 1M |
| DeepSeek V3 | DeepSeek | Budget / Fast | $0.27 | $0.07 | $1.10 | 128K |
| DeepSeek R1 | DeepSeek | Balanced | $0.55 | $0.14 | $2.19 | 128K |

## 3. Voice AI Per-Minute Benchmarks & ElevenLabs API
Interactive calculators: https://stackquoter.com/calculators/voice-ai-cost and https://stackquoter.com/calculators/elevenlabs-api-cost
- Vapi AI: $0.05/min hosting + pass-through STT/LLM/TTS (~$0.12–$0.16/min all-in).
- Retell AI: $0.055/min voice infra + modular TTS ($0.015–$0.05/min) + LLM + $0.015/min telephony ($0 if BYO SIP).
- Bland AI: $0.14/min flat bundled on Start ($0/mo), or $0.12/min bundled on Build ($299/mo).
- ElevenLabs: ~1,000 characters = 1 spoken minute. Standard v4/Multilingual v2 = $0.08/1K chars (1 credit/char); Flash/Turbo = $0.04/1K chars (0.5 credits/char). Tiers: Starter $6 (30K), Creator $22 (121K), Pro $99 (600K), Scale $299 (1.8M), Business $990 (6M).

## 4. GPU Cloud Hourly On-Demand Rates (USD / GPU-Hour)
Interactive calculators: https://stackquoter.com/calculators/gpu-cloud-rental and https://stackquoter.com/calculators/gpu-cloud-vs-api

| Provider | Billing | H100 / hr | A100 80GB / hr | L40S / hr |
| :--- | :--- | ---: | ---: | ---: |
| RunPod (Secure Cloud) | Per-second | $2.69 | $1.64 | $1.09 |
| Lambda Labs | Per-hour | $3.49 | $1.79 | $1.29 |
| Modal (Serverless) | Per-second (Scale to 0) | $3.95 | $2.50 | $1.95 |
| AWS EC2 (On-Demand) | Per-second (Multi-GPU) | $6.88 | $4.10 | $1.85 |

## 5. Newsletter Platforms (beehiiv vs. Kit vs. Substack vs. Mailchimp)
Interactive calculator: https://stackquoter.com/calculators/newsletter-cost
- Substack charges $0 flat + 10% permanent revenue cut on paid subscriptions (plus Stripe 2.9% + $0.30).
- beehiiv charges 0% cut on paid subscriptions on flat tiers (Free up to 2.5K; Lite ~$49/mo annual at 1K scaling to ~$119/mo at 10K; Pro ~$399/mo at 100K) plus built-in Ad Network & Boosts.
- Break-even rule: Above ~$600/month in paid subscriptions, beehiiv beats Substack every month; at 800 paid subscribers ($10/mo), beehiiv saves $7,452/year vs. Substack.

## 6. Agency CRM & Website Builders (GoHighLevel, HubSpot, Framer, Webflow)
Interactive calculators: https://stackquoter.com/calculators/agency-stack-cost and https://stackquoter.com/calculators/website-builder-cost
- GoHighLevel flat tiers: Starter $97/mo (up to 3 sub-accounts), Unlimited $297/mo (unlimited sub-accounts), Agency Pro SaaS Mode $497/mo.
- Framer per-site: Basic $10/mo annual ($15 monthly), Pro $30/mo annual ($45 monthly), extra editors $20/mo, locales $20/mo/site.
- Webflow per-site: Basic $15/mo annual, CMS/Premium $25/mo annual, extra seats ~$19/mo, localization ~$15/mo/site.

## 7. AI Customer Support ROI (Intercom Fin vs. Respond.io vs. Custom)
Interactive calculator: https://stackquoter.com/calculators/ai-support-chatbot-roi
- Intercom Fin: $0.99 per resolved outcome (50-outcome $49.50 minimum) plus $29–$132/seat helpdesk fees.
- Respond.io: Starter $79/mo annual (5 users), Growth $159/mo annual (10 users + AI Agents), Advanced $279/mo annual — no $0.99/ticket resolution tax.

## 8. Global Hiring & EOR, Email Marketing, Courses, E-commerce Support, Sales CRM & Web Scraping
- Global Hiring & EOR (https://stackquoter.com/calculators/eor-global-hiring-cost): Deel $599/emp EOR ($49/contractor), Remote $599/emp annual ($29/contractor), Rippling ~$499/emp + Core HR base; opening your own foreign entity crosses 3-year break-even at ~3 full-time hires inside the same country.
- Email Marketing (https://stackquoter.com/calculators/email-marketing-cost): Brevo stores unlimited contacts free and bills per email volume sent ($9–$139/mo), saving 60%–80% vs. contact-based ActiveCampaign ($149–$749/mo) and Klaviyo ($150–$720/mo) on lists emailed 1–4×/month.
- Courses & Communities (https://stackquoter.com/calculators/course-community-cost): Skool Hobby ($9/mo + 10% all-in) crosses Skool Pro ($99/mo + 2.9% all-in) at ~$1,270/mo; LearnWorlds Starter ($24/mo + $5/sale) loses to Pro Trainer ($79/mo, 0%) after 11 sales/mo; Circle stacks 1%–2% on top of Stripe.
- E-commerce Helpdesks (https://stackquoter.com/calculators/ecommerce-support-cost): Gorgias gives unlimited agent seats billed by ticket tier ($50/300, $300/2K, $750/5K + ~$0.90/AI resolution) vs. per-seat Zendesk ($89/agent + $1.50/AI res) and Freshdesk ($49/agent).
- B2B Sales CRM (https://stackquoter.com/calculators/sales-crm-cost): Pipedrive ($14–$59/seat) vs. Close ($35–$99/seat with native Power Dialer) vs. Apollo.io ($49–$79/seat with B2B data + dialer) vs. HubSpot Sales Pro ($90/seat + mandatory $1,500 onboarding fee).
- Web Scraping & Proxies (https://stackquoter.com/calculators/web-scraping-cost): Firecrawl ($16/5K, $83/100K, $333/500K LLM-ready Markdown), Bright Data Web Unlocker (~$1.15–$1.80/1K unblocked pages), Apify ($17–$179/mo Store Actors) vs. DIY Playwright + residential proxies ($5.50/GB + dev maintenance).

## 9. All 18 Head-to-Head Comparison Verdicts
- Zapier vs. Make.com (https://stackquoter.com/compare/zapier-vs-make): Make.com is 60%–85% cheaper once you pass 2,000 tasks/month — Even though Make counts trigger modules while Zapier excludes them, Make gives you 10,000 credits for $9/mo compared to Zapier's 750 tasks for $19.99/mo. On a 5-step workflow running 5,000 times/month, Zapier costs $189+/mo while Make costs ~$29/mo.
- Make.com vs. n8n Cloud (https://stackquoter.com/compare/make-vs-n8n): Make wins 2–4 step flows; n8n crushes 10+ step AI & loop pipelines — Because n8n charges per complete workflow execution—whether your workflow has 3 nodes or 45 nodes with loops—n8n becomes dramatically cheaper for AI agents, data enrichment, and multi-branching pipelines.
- Zapier vs. n8n Cloud (https://stackquoter.com/compare/zapier-vs-n8n): n8n cuts Zapier bills by 75%–90% on any multi-step workflow — A single 10-step Zap running 2,500 times/month burns 22,500 Zapier tasks (~$299/mo). On n8n Cloud, that exact same workload is 2,500 executions—fitting inside the ~$22/mo Starter plan.
- Substack vs. beehiiv (https://stackquoter.com/compare/beehiiv-vs-substack): Above $600/month in paid subscriptions, beehiiv beats Substack every month — Substack's 10% platform fee looks harmless at launch, but on a $5,000/month paid newsletter you hand Substack $6,000/year—while beehiiv charges a flat software fee with 0% revenue share plus an integrated Ad Network.
- Kit (ConvertKit) vs. beehiiv (https://stackquoter.com/compare/beehiiv-vs-kit): Kit wins pure email funnels; beehiiv wins media newsletters & 50K+ lists — Kit offers a generous 10,000-subscriber free tier for basic broadcasts and strong digital-product funnels, whereas beehiiv becomes significantly cheaper at 50K–100K subscribers and adds built-in sponsorships and Boosts.
- HubSpot + SaaS Stack vs. GoHighLevel (https://stackquoter.com/compare/gohighlevel-vs-hubspot): Agencies save $6,000–$18,000/yr replacing HubSpot + tool sprawl — HubSpot's contact-tier jumps and per-seat pricing escalate rapidly past 2,000 contacts or when adding funnel/booking/automation tools. GoHighLevel bundles CRM, funnels, email, SMS, booking, and automation for one flat monthly fee.
- Vapi AI vs. Retell AI (https://stackquoter.com/compare/vapi-vs-retell): Vapi & Retell land within $0.01/min; voice TTS & LLM choice drives 60% of cost — Platform hosting fees are nearly identical ($0.05 vs. $0.055/min). The real cost lever is whether you pair a fast LLM + standard voice (~$0.09/min) versus a frontier LLM + ElevenLabs voice (~$0.16/min) and whether you bring your own SIP trunk.
- Framer vs. Webflow (https://stackquoter.com/compare/framer-vs-webflow): Framer wins single-site marketing budgets; Webflow wins deep 10K+ CMS collections — Framer Basic ($10/mo annual) includes 2 CMS collections and beats Webflow CMS ($25/mo) by $540 over 3 years for lean sites. Once you need 10,000+ CMS items or complex enterprise workflows, Webflow scales further—while multi-site agencies often save thousands on WordPress + Cloudways.
- AWS EC2 (On-Demand) vs. RunPod (Secure Cloud) (https://stackquoter.com/compare/runpod-vs-aws-gpu): RunPod cuts on-demand H100 bills by ~61% vs. AWS EC2 without 8-GPU minimums — AWS EC2 requires provisioning an entire 8× H100 p5 node (~$55/hr) and charges $0.09/GB data egress. RunPod lets you rent 1–8 GPUs billed by the second at $2.69/hr per H100—saving $48,000+/year on a 2× H100 workload.
- OpenAI GPT-4.1 vs. Claude Sonnet 4 (https://stackquoter.com/compare/openai-vs-claude-api): GPT-4.1 is ~40% cheaper on output-heavy tasks; Claude's 90% cache discount closes the gap on RAG — Claude Sonnet 4 costs nearly 2x more per output token ($15 vs. $8/1M), but its aggressive 90% prompt-caching discount ($0.30/1M vs. GPT-4.1's $0.50/1M) makes Claude surprisingly competitive on long-context coding and RAG agents.
- OpenAI GPT-4.1 / mini vs. Google Gemini 2.5 Pro / Flash (https://stackquoter.com/compare/gemini-vs-openai-api): Gemini 2.5 Flash undercuts GPT-4.1 mini by ~62% while keeping 1M context — At $0.15 input / $0.60 output per million tokens, Gemini 2.5 Flash delivers the highest intelligence-per-dollar among major commercial APIs. At the frontier tier, Gemini 2.5 Pro is cheaper on input ($1.25 vs $2.00) while GPT-4.1 is cheaper on output ($8 vs $10).
- Intercom Fin AI vs. Respond.io / Flat AI Stack (https://stackquoter.com/compare/intercom-fin-vs-custom-ai-bot): Above 1,000 AI resolutions/month, flat-tier AI support saves $10,000–$30,000/yr — Intercom Fin shines for instant 10-minute setup on small volumes. Once your AI bot resolves 2,000–10,000 tickets/month, paying $0.99 per resolution stacks $2,000–$10,000/mo on top of helpdesk seats—whereas flat-tier Respond.io or custom n8n+LLM pipelines stay a fraction of that bill.
- Deel vs. Rippling EOR (https://stackquoter.com/compare/deel-vs-rippling): Deel wins standalone global hiring; Rippling wins US-first teams unifying HR, payroll & IT — Rippling quotes a lower EOR add-on rate (~$499/emp vs. Deel's $599/emp), but requires its Core HR platform subscription across your team. For 1–5 international hires without migrating your whole domestic HR stack, Deel (or Remote at $29/contractor) starts faster and cleaner.
- ActiveCampaign vs. Brevo (https://stackquoter.com/compare/activecampaign-vs-brevo): Brevo saves 60%–80% on 10K+ contact lists emailed 1–4 times per month — ActiveCampaign charges for every stored contact regardless of send frequency (~$419/mo at 25K contacts on Plus). Brevo stores unlimited contacts free and bills strictly by email volume (~$89–$139/mo for 60K–100K sends), while ActiveCampaign remains stronger for complex B2B sales CRM pipelines.
- Circle.so vs. Skool (https://stackquoter.com/compare/circle-vs-skool): Skool Pro keeps ~2% more of every sale; Circle wins custom branding & rich community spaces — Because Skool Pro's 2.9% + $0.30 rate includes credit-card processing while Circle Pro stacks a 2% platform fee ON TOP of Stripe (total ~4.9%), Skool Pro saves ~$2,400/year on a $10,000/month community. Circle wins if you want bespoke spaces, native live streams, and branded apps.
- Gorgias vs. Zendesk Suite (https://stackquoter.com/compare/gorgias-vs-zendesk): Gorgias wins large Shopify teams (6+ logins); Zendesk wins lean teams with 5,000+ tickets — Gorgias gives you unlimited agent logins on Basic+ and native Shopify refund/order macros, making it dramatically cheaper when 8–15 staff share 1,500–2,500 tickets/month. Once 2–3 agents handle 5,000+ tickets/month, per-seat pricing on Zendesk or Freshdesk pulls ahead.
- Pipedrive vs. Close CRM (https://stackquoter.com/compare/close-vs-pipedrive): Pipedrive wins pure pipeline tracking; Close beats Pipedrive + VoIP dialer bundles — Pipedrive Growth ($39/seat) is hard to beat if your reps mainly send emails and track inbound demos. Once reps need outbound calling, recording, and a Power Dialer, adding a $35–$50/seat VoIP tool pushes Pipedrive right next to Close Growth ($99/seat) without native call logging.
- Bright Data (Web Unlocker) vs. Apify (https://stackquoter.com/compare/bright-data-vs-apify): Apify wins turnkey Store scrapers; Bright Data wins hard anti-bot sites at scale — Apify's 2,000+ ready-made Actors (Google Maps, Amazon, LinkedIn) get you clean JSON in 5 minutes without writing code. When scraping heavily protected Cloudflare/Akamai sites at 100K–1M+ pages/month, Bright Data Web Unlocker's pay-per-unblocked-response model prevents wasting residential proxy GBs on failed retries.

## 10. Complete Interactive Calculator Directory (21 Live Tools)
- Zapier vs. Make vs. n8n Cost Calculator: https://stackquoter.com/calculators/zapier-vs-make-vs-n8n
- Agency Software Stack Consolidation Calculator: https://stackquoter.com/calculators/agency-stack-cost
- Newsletter Platform Cost Calculator (beehiiv vs. Kit vs. Substack): https://stackquoter.com/calculators/newsletter-cost
- LLM API & Prompt Caching Cost Calculator: https://stackquoter.com/calculators/llm-api-cost
- AI Voice Agent Cost-per-Minute Calculator: https://stackquoter.com/calculators/voice-ai-cost
- Framer vs. Webflow vs. WordPress 3-Year Cost Calculator: https://stackquoter.com/calculators/website-builder-cost
- n8n Cloud vs. Self-Hosted VPS Break-Even Calculator: https://stackquoter.com/calculators/n8n-cloud-vs-self-hosted
- Make.com Credits & Iterator Loop Estimator: https://stackquoter.com/calculators/make-credits-calculator
- ElevenLabs API Character & Audio Minute Cost Calculator: https://stackquoter.com/calculators/elevenlabs-api-cost
- GPU Cloud Rental Cost Calculator (RunPod vs. Lambda vs. Modal vs. AWS): https://stackquoter.com/calculators/gpu-cloud-rental
- Self-Hosted Open-Source LLM vs. API Break-Even Calculator: https://stackquoter.com/calculators/gpu-cloud-vs-api
- AI Customer Support Chatbot ROI Calculator (Intercom Fin vs. Respond.io vs. Custom): https://stackquoter.com/calculators/ai-support-chatbot-roi
- Global Hiring & EOR Cost Calculator (Deel vs. Remote vs. Rippling): https://stackquoter.com/calculators/eor-global-hiring-cost
- Email Marketing Cost Calculator (ActiveCampaign vs. Brevo vs. Klaviyo): https://stackquoter.com/calculators/email-marketing-cost
- Course & Paid Community Cost Calculator (Circle vs. Skool vs. LearnWorlds): https://stackquoter.com/calculators/course-community-cost
- E-commerce Helpdesk Cost Calculator (Gorgias vs. Zendesk vs. Freshdesk): https://stackquoter.com/calculators/ecommerce-support-cost
- B2B Sales CRM & Outbound Stack Calculator (Close vs. Pipedrive vs. Apollo): https://stackquoter.com/calculators/sales-crm-cost
- Web Scraping & Proxy Cost Calculator (Bright Data vs. Apify vs. Firecrawl): https://stackquoter.com/calculators/web-scraping-cost
- Social Media Scheduler Cost Calculator (Postiz vs. Buffer vs. Hootsuite): https://stackquoter.com/calculators/social-media-scheduler-cost
- AI Meeting Notes Cost Calculator (Circleback vs. Granola vs. Krisp vs. Otter): https://stackquoter.com/calculators/ai-meeting-notes-cost
- Screen Recording & Loom Alternative Cost Calculator (Cap vs. Tella vs. Loom): https://stackquoter.com/calculators/screen-recording-cost