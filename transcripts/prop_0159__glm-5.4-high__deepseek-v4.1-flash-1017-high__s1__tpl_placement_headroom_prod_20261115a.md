# Debate prop_0159__glm-5.4-high__deepseek-v4.1-flash-1017-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0159
- proposition: Large-scale AI training data centers should be required to curtail power use during regional grid peaks rather than receive priority over other discretionary industrial loads.
- model_pro: glm-5.4-high
- model_con: deepseek-v4.1-flash-1017-high
- side_swap: True

## Turn 1: PRO Opening

- model: glm-5.4-high
- raw_words: 306
- clipped_words: 306
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A single large AI training campus can draw as much power as a small city, and unlike a hospital or a water treatment plant, almost nothing bad happens if it pauses for a few hours. Training runs checkpoint; jobs resume; the model arrives slightly later. That asymmetry — enormous consumption, near-zero cost of interruption — is the entire case for curtailment, and my opponent cannot escape it.
[P1.2] Grid peaks are the most expensive and dirtiest moments on an electric system. Operators fire up peaker plants, import power at spiked prices, and, in the worst cases, resort to rolling blackouts that hit homes and essential services indiscriminately. Curtailing interruptible loads at those moments is the cheapest reliability resource that exists: no new generation, no new transmission, just flexibility we already own but refuse to use. Utilities have run demand-response programs for decades on this exact logic, paying industrial facilities to stand down a handful of hours per year.
[P1.3] Data centers are the most ideal candidates ever offered to such a program.
[P1.4] Priority access inverts that logic. It says the newest, richest, most deferrible load on the grid should get firm power while older industries and ordinary ratepayers absorb scarcity through higher prices and higher risk. That is not neutrality; it is a subsidy paid by everyone else.
[P1.5] Nor does curtailment meaningfully threaten AI progress. Grid peaks are rare — a few dozen critical hours annually in most regions — and training schedules are planned weeks ahead. A lab that can orchestrate tens of thousands of GPUs can schedule around a peak forecast. The industry itself increasingly negotiates flexible arrangements because it knows its own interruptibility.
[P1.6] The choice is simple: either discretionary loads shoulder their share of grid stress, or everyone else shoulders it for them. Priority is a handout; curtailment is fairness. I defend the fair rule.

## Turn 2: CON Opening

- model: deepseek-v4.1-flash-1017-high
- raw_words: 280
- clipped_words: 280
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] PRO's case rests on a flattering word: priority. But the motion does not ask data centers to sign demand-response contracts; it singles them out for forced curtailment ahead of every other discretionary industrial load. That is not fairness; it is arbitrary. A grid peak is a scarcity problem, and scarcity is best handled by prices, reliability contracts, and technology-neutral rules—not by deciding that one industry's electricity is less worthy because it is new and visible.
[C1.2] The supposed asymmetry is overstated. A training run is not a light switch. Checkpointing, restarting, and rescheduling tens of thousands of accelerators carries real costs in idle capital, missed customer deadlines, and engineering risk. And peaks can arrive with little warning, so the rule may interrupt runs that are not cleanly checkpointable.
[C1.3] More important, a data center may already be the load paying for firm capacity, storage, or new transmission. If it is, curtailing it confiscates the reliability it paid for. If it is not, a contract can price that. The proposition skips the distinction and mandates curtailment regardless.
[C1.4] It also creates perverse incentives. A campus forced to curtail at peaks has less reason to co-locate with clean firm power or invest in on-site storage; it may simply run diesel backup or build elsewhere. And why AI rather than aluminum smelting, cement grinding, or commercial ice rinks? Those are discretionary too.
[C1.5] The principled rule is not "AI last" or "AI first"; it is that all large loads face the same scarcity price and can contract for firmness. PRO calls that priority a handout, but a mandate is the real handout—to every competitor that avoids the cost of flexibility by making AI the designated shock absorber.

## Turn 3: PRO Rebuttal 1

- model: glm-5.4-high
- raw_words: 292
- clipped_words: 292
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6]
- cited_claim_ids: [C1.4], [C1.2], [C1.3]
- missing_claim_id_refs: (none)

[P2.1] My opponent's strongest word is "arbitrary," so start there. Curtailing the largest, fastest-growing, most interruptible load during the handful of hours when the grid cannot serve everyone is not arbitrary — it is targeted. Aluminum smelters, cement grinders, and cold-storage facilities have participated in interruptible tariffs and demand-response programs for decades; many already do exactly what this motion asks. AI campuses are the conspicuous exception: gigawatt-scale loads arriving faster than grids can build supply, and my opponent's own [C1.4] concedes those other industries are discretionary too.
[P2.2] If everyone else already curtails, exempting the newcomer is the arbitrary rule, not the uniform one.
[P2.3] On [C1.2], checkpointing costs are real but trivial against the alternative. A few hours of idle accelerators is measured in money. A rolling blackout is measured in hospital backup systems, spoiled food, traffic chaos, and public safety. Weigh those honestly: the mandate does not eliminate cost, it moves cost from unconsenting households to a compensated, forewarned industrial operator that plans runs weeks ahead.
[P2.4] That is a better trade by any reasonable accounting.
[P2.5] The contract argument in [C1.3] fails on its own terms. Firm-service contracts presuppose scarce capacity to sell; when a regional peak arrives, capacity does not exist to honor every firm claim, which is why operators shed load. And in practice, data centers frequently sign long fixed-rate arrangements whose costs socialize across all ratepayers — the "same scarcity price" my opponent invokes is precisely what many AI campuses do not pay.
[P2.6] Finally, the perverse-incentive claim gets it backwards. A known curtailment obligation is the strongest possible spur to on-site storage, flexible scheduling, and clean firm power — that is why utilities structure demand-response this way. Without it, campuses free-ride. The motion restores the incentive my opponent says he wants.

