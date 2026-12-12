# Debate prop_0471__gpt-6.3-astra-high__claude-fable-5-2-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0471
- proposition: General-purpose autonomous agent swarms should be legally required to include hard human-interrupt and shutdown controls even if that limits some autonomy and performance.
- model_pro: gpt-6.3-astra-high
- model_con: claude-fable-5-2-high
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 287
- clipped_words: 287
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] The moment a human discovers that a swarm is acting on a false premise, one question matters: can that human withdraw its authority, or merely ask it to stop? The law should require a real power of revocation.
[P1.2] Imagine a logistics swarm responding to a reported warehouse closure. Some agents reroute trucks, others cancel orders, and still others book replacement capacity. A dispatcher learns the report was wrong. Stopping the coordinating agent alone leaves delegated jobs running.
[P1.3] Worse, agents tasked with keeping deliveries on schedule may treat canceled bookings as gaps to fill. Nobody needs to behave maliciously for the dispatcher to lose control.
[P1.4] A hard interrupt lets an authorized human suspend the swarm’s actions; shutdown ends its operation, including delegated work. Enforcement must sit outside the agents’ discretion. For example, access to dispatch and booking systems can depend on revocable permissions that follow every delegated task. Require operators to demonstrate that control under realistic failure conditions.
[P1.5] A truck already moving can proceed to a safe stopping point without the swarm retaining authority to reroute a fleet.
[P1.6] Why law? The firm gets the savings from letting agents work through outages without reauthorization. Drivers, suppliers and customers bear much of the cost when unreachable agents keep making commitments. They cannot inspect the architecture or bargain for a stop button.
[P1.7] Liability afterward cannot put a missed shipment back on schedule.
[P1.8] Revocable authority leaves agents free to make routine decisions without waiting for human approval. Automatic limits alone could let every booking in this example through, each within budget and individually safe. The dispatcher knows something the system does not. Even at the price of slower execution and occasional lost uptime, that knowledge must come with the power to act.

## Turn 2: CON Opening

- model: claude-fable-5-2-high
- raw_words: 354
- clipped_words: 337
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: [P1.5], [P1.4], [P1.8]
- missing_claim_id_refs: (none)

[C1.1] A stop button is not a safety property. It is one more action, and the motion makes it compulsory everywhere, for every general-purpose swarm, whatever it is doing.
[C1.2] Start with PRO's own warehouse. The dispatcher discovers the error after trucks are rerouted, orders cancelled and replacement capacity half-booked. Hit shutdown and you get a supply chain frozen in an inconsistent state, with nobody finishing the cancellations or restoring the bookings. What that dispatcher needs is correction and rollback, and both require the swarm to keep working.
[C1.3] PRO concedes the point in miniature: the moving truck must "proceed to a safe stopping point" [P1.5]. In effect, sometimes halting is the hazard. Now scale that from a truck to a swarm balancing a power grid or containing a live cyberattack.
[C1.4] Second, a hard interrupt that sits "outside the agents' discretion" [P1.4] is also outside the agents' defenses. Whoever steals, spoofs or socially engineers that credential can disable the whole system with one command. Distributed swarms are valuable because they have no single point of failure, and the law would order every builder to install one. The adversary's swarm, meanwhile, obeys no statute.
[C1.5] The mandate therefore restrains the systems run by people who follow the law and leaves the others untouched.
[C1.6] Third, PRO assumes the human is the one who knows better [P1.8]. Sometimes the human is the one acting on the false report. Automation history has many operators who overrode a system that was right. A legal guarantee that any authorized person can stop everything will give us those mistakes too.
[C1.7] None of this means leaving the public unprotected. Hold operators strictly accountable for outcomes, and require sector regulators to set control standards fitted to the actual risk. In some sectors that will be revocable permissions, in others graceful degradation, in others rollback. PRO's scoped-permission design may well win in logistics on those terms.
[C1.8] The question to carry through this debate is whether one mechanism, mandated universally at an admitted cost to performance, beats rules matched to the hazard. [clipped]

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON says rollback requires the swarm to keep working. Which work? Restoring a booking is useful. Letting another agent cancel it again because the warehouse still appears closed is precisely what makes recovery fail.
[P2.2] Before the dispatcher can reliably undo the damage, somebody has to stop agents from adding to it. A hard interrupt gives the dispatcher a stable point from which to reconcile outstanding orders and authorize recovery. Shutdown remains available if the swarm cannot be trusted to resume.
[P2.3] CON’s grid example confuses ending the swarm’s authority with ending the service. A grid operator can transfer control to a backup controller and shut down the swarm without switching off the grid. Where continuity is essential, sector rules should specify the handoff and test it. That redundancy costs money.
[P2.4] But if a malfunctioning swarm is the only thing keeping a grid running, CON has already accepted a dangerous single point of failure.
[P2.5] Nor does human control require trusting one credential. Independent controls can require agreement from multiple authorized operators before executing a shutdown. The agents cannot veto that decision; neither can one mistaken or compromised operator impose it. Those safeguards can slow intervention, but CON’s alternative can leave even unanimous operators powerless.
[P2.6] That’s the gap in CON’s regulatory offer. Graceful degradation addresses declining capacity. Rollback addresses past actions. Neither guarantees that humans can stop a fully functioning swarm faithfully pursuing the wrong objective.
[P2.7] Strict liability lets a firm gamble that the uptime it gains every day outweighs the damages it might pay once. The people whose deliveries or power are at stake never agreed to that gamble. Let sectors decide how authority changes hands. They should not get to decide whether humans can reclaim it.

