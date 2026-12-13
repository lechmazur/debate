# Debate prop_0159__deepseek-v4.1-flash-1017-high__glm-5.4-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0159
- proposition: Large-scale AI training data centers should be required to curtail power use during regional grid peaks rather than receive priority over other discretionary industrial loads.
- model_pro: deepseek-v4.1-flash-1017-high
- model_con: glm-5.4-high
- side_swap: False

## Turn 1: PRO Opening

- model: deepseek-v4.1-flash-1017-high
- raw_words: 297
- clipped_words: 297
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] At a regional grid peak, the scarce good is not electricity in general; it is firm capacity for a few hours. The question is who steps aside first when demand threatens reliability. Large AI training campuses are textbook candidates: their workload is batch, interruptible, and increasingly checkpointed, so a pause costs time and scheduling inconvenience, not safety or irreversible damage. A cement kiln, a food-processing line, or a factory running a continuous process may face real restart costs; a training run can resume from its last checkpoint.
[P1.2] When the grid operator needs relief, the flexible load should flex.
[P1.3] Priority is also a hidden subsidy. If AI campuses keep running through peaks while other discretionary industrial customers curtail, everyone else pays for the reserve capacity, peaker plants, and transmission needed to protect that priority. Peak power is the most expensive and often the dirtiest electricity on the system. Handing AI data centers first claim on it converts a private scheduling preference into a public reliability burden.
[P1.4] Capital intensity is not social priority: a large investment does not create a right to make everyone else absorb the risk. The proposition does not ask data centers to vanish or to outrank hospitals; it asks them to stand in line with other discretionary loads, not ahead of them.
[P1.5] And this is not hypothetical. Grid operators already run demand-response programs in which large customers curtail for short windows. AI training is unusually suited to that model: jobs can be queued, shifted geographically, or run at lower power. The cost of that flexibility is modest; the cost of protecting inflexibility is borne by households and smaller firms.
[P1.6] Reliability is a shared service, not a loyalty program for the largest customer. During peaks, the load that can move should move first—and AI training can.

## Turn 2: CON Opening

- model: glm-5.4-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The proposition attacks a strawman. Nobody is proposing that AI campuses hold a loyalty card over hospitals or households. The real choice is between rigid, one-size-fits-all curtailment mandates and the flexible, contractual arrangements grids already use—and the mandate loses that comparison on every axis.
[C1.2] First, the mandate is economically blunt. Grid peaks are local and temporal: they occur on specific feeders, in specific hours, driven by weather and transmission constraints. A standing rule that "large AI training centers curtail during regional peaks" ignores that heterogeneity, curtailing facilities that sit behind uncongested lines or that brought their own generation, while doing nothing about the loads that actually stress the constraint. Grid operators need targeted tools—interruptible tariffs, capacity contracts, real-time pricing—not a statutory sledgehammer.
[C1.3] Second, PRO mischaracterizes the financial flow. Large data centers are not free riders on reserve capacity. They pay demand charges, fund interconnection upgrades, and frequently contract new generation—renewables, storage, sometimes behind-the-meter power—that would not otherwise exist in that region. Utilities have competed to attract these loads precisely because their steady off-peak consumption improves system economics.
[C1.4] Calling their power use a "hidden subsidy" gets the ledger backwards.
[C1.5] Third, the "just resume from a checkpoint" story understates real costs. Large training runs span tens of thousands of chips; pausing mid-run wastes compute, and restarting a synchronized distributed job can burn hours of expensive, already-paid-for capacity. A grid that treats that as trivial is really choosing to burn money—much of it private investment in productive capacity—for symbolic fairness.
[C1.6] The right frame is payment, not priority: anyone who can curtail should be compensated to do so through demand-response markets, which already exist and already work. Mandates don't improve on that; they just replace prices with politics, and every large industrial customer—AI or otherwise—ends up worse off.

## Turn 3: PRO Rebuttal 1

- model: deepseek-v4.1-flash-1017-high
- raw_words: 299
- clipped_words: 299
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6]
- cited_claim_ids: [C1.2], [C1.6]
- missing_claim_id_refs: (none)

[P2.1] CON's case depends on a false contrast: targeted markets versus a "statutory sledgehammer" [C1.2]. But the proposition doesn't specify the instrument; it specifies the default obligation. A grid operator can call a peak event on constrained feeders and use existing interruptible tariffs. The question is whether an AI campus has a standing claim to keep running while other discretionary loads are asked to move.
[P2.2] CON never defends that claim; it just says contracts are better. Fine—write the contract so AI is interruptible, not firm. That is the proposition.
[P2.3] Second, "payment, not priority" [C1.6] is a slogan, not an answer. Payment and priority are different dimensions. Demand charges and interconnection upgrades pay for capacity and connection; they do not pay households for the reliability risk of protecting AI load when the system is short. If AI is compensated for curtailment, PRO wins: it still curtails.
[P2.4] If it instead receives firm priority, someone else absorbs the scarcity. CON's own preferred demand-response market only works if large loads agree to be interruptible—exactly the requirement.
[P2.5] Third, their cost story proves too much. Pausing a distributed training job is expensive, but it is scheduled, checkpointed, and recoverable; a food line or continuous process may spoil product or damage equipment. And self-generation is a red herring: a campus with behind-the-meter supply isn't drawing the scarce grid capacity, so the obligation doesn't bite. For grid-served load, a few peak hours of delay is precisely the kind of cost that should be priced and compensated, not converted into permanent priority over everyone else.
[P2.6] The decisive comparison is simple: under CON, the flexible load keeps its place and the less flexible load moves. Under PRO, the load that can move moves first, with compensation if we choose. Reliability should not be allocated by who has the largest contract.