## Turn 4: CON Rebuttal 1

- model: deepseek-v4.1-flash-1017-high
- raw_words: 280
- clipped_words: 280
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: [P2.1], [P2.3], [P2.5], [P2.6]
- missing_claim_id_refs: (none)

[C2.1] PRO's rebuttal actually concedes the central point. [P2.1] says aluminum and cold storage already curtail under interruptible tariffs. Exactly: they do so through voluntary, compensated, often opt-in arrangements—not because a statute declares them inferior to every other discretionary load. If those programs work, the fix is to enroll AI campuses in the same programs, with the same prices and contracts.
[C2.2] PRO instead defends a special rule that says AI training must stand down before a crypto campus, a batch-computing facility, or any other equally deferrable load. That is not "targeted"; it is arbitrary with a press release.
[C2.3] The cost comparison in [P2.3] is a false choice. Nobody on this side says let blackouts happen. The real comparison is a mandate versus scarcity pricing and reliability contracts that shed the cheapest megawatt first. A price spike or capacity auction can curtail AI when that is the least-cost option; a categorical rule curtails it even when another load could shed more cheaply, or when the campus has paid for firm service.
[C2.4] And the motion nowhere guarantees compensation—PRO's "compensated, forewarned operator" is an assumption, not text.
[C2.5] [P2.5] is a tariff critique, not a defense of the motion. If data centers are underpaying for firmness or socializing fixed costs, the remedy is cost-causation pricing, firm-service obligations, and enforcement—not making one industry the designated shock absorber. Fix the price, not the hierarchy.
[C2.6] Finally, [P2.6] proves too much. A known obligation can spur storage, but so can a credible scarcity price; a blunt curtailment mandate can equally spur diesel backup or relocation. If PRO wants flexibility, pay for it or price scarcity. The proposition singles out AI for coercion while leaving the actual market failure—mis-priced firmness—untouched.

## Turn 5: PRO Pressure Questions

- model: glm-5.4-high
- raw_words: 85
- clipped_words: 85
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: You say the fix is "enrolling AI campuses in the same programs" — but enrollment under your regime is voluntary. When a gigawatt-scale campus simply declines to enroll, what exactly stops it from consuming through the peak while every enrolled load stands down?
[P3.2] Q2: You insist scarcity pricing beats a rule because it curtails "the cheapest megawatt first." If a campus can outbid households and hospitals during a price spike, what in your system protects them — a price they cannot afford to pay?

## Turn 6: CON Pressure Questions

- model: deepseek-v4.1-flash-1017-high
- raw_words: 70
- clipped_words: 70
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: Your motion targets AI that receives "priority" over other discretionary loads—so name the actual priority rule: which tariff or contract gives an AI campus firm service that an aluminum smelter or crypto facility lacks?
[C3.2] Q2: If reliability should shed the cheapest megawatt first, why force AI to curtail even when an equally deferrable unenrolled load could shed more cheaply—and who compensates the campus for capacity it already paid for?

## Turn 7: PRO Rebuttal 2

- model: glm-5.4-high
- raw_words: 287
- clipped_words: 287
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5]
- cited_claim_ids: [P2.5], [C3.1], [C3.2]
- missing_claim_id_refs: (none)

[P4.1] A1: The priority need not be a named statute to be real. It is the de facto priority created when gigawatt-scale campuses sign long fixed-rate arrangements, get wheeled ahead of transmission queues, and draw straight through scarcity events while enrolled industrial loads stand down — the exact arrangements my own [P2.5] flagged and my opponent never denied, only relabeled. His [C3.1] asks me to name a tariff; the observable pattern is the answer. A campus consuming at full tilt during a peak while demand-response participants idle has priority in the only sense that matters: it gets the electrons.
[P4.2] A2: On [C3.2], two responses. First, compensation is compatible with the motion, not excluded by it — interruptible tariffs have compensated participants for decades, and nothing in "required to curtail" forbids payment. Second, the "cheapest megawatt first" logic fails precisely because it depends on enrollment. An unenrolled deferrable load never enters the auction, never reveals its price, and never curtails — so the "cheapest" shedding never happens.
[P4.3] My opponent's system sheds only among the willing, which is why the willing grow weary and the unwilling grow gigawatts.
[P4.4] That exchange exposes the fault line running through his whole case. Every CON remedy — scarcity pricing, contracts, capacity auctions — is voluntary at the point of entry, and a campus that declines to enter escapes it entirely. He answered my first pressure question with silence on that gap: no mechanism stops a decliner. The mandate is not a rejection of markets; it is the floor that makes markets honest, ensuring the largest deferrable load cannot opt out of the scarcity everyone else manages.
[P4.5] Rules against free-riding are how price systems survive. His order protects the free-rider; the motion protects the grid.

