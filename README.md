# wivy.ai early access: is there an invite code, can you sign up today, and what does it actually cost? (Pricing, MCP setup, and the contract terms worth reading first)

As of December 10, 2026, wivy.ai does not publish an early access program, waitlist, or invite code. The homepage button goes straight to a normal sign-up form, and the terms of service mention a beta/staging environment without explaining how anyone gets into it. The "Wivy" that advertised exclusive launch access is a different product from a different company: a cloud-cost FinOps agent announced in July 2025. Below is what you can use on wivy.ai today, how the API and MCP connections work, the one price the company has actually put a number on, and the billing mechanics that decide whether a failed render costs you money.

> You don't need an invite to start. Registration is open, and the only figure Wivy has published in public is "Seedance 2.5 from $0.04/s" in its own X post on December 9, 2026. Every other model's rate has to be read off the live pricing table before you add credit.
> 👉 [Create an account and start generating](https://wivy.ai/sign-up?ref=likk)

## Is there an early access gate on wivy.ai?

No gate is visible on any public page. The homepage call to action is "Get started", which points at a sign-up form, and there is no application field, referral code box, or queue position anywhere on the page. The FAQ answers questions about models, pricing, and MCP, and never mentions a waitlist.

The terms of service, effective November 20, 2026, contain the only sentence that touches on pre-release access: "A beta or staging environment is intended for testing; test balances and test transactions have no cash value." That confirms a test environment exists. It does not say who gets in, or whether unreleased models appear there first.

Two other clauses in the same document rule out reading an early access promise into anything. Wivy states that "model availability, capabilities and supported inputs can change", and that AI processing "depends on third-party providers and may be delayed, fail or become unavailable", with no guarantee of uninterrupted availability. If your reason for wanting early access is to be first on a new model, the contract gives you no claim to that.

One line on the homepage, "Trusted by 10,000+ companies", is the company describing itself. There is no third-party count to check it against, so treat it as marketing copy rather than a verified user number.

## The other Wivy, and why it keeps showing up in this search

A separate company sells a product also named Wivy. It was announced in New York on July 15, 2025 as a FinOps agent that executes cloud-cost actions rather than just reporting on them: deleting unattached EBS volumes on a dev account, filing Jira tickets for resources missing tags, recommending rightsizing for low-utilization instances, and pushing a weekly cost report to managers through Slack. Its integrations run across AWS, Google Cloud, Azure, Slack, Teams, Jira, ServiceNow, and CloudHealth.

That launch release included the sentence "Early adopters can take advantage of exclusive launch access". It is from 2025, it belongs to that company, and it has nothing to do with the generative-media API. If a search result or a forum post told you Wivy is handing out early access, check which Wivy it was talking about. Different company, different domain, different product category, same brand name.

## What is actually running right now

Wivy positions itself as one API for generative media: a single endpoint, one key, one bill, and the same request format across providers. The models named in the FAQ are Seedance, Kling, Veo, GPT Image, Nano Banana, and ElevenLabs, "and more, all in one place with one balance". A post from the official X account on December 9, 2026 adds Seedance 2.5, HappyWan, MAGI-2, Nano Banana 3, and Eleven v4, along with a claim of "face references" support across 100+ models.

Output types are split four ways. Image covers product shots, stills, and placement sizes. Video takes a prompt or a single frame and assembles clips with hooks, captions, and end cards on one timeline. Audio handles voiceover, music, and sound effects in any language, either timed to video or exported alone. 3D generates objects and scenes from a photo or prompt that can be rotated, restyled, and dropped into the next shot.

The agent workflow starts from a product photo, a link, or a written brief. The example on the site reads "need ugc style photos for our ski collection. real creators, phone shot, on the mountain. keep it natural", after which the agent casts AI actors, sets the scenes, writes the script, and returns images. You can drop your own footage into the same project at any point.

Connections run two ways. From your own code against the API, or from Claude, ChatGPT, or Cursor through MCP. The MCP setup on the site is four steps:

1. Open the MCP setup in your Wivy dashboard.
2. Add the remote URL it displays.
3. Configure a restricted Wivy API key in the client's secure credential settings.
4. Ask the agent to verify the connection.

The scoped key matters here. A restricted key limits what the client can do inside your workspace, which is the difference between letting Cursor generate an image and letting it spend your whole balance.

👉 [Open the dashboard and run the MCP setup](https://wivy.ai/dashboard/models?ref=likk)

## Pricing: one confirmed number, and a lot of blanks

The billing model is confirmed. You pay per generation from a single credit balance, each model carries a per-second or per-image price, and the same rates apply in the app, through MCP, and through the API. Wivy explains the low prices by buying capacity at volume and passing the savings on, with "the exact same models at full settings and resolution".

The only figure with a number attached is Seedance 2.5 at "from $0.04/s", from the official X post on December 9, 2026. The same post claims savings of 70%+, models "up to 5× cheaper & 3× faster", and no concurrency or hourly limits. All of those are the company's own claims, published the day before this article, with no independent audit behind them.

Here is what is confirmed and what you still have to check yourself:

| Item | Status | Detail |
| --- | --- | --- |
| Billing unit | Confirmed | Per generation, deducted from one credit balance; each model priced per second or per image |
| Price parity | Confirmed | Same rates in the app, through MCP, and through the API |
| Seedance 2.5 rate | Wivy's own claim | "from $0.04/s", posted December 9, 2026; resolution tier not stated |
| Kling, Veo, GPT Image, Nano Banana, ElevenLabs rates | Not verified here | Read each model's per-second or per-image figure off the live pricing table |
| Subscription plans, annual billing, free credits | Not verified | No official plan page confirmed; treat any plan structure you see quoted elsewhere as unconfirmed |
| Payment processing | Confirmed | Stripe |
| Refund basis | Confirmed | Assessed per transaction, against the service provided and applicable law |
| Live pricing table | Check before you pay | [Open Wivy and read the per-model rates](https://wivy.ai/?ref=likk) |

The $0.04/s figure needs one more caveat, because it decides whether the comparison you saw on X holds up. Price sheets for the same model elsewhere are resolution-dependent. Made's Seedance 2.5 sheet, last verified October 29, 2026, lists $0.0874 per second at 480p, $0.196 at 720p, $0.483 at 1080p, and $0.777 at 4K, plus higher backup-provider rates when the main provider is busy. Wivy's post does not say which resolution its $0.04/s refers to. Until you see the tier on the pricing table, the two numbers are not the same measurement.

A widely shared thread from a user on the same day went further and listed per-second rates for Kling, Wan, MAGI-2, HappyWan, GPT Image, Nano Banana 3, and Eleven v4, and put a full ad at around $0.70 against $3+ elsewhere. Those figures are one user's reading, not Wivy's published price list, and they should be checked line by line before you budget against them.

Replies under the launch post are mostly builders reacting to the price. One user reported running a bitrate comparison against Krea and Kreatorflow and said Wivy's output looked more cinematic at a lower price. That is a single person's test on a single day, not a benchmark, and it should not be the reason you move a production pipeline.

## The terms that decide what you actually pay and own

Wivy's terms contain several mechanics you will not find on the homepage, and they matter more than the marketing numbers.

**Funds can be reserved before a request runs.** A request may reserve funds before processing, with the final charge based on the accepted pricing terms and verified usage. If the submission or final cost is uncertain, reserved funds may stay pending while the result is reconciled. In practice your available balance can sit lower than what you have actually spent, for as long as reconciliation takes.

**Failed work is settled "according to its recorded outcome".** The terms do not say every failure is free. If a charge or hold looks wrong, you contact support at help@wivy.ai, and the resolution follows what the record shows.

**Accepted prices do not move retroactively.** "Future pricing changes do not change terms already accepted for a request." A quote you accepted for a running job stays where it was.

**Promotional credits are not cash.** Promo credits and cashback are bound by the eligibility and terms shown with the offer and are "not a promise of cash withdrawal".

**Outputs come with no clearance guarantee.** Generated outputs "may be inaccurate, unsuitable, similar to other users' outputs, or subject to third-party rights and model-provider terms". Wivy does not promise that an output is unique, copyrightable, or cleared for a particular use, and model-specific restrictions still apply on top. If you are producing brand work or paid media, that review step is yours.

**Likeness and voice need permission.** You must obtain appropriate permission to use someone's likeness, voice, or personal information, and you must not present synthetic content deceptively where disclosure is required.

**There is no uptime commitment.** The service is provided "as available" without a guarantee of fitness for a specific purpose. Access can be restricted to investigate abuse, protect security, address payment problems, or meet compliance requirements, and accepted requests plus unsettled balances still need reconciling even after access is restricted. The upside for consumers is that the terms impose no mandatory arbitration and do not remove statutory protections.

👉 [Sign up and check the terms that apply to your first request](https://wivy.ai/sign-up?ref=likk)

## Who should start now, and who should wait

Sign up now if you are currently holding separate accounts and separate keys across several model providers and want one balance and one request format instead. The MCP path is the strongest reason to move early: being able to generate images and video from inside Claude, ChatGPT, or Cursor with a scoped key removes a lot of copy-paste work for small teams shipping ad creative. The agent flow from a brief to finished statics is also genuinely usable without a video editor, which is not true of most model APIs.

Wait, or at least top up small, if any of these describe you. You only ever call one model, at low volume, in which case a single-provider account is simpler than a router. You need a contractual SLA or procurement paperwork, since the terms explicitly provide the service as available. You need output cleared for commercial publication with a warranty attached, because Wivy does not promise uniqueness, copyrightability, or clearance. Or you need a fixed monthly number you can forecast, and no official plan structure has been confirmed here.

## Before you add credit

Run the decision in this order.

Testing models: put in the smallest amount that lets you generate, run Seedance 2.5 at the resolution you would actually ship, and check the per-second charge that lands in your activity against the $0.04/s claim. That single check tells you whether the marketing number applies to your use case.

Wiring it into a product: do the four-step MCP setup first with a restricted key, confirm the connection, then read the per-model rates for every model in your pipeline before you commit volume.

Commercial or likeness-based content: read the output and likeness clauses before your first upload, not after your first client delivery.

👉 [Start with a small credit balance on Wivy](https://wivy.ai/?ref=likk)
