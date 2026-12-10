# Canny Autopilot review: what it captures on its own, what it adds to your bill, and whether Free or Pro is enough (with full pricing tables)

Autopilot is the most capable automatic feedback capture in this product category, and it doubles as a billing multiplier. Every customer whose request it lifts out of a closed Zendesk ticket, a Gong call or an App Store review becomes a tracked user, and tracked users are the unit Canny charges for. Free includes 25 of them at $0. Pro starts at **$79 a month billed yearly** for 100 tracked users, or about $99 month to month.

That tension runs through everything below: what the AI handles without a human touching it, where it deliberately stops, how the tracked-user meter moves once you connect a high-volume source, three rules that exist only in Canny's help center, and the late-2026 security disclosure that belongs in any buying decision.

> **Short version for most teams:** start on Free, connect one source, and let Autopilot run for a few weeks before paying anything. Move to Pro on yearly billing when you need Jira, Linear or GitHub sync, a custom domain, custom statuses or changelog emails. Business only earns its quote when SSO or CRM revenue weighting is a hard requirement.
> 👉 [Compare the Free, Pro and Business plans and the current price steps](https://canny.io/pricing?referral=8IV30T)

## All three plans, and what each one gates

Free is a permanent plan, not a trial, and it already includes Autopilot. The jump to Pro is about integrations and branding, not about getting the AI at all.

| Plan | Price and billing | Tracked users and seats | What's included | Get started |
| --- | --- | --- | --- | --- |
| **Free** | $0, no time limit | 25 tracked users, 5 Owner/Manager seats, unlimited Contributor seats | Autopilot capture and deduplication, unlimited boards and feedback, public roadmap, changelog, live human support | [ Open a free workspace](https://canny.io/pricing?referral=8IV30T) |
| **Pro** | From **$79/mo billed yearly** at 100 tracked users (about $99 monthly); $279/mo at 500; $529/mo at 1,000 | 100+ tracked users, 10 Owner/Manager seats | Everything in Free plus Jira, Linear, GitHub, ClickUp, Asana and Azure DevOps sync, custom domains, custom statuses, changelog emails, Smart Replies, comment summaries, advanced privacy, segmentation and MCP connectors | [ See the Pro price steps](https://canny.io/pricing?referral=8IV30T) |
| **Business** | Custom quote, billed yearly | 5,000+ tracked users | Everything in Pro plus SSO, HubSpot and Salesforce as paid add-ons, invoice payment, and the option to remove Canny branding (paid) | [ Check Business terms](https://canny.io/pricing?referral=8IV30T) |

Pro pricing moves in steps. Yearly billing saves up to 20% against monthly, and the per-user cost falls as you climb:

| Tracked users | Billed yearly | Billed monthly | Yearly price per tracked user |
| --- | --- | --- | --- |
| 100 | $79/mo (about $948/yr) | $99/mo | roughly $0.79 |
| 500 | $279/mo | $349/mo | roughly $0.56 |
| 1,000 | $529/mo | $661/mo | roughly $0.53 |

Two caveats on that table. The per-user figures are yearly price divided by users, not a rate Canny quotes. And above 1,000 the pricing page stops publishing steps; a competitor's September 2026 analysis lists $1,079/mo at 5,000 tracked users, which would put the per-user cost near $0.22, but Canny has not confirmed that number publicly.

If you sit just above a step, you pay for the whole step. A board at 510 tracked users costs the same as one at 500 until you cross the next boundary.

## What Autopilot actually automates

Autopilot reads conversations from connected sources once they're closed or resolved, pulls out feature requests, and drops suggestions into an Autopilot inbox. Each suggestion offers one of two outcomes: create a new idea, or attach the signal as an insight to an idea that already exists. You get five actions on each item — Looks good, Merge idea, Make idea, Move, Delete — plus two separate tabs for what Autopilot classed as Spam or "No feedback found," so you can overrule the classifier.

The reassurance that matters for a support team: **approving a suggestion publishes nothing to your portal and notifies nobody.** It lands internally. When you first connect a source, Canny also reaches back through the previous 30 days of closed conversations, so the inbox fills immediately rather than in a week.

Three settings determine how much rope you give it:

- **Idea Deduplication** (Settings → Autopilot → Feedback Discovery). New signals that match an existing idea attach as insights instead of spawning duplicates. Those insights are attributed to the real end user from the source conversation, which is why they count toward your plan.
- **Public Actions: Manual or Automated.** Manual parks suggested public actions in the inbox for approval. Automated executes them, with rollback available.
- **Publish to portal, off by default.** Ideas Autopilot creates are internal by default. Publishing one does not later sync status changes back to a public portal status, so the portal and the internal idea can drift apart unless someone owns that.

It also groups ideas semantically and applies topic tags, and since **29 October 2026** every idea gets a label (new feature, bug, pricing, usability) for filtering. Owners can trigger auto-grouping manually once at least three groups exist. Smart Replies, which answers portal posts to ask for detail, and Comment Summaries both start on Pro.

Source coverage is wide and still expanding. Intercom, Zendesk, Freshdesk, Help Scout, Slack, Gong, Zoom, Fathom, Grain, Fireflies, Google Meet, review sites, the App Store and Google Play are all listed. The 2026 changelog dates the newer ones: Fathom and Grain on 30 July, Fireflies on 11 August, an @Canny mention in Slack that hands a thread to Autopilot on 13 August, and Google Meet on 24 September, which needs a Google Workspace super admin to install and can be limited to ten Google Groups. Canny's integrations page lists 26 Autopilot sources while the pricing page advertises unlimited sources, so treat "26 listed" as the conservative count.

The MCP server is worth knowing about if your team works inside Claude, ChatGPT, Cursor or Copilot. It needs Pro or Business with Canny Ideas enabled, the workspace Owner connects first, and each member then authorizes their own connector under their own Canny role, Contributors included. Canny's help center claimed over 60 tools in late August, up from 55+ in June, so the count moves.

One habit to build: an insight is a summary of a conversation, not the customer's own words. Open the source thread before you quote anyone in a roadmap doc.

## How Autopilot pushes the bill up

Canny defines a tracked user as someone who has given feedback, and the definition stretches further than most buyers expect. Posting, voting and commenting all count **whether the action was taken by the user, by an admin on their behalf, or by Autopilot.** When your support lead logs a request for a customer, that customer is now on the meter. The better Autopilot performs, the faster the number climbs.

Canny's own FAQ gives the planning figure for B2B SaaS: roughly 1–5% of total users become tracked users. A company with 2,000 customers can sit near 100 tracked users for a long time, which is the Pro entry tier. A product with 20,000 users maps to 200–1,000 tracked users, or roughly $279 to $529 a month on yearly billing. Run that arithmetic on your own user count before you connect Gong.

Then there's the fork everyone hits eventually, and it's a genuine either/or:

- **No spend limit set:** Canny upgrades you to the next tier automatically when you exceed your limit, charges a prorated amount for the rest of the billing period, and keeps you there until you cross the following limit.
- **Spend limit set:** once you hit the cap, Canny stops tracking feedback from new users. Those customers can't be counted until you raise the limit or the period resets.

You trade a surprise bill for lost feedback. Neither option is free, and the choice depends on whether an uncaptured request is worse than an unplanned invoice at your company. A practical sequence: turn on the highest-volume source alone, watch the tracked-user count for two weeks, set the cap just above the new baseline, then add the next source.

👉 [See where the Pro steps land for your tracked-user count](https://canny.io/pricing?referral=8IV30T)

## Three rules that only live in the help center

**Legacy accounts are billed differently.** Autopilot credits are uncapped on Free and Pro for accounts that signed up or changed plans on or after 9 May 2025. Accounts still on the old Starter or Growth plans are metered at 1 Autopilot Credit = $0.10, with one credit per text conversation and five per audio call, and Autopilot pauses when credits run out. Same product, two rulebooks, decided by your signup date. If your workspace predates May 2025 and you never changed plans, check which set applies before you budget.

**CRM on Business is an add-on, not a feature.** HubSpot and Salesforce are paid extras on the custom-priced Business plan, not part of the quote. Canny also doesn't sell individual features à la carte on Pro, so a Pro account cannot add CRM sync at any price. The workaround below Business is pushing `monthlySpend` yourself or routing revenue data through Segment.

**There's no native mobile SDK.** Canny's mobile widget loads in a WebView using a server-generated SSO token, and the developer docs call it an advanced feature while recommending the full Canny site for most cases. We found no native mobile admin app on canny.io either. If your roadmap assumes a drop-in iOS or Android SDK, that assumption is wrong.

Two smaller limits worth pricing in: Pro caps Owner/Manager seats at 10, and the Free plan sends no changelog emails and supports no custom domain, so the public-facing loop stays on a canny.io subdomain until you pay.

## Security and compliance, stated carefully

From late August 2026, Canny began telling customers it was investigating unauthorized access to its systems. Reporting around the disclosure says some Canva enterprise records were exposed, and Anaconda subsequently dropped Canny. Canny has not published a cause, and its security page does not mention the incident. Claims circulating later about the volume of Canva data involved were not substantiated.

Optional two-factor authentication for admins shipped in late October 2026, roughly two months after those customer notifications began. That timing is a fact; treating it as a direct response to the incident would be inference.

On paper the compliance stack looks standard. The pricing page lists SOC 2, GDPR and CCPA, and Business includes security reviews and invoice payment. Canny's security page says it is SOC 2 certified and that reports are available on request, without stating which report type. Before you sign anything that puts customer conversation data into a third party, ask for two documents: the SOC 2 report with its type stated, and the incident report from the 2026 event. A vendor that answers both quickly has told you something useful about how it handles the next one.

## Who Canny fits, and who should walk away

Canny suits a B2B software product with up to a few thousand customers, where feedback arrives mostly through support tickets and sales calls and the tracked-user count barely moves month to month. The 1–5% rule keeps the bill predictable in that shape, and Autopilot genuinely removes triage work that would otherwise sit with a PM.

It fits badly in three cases. High-volume consumer or freemium products, where a busy public board can climb the tiers quickly, need a custom tracked-user arrangement and a sales conversation. Teams that need surveys or NPS rather than voting are buying the wrong category. And teams that want flat per-seat pricing with unlimited end users should look at Featurebase, which prices the opposite way: 1 seat and unlimited end users free, then $29 per seat per month on yearly billing for Growth, $59 for Professional, $99 for Enterprise, with a 10-day trial. FeatureOS charges in seat bundles with extra seats at $15 and offers no free plan, only a 14-day trial. FeedbackKit runs $0 for one project and ten visible feedback items, $15 a month for Pro, $39 a month for Team, and ships no changelog, no Jira sync and no AI capture.

Third-party scores line up with that read. Capterra shows **4.6/5 from 77 reviews**, with ease of use at 4.7 and features at 4.3. G2 shows **4.5/5 from 110 reviews**, where reviewers praise ease of use most often and complain about missing features and integration issues. Canny itself claims 100K+ registered companies and 15M+ feedback items.

## Before you enter a card number

Pick the plan from the tracked-user estimate first, not from the feature list:

- **Free** if you expect to stay under 25 tracked users for the next few months and can live on a canny.io subdomain. Most teams new to Canny sit here for months.
- **Pro yearly** if you need Jira, Linear or GitHub sync, a custom domain or changelog emails, and your estimate lands between 100 and 500 tracked users. The annual discount is up to 20%, and Canny's help center describes a 14-day Pro or Business trial with no card required, though the pricing page itself doesn't state a trial length.
- **Business** if SSO is mandatory, if you need HubSpot or Salesforce revenue beside ideas, or if more than 10 people need Owner/Manager seats.

Then confirm two things in writing before Autopilot goes live on a high-volume source. Your tracked-user estimate under the 1–5% rule, and which side of the spend-limit fork you can tolerate: automatic tier upgrades with prorated charges, or a hard cap that stops counting new customers' feedback. Those two answers decide your first invoice far more than any feature comparison.

👉 [Start on the Free plan and check the Pro steps before you commit](https://canny.io/pricing?referral=8IV30T)
