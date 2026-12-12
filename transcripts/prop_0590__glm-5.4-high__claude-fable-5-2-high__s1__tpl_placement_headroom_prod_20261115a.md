# Debate prop_0590__glm-5.4-high__claude-fable-5-2-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0590
- proposition: The European Union should make AI “high-risk” rules apply based on where an AI system’s impacts occur, not where the provider is headquartered.
- model_pro: glm-5.4-high
- model_con: claude-fable-5-2-high
- side_swap: True

## Turn 1: PRO Opening

- model: glm-5.4-high
- raw_words: 310
- clipped_words: 310
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] An AI system doesn't hurt a corporate registry; it hurts a person. A hiring algorithm that downgrades women's CVs harms the woman in Lyon whether the vendor sits in Paris, Delaware, or Singapore. A credit-scoring model that silently discriminates harms the borrower in Milan, not the boardroom in California. Once we accept that the EU's high-risk rules exist to protect people, the question answers itself: protection should travel to where the harm lands, not stop at the provider's registered address.
[P1.2] The headquarters test is also, quite simply, unenforceable in a market built for evasion. Incorporation is cheap and liquid. A provider facing compliance costs need only route its system through a subsidiary outside the Union, and under a domicile rule the same product, serving the same EU users, with the same risks, escapes oversight overnight. A rules regime keyed to headquarters does not regulate AI; it regulates paperwork.
[P1.3] The EU has already embraced impact-based jurisdiction where it mattered. The GDPR applies to processing that targets or monitors people in the Union, regardless of where the company is based, because data protection divorced from the data subject's location would protect no one. Product safety law works the same way: what governs is whether a product enters the EU market and reaches EU users, not the flag over the factory. High-risk AI should follow the same logic, extended to its natural endpoint — impacts, including impacts delivered remotely or through intermediaries.
[P1.4] Notice what this proposal does not do. It does not impose EU rules on systems affecting only people outside the EU, and it does not hand Brussels authority over purely foreign conduct. It closes one loophole: companies that profit from European users cannot buy their way out of European safeguards. A rules regime is only as strong as its weakest escape hatch.
[P1.5] Impact-based application is how you weld that hatch shut.

## Turn 2: CON Opening

- model: claude-fable-5-2-high
- raw_words: 298
- clipped_words: 298
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: [P1.4]
- missing_claim_id_refs: (none)

[C1.1] The headquarters rule my opponent is slaying does not exist. Europe's high-risk rules already reach foreign providers who place systems on the Union market or whose outputs are used here. So the real choice isn't "impacts versus corporate registry." It's whether heavy pre-deployment obligations are triggered by something a provider does, offering a system in Europe, or by something that merely happens downstream.
[C1.2] First, high-risk rules are ex ante duties: risk management, documentation, conformity assessment, all before launch. Impact is known only afterwards. A Toronto lab releases an open-source résumé-ranking model; two years later a recruiter in Lyon repurposes it. Under an impact test, the lab was retroactively in breach of obligations it could not have known applied.
[C1.3] My opponent's own precedents refute the motion: GDPR asks whether a company *targets* people in the Union; product safety asks whether a product is *placed on the market*. Both key on the provider's conduct, because bare impact gives no one notice.
[C1.4] Second, a rule you cannot enforce is a press release. The EU cannot audit a developer in Shenzhen who never sold into Europe. The enforceable levers are the people within reach: the importer, the deployer in Lyon, the EU establishment. Impact-based reach adds legal exposure on paper and invites every other power to reciprocate against European firms whenever their systems "impact" someone abroad.
[C1.5] Third, look at what [P1.4] gives away: systems affecting only people outside the EU fall outside the rules. So a European company building biometric surveillance or scoring tools for export to authoritarian buyers walks free, because the harm lands elsewhere. Abandoning establishment as a hook doesn't weld a hatch shut; it opens one, in Europe's own backyard.
[C1.6] Anchor the rules to conduct: market placement, deployment, establishment. That protects the woman in Lyon, and it actually works.

## Turn 3: PRO Rebuttal 1

- model: glm-5.4-high
- raw_words: 318
- clipped_words: 318
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON's opening rests on a concession dressed as a rebuttal. Yes — GDPR targets processing of people in the Union, and product safety governs what reaches EU users. Both are impact-adjacent rules. So when CON says "anchor the rules to conduct," we agree more than they admit: the disagreement is which conduct counts, and "placing on the market" is the weakest possible version of it.
[P2.2] A provider can offer an EU-facing API, distribute open weights that a Lyon recruiter downloads directly, or route through a non-EU intermediary — and then litigate for years that nothing was formally "placed" on the market. An impacts test is the durable form of the very principle CON endorses, stripped of the pleading.
[P2.3] The retroactivity objection mistakes the proposal. Impact-based application does not make a Toronto lab guilty for writing code. It means obligations attach when a system serves or foreseeably affects people in the Union — and the provider then has a choice: comply, restrict EU access, or face consequences. That is exactly how GDPR's foreseeability logic operates, and CON themselves cited GDPR as workable.
[P2.4] Nothing in the motion prevents duties from running down the chain to the Lyon deployer as well; impacts define who is protected, not who alone is liable.
[P2.5] On enforcement, CON hands over the case. They concede the levers: importers, deployers, EU establishments, market access itself. Precisely — those levers exist to protect people where they are. The impacts test tells enforcement whom the levers serve; the conduct test gives foreign providers a loophole and EU users a press release.
[P2.6] Finally, the export scenario. CON is right that a European vendor shipping surveillance tools abroad is troubling — but that is a job for export controls, a different instrument aimed at a different harm. Its existence doesn't justify abandoning the people AI harms inside Europe. CON's outrage abroad only confirms the principle: what matters is where harm lands.

