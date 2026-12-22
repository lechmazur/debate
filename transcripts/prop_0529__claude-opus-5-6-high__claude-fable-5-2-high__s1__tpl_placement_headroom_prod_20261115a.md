# Debate prop_0529__claude-opus-5-6-high__claude-fable-5-2-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0529
- proposition: Countries should coordinate public compute and cloud access for academic researchers rather than leave frontier AI research capacity to large firms.
- model_pro: claude-opus-5-6-high
- model_con: claude-fable-5-2-high
- side_swap: True

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 315
- clipped_words: 315
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] When a handful of companies own the only machines capable of probing frontier AI, they also decide which questions get asked about it. That is the problem public compute solves.
[P1.2] Science depends on people who can check a claim without needing the claimant's permission. Today, an academic who wants to know why a large model deceives, fails in Swahili, or leaks private data typically works through a company's interface, on the company's terms, with a model that can be changed or withdrawn overnight. Training data stays hidden. Intermediate checkpoints stay hidden.
[P1.3] We would never accept drug safety research in which only manufacturers owned laboratories.
[P1.4] Firms are not villains here; they are firms. They fund what they can sell. Reproducibility studies, low-resource languages, negative results and unflattering safety findings benefit everyone and enrich almost no one. Markets reliably underprovide exactly that kind of knowledge, which is why governments fund basic science at all.
[P1.5] Why coordinate? Because compute is expensive, lumpy and quickly outdated. A single university cannot sustain a serious cluster, and many countries cannot either. Pooling spreads fixed costs, keeps machines busy, and lets a brilliant team in Nairobi or Tallinn compete on the quality of its proposal rather than the wealth of its host.
[P1.6] Coordinated buying also gives researchers bargaining power with cloud vendors that isolated labs lack.
[P1.7] This is proven institutional design. CERN pooled money for instruments no single European country would comfortably build alone. Europe's EuroHPC already shares supercomputers across borders, and the American NAIRR pilot has connected researchers with public and donated computing resources. The model exists; the task is to scale it.
[P1.8] Nor must public systems outspend the largest firms. They must be big enough to train open models, dissect them, and test corporate claims independently. The choice is between a frontier the public can examine and one it must take on trust. Countries should build the means to look.

## Turn 2: CON Opening

- model: claude-fable-5-2-high
- raw_words: 324
- clipped_words: 324
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: [P1.2], [P1.3], [P1.8]
- missing_claim_id_refs: (none)

[C1.1] Public compute buys machines. It does not buy the thing my opponent actually wants, which is the ability to look inside the systems that matter.
[C1.2] Take the examples in [P1.2]: why a deployed model deceives, fails in Swahili, or leaks private data. Those are questions about a company's model, with its weights, training data and checkpoints. A government supercomputer in Bologna answers none of them. You can own every GPU in Europe and still be locked out of the model a billion people use.
[C1.3] The fix for hidden checkpoints is mandated disclosure and auditor access, which is law and costs almost nothing in hardware. The drug analogy in [P1.3] proves my point: we do not make pharma safe by building state-owned drug factories; we compel firms to hand over their trial data.
[C1.4] Then comes the concession in [P1.8] that public systems need not match the largest firms. So frontier capacity stays with firms anyway. The motion promises an alternative to corporate control and delivers a second-tier cluster that studies second-tier models while the real frontier moves on.
[C1.5] It is also a poor purchase. CERN's collider serves for decades and has no commercial rival. AI chips are outclassed within a few years, and multinational procurement can take that long just to agree on siting, allocation rules and whose researchers go first. Worse, the money flows to the same chip designer and the same cloud vendors, so the plan subsidises the concentration it claims to fight.
[C1.6] Allocation by committee creates its own gatekeeper too. Panels reward established labs and safe proposals, so the team in Nairobi swaps a corporate terms-of-service for an intergovernmental queue.
[C1.7] Academia's edge has never been scale. It is ideas, critique and talent, much of which needs modest compute. Fund researchers flexibly, let them rent what they need, and legislate access to what firms build. That gives real scrutiny without states running an AI hardware race they have already conceded they will lose.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 320
- clipped_words: 320
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9]
- cited_claim_ids: [C1.3], [C1.2], [C1.4], [C1.5], [C1.7]
- missing_claim_id_refs: (none)

