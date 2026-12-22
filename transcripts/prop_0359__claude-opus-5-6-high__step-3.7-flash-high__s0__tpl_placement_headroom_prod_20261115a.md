# Debate prop_0359__claude-opus-5-6-high__step-3.7-flash-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0359
- proposition: Ride-hail services should be required to show drivers and riders the full fare split by default rather than keep pricing logic largely opaque.
- model_pro: claude-opus-5-6-high
- model_con: step-3.7-flash-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 328
- clipped_words: 328
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A rider pays $40 for a trip to the airport. The driver receives $19. Neither knows the other's number, and the only party that sees both is the company setting both. That is the arrangement this motion ends.
[P1.2] The duty is modest: on every trip, by default, show both sides what the rider paid, what the driver earned, what went to taxes, fees and insurance, and what the platform kept. No price caps, no mandated commission, no published source code. Just a receipt that tells the whole truth about one transaction to the two people who made it happen.
[P1.3] Why require it? Because the old link between fare and pay has been broken. Ride-hail once worked largely on a visible commission: the driver got the fare minus a stated percentage. Under upfront pricing, the rider's price and the driver's pay can be calculated separately, so the gap between them can widen without either person noticing.
[P1.4] When a rider pays surge prices, she reasonably assumes the driver is benefiting. Sometimes he isn't, and today she has no way to know.
[P1.5] That matters most for drivers. Platforms commonly call them independent contractors, people running their own small businesses. But a business owner who cannot see what the customer paid for his work cannot judge whether a trip, a shift or a platform is worth his time. He carries the fuel, the depreciation and the risk while the intermediary holds the information.
[P1.6] Competition needs this too. If one app keeps 20 percent and another keeps 40, drivers and riders should be able to notice and switch. Hidden margins protect the company that takes more, not the one that serves better.
[P1.7] And it must be required, and default, because voluntary disclosure appears when flattering and gets buried when embarrassing. The platforms already compute every one of these numbers. So CON must answer one question: if the split is fair, why should the two people it affects most be kept from seeing it?

## Turn 2: CON Opening

- model: step-3.7-flash-high
- raw_words: 300
- clipped_words: 300
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] PRO’s core claim rests on a false premise: that hiding the full fare split is the root of ride-hail market failures, rather than a necessary guardrail protecting both parties. Mandatory default disclosure of the exact split would create tangible harms that far outweigh its unproven benefits, while solving no problem that existing, less intrusive measures do not already address.
[C1.2] First, it exposes drivers to severe, well-documented harassment and retaliation from dissatisfied riders. A rider who experiences a minor trip issue, after seeing the driver’s exact net payout, may send threatening messages, file frivolous fraud claims against the driver to reduce their own fare, or even show up at the driver’s registered address, mistakenly blaming the driver for the platform’s cut. Platforms currently restrict this data to protect driver safety—a trade-off PRO completely dismisses.
[C1.3] Second, PRO’s claim that drivers need this data to judge their work is factually wrong. Drivers already receive clear, trip-specific payout estimates before they accept every ride, including per-mile and per-minute rates, and can compare net earnings across platforms in real time. The extra granularity of the full post-trip split adds no actionable value for drivers, while putting them at risk.
[C1.4] Third, forced disclosure would dismantle the dynamic pricing and cross-subsidy mechanisms that keep ride-hail accessible for most users. Platforms use their margin to offer discounted fares for low-income riders, surge bonuses for drivers during peak hours, and free trips for essential workers. Requiring public per-trip margin disclosure would let competitors poach high-demand routes and undercut these subsidies, raising fares for riders and slashing driver earnings over time. For users who do want to see the split, it is already available on request from customer service, making a mandatory default an unnecessary burden that clutters receipts for millions of riders who have no interest in the data.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 334
- clipped_words: 334
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: [C1.4], [C1.2], [C1.3]
- missing_claim_id_refs: (none)

[P2.1] CON's case collapses on its own last sentence. We are told the split is so dangerous that revealing it invites stalking and wrecks the pricing model, and then that it is "already available on request from customer service" [C1.4]. Both cannot be true. If any angry rider can get the number by asking, secrecy protects no driver and no subsidy.
[P2.2] All that remains is friction, and friction serves only the party that would rather nobody asked.
[P2.3] Take the safety claim [C1.2]. CON fears riders "mistakenly blaming the driver for the platform's cut." That mistake is a product of opacity. The rider who paid $40 and assumes the driver pocketed most of it is the one who resents him.
[P2.4] Show her that he received $19 and the blame has somewhere accurate to go. Nor does a fare split contain a home address. If riders can find where drivers live, that is an alarming privacy failure, and hiding the platform's margin does nothing to fix it.
[P2.5] Next, CON says drivers already see their payout [C1.3]. Yes, and that is half a transaction. A payout tells a driver what he is offered; the split tells him what his work sold for. If his $19 stays flat while the rider's price climbs from $30 to $40, his screen shows nothing changed.
[P2.6] The split shows that the extra $10 went elsewhere. That is actionable: it informs which app he drives for, which trips he declines, and what he bargains over.
[P2.7] Finally, subsidies [C1.4]. A discounted ride would simply show the platform taking little or even losing money, which is flattering to disclose. And a receipt seen by two people is not "public." Even if rivals learned the margins and undercut them, that means lower fares or better pay, the very competition CON describes as a threat.
[P2.8] So weigh it: CON's harms are speculative and self-contradicted, while the information gap exists on every opaque trip. Drivers and riders should not have to petition customer service to understand their own transaction.

