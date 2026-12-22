# Debate prop_0604__claude-opus-5-6-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0604
- proposition: The European Union should move from “risk-based” AI regulation to mandatory licensing for frontier general-purpose AI models deployed in the EU market.
- model_pro: claude-opus-5-6-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 311
- clipped_words: 311
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Before a new medicine reaches a single European pharmacy, its maker must prove to a regulator that it is safe enough to sell. Before a new aircraft type carries a passenger, it must be certified. Yet a frontier AI model, built into hospitals, banks, code repositories and ministries within weeks, needs no one's permission at all.
[P1.2] That is the hole in the EU's risk-based approach. Under the AI Act, developers of the most powerful general-purpose models must notify the Commission, evaluate their own systems, mitigate risks and report serious incidents. These are real duties, but no regulator has to say yes before release. The developer decides whether its own safety case is good enough, under intense pressure to ship before its rivals.
[P1.3] Risk-based regulation works when risk follows use: a CV-screening tool can be judged as a CV-screening tool. A frontier model has no single use. The same system tutors a child, writes software and may help an attacker find vulnerabilities. Its dangers lie in its capabilities, upstream of any application, so that is where the gate belongs.
[P1.4] Timing makes this decisive. If a model's weights are published and a dangerous capability is discovered afterwards, there is no recall. Copies persist beyond any regulator's reach. Even with a closed model, one flaw spreads simultaneously to thousands of dependent businesses.
[P1.5] Fines punish that failure; only prior authorisation can prevent it.
[P1.6] Licensing means a clear bargain: independent testing, adequate security and a credible incident plan before deployment, with conditions that can be tightened or withdrawn as evidence changes. It would cover the handful of developers at the frontier, not the startup building on top of them. Those startups gain a foundation someone independent has actually checked.
[P1.7] Europe already demands proof before exposure when failure is widespread and hard to reverse. Frontier AI fits that description, and its makers should carry the same burden.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] PRO says “only prior authorisation” can prevent harm. That confuses two different requirements: making developers produce independent evidence before launch, and making a public official approve every frontier model before anyone can use it.
[C1.2] Keep the EU’s risk-based framework and strengthen its upstream rules. Require independent testing against binding safety standards, with results and proposed safeguards filed in advance. A failed mandatory test bars release. Give regulators a fixed review window and power to halt deployment where evidence is incomplete or a serious risk remains unresolved.
[C1.3] If the standards are met and the regulator raises no objection, deployment proceeds without a licence.
[C1.4] Consider two ways to release the same model. One offers a monitored service with strict usage limits and an emergency shutoff. The other publishes weights anyone can copy and modify. Identical capabilities, radically different consequences if the tests missed something.
[C1.5] The prospect of irreversible distribution warrants much closer scrutiny before publication.
[C1.6] A licensing authority could certainly distinguish those cases. But it must still reach and defend an affirmative safety judgment on both. When several applications arrive together, scarce technical experts face a choice: delay access to models that passed independent checks, or cut short the deeper investigation that an irreversible release deserves.
[C1.7] PRO counts a handful of developers. What matters is how often their models change. If substantial updates require fresh approval, regulators face a recurring queue and established providers enjoy a protected market while challengers wait. If approval carries over, customers may be relying on a licence for capabilities nobody independently reviewed.
[C1.8] Make developers bear the burden of testing. Give regulators the power to intervene before exposure. Reserve their most intensive scrutiny for releases where a mistake would be hardest to undo.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 316
- clipped_words: 316
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: [C1.3], [C1.6], [C1.7]
- missing_claim_id_refs: (none)