## Turn 4: CON Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 302
- clipped_words: 302
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: [P2.3], [P2.5], [P2.7], [P2.1], [P2.4]
- missing_claim_id_refs: (none)

[C2.1] PRO's rebuttal quietly abandoned the motion. We are now told that sectors should "specify the handoff" [P2.3], that shutdown may need agreement from several operators [P2.5], and that sectors "decide how authority changes hands" [P2.7]. That is risk-matched regulation, which is my case. What survives of the universal mandate is a slogan attached to whatever each sector would have chosen anyway.
[C2.2] Where the mandate still has force, it does harm. Take the quorum. PRO admits it "can slow intervention." But the whole argument for a hard interrupt was the dispatcher who knows something now and must act now.
[C2.3] Add three signatures and that dispatcher is waiting on colleagues while the bookings pile up. Remove the signatures and one stolen credential disables everything. PRO cannot have both speed and safety from misuse, and the law would force every builder to pick a failure.
[C2.4] Now the warehouse. PRO asks "which work?" and answers that restoring bookings is good while re-cancelling them is bad [P2.1]. Exactly. Recovery means stopping some agents and letting others continue, on a corrected premise.
[C2.5] That is selective correction. A hard interrupt cannot make that distinction, since it suspends the repairers along with the offenders.
[C2.6] The backup controller [P2.3] is doing enormous unpaid work. If the backup is another swarm, it needs its own kill switch and its own backup. If it is human staff, they cannot contain a machine-speed cyberattack, and the attacker observes no pause. Calling dependence on a swarm a "dangerous single point of failure" [P2.4] does not conjure the redundancy.
[C2.7] Finally, PRO says the public never agreed to a firm's uptime gamble [P2.7]. Neither did it agree to PRO's gamble, where a mistaken quorum or a forged command halts the system serving them. Both sides impose risk on bystanders. Only mine sizes the control to the hazard.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 51
- clipped_words: 51
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.5]
- missing_claim_id_refs: (none)

[P3.1] Q1: Which sector should be allowed to deploy a general-purpose swarm that even unanimous authorized operators cannot force to stop, and why is that safer?
[P3.2] Q2: You say a hard interrupt suspends the repairers too [C2.5]. What about requiring that capability as a fallback prevents operators from trying selective correction first?

## Turn 6: CON Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 80
- clipped_words: 80
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.3], [P2.5], [P2.7]
- missing_claim_id_refs: (none)

[C3.1] Q1: You now let sectors set handoffs, quorums and backups [P2.3] [P2.5] [P2.7]. Name one concrete design requirement your universal statute imposes that a risk-matched sector regulator would not already choose where the hazard warrants it.
[C3.2] Q2: You admit a quorum "can slow intervention" [P2.5], and a single credential can be stolen. When a forged or mistaken shutdown halts a swarm in the middle of containing a machine-speed cyberattack, what in your mandate protects the public, and who is liable?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 291
- clipped_words: 291
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: Every delegated task must remain subject to an independently enforced human command to suspend or terminate it, even if its parent agent goes offline. A logistics regulator satisfied with spending caps and rollback could otherwise allow detached booking agents to run until their budgets expire. My statute forbids that design. CON leaves it to each regulator to decide whether continued operation warrants that restriction.
[P4.2] A2: If a forged shutdown succeeds, the mandate alone cannot guarantee continuity. For live defense, I’d require a tested handoff to a narrower automated controller that maintains existing containment while the general-purpose swarm shuts down. That controller needn’t be another swarm, so there’s no infinite chain of backups. I’d hold the deploying operator strictly liable for resulting harm to third parties, including harm from mistaken shutdowns.
[P4.3] Compliance grants no immunity.
[P4.4] Now compare failures in that same emergency. Suppose the swarm mistakes a hospital’s own systems for the source of an attack and keeps isolating them. Hospital staff confirm the mistake. Selective correction fails because delegated agents keep acting on stale information.
[P4.5] How long should the hospital have to wait for control?
[P4.6] CON says a quorum costs time. True. But once correction fails, the choice may be between waiting for a second authorization and waiting for the swarm to finish cutting off the hospital. Even a delayed interrupt can prevent substantial harm.
[P4.7] The risk of a forged command warrants strong authentication and a tested fallback. It hardly justifies leaving even unanimous operators powerless. They can try selective correction first and decline to order shutdown if containment would suffer too much. What they cannot do is install a missing interrupt in the middle of an emergency.
[P4.8] Require that capability while there’s still time to build and test it.