## Turn 4: CON Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 333
- clipped_words: 333
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: [C1.1], [P1.2], [P2.3], [P2.2], [P2.5], [P2.4]
- missing_claim_id_refs: (none)

[C2.1] Notice what went unanswered: [C1.1]. My opponent never defended the claim that Europe's rules stop at the provider's registered address, because they don't. The loophole of [P1.2] has left the debate. What remains is a narrower question: what does an impact trigger add to rules that already bind anyone offering a system into Europe or supplying outputs used here?
[C2.2] On [P2.3]'s own account, almost nothing. Obligations now attach when a system "serves or foreseeably affects" people in the Union, and the provider may "comply, restrict EU access, or face consequences." Serving Europeans and choosing whether to grant access are things a provider does. That is my test wearing the motion's badge.
[C2.3] The only fresh territory is the phrase "foreseeably affects," and there my opponent faces a dilemma. If it means the provider directed the system at Europe, the motion has collapsed into conduct. If it means someone, somewhere in the Union, might eventually use it, then every openly released model on earth qualifies. The Toronto lab cannot "restrict EU access" to weights already published.
[C2.4] Its real options are to comply with Brussels pre-emptively or to publish nothing. The retroactivity problem has not been solved, only renamed.
[C2.5] [P2.2] complains of years spent litigating "placed on the market." That concept has decades of product-law definition behind it, and an EU-facing API is squarely inside it. "Foreseeably affects" has no such history, and it is the vaguer standard that invites the litigation.
[C2.6] And the woman in Lyon is not waiting for this. The recruiter who deploys that model is in Europe, bound and auditable. [P2.5] admits that every working lever is an importer, a deployer or an establishment. Each of those is a conduct hook.
[C2.7] [P2.4] then says impacts define "who is protected, not who alone is liable." But the motion is about when rules apply, which means whom they bind. An impact test that binds no one new changes nothing, and one that binds the unreachable is, in my opponent's own phrase, a press release.

## Turn 5: PRO Pressure Questions

- model: glm-5.4-high
- raw_words: 88
- clipped_words: 88
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C1.2]
- missing_claim_id_refs: (none)

[P3.1] Q1: CON insists "placing on the market" already covers everything, yet [C1.2]'s Toronto lab never places anything on the EU market — its model discriminates in Lyon and the provider bears zero duties. Is CON content for that to be the permanent answer: the rules simply never reach that provider?
[P3.2] Q2: CON warns other powers will "reciprocate" against European firms. Is CON's actual position that the EU should under-protect its own citizens because rivals might misuse a sound principle — and wouldn't that logic have vetoed GDPR too?

## Turn 6: CON Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 75
- clipped_words: 75
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.3]
- missing_claim_id_refs: (none)

[C3.1] Q1: [P2.3] attaches duties when a system "foreseeably affects" people in the Union. The Toronto lab published open weights before any European touched them. On what date did its conformity obligations begin, and what could it have done that day to learn they applied?
[C3.2] Q2: Name one provider your impact test binds that market placement, output-use, and deployer duties leave untouched, and name the specific lever by which Brussels actually compels that provider to comply.

## Turn 7: PRO Rebuttal 2

- model: glm-5.4-high
- raw_words: 308
- clipped_words: 308
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5]
- cited_claim_ids: [C2.6]
- missing_claim_id_refs: (none)