[P2.1] Suppose CON wins its disclosure law tomorrow. A company hands over the weights of a giant model. Now what does the professor run them on?
[P2.2] That question sinks [C1.3]. Disclosure "costs almost nothing in hardware" only if nobody intends to use what is disclosed. Probing a large model, retraining it, or testing whether a safety fix survives takes serious compute. A right to inspect without the means to inspect is a library card for a locked building.
[P2.3] Disclosure complements public compute; it cannot replace it.
[P2.4] Nor does the pharma analogy rescue CON. We do compel trial data, but we also publicly fund university laboratories and independent trials, because regulators reading company files is not the same as science. Nobody here proposes state drug factories. We propose laboratories.
[P2.5] [C1.2] also mistakes auditing for research. An audit can show that a model deceives. Learning why means training models under controlled variations: change the data, change the objective, compare the results. No firm's disclosure contains the experiments it never ran.
[P2.6] That answers the "second-tier" jibe in [C1.4]. Biologists learn about human disease from mice. Researchers can uncover mechanisms in open models below the largest commercial scale, then test them against corporate systems. Matching the biggest training budget was never the requirement; independent experimental capacity is.
[P2.7] On cost, [C1.5] attacks a caricature. The motion covers cloud access as well as hardware, so countries can mix shared machines with rented capacity as chips age. And if suppliers are concentrated, that is a reason to bargain together, not to send each lab in alone.
[P2.8] Then look at [C1.7]: "Fund researchers flexibly, let them rent what they need." That is publicly funded cloud access, minus the coordination that lowers its price and opens it to poorer countries. CON fears Nairobi waiting in a queue. Its alternative leaves Nairobi with whatever its national budget can rent.
[P2.9] A queue can be reformed; an unaffordable bill simply ends the research.

## Turn 4: CON Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.1], [P2.6], [P2.7], [P2.5], [C1.7], [P2.8], [P2.9]
- missing_claim_id_refs: (none)

[C2.1] "Now what does the professor run them on?" [P2.1] The firm's own machines. Any serious disclosure regime grants auditors access inside the company's secured environment, at the company's expense, because no firm ships frontier weights to an outside multinational cluster. And interrogating an existing model costs a small fraction of training one; that is rentable.
[C2.2] The locked building opens with a legal key, not a second building.
[C2.3] Notice how far PRO has retreated. In [P2.6] the research that matters happens on "mice": open models below commercial scale. In [P2.7] the hardware dissolves into "rented capacity." The experiments in [P2.5], vary the data, vary the objective, compare, are run on smaller models with rented cloud.
[C2.4] That is my position in [C1.7]. PRO has abandoned the frontier and the machines, and what remains is a single word: coordination.
[C2.5] So test that word. PRO says it lowers prices and rescues Nairobi [P2.8]. Coordination creates no money. Every hour of compute is paid for by some treasury, and consortia allocate in the shadow of who paid: contributors expect returns.
[C2.6] Kenya gets whatever richer members choose to concede, after the administrators take their share. A grant in a researcher's hand is portable and spendable on whichever vendor is cheapest this quarter. A consortium contract fixes the vendor for years, which hands suppliers leverage rather than taking it.
[C2.7] "A queue can be reformed; an unaffordable bill simply ends the research" [P2.9]. But the bill is identical either way; only the queue is new.
[C2.8] Both sides fund academics. Both sides accept firms keep the frontier. PRO adds an intergovernmental body between the researcher and the compute, and must show that body earns more than it costs. Its evidence so far is a discount it hopes for and a mouse it could have rented.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 90
- clipped_words: 90
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.1], [C2.7]
- missing_claim_id_refs: (none)

[P3.1] Q1: Under [C2.1], researchers work inside the firm's own secured environment, on the firm's machines, at the firm's expense. When a team wants to retrain the model to test an embarrassing hypothesis the company disputes, who controls the hardware, the queue and the logs, and how is that independent science?
[P3.2] Q2: You say "the bill is identical either way" [C2.7], yet your remedy is flexible grants. Which treasury funds the Nairobi team's grant, and why would a lone lab renting at list price pay no more than countries buying together?

## Turn 6: CON Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 75
- clipped_words: 75
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P1.8], [P2.6], [P2.7]
- missing_claim_id_refs: (none)

[C3.1] Q1: You concede public systems need not match the largest firms [P1.8], and that the decisive experiments run on "mice" [P2.6] using "rented capacity" [P2.7]. What frontier capacity, specifically, does your plan actually take out of large firms' hands?
[C3.2] Q2: In your pooled consortium, Kenya contributes a sliver of the budget. What binding rule gives the Nairobi team more compute hours than Kenya paid for, and why would the treasuries funding the rest accept it?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 317
- clipped_words: 317
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9], [P4.10]
- cited_claim_ids: [C2.8], [C2.7], [C2.1]
- missing_claim_id_refs: (none)

[P4.1] A1: The monopoly on asking. The motion concerns frontier AI *research* capacity, not market leadership. My plan takes away firms' exclusive power to decide which large-scale experiments happen: training open models under controlled variations, retraining them, and publishing the result without permission. "Mice" are smaller than the biggest commercial systems, but they are not laptop-sized.
[P4.2] Serious training runs need many chips, tightly connected, for weeks. A scattered grant rarely buys that; a shared allocation can.
[P4.3] A2: A founding rule reserving a fixed share of hours for open, merit-reviewed proposals, regardless of the applicant's national contribution. Contributors keep the remainder. Treasuries already accept this logic: European research funds award competitive grants on excellence rather than guaranteeing each country its money back, and CERN hosts scientists from non-member states. They accept it because published findings cross borders.
[P4.4] If Nairobi's team discovers why safety training fails in Swahili, every country deploying that model benefits.
[P4.5] Those answers expose what [C2.8] misses. It calls coordination an extra body between researcher and compute. But coordination is what turns many small budgets into one large experiment. Ten labs with ten modest grants can run ten modest studies.
[P4.6] Pooled, they can take turns running the study none could attempt alone. So the bill is not "identical either way" [C2.7]: idle time falls, bargaining power rises, and the same money reaches a different class of science.
[P4.7] Vendor lock-in is a contract-design problem. Countries can buy in shorter terms from several suppliers, an option a lone lab has little leverage to demand.
[P4.8] Now compare the gatekeepers. Under [C2.1], the deepest work happens inside the company's building, on the company's machines. That may suit an audit. It cannot sustain a research field whose findings may embarrass the host.
[P4.9] A public panel can be slow or cautious, but it has published rules, appeals, and no product to protect.
[P4.10] CON offers researchers a visitor's badge. Coordination gives them a laboratory.

