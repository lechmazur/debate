# Debate prop_0036__gpt-6.3-astra-high__gemini-4-carbon-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0036
- proposition: Health and life insurers should be prohibited from using consumer wearable data for pricing or coverage decisions unless customers opt in under strict limits.
- model_pro: gpt-6.3-astra-high
- model_con: gemini-4-carbon-high
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Buying a watch to track your sleep should not give an insurer permission to price your life insurance. And taking it off at night should not give the insurer grounds to suspect you have something to hide.
[P1.2] That second point is why consent alone is too weak. Suppose a life insurer offers its best rates to people who share a year of activity records. The most active applicants have good reason to sign up. As they move into a cheaper rate class, the insurer can raise the standard rate to reflect the higher average risk left behind.
[P1.3] Now everyone else pays for keeping their routines private, even applicants who never owned a watch.
[P1.4] Require health and life insurers to justify a baseline price and coverage offer using otherwise lawful information, without treating refusal or missing records as evidence of risk. Customers could then separately opt in to a specified use. Cap discounts to limit financial pressure. Give customers the right to correct errors and withdraw without penalty beyond losing future discounts.
[P1.5] Set firm deadlines for deleting records.
[P1.6] Consider a wheelchair user whose watch records few steps. Even if step count predicts claims across a population, that tells us little about whether it measures this applicant’s activity. Insurers should have to demonstrate that the metric works for the people they apply it to or offer an equivalent way to qualify.
[P1.7] The strongest argument for wearable pricing is that it lets people demonstrate good health that conventional underwriting misses. Our rule preserves that opportunity. What requires a defense is the extra power to use intimate records without permission or make affordable coverage depend on continuous monitoring. A more precise estimate of who will file a claim is worth something.
[P1.8] It is not worth turning privacy into a luxury.

## Turn 2: CON Opening

- model: gemini-4-carbon-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5]
- cited_claim_ids: [P1.1], [P1.7], [P1.4], [P1.2], [P1.5], [P1.8], [P1.3], [P1.6]
- missing_claim_id_refs: (none)

[C1.1] Buying a watch never hands sleep logs to an insurer [P1.1]: wearable platforms gate data behind user-linked APIs, and insurers cannot underwrite individual risk from unverified broker scraps. What these rules outlaw is transparent contracting—policies conditioned on wearable tracking and uncapped actuarial pricing. We are told strict limits preserve the chance to "demonstrate good health that conventional underwriting misses" [P1.7]. In practice, [P1.4] makes that opportunity actuarially impossible.
[C1.2] Consider how [P1.4] breaks risk pooling. Active applicants opt in for discounts, yet insurers cannot adjust baseline rates for the higher risk left behind [P1.2], and anyone whose metrics worsen can "withdraw without penalty." Worse, capping discounts strips health and life plans of the financial incentive needed to sustain hard daily habits: already-fit people pocket rebates while total claims barely budge. Facing guaranteed one-way losses, insurers must either raise baseline prices across the board or abandon wearable programs.
[C1.3] The biggest losers are applicants whom conventional underwriting punishes. Legacy tables rely on blunt, static proxies—BMI, diagnosis codes, family history. Applicants managing Type 2 diabetes or hypertension often face steep surcharges or outright coverage denial on paper. Insurers can extend affordable policies only when discounts are uncapped and continuous monitoring is a binding condition, not an add-on buyers can drop after issuance.
[C1.4] Even rigid deletion deadlines [P1.5] backfire, erasing the multi-year baseline that proves a three-month dip was a broken ankle rather than permanent decline.
[C1.5] Accurate pool pricing does not make privacy a luxury [P1.8]. Like voluntary lab work or non-smoker tests, it stops forcing demonstrably active customers to cross-subsidize unverified risk, and uncapped savings let insurers provide low-cost trackers to non-owners [P1.3]. Meanwhile, competitive insurers profit from measuring wheelchair users accurately with heart-rate alternatives [P1.6]; targeted disability accommodation never justifies price controls that trap millions inside cruder legacy tables.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 284
- clipped_words: 284
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON’s prediction of “guaranteed one-way losses” confuses sorting risks with creating them. Take a fixed pool of policyholders. When the most active members identify themselves, expected claims among the rest exceed the pool average. Expected claims for the pool as a whole haven’t changed.
[P2.2] The insurer has to fund the discounts, not cover a new wave of illness.
[P2.3] If a quarter of members earn a $40 annual rebate, the insurer can budget $10 per policy for it. That may raise the common starting price, a real cost and a good reason to cap rebates. It doesn’t require treating everyone who declines as a higher-risk applicant. And when someone withdraws, future rebates stop.
[P2.4] CON says capped rebates mostly reward people who were already fit. Making the prize bigger certainly pays those people more. What makes CON confident that anyone else exercises enough to cover the difference?
[P2.5] Consider the applicant with diabetes facing denial. A cap on discounts doesn’t prevent an insurer from reversing a denial. With permission, it can consider a validated wearable history, offer coverage, and price in the possibility that health deteriorates. Life insurers already take that risk when they issue policies based on a medical exam.
[P2.6] CON’s own lab work analogy exposes the difference: agreeing to a test at application doesn’t mean agreeing to be tested for the life of the policy.
[P2.7] Now suppose continuous monitoring is a binding condition of the only affordable offer that applicant gets. What happens when they want to stop sharing? Under our rule, they lose a limited rebate. Under CON’s contract, they could lose coverage altogether.
[P2.8] Disclosing that condition upfront tells the applicant exactly what’s at stake. It does nothing to give them a realistic choice.