## Turn 4: CON Rebuttal 1

- model: step-3.7-flash-high
- raw_words: 281
- clipped_words: 281
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4]
- cited_claim_ids: [P2.1], [P2.3], [P2.5], [P2.7]
- missing_claim_id_refs: (none)

[C2.1] PRO’s “self-contradiction” claim [P2.1] ignores a critical distinction: disclosure on request is mediated, verified, and can redact sensitive information, while default auto-disclosure sends the full split to every rider after every trip, no questions asked. A rider seeking the split via customer service must state a legitimate reason, and platforms can withhold requests if they appear intended for harassment—something impossible with a default pop-up on every receipt.
[C2.2] Next, PRO’s safety rebuttal [P2.3] is disconnected from typical rider behavior. Most trip grievances stem from driving quality, wait times, or route issues, not confusion about platform margins. Default disclosure does not resolve those frustrations, but it gives angry riders concrete, misattributed ammunition to blame drivers for costs the platform sets. PRO notes the split does not include a home address, but that is irrelevant: riders already have the driver’s name, car details, and trip route from the receipt—extra payout data only fuels misplaced anger that leads to the harassment CON identified.
[C2.3] On driver information [P2.5], PRO overstates the split’s value. Drivers already see per-mile rates, surge multipliers, and trip distance before accepting rides, so they can already identify low-paying trips in real time. The post-trip split adds no actionable data they do not already have to judge which trips to accept, while exposing them to post-trip rider resentment.
[C2.4] Finally, PRO dismisses cross-subsidy risks [P2.7] by calling competitor undercutting “the very competition CON describes as a threat,” but ignores that this competition erodes the targeted subsidies that keep fares low for low-income riders and bonuses high for drivers during off-peak hours. Default disclosure forces platforms to choose between publicizing their subsidy losses and cutting those programs, harming the exact users PRO claims to support.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 90
- clipped_words: 90
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.1], [C2.2]
- missing_claim_id_refs: (none)

[P3.1] Q1: You say platforms can screen split requests for a "legitimate reason" [C2.1]. When a driver simply wants to know what a rider paid for his own work, is that reason legitimate, and why should the company keeping the undisclosed share be the judge?
[P3.2] Q2: You say the split would give riders "misattributed ammunition" to blame drivers for costs the platform sets [C2.2]. How does a receipt itemizing exactly what the platform kept make a rider more likely to blame the driver than a receipt showing only the $40 total?

## Turn 6: CON Pressure Questions

- model: step-3.7-flash-high
- raw_words: 95
- clipped_words: 95
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [C2.4], [C2.3]
- missing_claim_id_refs: (none)

[C3.1] Q1: You claim default disclosure will force platforms to cut low-income rider subsidies [C2.4], but if a receipt shows the platform absorbed most of the cost for a discounted trip, wouldn’t that build rider trust in those programs instead of pushing platforms to slash them?
[C3.2] Q2: You argue drivers already have enough data to judge pay [C2.3], but if a driver’s per-mile rate is fixed while the rider’s upfront price jumps 30% for the same off-peak route, what actionable data does his pre-accept screen give him to confirm that margin grab the split would expose?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 312
- clipped_words: 312
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9]
- cited_claim_ids: [C2.4], [C2.3], [C2.2], [C2.1]
- missing_claim_id_refs: (none)