## Turn 8: CON Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 318
- clipped_words: 318
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: [P2.6], [P4.3], [P4.5], [P4.1], [P4.7]
- missing_claim_id_refs: (none)

[C4.1] A1: The firm owns the hardware; the statute owns the terms. Regulators set the queue, hold the logs and guarantee publication rights, exactly as financial auditors and drug inspectors work on premises they do not control. And the "embarrassing hypothesis" that needs retraining? By your own account in [P2.6] that happens on open models, and no company can veto a rented training run.
[C4.2] Legal access covers proprietary systems and rented compute covers independent experiments. Neither track needs a consortium.
[C4.3] A2: The same treasuries and funders that would pay for your "fixed share of hours" in [P4.3]. That answer admitted the Nairobi rescue is a transfer from richer members, not a product of pooling. A transfer can arrive as a grant, portable and spendable now, instead of as hours rationed by a panel. On price, a lone lab may pay somewhat more per hour.
[C4.4] But a funder can negotiate academic rates without also deciding who computes when. You have bundled a purchasing discount with an allocation bureaucracy, and only the first is worth having.
[C4.5] Look at what [P4.5] actually describes: ten labs "take turns" running one big study. That means nine labs wait. Nothing was multiplied, because the money was concentrated on one project, and any funder can do that today by writing one large grant. The scale you claim for coordination comes from grant size.
[C4.6] The "monopoly on asking" [P4.1] fails for the same reason. No firm holds a monopoly on training open, mid-sized models on rented cloud. The only monopoly firms hold is over their own frontier systems, and your plan leaves it untouched. Only law reaches it.
[C4.7] So the motion's promise, capacity "rather than" left to large firms, has shrunk to a buying club with a committee attached, whose lock-in you now call "a contract-design problem" [P4.7]. My side delivers the same experiments without the queue, and the only key that opens the building that matters.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 210
- clipped_words: 210
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6], [P5.7]
- cited_claim_ids: [C4.4], [C4.3], [C4.5], [C4.1]
- missing_claim_id_refs: (none)

[P5.1] Watch what CON's alternative needed in order to survive. To match the price, a funder must negotiate academic rates for everyone [C4.4]. To include Nairobi, richer treasuries must pay across borders [C4.3]. To reach serious scale, someone must write one very large grant and choose who gets it [C4.5].
[P5.2] To open company systems, regulators must "set the queue" [C4.1].
[P5.3] Shared purchasing, cross-border funding, merit selection, a public queue: that is countries coordinating public compute and cloud access. CON has rebuilt the motion piece by piece and objected only to its name.
[P5.4] Yes, nine labs wait while one runs. That is how telescopes work, and nobody concludes that astronomers should each buy a smaller lens. Waiting for a turn at a serious experiment beats never having one.
[P5.5] And yes, firms will keep their own systems. The motion asks who holds the capacity to do frontier research. Law can compel a company to answer questions about what it built. It cannot supply the independent experiments that tell us which questions to ask, or whether the answers are true.
[P5.6] A legal key still needs scientists who have learned, on machines no company controls, what to look for inside.
[P5.7] Disclosure lets the public read the firm's notebook. Public compute lets it keep its own.

## Turn 10: CON Closing

- model: claude-fable-5-2-high
- raw_words: 197
- clipped_words: 197
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: [P5.5], [P5.3], [P5.4]
- missing_claim_id_refs: (none)

[C5.1] Ask what changes at the frontier the day PRO's consortium opens. Nothing. Firms "will keep their own systems" [P5.5]. The models a billion people use stay as closed as before, and PRO's researchers study mice on rented cloud, which they can do this afternoon.
[C5.2] The motion promised capacity "rather than" left to large firms. It delivers a purchasing arrangement beside them.
[C5.3] PRO says I rebuilt its plan [P5.3]. No. A grant is not a consortium; a statute compelling access is not a supercomputer; a regulator enforcing audit rights is not a committee rationing hours. Money in a researcher's hand and law on a company's door are the opposite of an intergovernmental body standing between scientist and machine.
[C5.4] The telescope in [P5.4] shows why. Astronomers queue because nobody rents out telescopes by the hour. Compute is rented by the hour, by anyone, today. Queueing for a commodity is a cost with no instrument at the end of it.
[C5.5] So weigh what each side adds. PRO adds a queue to experiments already possible. I add the one thing currently impossible: a legal right to enter the building that matters. Spend political capital on the key, not the waiting room.