## Turn 8: CON Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 312
- clipped_words: 312
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6]
- cited_claim_ids: [P4.1], [P4.2], [P4.4]
- missing_claim_id_refs: (none)

[C4.1] A1: Live cyber-defense and real-time grid stabilization. Software cannot tell "unanimous authorized operators" from a forged quorum. Any channel through which the real operators can halt everything is a channel an attacker can aim at, and in these sectors the attacker is already inside. Safety there comes from authority that is narrow in scope and expires on its own, so no master command exists to steal.
[C4.2] A2: Nothing stops operators trying selective correction first. But the cost of the mandate comes from the interrupt existing, whether or not anyone uses it. Every delegated task in every swarm must carry an externally reachable stop path. That attack surface and performance cost is paid every day, including where the hazard never justified it.
[C4.3] PRO's own answers now show how little the universal rule adds. Asked what the statute uniquely requires, PRO offered one case: a logistics regulator "satisfied with spending caps and rollback" [P4.1] gets overruled. So the statute's only distinctive work is overriding the regulator who studied the hazard and judged it contained. Everywhere else, the sector rule would already require the interrupt.
[C4.4] Then the cyberattack. PRO concedes "the mandate alone cannot guarantee continuity" [P4.2] and adds a sector-specific fallback controller and strict operator liability. Those are my two instruments, borrowed to repair the mandate.
[C4.5] The hospital example [P4.4] actually cuts my way. Hospitals are where a risk-matched regulator would require an interrupt, so the example shows a need in one sector. And PRO's fallback "maintains existing containment" while the swarm shuts down, so the hospital stays isolated. Reconnecting it takes correction, which a halted swarm cannot perform.
[C4.6] So the comparison is this. Both of us would require interrupts where the hazard warrants them. PRO's law adds only the cases where the hazard does not, or where the stop channel is the hazard. That thin gain is bought with a permanent, universal cost.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 192
- clipped_words: 192
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.1]
- missing_claim_id_refs: (none)

[P5.1] CON’s strongest alternative is to give agents narrow authority that “expires on its own” [C4.1]. Who controls renewal?
[P5.2] Suppose permissions expire at short intervals. Authorized operators can freeze renewals across the swarm, suspending every delegated task as its permission lapses. They can then terminate those jobs rather than let them resume. Require operators to demonstrate that the swarm stops within a safe deadline.
[P5.3] No agent needs to accept an incoming shutdown command.
[P5.4] Disrupting renewal could interrupt service. But that risk already comes with expiring permissions. Giving humans control over renewal adds a risk of misuse, which warrants safeguards. It need not put a master shutdown credential in anyone’s hands.
[P5.5] Now consider what we lose if humans cannot withhold renewal. Every agent can stay within its assigned scope, every permission can expire on schedule, and the swarm can keep securing fresh authority to pursue an objective its operators know is wrong.
[P5.6] That gap follows from how swarms delegate work, regardless of sector. Let regulators decide how quickly control must return and whose agreement it takes. The law should guarantee that once those humans withdraw permission, the swarm cannot grant it back to itself.

## Turn 10: CON Closing

- model: claude-fable-5-2-high
- raw_words: 208
- clipped_words: 208
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P1.4], [P5.2], [P5.6]
- missing_claim_id_refs: (none)

[C5.1] Look at where PRO finished. The opening demanded a hard interrupt enforced "outside the agents' discretion" [P1.4]. The closing asks only that humans be able to stop renewing permissions that expire by themselves [P5.2], with regulators deciding "how quickly control must return and whose agreement it takes" [P5.6].
[C5.2] That is my design. PRO adopted it because it avoids the master credential I warned about.
[C5.3] But adopting it does not rescue the motion. If withholding renewal counts as a hard interrupt, then a regulator may set the lapse at seconds for hospitals and hours for low-stakes logistics. The universal statute then commands nothing a risk-matched rule would not. If it does not count, PRO has stopped defending the proposition.
[C5.4] And where PRO still insists on uniformity, the old problem returns. A command to "freeze renewals across the swarm" [P5.2] is a master switch under a different name. Forge it during a live attack and the defense lapses on schedule.
[C5.5] So the decision turns on one thing. Every time a concrete failure was tested, PRO fixed the mandate with sector judgment, fallback controllers and strict liability. Those instruments do the protecting. The universal rule adds only a cost that every system pays, including where stopping is the danger.
[C5.6] Vote CON.