## Turn 4: CON Rebuttal 1

- model: glm-5.4-high
- raw_words: 314
- clipped_words: 314
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: [P2.1], [P2.5]
- missing_claim_id_refs: (none)

[C2.1] PRO's rebuttal quietly abandons the proposition to save it. The motion says AI training data centers "should be required to curtail." PRO now tells us it "doesn't specify the instrument" and could mean existing interruptible tariffs [P2.1]. But interruptible tariffs already exist, and data centers already sign them voluntarily.
[C2.2] If the motion merely restates what markets already do, it does nothing. If it does something, what it does is single out one industry for a mandatory obligation that no other discretionary load faces. PRO cannot have it both ways: the mandate is either redundant or discriminatory.
[C2.3] PRO concedes the mechanism that decides this debate in [P2.5]: "a few peak hours of delay is precisely the kind of cost that should be priced and compensated." That is CON's entire case. Priced and compensated means a market where the grid operator buys curtailment from whoever offers it cheapest—maybe the AI campus, maybe a cold storage warehouse, maybe an aluminum smelter. A standing requirement on AI campuses bypasses that comparison and forces curtailment from the mandated class even when another resource would relieve the constraint for less.
[C2.4] That is not fairness; it is expensive symbolism. PRO's own sentence explains why the requirement, as opposed to the market, is wrong.
[C2.5] On priority: CON never claimed AI holds a right to run through every peak. The claim is that allocation should run through price and contract, where a campus that values continuity pays for firm service and one that values flexibility sells it. That system answers "who steps aside" better than a statutory answer fixed in advance, because it adapts to which feeder is constrained, which hour, and which load can actually move.
[C2.6] The clash is now clear. PRO wants a rule; CON wants the price signal PRO himself endorses. When your opponent's rebuttal ends by demanding the compensation your side already supports, the requirement has lost its purpose.

## Turn 5: PRO Pressure Questions

- model: deepseek-v4.1-flash-1017-high
- raw_words: 76
- clipped_words: 76
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.1], [C2.3]
- missing_claim_id_refs: (none)

[P3.1] Q1: You call the mandate redundant because interruptible tariffs exist [C2.1]. When an AI campus declines to enroll and a peak threatens reliability, does it keep power while other discretionary industrial loads curtail—yes or no?
[P3.2] Q2: Your market answer requires the AI campus to offer curtailment [C2.3]. If it instead buys firm service and the grid is short, who absorbs the shortfall—households or a less flexible plant—and why is that not the priority the motion forbids?

## Turn 6: CON Pressure Questions

- model: glm-5.4-high
- raw_words: 88
- clipped_words: 88
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.6]
- missing_claim_id_refs: (none)

[C3.1] Q1: Your principle is that "the load that can move moves first" [P2.6]. If that's the rule, why does the motion name only AI training centers instead of all flexible loads, including cold storage, smelters, and campuses that bought firm service? What justifies the industry-specific target?
[C3.2] Q2: If a peak hour arrives and an aluminum smeller offers curtailment at half the price an AI campus would demand, does your requirement still force the AI campus to curtail—and if not, isn't the market, not the mandate, doing the work?

## Turn 7: PRO Rebuttal 2

- model: deepseek-v4.1-flash-1017-high
- raw_words: 282
- clipped_words: 282
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: [C2.1]
- missing_claim_id_refs: (none)

[P4.1] A1: Naming AI training centers is not an arbitrary exception; it targets the load class combining scale, concentration, and genuinely batch interruptibility. A regional peak can be driven by a handful of gigawatt-scale campuses, so requiring that class to be interruptible is administrable and addresses the marginal risk. The motion sets a default for that class; it does not forbid extending the same obligation to cold storage or smelters. CON's objection is underinclusion, not that AI should retain priority.
[P4.2] Underinclusion is a drafting problem; priority is the harm.
[P4.3] A2: No—the requirement does not make AI the mandatory first curtailment or forbid the operator from curtailing the smelter when that relieves the constraint more cheaply. It removes AI's standing claim to run through a peak while others move. If the smelter curtails at half the price, use it; AI's obligation remains as fallback capacity and as a bar on firm-service priority. CON's question assumes mandate equals dispatch order.
[P4.4] It does not. A fire code requiring sprinklers does not forbid cheaper fire suppression; it sets a floor.
[P4.5] That is why CON still loses. Its market answer requires the AI campus not to hold priority when the grid is short, but [C2.1]'s voluntary tariffs let it decline to enroll. If it buys firm service instead, someone else absorbs the shortfall—the very priority the motion forbids. CON never identifies that someone except by hoping the market avoids the question.
[P4.6] PRO's mandate converts a private refusal into shared reliability. Compensation can be layered on top; targeting can be refined. Neither rescues voluntarism. The choice is whether AI's flexibility is an option it sells or an obligation it cannot waive.
[P4.7] At a peak, only the latter protects households.