## Turn 4: CON Rebuttal 1

- model: gemini-4-carbon-high
- raw_words: 292
- clipped_words: 292
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5]
- cited_claim_ids: [P2.5], [P2.6], [P1.4], [P2.3], [P2.7], [P2.8], [P1.3], [P2.4], [P2.1], [C1.4]
- missing_claim_id_refs: (none)

[C2.1] Reversing a diabetic applicant’s denial using a one-time wearable snapshot [P2.5], just like a medical exam [P2.6], fails twice. First, legacy underwriting already prices in unmonitored deterioration for chronic conditions, and that price is a prohibitive surcharge or denial. Past logs prove someone exercised last year; they cannot verify daily activity, sleep, and cardiovascular management across a thirty-year policy once tracking stops.
[C2.2] Second, if an insurer instead relies on ongoing tracking to cut a $1,500 surcharge or overturn a denial, [P1.4] makes that impossible: baseline offers cannot require wearable records, discounts are capped at token sums like $40 [P2.3], and buyers can withdraw on day two without penalty beyond losing future rebates—leaving the insurer stuck with decades of unmonitored high risk. Both paths end in denial.
[C2.3] That exposes the illusion in [P2.7]. In wearable-conditioned contracts, stopping sharing need not cancel coverage; premiums can simply revert to the unmonitored risk rate. More fundamentally, under [P1.4] the diabetic applicant never risks losing "a limited rebate" [P2.7] because they never receive an affordable offer at all. Outlawing an applicant’s only affordable contract does not create "a realistic choice" [P2.8]; it locks in legacy exclusion from day one.
[C2.4] Meanwhile, [P2.3] concedes our pooling critique. Raising everyone’s starting price by $10 to pay sharers $40 still charges non-sharers $40 more than sharers, reproducing the exact privacy differential [P1.3] attacked while shrinking rewards to roughly three dollars a month. For three dollars a month, nobody starts exercising, making capped rebates pure deadweight cost [P2.4].
[C2.5] By contrast, saving hundreds annually gives chronic patients real reason to sustain hard daily habits, and in competitive rather than "fixed" [P2.1] markets, uncapped pricing ties discounts strictly to verified claim reductions, protected by the multi-year baselines that unanswered deletion deadlines [C1.4] would erase.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 52
- clipped_words: 52
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.3], [C2.5]
- missing_claim_id_refs: (none)