[P2.1] CON has quietly abandoned the status quo. Mandatory independent tests, safeguards filed in advance, a failed test that "bars release", regulators empowered to halt deployment: that is a gate before market. The remaining dispute is what happens when the regulator has not reached a judgment. Under licensing, the model waits.
[P2.2] Under [C1.3], it ships.
[P2.3] That default decides this debate, because CON's own strongest argument is that experts will be scarce. Take the scenario in [C1.6]: several applications arrive together and the review window is closing. CON's system does not create more experts. It turns their overload into permission.
[P2.4] A regulator that examined the file and found it safe, and a regulator that never got past page ten, produce the same result: silence, then release. If that model's weights are published, the oversight arrives after the last moment it could matter.
[P2.5] Nor do passed tests fill the gap. Standards capture the dangers we already know how to measure; frontier models matter precisely because they can develop capabilities the test-writers did not anticipate. Someone accountable must ask whether the evidence is sufficient, not merely whether the boxes were ticked.
[P2.6] CON's contrast between a monitored service and open weights is a good argument for differentiated licences. A reversible, tightly limited service can receive a faster, conditional licence; irreversible publication should face the deepest review. Nothing about licensing requires identical scrutiny.
[P2.7] The update dilemma in [C1.7] hits CON equally. Either significant updates trigger new tests and a new filing, creating a queue, or they do not, leaving new capabilities unreviewed. Licensing can answer it openly: define material changes in the licence, let minor ones proceed, and require approval for major ones.
[P2.8] Waiting has a cost, but it is visible, temporary and fixable with more staff. A dangerous model released because nobody objected in time may be none of those things. When Europe is unsure, uncertainty should hold the door closed.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 281
- clipped_words: 281
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO’s reviewer who never gets past page ten might indeed miss a danger. But the decisive fact in that example belongs on page one: does the developer intend to publish the weights?
[C2.2] Require that disclosure upfront. Flag irreversible releases for immediate scrutiny. If reviewers haven’t resolved whether dangerous capabilities become accessible once users strip away safeguards, they can halt publication while they investigate. They needn’t prove harm before the deadline.
[C2.3] Even if PRO establishes a case for express clearance before publishing weights, that hardly justifies licensing every frontier service.
[C2.4] Consider the other file on that reviewer’s desk. A provider has updated a monitored service to correct a flaw that exposes users’ confidential information. The fix involved substantial retraining, so both systems require fresh independent evaluation. The revised model passes, the provider files its evidence, and the review window expires while officials investigate the irreversible release.
[C2.5] Under licensing, even PRO’s “faster, conditional licence” requires somebody to issue it. Until then, customers must either keep using the vulnerable version or suspend the service. PRO calls waiting temporary. Confidential information disclosed during that wait may be impossible to recover.
[C2.6] And why assume independent evaluators merely tick boxes while public officials alone can spot surprises? Require evaluators to probe for unexpected capabilities, explain where their methods might fail and flag unresolved concerns directly to regulators. Independent teams can do that work in parallel across providers.
[C2.7] PRO is right that both systems need fresh evidence after major updates. Only licensing makes every independently tested improvement wait indefinitely for a second judgment. When experts are scarce, Europe should let them put an irreversible release on hold and investigate it thoroughly without simultaneously blocking a safer replacement elsewhere.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 88
- clipped_words: 88
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.2]
- missing_claim_id_refs: (none)

[P3.1] Q1: In [C2.2], reviewers "can halt publication while they investigate." If the review window expires on an open-weights release and overstretched reviewers have neither cleared it nor issued a halt, does it ship: yes or no? If no, how is that not licensing?
[P3.2] Q2: You defend release by default for monitored services because they have an emergency shutoff. Once hospitals and banks depend on a model whose dangerous flaw nobody at the regulator reviewed, what exactly does that shutoff reverse: the harm already done, or only future access?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 61
- clipped_words: 61
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If substantial retraining fixes a hospital model’s privacy flaw and independent evaluators clear the update, would you still bar the hospital from installing it while officials review an open-weights release?
[C3.2] Q2: For a monitored service, what specific danger is a licensing official better placed to detect than independent evaluators legally required to probe for unexpected capabilities and report unresolved concerns?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 314
- clipped_words: 314
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: [C2.6], [C2.2]
- missing_claim_id_refs: (none)