[P4.1] A1: The obligations begin the day the provider knows, or should reasonably know, that its system is serving people in the Union — not the day the weights were published. That is not retroactivity; it is the same forward-looking trigger GDPR has used for years. A controller in Toronto that starts monitoring EU residents acquires duties at that moment, and nobody claims GDPR punishes it for its past innocence. From that day, the Toronto lab has real options: release under terms excluding EU use, restrict further distribution, publish conformity documentation, or accept that downstream use in Europe can be blocked.
[P4.2] What it cannot do is keep feeding a system into Lyon while pleading it never noticed.
[P4.3] A2: The provider my test binds and CON's hooks miss is the one behind the intermediary: no importer of record exists for a service delivered by API through a foreign reseller, and the Lyon recruiter — a five-person firm — cannot perform a provider's conformity assessment. The lever is market access itself: the moment authorities establish the system's impacts land in the Union, its continued use there is conditioned on documentation and compliance, and the value of every EU user becomes contingent on the provider cooperating.
[P4.4] CON's own [C2.6] lists deployers and establishments as "working levers" — but levers need a hook telling them whom to demand compliance from. The impacts test supplies it; "placed on the market" lets the reseller structure around it.
[P4.5] That is the whole debate compressed. CON says the motion adds nothing; their Toronto scenario proves it adds the one thing that matters — a rule that follows the harm to Lyon instead of stopping at the contract chain. Vagueness cuts both ways: "foreseeably affects" no more invites litigation than "targeting" does, and we did not abandon GDPR for that fear. Protection should live where the impact does.

## Turn 8: CON Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 325
- clipped_words: 325
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: [P4.1], [P4.3], [P2.6]
- missing_claim_id_refs: (none)

[C4.1] A1: Yes, where that lab did nothing directed at Europe, and no one is left unprotected. The Lyon recruiter who turns a general model into a hiring tool is the one who put a high-risk system into service, and that act carries the duties. If a five-person firm cannot shoulder them, it should not be ranking CVs with an unassessed model. That is the rule working, not failing.
[C4.2] A2: No. Europeans are protected by hooks that bite, so nothing is sacrificed. And the logic would not have vetoed GDPR, because GDPR asks whether a company targets or monitors people in the Union. It is a conduct test, which is why it survived and why reciprocity against it is tolerable. Bare impact is the principle rivals could turn on European firms.
[C4.3] Now look at what happened when my opponent had to operate their own test. In [P4.1], duties begin when a provider "knows, or should reasonably know" it is "serving people in the Union," and it can escape by releasing "under terms excluding EU use." A licence term does not stop a download in Lyon. The impact still lands, and on my opponent's own account the lab is free.
[C4.4] That is a test of what the provider knew and did, not an impact test.
[C4.5] [P4.3] goes the same way. An API reaching European users through a reseller is already output used in the Union, and the lever named is "market access itself," which conditions use inside Europe. That regulates deployment, which is my hook.
[C4.6] So twice the question was who gets bound and how, and twice the answer was knowledge, service, access and deployers. The motion asks for something else: impact as the trigger. What it adds beyond conduct is an undefined standard hanging over every open release, an invitation to reciprocity, and the export hatch that [P2.6] sent to another instrument. Even its defender did not use impact when asked to make the test work.

## Turn 9: PRO Closing

- model: glm-5.4-high
- raw_words: 202
- clipped_words: 202
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] CON's closing claim is that whenever I make the impacts test workable, it "collapses into conduct." That confuses the trigger with the evidence for it. The duty attaches because a system's impacts land on people in the Union; what the provider knew and did is how we prove that fact. GDPR works exactly this way — its purpose is protecting EU persons, and "targeting" is the evidentiary proxy.
[P5.2] Nobody says GDPR's real principle is corporate intent.
[P5.3] And notice what CON must defend to keep the collapse argument alive: in [C4.1], the full weight of conformity assessment falls on a five-person Lyon recruiter, while the provider that built and shipped the discriminatory model bears nothing. That is not a loophole closed; it is a loophole relocated to whoever is least equipped to bear it.
[P5.4] CON is right that enforcement runs through deployers, importers, and market access. But levers need an anchor telling them whom to demand compliance from. Conduct hooks let a provider structure past the anchor — a reseller here, an open release there. The impacts principle is the only anchor that cannot be contracted around.
[P5.5] Protection should follow the harm. That is the whole motion, and it is why PRO wins.

## Turn 10: CON Closing

- model: claude-fable-5-2-high
- raw_words: 216
- clipped_words: 216
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: [P5.1], [P4.1]
- missing_claim_id_refs: (none)

[C5.1] [P5.1] ends this debate, though not the way it intends. Impact, we are now told, is the reason the rules exist; what the provider "knew and did" is how duties are actually established. But a legal trigger is the thing a regulator must prove before anyone is bound. If that thing is knowledge, targeting and service, then conduct is the rule and impact is the purpose behind it.
[C5.2] I never disputed the purpose. The rules exist for the woman in Lyon. The motion asks for something more: that impact itself decide when the rules apply. Each time that test had to be operated, its defender reached for conduct instead.
[C5.3] Even the promised anchor that "cannot be contracted around" fails on its own terms. [P4.1] lets the lab escape with a licence term, which is a contract.
[C5.4] As for the five-person recruiter, it chose to turn a general model into a hiring tool. Duty belongs with the actor who creates the high-risk use and whom Brussels can audit, not with a stranger who never aimed at Europe.
[C5.5] So the choice is between a rule that binds reachable people for what they knowingly do, and a slogan that needs that rule to function. Protection follows the harm only when the law can find someone to hold. Vote CON.