[P4.1] A1: Yes, it would build trust. The claim that disclosure forces subsidy cuts is CON's own [C2.4], and this question explains why it fails. A receipt showing that the platform absorbed most of a discounted fare is the best advertisement that program could have. A company proud of its subsidies gains by showing them.
[P4.2] The only margins disclosure embarrasses are the ones that can't be explained.
[P4.3] A2: None. His screen shows distance, time and his own payout. If the rider's price jumps 30 percent while his rate stays fixed, nothing he sees before accepting reveals it. Only the split does.
[P4.4] That second answer settles the driver half of this debate. CON told us the split adds "no actionable data" [C2.3]. Yet its own question describes a "margin grab the split would expose." A driver who sees that pattern week after week can favor another app, decline those trips, or bargain with evidence instead of suspicion.
[P4.5] Post-trip information shapes the next decision, which is how any small business learns from its sales.
[P4.6] What remains is safety, and there CON's mechanism runs backward. I agree that most grievances start with driving, waits or routes [C2.2]. But an angry rider already has the driver's name, car and route. The split adds one fact: how much of her money he never received.
[P4.7] That cools resentment at least as readily as it feeds it. Harassment deserves real remedies, such as limiting personal details, blocking contact and banning abusers. Hiding the company's cut is not one of them.
[P4.8] Nor does mediated access rescue secrecy [C2.1]. It makes the party with the most to hide the judge of who has a "legitimate reason" to look.
[P4.9] So weigh a speculative risk, treatable by direct protections, against a blind spot built into every opaque trip. Drivers and riders cannot challenge a margin they never see. Default disclosure lets them see it.

## Turn 8: CON Rebuttal 2

- model: step-3.7-flash-high
- raw_words: 303
- clipped_words: 303
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: A driver’s request to see what a rider paid is not inherently legitimate under current on-request systems, because drivers already receive full, trip-specific payout data to evaluate their earnings. Unfiltered default disclosure to riders exposes drivers to bad-faith inquiries and targeted harassment over platform-set rates they cannot control. Mediated request review is a necessary guardrail, not a tool to hide fair splits—it lets platforms block requests from riders abusing drivers, impossible with blanket default disclosure.
[C4.2] A2: A receipt itemizing the full split does not redirect rider frustration away from drivers. A rider upset about a trip already has the driver’s name, car details, and route; adding the exact platform margin gives them a misattributed number to weaponize against the driver, rather than leaving them to vent about a vague total fare. This makes harassment more targeted and false fraud claims more credible, which is the safety risk CON identified, not a fix for it. These answers expose the flaw in PRO’s case: the benefits it claims are either already accessible via mediated requests, or nonexistent, while the harms it dismisses as speculative are severe.
[C4.3] Drivers already have all the payout data they need to evaluate trips, and the post-trip split adds no new information to improve their decision-making, only exposes them to resentment from riders who blame them for platform-set rates. PRO claims default disclosure builds trust in subsidy programs, but subsidy details are available on request, and forcing margin disclosure would let competitors poach routes, eroding cross-subsidies that keep fares low for riders and bonuses high for drivers. Mandatory default disclosure solves no need, inflicts safety and pricing harms, and clutters receipts for millions of riders uninterested in margin data.
[C4.4] CON’s position preserves guardrails that protect both parties, while allowing anyone who wants the split to access it through safe channels.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 209
- clipped_words: 209
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1], [C4.4]
- missing_claim_id_refs: (none)

[P5.1] This debate turns on one sentence. Asked whether a driver may know what a rider paid for his own work, CON answered that his request is "not inherently legitimate" [C4.1].
[P5.2] That is the opaque system described by its own defender. The man who supplied the car, the fuel and the labor must justify his curiosity to the company whose share he is asking about, and that company may refuse. CON then promises access for "anyone who wants the split" [C4.4]. Both statements cannot stand.
[P5.3] Either access is a right, and default disclosure simply honors it, or it is a favor, and the platform decides when its own margin gets examined.
[P5.4] CON's remaining shield is safety. But that fear concerns what riders might do, and it cannot explain why drivers are kept in the dark. Even for riders, the anger CON describes lands on drivers today, under a bare total that lets them take blame for money they never received. Abuse should be met by stopping abusers, not by concealing the company's cut.
[P5.5] So weigh a risk that can be treated directly against a blindness that secrecy itself creates. Two people made that $40 trip happen. Neither should need permission to learn where the money went. Show them the receipt.

## Turn 10: CON Closing

- model: step-3.7-flash-high
- raw_words: 190
- clipped_words: 190
- claim_ids: [C5.1], [C5.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] This debate turns on a simple fact PRO cannot refute: its mandated default disclosure creates concrete, documented harms while offering no benefit that existing, less intrusive measures do not already deliver. Drivers already receive full trip-specific payout data to evaluate their work, and any rider or driver who wants the full split can request it through mediated, redacted channels that block bad-faith inquiries—so the only thing default disclosure adds is unvetted exposure of drivers to targeted harassment from riders who will misattribute the platform’s cut to the driver, a risk CON proved is real, not speculative.
[C5.2] PRO claims the split will help drivers spot margin grabs, but drivers already see per-mile and per-minute rates before accepting rides, and can compare net earnings across platforms in real time; the post-trip split adds no actionable data they do not already have. Worse, forced default disclosure would let competitors poach high-demand routes and undercut cross-subsidies that keep fares low for vulnerable riders and surge bonuses high for drivers. The motion demands a one-size-fits-all mandate that solves no problem while creating real harms, and the status quo’s opt-in access is the far better balance.