[P4.1] A1: No. A licence can pre-authorise urgent corrective updates to an already approved service: independently tested, limited to the existing deployment, reversible, and subject to prompt official review. Major new capabilities still wait for approval. The hospital gets its fix because a regulator has already examined the underlying system and set the terms for repairing it. That is a narrow exception written into permission, not a reason to let every new frontier model launch without it.
[P4.2] A2: My claim isn't that officials have sharper eyes. Evaluators may well find the danger first. The licensing official supplies what they cannot: a public decision about whether the remaining risk is acceptable, made by someone who isn't the developer's contractor and who can compare evidence across providers.
[P4.3] Follow CON's own safeguard to its end. Under [C2.6], evaluators "flag unresolved concerns directly to regulators." Suppose one writes: this model passed the required tests, but we saw signs of an offensive cyber capability we couldn't fully measure. The flag lands on an overloaded desk.
[P4.4] The window closes. Under CON's default, the model ships with the warning unread. Under licensing, someone must answer it first.
[P4.5] That is why [C2.2] doesn't rescue CON. Reviewers "can halt" a release, but a power to halt protects nobody unless someone exercises it in time. Scarcity makes that failure more likely, precisely when several powerful models arrive together.
[P4.6] CON now entertains express clearance for open weights while resisting it for hosted services. But an emergency shutoff ends future access; it cannot retrieve leaked patient records or undo a cyberattack. Reversible deployment is not reversible harm.
[P4.7] So compare the failures. Licensing's worst case, delay, can be narrowed by design: repair pathways, tiered review, more staff. CON's worst case is built into its design: official silence counts as consent. For technology this powerful, Europe should require an answer before release, not infer one from an expired deadline.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: Yes, under my original proposal, assuming all mandatory checks passed. I’d tighten it: require express clearance for irreversible publication of weights. That is licensing for that form of release. PRO still has to justify extending it to every frontier service.
[C4.2] A2: Only future access. A shutoff cannot retrieve leaked records. It can stop further disclosures, and restricting which records a service can access limits the damage from the outset. Both protections matter precisely because the first disclosure is irreversible.
[C4.3] PRO’s unread cyber warning exposes a second gap worth closing. Make an independent evaluator’s formal finding of a serious unresolved risk automatically bar deployment until regulators resolve it. The hold takes effect when the evaluator files the warning, even if nobody opens the file that day. Passing standard tests cannot override that finding.
[C4.4] What remains is a monitored service with independently verified safeguards and no outstanding warning. Officials can compare filings across providers and intervene under either system. Europe can make public judgments about acceptable risk through binding standards, just as PRO would let officials set repair conditions in advance rather than inspect each substantially retrained model before use.
[C4.5] Now put two options before the hospital. Its incumbent offers a substantially retrained privacy fix. A challenger offers a new service that keeps sensitive records out of the model altogether. Both pass independent scrutiny.
[C4.6] Under PRO’s repair exception, the incumbent can deploy immediately while the challenger waits for an official signature. Having examined yesterday’s model hardly tells officials which of today’s alternatives better protects patients.
[C4.7] That is the cost of giving prior approval more weight than present evidence. Reserve affirmative decisions for irreversible releases and serious unresolved risks. Let officials investigate those cases without making hospitals wait for a safer alternative.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 215
- clipped_words: 215
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] Every time this debate has tested CON's default, CON has had to abandon it. Open weights now need "express clearance", which [C4.1] itself calls licensing. A serious evaluator warning now freezes deployment until regulators answer. CON keeps discovering that silence is not safe enough, then asks Europe to trust it everywhere else.
[P5.2] What remains is the hosted model with "no outstanding warning." But no warning means only that nobody formally reported a serious danger. It does not mean anyone accountable decided the remaining uncertainty was acceptable. CON's automatic hold catches the risk an evaluator recognises and escalates.
[P5.3] It does nothing about the doubt judged too tentative to file, on a model about to sit beneath hospitals and banks at once. And CON concedes that a shutoff restores "only future access."
[P5.4] Yes, the hospital's challenger may wait. That cost is real, but tiered review can shorten it, and a privacy-protecting service built on an already licensed model needs no new frontier licence. Patients whose records leak get no such remedy.
[P5.5] So the choice is who bears the burden of uncertainty. CON places it on the public, unless someone raises an alarm. Licensing places it on the developer, until someone accountable says yes. For systems this powerful, Europe should never mistake an unanswered question for an answer.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 195
- clipped_words: 195
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] PRO says licensing puts the burden of uncertainty on developers. Ask who bears it while a hospital waits for a safer model.
[C5.2] The challenger offers its own new frontier model, one that keeps sensitive records out of the model altogether. Building on an already licensed model, as PRO suggests, would avoid the queue. It wouldn’t tell the hospital which model better protects its patients.
[C5.3] Now consider the doubt PRO says is too tentative for an evaluator to flag. That doubt can survive substantial retraining of the incumbent’s model too. Yet PRO would let the incumbent deploy its privacy fix under conditions officials set in advance. Yesterday’s approval cannot settle what changed during retraining.
[C5.4] Why should that uncertainty be tolerable when the incumbent changes its model but decisive when the hospital changes suppliers?
[C5.5] Require express clearance for irreversible publication. Freeze deployment whenever independent evaluators flag a serious unresolved danger. Beyond those cases, let officials set binding safeguards in advance and intervene where the evidence warrants it. PRO already trusts that approach for repairs.
[C5.6] Europe should extend it to independently tested alternatives so hospitals can choose the strongest protection available, even when it comes from a newcomer.