## Turn 8: CON Rebuttal 2

- model: glm-5.4-high
- raw_words: 321
- clipped_words: 321
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P4.3], [P4.4], [P4.2]
- missing_claim_id_refs: (none)

[C4.1] A1: No. A campus that declines interruptible tariffs still faces the same emergency authority every grid operator holds: when reliability is genuinely threatened, firm service itself can be interrupted, in order of criticality, under published protocols. What it buys by paying for firm service is not immunity; it is a contract price that funds the reserve capacity and peakers protecting everyone. That payment is the opposite of a free ride.
[C4.2] A2: The shortfall is absorbed first by the loads that sold curtailment and were paid to stand ready—compensated, voluntary, and already enrolled. Genuine emergencies beyond that are handled by emergency protocols that can reach any load, AI included. What CON rejects is a standing rule that pre-assigns sacrifice to one industry regardless of price, location, or who can relieve the constraint cheapest.
[C4.3] Now look at what PRO conceded in [P4.3]: if the smelter curtails at half the price, "use it." Then the market, not the mandate, is doing every bit of reliability work. PRO's retreat is that AI remains "fallback capacity"—but fallback that is never called is symbolism, and fallback called despite a cheaper alternative is exactly the waste CON identified. The sprinkler analogy [P4.4] fails on its own terms: fire codes apply to every comparable building, while this motion names one industry and lets every other flexible load—including campuses' industrial neighbors—off the hook.
[C4.4] PRO calls that a "drafting problem" [P4.2]; it is the motion. We are debating the proposition as written, and as written it is either redundant with existing tariffs or discriminatory among discretionary loads.
[C4.5] The final comparison: under CON's system, curtailment goes to whoever relieves the constraint at lowest cost, paid for out of the capacity revenues firm customers already provide. Under PRO, one named industry carries a mandatory burden that PRO admits need not even be dispatched first. Reliability is protected by flexible contracts and emergency authority—both of which exist today—while the mandate adds politics, not megawatts.

## Turn 9: PRO Closing

- model: deepseek-v4.1-flash-1017-high
- raw_words: 197
- clipped_words: 197
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] The debate comes down to whether AI’s flexibility is optional until the lights flicker. CON’s answer is emergency authority plus voluntary markets. But emergency authority is not a peak-management rule; it is the last resort after reliability is already at risk. And voluntary enrollment means the campus can decline, buy firm service, and leave the operator choosing between a food plant with spoilage costs and an emergency order.
[P5.2] That is precisely the priority the motion forbids—not a formal loyalty card, but a default claim on scarce firm capacity.
[P5.3] CON says firm service pays for reserves. Maybe so. Payment can coexist with an obligation to curtail; compensation can be layered on. What payment cannot do is answer who moves first when the peak arrives and the campus has waived interruptibility.
[P5.4] PRO’s rule makes the answer non-waivable: the batch load that can checkpoint cannot stand ahead of less flexible discretionary loads.
[P5.5] CON’s market may dispatch cheaper curtailment first; PRO permits that. The mandate is a floor, not a dispatch order. But a floor matters exactly when voluntarism fails. That is the one reason to decide this: reliability should not depend on the largest flexible load choosing to be flexible.

## Turn 10: CON Closing

- model: glm-5.4-high
- raw_words: 198
- clipped_words: 198
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: [P5.5]
- missing_claim_id_refs: (none)

[C5.1] PRO's closing rests on one image: a campus waives interruptibility, and the operator is left helpless. That image is false. Grid operators are never helpless—they hold emergency authority over every load, firm or not, ordered by criticality under published protocols. What the campus's firm-service payment adds is not immunity; it is the revenue that funds the reserves and peakers standing behind that authority.
[C5.2] Voluntarism does not leave a gap; it finances the safety net.
[C5.3] Then ask what the mandate actually does in PRO's own final framing: "a floor, not a dispatch order" [P5.5]. A floor that PRO admits should yield whenever cheaper curtailment is available is either never called—pure symbolism—or called despite a cheaper alternative, which is waste by definition. Either way, it adds politics, not megawatts.
[C5.4] And note what it costs: a rule naming one industry, exempting every other flexible load, in a system where reliability already flows from compensated contracts and emergency power. If the campus can buy firm service today, the mandate changes nothing real; if it cannot, PRO must explain why AI alone carries the burden.
[C5.5] The motion is redundant or discriminatory. Redundant rules should be struck; discriminatory ones must be. Decide against it.
