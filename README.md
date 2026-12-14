# make.com pro plan free: Is there a free Pro plan or trial, what does Pro add, and how do you pay $21 instead of $28? (Full plan, credit and discount comparison)

Make does not have a free Pro plan, and its pricing page lists no trial period for any paid plan. The Free tier is a separate plan with its own hard limits: 1,000 credits a month, two active scenarios, and at least 15 minutes between runs. Pro at the 10,000-credit tier costs **$28 a month, or $21 a month when you pay for a year**.

What follows is what Free actually covers and where it stops, the three things Pro adds over Core, the discounts that really exist, and the credit rules that decide whether 1,000 or 10,000 credits is the right size for you.

> **Most readers land on one of two choices.** Stay on Free if you run one or two automations that can wait 15 minutes. Buy Core billed yearly at **$12/month** for 10,000 credits if you need more scenarios or scheduling down to the minute. Pro at **$21/month** (annual) only pays off when you need priority execution, custom variables and full-text log search.
> 👉 [Compare every Make plan and current price](https://www.make.com/en/pricing?pc=mation)

## All Make plans at the 10,000-credit tier

Prices below are the 10,000 credits/month tier, which is the default position on Make's pricing slider. Every plan scales with the credit tier you pick, so treat this as the reference point rather than the only price.

| Plan | Monthly | Annual (per month) | What you get | Start |
| --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 credits/month, 2 active scenarios, 15-minute minimum interval | [ Create a free account](https://www.make.com/en/register?pc=mation) |
| Core | $16 | $12 | 10,000 credits/month, unlimited active scenarios, scheduling down to the minute, Make API | [ Start on Core](https://www.make.com/en/register?pc=mation) |
| Pro | $28 | $21 | Everything in Core plus priority scenario execution, custom variables, full-text execution log search | [ Start on Pro](https://www.make.com/en/register?pc=mation) |
| Teams | $51 | $38 | Everything in Pro plus teams, team roles and shared scenario templates | [ Start on Teams](https://www.make.com/en/register?pc=mation) |
| Enterprise | Custom | Custom | 24/7 support, overage protection, advanced security, SSO, custom functions, enterprise app integrations | [ See Enterprise and talk to sales](https://www.make.com/en/pricing?pc=mation) |

Annual billing is marked "Save 25%" on Make's own page, and the numbers match: $16 to $12 on Core, $28 to $21 on Pro. Pro works out to **$2.10 per 1,000 credits** on the annual plan; Core is $1.20.

The parameters that decide whether a plan is usable day to day sit on a second sheet:

| Limit | Free | Core | Pro | Teams | Enterprise |
| --- | --- | --- | --- | --- | --- |
| Max run time per execution | 5 min | 40 min | 40 min | 40 min | 40 min |
| Max file size | 5 MB | 100 MB | 250 MB | 500 MB | 1,000 MB |
| Execution log retention | 7 days | 30 days | 30 days | 30 days | 60 days |
| Data transfer | 512 MB | 5 GB per 10,000 credits | 5 GB per 10,000 credits | 5 GB per 10,000 credits | 5 GB per 10,000 credits |
| Make API | No | Yes | Yes | Yes | Yes |
| Custom variables | No | No | Yes | Yes | Yes |
| Make Code app (JavaScript/Python) | Not included | 2 credits/second | 2 credits/second | 2 credits/second | 2 credits/second |

## What the Free plan gives you, and where it runs out

Free covers the visual builder, 3,500+ app integrations, routers and filters, and customer support. It runs two scenarios at a time, at most every 15 minutes, with 5-minute executions, 5 MB files, 7 days of logs and 512 MB of data transfer. There is no Make API access and no custom variables.

The limit that catches people first is credits. Free includes 1,000 a month and **you cannot buy more on Free**. The extra-credit option exists only on Core, Pro and Teams, so running out means upgrading or turning automations off.

1,000 credits is also less than it sounds, for two reasons that Make documents but rarely puts on the pricing page:

- **A polling trigger uses a credit per check, even when nothing new arrived.** On the 15-minute minimum a single scheduled check runs 96 times a day, roughly 2,880 checks a month, before any module does real work.
- **Actions count per item, not per step.** A search that returns 10 rows followed by a delete step uses 11 credits: one for the search, ten for the deletes.

As a rough scale reference, a five-module scenario running every 15 minutes works out to about 14,400 credits a month. That's a third-party estimate assuming every module runs and consumes one credit each time; filters, routers and empty results pull it down, and per-item steps push it up. Check the usage counter in your account after the first week rather than trusting any projection.

Routers, filters and error handlers (Rollback, Break, Resume, Commit, Ignore) don't consume credits at all, so branching logic is free and heavy data handling is not.

👉 [Start on the Free plan and watch the usage counter for a week](https://www.make.com/en/register?pc=mation)

## What Pro adds over Core: three features, not a bigger toolbox

Pro is not a capacity upgrade. Both plans give you unlimited active scenarios, scheduling down to the minute, and Make API access at the 10,000-credit tier. The difference is three specific features:

- **Priority scenario execution.** Your runs go ahead of queued ones during peak load, which cuts waiting time. This matters when a scenario feeds something a customer is waiting on.
- **Custom variables.** Values you store once and edit across multiple scenarios at the same time, instead of opening each scenario to change the same threshold or ID.
- **Full-text execution log search.** You can search inside execution logs rather than scrolling through runs to find one failed bundle.

That's the whole list. If none of the three changes your week, Core at **$16 monthly or $12 annual** does the same job for $108 a year less than Pro on annual billing ($144 versus $252). If you do need them, the monthly-to-annual gap on Pro is worth taking: $28 versus $21 is $84 a year for the same plan.

👉 [Price Pro at your credit level on the annual plan](https://www.make.com/en/pricing?pc=mation)

## The discounts that exist, and the ones that don't

Make's published savings are narrower than the search results suggest.

**Annual billing: 25%.** This is the only automatic discount. You'll see third-party articles claim 31% on Core and 29% on Pro and Teams; those figures don't match Make's page or its own arithmetic ($16 to $12 and $28 to $21 are both exactly 25%). Use 25% when you budget.

**Start-up Plan: under 20 employees.** Make's wording is that qualifying companies "get 50% off Business." Note the plan name in that sentence: the current lineup is Free, Core, Pro, Teams and Enterprise, with no plan called Business. Read the offer on Make's page and confirm what it applies to before you count on it.

**NGO and NPO pricing.** Make invites non-profits to contact them for details. No published percentage.

**AI features are not the Pro differentiator.** Maia by Make, the MCP server, AI Content Extractor, AI Web Search (beta), Make AI Agents (beta) and the AI Toolkit are marked as included on all plans, Free included. This is where a lot of "Pro features for free" confusion comes from: the AI layer is available without Pro, while the three Pro features above are not.

There is no documented free trial and no published refund window. If either matters to your purchase, ask Make before you enter card details rather than assuming a grace period exists.

## Credits: the rules that actually change your bill

Most of the credit rules live in help docs and FAQ, not on the pricing page.

**Credits don't roll over.** Unused credits expire at the end of each billing cycle. Extra credits bought on a monthly plan last one month; on annual Pro and Teams they last to the end of the year, except on annual Core, where extra credits expire at each monthly reset.

**Extra credits cost 25% more per credit than the ones in your plan**, can only be paid for by card, and can only be bought on Core, Pro and Teams. Bundles come in 1,000 or 10,000.

**Auto-purchasing exists on Core, Pro and Teams only.** It buys 10,000 credits automatically just before you run dry. Free has no equivalent, and it's the main reason heavy Free users end up upgrading mid-month.

**Annual Pro and Teams deliver the whole year's credits up front. Annual Core still delivers a monthly allowance.** If you're choosing between the two on annual billing, this changes how much buffer you actually have: Pro lets you absorb a heavy launch month, Core doesn't.

**Make Code app burns credits by time, not by step**: 2 credits per second of JavaScript or Python execution, and it isn't included on Free.

**Data transfer scales with credits** at 5 GB per 10,000 monthly credits. Doubling your credits doubles the transfer allowance.

**Running out doesn't lose data.** Scenarios stop, incoming webhooks queue up, and polling scenarios pick up records from their last successful run once credits are added.

👉 [Check the credit tier that matches your monthly volume](https://www.make.com/en/pricing?pc=mation)

## Downgrades, cancellations, and what happens to running scenarios

Downgrading stops any active scenario that uses a feature your new plan doesn't include, and Make notifies you first. Unused credits transfer to the new subscription.

Cancelling is simpler and slightly sharper than most people expect. Your paid plan runs to the end of the billing cycle or the annual term, then the organization switches to Free automatically. The exception: if the owning user already owns another organization on a Free plan, the subscription is removed entirely and no credits can run until a plan is added back to that organization. If you're consolidating accounts, check this before cancelling.

## Who should not buy Pro

- **You run one or two automations that can wait 15 minutes.** Free is enough. Upgrading buys you capacity you won't use, and 1,000 credits covers a surprising amount once filters cut the noise.
- **You need more scenarios and minute-level scheduling, not priority or log search.** Core at $12/month annual is the right purchase. Pro's three features are specific tools, not a general performance boost.
- **You need several people building and maintaining scenarios.** That's Teams at $38/month annual, for team roles and shared templates, not Pro.

Pro makes sense when a scenario failing silently costs you money, or when you're maintaining enough scenarios that editing shared values one by one has become a chore.

## Questions that come up

**Is there a free trial of Pro?** Make's pricing page lists no trial for paid plans. Access starts with the permanent Free plan. Offers you see elsewhere promising a free month of Core come from affiliate promotions, not from Make's published pricing, so verify terms on the checkout page rather than relying on the claim.

**Can I get Pro free with a promo code?** There is no official promo-code programme on Make's pricing page. The published reductions are annual billing, the Start-up Plan and non-profit pricing.

**What happens when Free credits run out?** Scenarios stop until the cycle resets or you upgrade. Webhooks queue, polling scenarios catch up afterwards. You cannot top up on Free.

## What to do next

Match the plan to what you're actually running:

- One or two low-frequency flows that tolerate a 15-minute gap: **Free**.
- More than two scenarios, or schedules that need to run every minute: **Core, $12/month billed yearly**.
- Business-critical runs where queue time and log search matter, or shared values across many scenarios: **Pro, $21/month billed yearly**.
- Several people building together: **Teams, $38/month billed yearly**.

Before you pay, confirm three things on the checkout page: the credit tier you selected (price changes with it), whether you qualify for the Start-up Plan, and the per-credit price of extra credits at your tier, since top-ups cost 25% more than the credits bundled into your plan.

👉 [Open a Make account and pick your plan](https://www.make.com/en/register?pc=mation)