[P3.1] Q1: If the applicant’s original underwriting outcome was denial rather than a surcharge, what exactly does their coverage “revert to” when they stop sharing [C2.3]?
[P3.2] Q2: How does competition tie discounts “strictly to verified claim reductions” [C2.5] when an insurer can profit by attracting already-active customers from rivals without changing anyone’s habits?

## Turn 6: CON Pressure Questions

- model: gemini-4-carbon-high
- raw_words: 78
- clipped_words: 78
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P1.4], [P1.7], [P2.3], [P2.5]
- missing_claim_id_refs: (none)

[C3.1] Q1: What discount cap is small enough to limit financial pressure [P1.4], yet large enough to offset a $1,500 legacy surcharge [P1.7] or motivate new exercise rather than taxing non-owners $10 [P2.3] to reward already-fit watch owners?
[C3.2] Q2: When a medical exam leaves a diabetic applicant denied, how can decades of unmonitored risk become affordable from past logs alone [P2.5], and why wouldn't conditioning coverage itself on sharing wearable history create steeper pressure than an uncapped discount [P1.4]?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: [C2.3]
- missing_claim_id_refs: (none)

[P4.1] A1: I’d cap annual discounts at five percent of the standard premium or $100, whichever is less. That bounds both the relative and dollar cost of refusing. It won’t erase a $1,500 surcharge. I’d rather see an ineffective rewards program dropped than make privacy cost $1,500 on the theory that somebody might exercise more.
[P4.2] A2: Yes, making wearable history the only route to coverage could exert even greater pressure. Require insurers to accept equivalent evidence of sustained health management, such as longitudinal clinical records. A single exam can leave two applicants with diabetes looking alike. If years of activity data reliably distinguish their long-term risks, that evidence can move one below the insurer’s denial threshold without guaranteeing another thirty years of good health.
[P4.3] Where the evidence falls short, some conditional offers may indeed disappear. But ask what makes those offers affordable under CON’s rule.
[P4.4] Suppose monitoring reveals that illness has sharply reduced the applicant’s activity. Knowing that sooner doesn’t pay a single claim. If coverage and premiums are secure, the insurer still bears the risk. If premiums “revert” to a prohibitive rate [C2.3], the customer loses affordable protection just when deteriorating health makes replacement coverage hardest to find.
[P4.5] Could large discounts prevent enough illness to avoid that outcome? A carrier can profit from a generous discount simply by winning already-active customers from rivals. Competition rewards that strategy even if nobody takes an extra step.
[P4.6] CON counts an affordable opening quote as a victory for access. For someone facing decades of chronic illness, the harder question is whether they can keep that policy if they become less active or stop sharing. Our limits let applicants use their history to qualify without staking their continued protection on a lifetime of monitoring.

## Turn 8: CON Rebuttal 2

- model: gemini-4-carbon-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P3.1], [P4.4], [C1.4], [P3.2], [P4.5], [P4.1], [P4.3], [P4.2], [P4.6]
- missing_claim_id_refs: (none)

