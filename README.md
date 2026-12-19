# Does Runpod Give Free Credits? No Free Trial, No Signup Grant — Just a $5–$500 Referral Bonus (and the Rules That Decide Whether You Keep It)

Runpod does not give free credits in the way most GPU clouds do. There is no free trial anywhere on the site, and signing up alone gets you nothing. The only free credit an ordinary new user can claim is a **referral bonus of $5 to $500** (most people get $5), and it only lands after you sign up through a referral link with Google and load at least $10 of your own money. Companies with funding have a separate route: the Startup Program, worth $1K or $5K depending on the tier.

That's the whole answer. Everything below is the detail that actually affects your wallet: how the bonus works, why people lose it, what $10 and the bonus really buy on the current price list, and when Runpod is the wrong pick entirely.

> **Quick pick:** No free trial, no signup credit, no coupon codes. The one real freebie is the referral bonus: **$5–$500, one-time, after a Google signup through a referral link and a $10 deposit** — expires 90 days after it lands. Most realistic outcome: about $5–$10 of bonus on top of $10 you deposit yourself.
> 👉 [Sign up through a referral link and claim the bonus](https://runpod.io?ref=9vs4cwnv)

## Every official route to free Runpod credit

Runpod is a prepaid GPU cloud: you load money, and Pods and Serverless endpoints burn it down per second. There is no free tier. Here is the complete list of ways to get credit you didn't pay for, checked against Runpod's own pages:

| Route | What you get | Expires | Who qualifies |
| --- | --- | --- | --- |
| Free trial | None | n/a | Not offered on any Runpod page |
| Referral sign-up bonus | $5–$500 after Google signup and a $10 load; EU customers fixed $5 | 90 days | Any brand-new account via a referral link |
| Startup Program | $1K (raised under $1M) or $5K (verified VC), application-based | 1 year after issue | Companies with a real GPU workload |
| Growth Track (Startup) | +$10K on a $25K commit, +$25K on $50K | 1 year after issue | Startups that raised over $5M |
| Academic research | "Educational pricing", no figure published | n/a | Universities and labs; students case by case |
| Coupon or promo code | None exists | n/a | Nobody — the Billing page has no field to enter one |

Two points worth pausing on. First, the widely repeated "$10 free Runpod credit" claim is wrong: the billing docs say you can "start with as little as $10", which is a minimum deposit of your own money, not a grant. Second, there is genuinely no promo code system. If a coupon site shows you a Runpod code, there is nowhere to type it.

That leaves the referral bonus as the only path most readers can take. It's small, it's conditional, and most articles covering this topic skip the conditions entirely — which is why so many people deposit $10 and never see their bonus.

## How to claim the referral bonus (and actually receive it)

The bonus is real, but four conditions all have to hold at once:

1. **Sign up through a referral link, using Google SSO.** Runpod's docs are blunt: sign-ups through any other method are not eligible. An email-and-password account gets nothing.
2. **Be a first-time user.** If the email was ever used on a Runpod account before, including a deleted one, the bonus is gone.
3. **Load at least $10.** The credits are awarded only after that minimum $10 load, once the first payment clears.
4. **Sign up after June 15, 2025.** Accounts created before that date don't qualify under the current rules.

On amounts: European customers get a fixed $5. Non-European customers get a random weighted draw between $5 and $500, and Runpod's own docs state the odds plainly — "most will receive a bonus of $5, with about 96% receiving $10 or less". So budget your expectations around $5–$10 of bonus, treat anything above that as luck, and note the credits are **non-transferable and expire 90 days** after they're issued.

The signup flow itself is simple: open the referral link, a window appears saying "You've unlocked a referral bonus!", click **Sign up & Claim reward**, register with Google, then load at least $10 on the Billing page.

Why people don't get it, per Runpod's own help center:

- They clicked **"Sign up without the bonus"** (the other button in that window) or registered with email and password instead.
- An older referral link was still attached to the browser session, so a different (or no) code got associated with the signup.
- They opened the link on one browser or device and finished signup elsewhere, or an extension or antivirus blocked the cookies that carry the referral.
- Two accounts looked like the same person, so the bonus was withheld.
- The referral code can't be changed manually after signup — there's no fix-it-later option.

The practical rule: do the whole thing in one sitting, in one browser, and if that browser has visited Runpod links before, use a private window. 👉 [Open the referral signup and claim the bonus in one go](https://runpod.io?ref=9vs4cwnv)

## What your $10 (plus the bonus) actually buys

Since the $10 is your money, the useful question is what it rents. Runpod lists every GPU at two hourly rates: Community Cloud (a vetted peer network, cheaper) and Secure Cloud (T3/T4 data centers, what Runpod recommends for production). Prices checked in mid-to-late November 2026:

| GPU | Community Cloud | Secure Cloud | $10 buys (approx.) |
| --- | --- | --- | --- |
| RTX 4090 | $0.34/hr | $0.89/hr | 29 hrs / 11 hrs |
| A100 PCIe | $1.19/hr | $2.09/hr | ~8 hrs / ~5 hrs |
| RTX 5090 | n/a listed here | $1.39/hr (raised from $1.19 on Nov 13, 2026) | ~7 hrs |
| H100 SXM | $2.69/hr | $4.39/hr | ~3.7 hrs / ~2.3 hrs |

Prices change often enough that the Secure 4090 was $0.74/hr in August 2026, so check the live page before you do your own math. 👉 [Check current per-hour GPU pricing](https://www.runpod.io/pricing?ref=9vs4cwnv)

The $5 minimum bonus is small but not useless. One third-party record from early December 2026, running on a Secure Cloud 4090 at $0.89/hr, put $5 at roughly 20,200 seconds of compute: about **710 images** with FLUX 3 Klein fast (~$0.007 each) or about **93 five-second clips** with Wan 2.2 5B (~$0.054 per clip, model already loaded). That's a realistic evening of experimentation, paid for entirely by the bonus.

A few billing rules that decide whether $10 is enough:

- You need at least one hour's worth of credit for your chosen GPU before a Pod will deploy.
- At a $0 balance, Pods stop, and any Pod without a network volume gets terminated with its data. Runpod's docs are explicit that the platform is not for long-term storage.
- Stopped Pods still bill disk at **$0.20/GB/month**, double the running rate. Terminate Pods you're done with.
- Credits are **non-refundable and cannot be withdrawn** once deposited.
- The default spend cap is $80/hour across all resources, which only matters if you're running multi-GPU H100 or B200 setups.

## Startup Program: $1K or $5K for companies

If you're reading this for a company rather than yourself, the math changes completely. The Startup Program is application-based, tiers by funding raised, and credits work across Pods, Serverless, Clusters and Storage, expiring one year after issue:

- **Starter ($1K):** raised under $1M. Fill the form with your company email — you don't need a Runpod account first — and a credit code arrives by email to redeem on the billing page.
- **Venture ($5K):** portfolio companies of a verified VC (currently a16z, Neo, and South Park Commons) that raised under $5M. Name your firm in the form; credits are added after the VC is confirmed. You can move to Growth Track later and keep the Venture credits.
- **Growth Track:** raised over $5M. Commit $25K upfront and get $10K in bonus credits, or commit $50K and get $25K; over that, talk to sales. Fixed terms, no negotiation, dedicated account team.

What the team reviews is consistent across tiers: a real company (company-domain email, live website, LinkedIn), a real GPU workload (production inference, training, fine-tuning, or compute-intensive R&D with a clear path), and near-term needs — not something you'll start in six months. Funding may be verified. One free offer per company, and existing Runpod customers can't claim Starter or Venture, though they can still apply for Growth Track. 👉 [Check the Startup Program tiers and apply](https://www.runpod.io/startup-program?ref=9vs4cwnv)

If you're a student or academic: there's no published student discount or free amount. The academic research page mentions "educational pricing" with no figure, prioritizes universities and labs, evaluates individual students case by case, and answers within 7–10 business days.

## Who shouldn't bother, and what they can use instead

If you want to try a GPU with zero money down, Runpod will frustrate you. The smallest real experiment costs a $10 deposit, and there's no trial to soften it. In that case, Modal gives **$30 of actual credit every month** with no deposit, which is a much better fit for pure experimentation. Beam offered the same until its $30 monthly credit was removed from its official pages in September 2026.

Runpod is the better pick once you've decided you'll actually use GPU time: per-second billing means a 20-minute job costs 20 minutes, Community Cloud prices like the 4090 at $0.34/hr are among the cheapest for a specific card, and the referral bonus adds a modest top-up on the money you were going to spend anyway.

So the decision rule: **individual new user →** sign up through a referral link with Google, load exactly $10, use the bonus inside 90 days. **Funded company with a real workload →** apply to the Startup Program tier that matches your funding. **Just exploring for free →** a provider with a genuine monthly credit, not Runpod.

Before you click checkout, confirm two things from your side: the bonus expires 90 days after it lands, and credits don't come back once deposited — which is exactly why your first deposit should be $10 and nothing more. 👉 [Start with a $10 load and the referral bonus](https://runpod.io?ref=9vs4cwnv)