## Turn 8: CON Rebuttal 2

- model: deepseek-v4.1-flash-1017-high
- raw_words: 300
- clipped_words: 300
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: [P4.1], [P4.2]
- missing_claim_id_refs: (none)

[C4.1] A1: Nothing stops a decliner under a purely voluntary program—which is why I do not defend pure voluntarism. The free-rider problem is real, but the remedy is a symmetric default obligation on all large discretionary loads: either contract for firm capacity at cost-causation prices, or be interruptible under the same tariff. A campus that declines curtailment pays for the firmness it consumes; a crypto farm or smelter cannot opt out either. That closes PRO's gap without the motion's arbitrary AI-only hierarchy.
[C4.2] PRO's mandate is a floor for one industry, leaving every other decliner untouched.
[C4.3] A2: Essential services are not protected by making AI the designated shock absorber. They are protected by reliability standards, capacity adequacy, and regulated priority for hospitals and households—who are not bidding real-time industrial prices. If a campus outbids others during scarcity, it pays the scarcity price, and that money procures generation or imports; the lights stay on. If capacity cannot serve everyone, the system operator sheds contracted interruptible load, cheapest first.
[C4.4] PRO's rule short-circuits that comparison: it forces AI down even when another unenrolled load could shed more cheaply, and even when AI already paid for firm service.
[C4.5] These answers expose why CON still wins. PRO's case needs two things it cannot supply: a priority rule and a reason AI alone must be the shock absorber. [P4.1] admits priority is "de facto," an observable pattern, not an entitlement the motion corrects. [P4.2] admits compensation is compatible, not guaranteed.
[C4.6] And their answer to opt-out is to mandate the largest visible load, not to fix the market failure. The principled rule is universal: every large load faces the same scarcity price and firm-service obligation. That protects the grid from free-riders and protects hospitals through reliability, without confiscating paid-for capacity or substituting political hierarchy for least-cost dispatch. Vote CON.

## Turn 9: PRO Closing

- model: glm-5.4-high
- raw_words: 194
- clipped_words: 194
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.1], [C4.5]
- missing_claim_id_refs: (none)

[P5.1] The debate ends where CON's [C4.1] begins: "either contract for firm capacity, or be interruptible." That is mandatory curtailment for large discretionary loads — the motion's principle, conceded. What remains is only scope, and scope follows facts: AI training campuses are the load growing by gigawatts right now, the one arriving faster than any tariff reform, capacity auction, or transmission project can possibly catch up. CON's universal, symmetric, technology-neutral system is a decade-long construction project.
[P5.2] The grid peak is this summer.
[P5.3] Between a perfect framework that does not yet exist and a workable rule that does, the motion wins. It requires the sector creating the crunch to stand down during the handful of hours when the grid cannot serve everyone — with compensation fully compatible, as CON himself conceded in [C4.5].
[P5.4] CON calls this hierarchy. But triage during genuine scarcity is not politics; it is the oldest duty of grid operation. Refusing to name the largest deferrable load is not neutrality — it is a decision to let households and hospitals absorb scarcity instead. Every reform CON proposes can still happen; the mandate is simply the floor that stops the free-riding now.
[P5.5] Vote PRO.

## Turn 10: CON Closing

- model: deepseek-v4.1-flash-1017-high
- raw_words: 189
- clipped_words: 189
- claim_ids: [C5.1], [C5.2], [C5.3]
- cited_claim_ids: [P4.1], [C4.1]
- missing_claim_id_refs: (none)

[C5.1] Decide this on the one question PRO never answers: why AI alone? Their closing says the principle is mandatory curtailment for large discretionary loads and only "scope" remains. But scope is the motion. The motion does not create a symmetric obligation; it ranks AI below every other discretionary industrial load.
[C5.2] PRO's best defense is [P4.1]'s "de facto" priority—a pattern, not an entitlement. A campus drawing power during a peak is not proof it holds a legal priority over a smelter or crypto farm; it may simply be the load PRO noticed. If the real problem is free-riding, CON's [C4.1] answer is stronger: every large discretionary load either contracts for firm capacity at cost-causation prices or is interruptible under the same tariff. That closes the opt-out gap without confiscating paid-for firmness or letting an equally deferrable unenrolled load escape.
[C5.3] PRO's urgency does not rescue the mismatch: if the grid peak is this summer, the remedy is an emergency, technology-neutral curtailment rule—not a permanent statutory hierarchy that makes AI the designated shock absorber. The proposition's own asymmetry is its defeat. That is the decisive comparison, and it is why CON wins.