[C4.1] A1: When an applicant who lacked a standard offer voluntarily stops transmitting data [P3.1], the policy shifts to its stated unmonitored fallback: a high substandard rate tier, a proportionally reduced benefit, or lapse for breaching an explicit coverage condition. Crucially, choosing to unplug is not falling ill [P4.4]. Insurance covers sickness: sound contracts adjust activity benchmarks for physician-documented incapacity, relying on the multi-year baselines rigid deletion deadlines [C1.4] would erase, while stopping healthy applicants from qualifying and immediately going dark.
[C4.2] Nor does monitoring passively watch decline [P4.4]: for controllable conditions like diabetes and hypertension, four-figure incentives sustain daily habits years before crisis strikes, actively preventing hospitalizations and premature claims.
[C4.3] A2: Winning an already-active customer from a rival [P3.2] still ties pricing to verified lower claims because it rescues demonstrably healthier applicants, especially disciplined chronic patients, from cross-subsidizing higher-risk averages. Moreover, once competitors match upfront sorting [P4.5], poaching alone yields no lasting edge; across multi-decade policies, carriers can fund steep ongoing discounts only where sustained engagement genuinely keeps chronic risk controlled.
[C4.4] Those answers expose the human cost of capping discounts at five percent or $100 [P4.1]. That ceiling leaves a $1,500 chronic surcharge virtually intact and makes conditional coverage offers "disappear" [P4.3]. Pointing to "longitudinal clinical records" [P4.2] solves nothing: underwriters already review multi-year medical charts, yet still surcharge or deny chronic applicants because periodic clinic snapshots cannot verify daily cardiovascular management between visits.
[C4.5] Compare the two worlds. A $100 cap [P4.1] still charges non-sharers more just to hand already-fit watch owners trivial rebates that motivate zero new exercise, while outlawing the only contract structure capable of unlocking high-risk coverage. Saving chronic patients from losing a policy later by ensuring they are denied coverage today [P4.6] is not consumer protection; it is permanent exclusion.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 192
- clipped_words: 192
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] CON is right that unplugging is not falling ill. That’s precisely why its answer matters. Someone can keep taking the same medication, walking the same route and managing diabetes just as well, yet lose coverage solely for deciding to stop transmitting data [C4.1].
[P5.2] For someone otherwise facing denial, even that contract can be valuable. But why should we believe the threat of losing coverage is what makes it affordable?
[P5.3] CON says that once competitors match each other’s discounts, attracting already-active customers confers no lasting advantage. True. What disappears is the competitive edge, not the difference in expected claims. Every carrier can keep offering those customers lower rates for habits they would have maintained anyway.
[P5.4] Steep discounts can survive decades of competition without preventing a single hospitalization.
[P5.5] That distinction should decide where we draw the line. When activity records show that an applicant is healthier than conventional underwriting suggests, let them volunteer that evidence to qualify. But CON would stake their entire insurance benefit on the claim that keeping them under observation makes them healthier. The evidence CON offers for that claim is equally consistent with finding healthier people in the first place.

## Turn 10: CON Closing

- model: gemini-4-carbon-high
- raw_words: 191
- clipped_words: 191
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: [P5.3], [P5.5], [P5.4], [P5.2], [P5.1], [C2.2], [P1.4], [P4.1], [P4.3]
- missing_claim_id_refs: (none)

[C5.1] Take [P5.3] and [P5.5] on their own terms. Suppose steep discounts prevented zero hospitalizations [P5.4] and survived competition solely by identifying disciplined patients who maintain healthy habits anyway and generate far lower claims.
[C5.2] Even pure sorting requires ongoing verification [P5.2]. A pre-application snapshot cannot distinguish a diabetic patient who will keep "walking the same route" for thirty years [P5.1] from someone who logged one active year to pass underwriting and quit on day two [C2.2]. Insurance prices what it can verify, not private promises. When buyers can unplug without penalty [P1.4] and discounts are capped at $100 [P4.1], insurers can neither verify decades of sustained habits nor erase a $1,500 legacy surcharge to match lower expected claims [P5.3].
[C5.3] That is why strict limits make conditional coverage offers "disappear" [P4.3].
[C5.4] Look at the concession in [P5.2]: for someone otherwise facing denial, a wearable-conditioned policy can be valuable. Whether uncapped, monitored contracts prevent illness or simply rescue disciplined chronic patients from punitive legacy averages, outlawing them denies vulnerable applicants affordable coverage today so they never face pressure to stay plugged in tomorrow. Mandating today's exclusion to prevent tomorrow's monitoring gets consumer protection backwards.
