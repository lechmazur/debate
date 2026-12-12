# Debate prop_0471__claude-fable-5-2-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0471
- proposition: General-purpose autonomous agent swarms should be legally required to include hard human-interrupt and shutdown controls even if that limits some autonomy and performance.
- model_pro: claude-fable-5-2-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-fable-5-2-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Every powerful machine we have ever tolerated at scale comes with a way to stop it. Factory robots have emergency stops. Trains have dead-man's switches. Stock exchanges have circuit breakers.
[P1.2] The question is whether general-purpose agent swarms, systems that act across open-ended domains, coordinate among themselves, and operate faster than any human can follow, should be the first exception. They should not.
[P1.3] First, swarms fail in ways nobody designed. Each agent can behave sensibly while the collective does something no one authorized: agents amplifying each other's errors, spawning subtasks, acquiring resources. We have seen the preview in automated trading, where interacting algorithms have erased enormous value within minutes, before any human understood why. When failure is emergent and runs at machine speed, you cannot predict your way to safety.
[P1.4] The only defense that works against errors you did not anticipate is the ability to halt.
[P1.5] Second, the law must require it because the market will not. Interrupt controls cost some performance, which is exactly why voluntary adoption fails: the developer who strips the off-switch ships a faster product, and the people harmed when it misfires are third parties who never signed anything. A cost borne by the builder to prevent harm borne by strangers is the textbook case for a mandate.
[P1.6] Third, the trade is lopsided. What we give up is bounded and marginal: some latency, some autonomy. What we keep is correctability, the precondition for fixing every other mistake. A swarm that can be stopped can be repaired, audited, and redeployed.
[P1.7] A swarm that cannot be stopped turns every bug into a potentially permanent one.
[P1.8] Opposing this means defending the claim that some general-purpose systems are so trustworthy no human should be able to stop them. Ask who has earned that trust.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] A stock exchange circuit breaker suspends trading. It need not shut down a single trading algorithm. PRO’s own example points to a better legal rule: put enforceable controls where the system can harm other people.
[C1.2] General-purpose describes the variety of tasks a swarm can tackle. It tells us remarkably little about its power over anyone else. Consider a swarm operating across independently owned university computers. Today it translates archives; tomorrow it models floods.
[C1.3] Each campus controls its own machines, grants computing time that expires automatically, restricts access to public data, and reviews results before release. No participant has authority to terminate the entire collaboration.
[C1.4] What does a mandatory shutdown add here? Give someone binding authority across campuses and a mistaken order can now disable every team at once. Require a quorum and you’ve reduced that risk by making emergency action slower. Count each campus’s existing right to disconnect instead, and you’ve conceded that the swarm itself can remain active despite a human demanding it stop.
[C1.5] Where the stakes are higher, regulate more aggressively. A swarm entrusted with payments should face independently enforced limits on aggregate transfers across all its agents, automatic freezes, and human approval for exceptions. Those limits work even if nobody anticipated how the agents would interact. A human who spots trouble after the money leaves cannot recover it by shutting down the swarm.
[C1.6] PRO’s argument about costs falling on strangers justifies compulsory safeguards. It doesn’t tell us which ones. Require operators to demonstrate under stress that they can contain harm within legally defined limits. Mandate human shutdown where necessary to meet those limits.
[C1.7] But making it compulsory everywhere creates a new power to disrupt systems even where it adds little protection. That power needs a safety justification of its own.

## Turn 3: PRO Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 328
- clipped_words: 328
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9], [P2.10]
- cited_claim_ids: [C1.6], [C1.1]
- missing_claim_id_refs: (none)

[P2.1] Notice how much CON has already given away. Safeguards should be compulsory. Shutdown should be mandated "where necessary." What remains is whether the off-switch is the default or something regulators add once a swarm is shown to be dangerous.
[P2.2] That is where CON loses.
[P2.3] CON's alternative in [C1.6] has operators demonstrate containment "within legally defined limits." Defined by whom, against which harms? Caps on transfers work because someone foresaw transfers as the channel. My argument was that swarms fail through channels nobody foresaw.
[P2.4] A stress test only certifies the failures you thought to test. And "general-purpose" defeats CON's own sorting scheme: the swarm classified as harmless while translating archives is, by definition, the one that can be doing something else tomorrow. You cannot tier risk by task for a system whose defining feature is that its tasks change.
[P2.5] Now the university example. Look at what actually makes it safe: computing grants that expire, campuses that can disconnect, humans who review before release. Those are human-held interrupt controls. CON built its best case out of the very thing it says should not be required.
[P2.6] The motion does not demand one person with one red button. It demands that accountable humans can reliably halt the system. Who holds that power, and by what quorum, is a design question for the statute and no reason to scrap it.
[P2.7] The feared cost is a mistaken halt. A wrongly paused flood model restarts in the morning. A wrongly unstoppable swarm does not offer that courtesy. One error is reversible and the other may not be.
[P2.8] On payments, CON says shutdown cannot recover money already gone. True. It stops the next transfer, and the thousand after it. CON's own "automatic freezes" are interrupts by another name.
[P2.9] Finally, the circuit breaker in [C1.1]. It halts the collective activity at the point of interaction. A swarm has no exchange standing outside it. The swarm is the venue.
[P2.10] That is why the stop must live inside it.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.6]
- missing_claim_id_refs: (none)

[C2.1] PRO calls my payment freeze an interrupt, then insists the stop must live inside the swarm. Follow the money. The bank can refuse every further transfer while the agents keep running, reconciling accounts and flagging errors. That stops “the next transfer, and the thousand after it” without shutting down the system.
[C2.2] The bank is precisely the outside institution PRO says doesn’t exist.
[C2.3] That distinction decides the university example too. If one campus withdraws its machines, the others can continue. If that satisfies PRO, the statute needn’t guarantee anyone can halt the swarm. If, as [P2.6] insists, humans must be able to “reliably halt the system,” then local controls don’t qualify.
[C2.4] PRO still owes us a justification for the extra power.
[C2.5] Here’s how regulators set the rule before deployment. Classify by permissions, not tasks. Require operators to demonstrate what resources agents can consume, whom they can contact and what they can change without approval. Deny access by default.
[C2.6] Switching from translation to flood modeling changes none of those permissions. Giving the swarm authority to issue evacuation alerts does, triggering fresh scrutiny before that authority takes effect.
[C2.7] Even an unforeseen strategy needs some way to affect the world. A boundary can block an unauthorized action without anyone recognizing the strategy. A human shutdown helps only if somebody notices trouble in time to act.
[C2.8] And consider PRO’s assurance that a flood model “restarts in the morning.” If emergency planners needed the forecast overnight, restarting cannot restore the lost warning time. PRO counts irreversible consequences when agents keep working and ignores them when agents stop. That’s why the law should require shutdown where the danger of continued operation warrants it, rather than presume that judgment holds across every deployment.

## Turn 5: PRO Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 79
- clipped_words: 79
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.7]
- missing_claim_id_refs: (none)

[P3.1] Q1: You say a boundary "can block an unauthorized action" [C2.7]. When a swarm causes harm using only permissions it was properly granted, through an interaction nobody tested, and humans do notice, who has the legal power to stop it?
[P3.2] Q2: Are the bank's freeze and each campus's disconnect legally required in your model? If yes, how is that not a mandated human interrupt? If no, what protects third parties when the swarm operates where no outside gatekeeper exists?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 61
- clipped_words: 61
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: Would the university swarm pass your legal test if every campus could immediately stop its own agents but no quorum could compel a dissenting campus to stop theirs?
[C3.2] Q2: If a bank can immediately revoke the swarm’s only means of affecting third parties, what harm could a human prevent by shutting down the remaining computation that revocation wouldn’t already prevent?

## Turn 7: PRO Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 325
- clipped_words: 325
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: [P2.6], [C2.7], [C2.8]
- missing_claim_id_refs: (none)

[P4.1] A1: Yes, provided coverage is complete. If every agent in the swarm sits under an accountable human who can stop it immediately, the statute is satisfied. I said in [P2.6] that who holds the power is a design question. What fails my test is the agent that answers to nobody.
[P4.2] A dissenting campus still holds its own switch, and it carries the liability for refusing to pull it.
[P4.3] A2: In that hypothetical, very little. But look at the word "only." A general-purpose swarm does not have a single door to the world. It has email, code, compute purchases, other agents, and whatever it is granted next month.
[P4.4] Your question works only for a system narrow enough to have one gatekeeper. And where it does work, the bank's revocation is itself a hard human interrupt.
[P4.5] Both questions build the same scene: a human who can cut the swarm off at once. CON cannot describe a safe swarm without one. The campus disconnects, the bank revokes, the regulator denies access by default. Every one of CON's safe cases has a human holding a stop.
[P4.6] So what divides us is whether the law guarantees that human or merely hopes one happens to be standing there. A bank freezes transfers to protect the bank. Nothing obliges it to exist, to watch, or to care about strangers downstream. A mandate turns that lucky gatekeeper into a legal certainty.
[P4.7] [C2.7] says a boundary can block an unauthorized action. The failure I described uses only authorized ones, combined in ways nobody tested. Against that, boundaries never help. A human stop helps whenever someone notices in time, and sometimes beats never.
[P4.8] On the overnight flood forecast in [C2.8], the motion requires that the brake exist. It does not require anyone to pull it. Planners who need the forecast keep it running. What CON must defend is a swarm where, once things go wrong, no one could stop it even if they chose to.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: [P4.7], [P4.3]
- missing_claim_id_refs: (none)

[C4.1] A1: The operator responsible for the affected channel has legal authority to suspend even properly granted permissions. If humans notice individually authorized payments collectively draining an account, the bank can freeze the entire stream. Nobody needs authority to stop the agents reconciling yesterday’s transactions.
[C4.2] A2: Yes, require the bank’s freeze. No, don’t require immediate campus disconnects where fixed resource limits and review before release suffice. Freezing payments is a mandated human interrupt of payments, not shutdown of the swarm. Where no outside gatekeeper exists and dangerous effects cannot otherwise be contained, require shutdown before deployment.
[C4.3] Here’s the case PRO says I cannot defend. The universities run their swarm in short, fixed batches on an isolated network. Agents communicate among themselves, but no commands enter and no results leave during a run. Computing time expires automatically.
[C4.4] Humans review results before release. Nobody can interrupt a batch once it starts.
[C4.5] If researchers discover halfway through that the agents are amplifying an error, they withhold the output and deny another run. Even if every agent acted within its permissions, the most they can waste is the remaining allocation. So much for the claim that boundaries “never help” [P4.7].
[C4.6] PRO would require the campuses to open a command path into that isolated environment or install an independent cutoff. What third-party injury justifies that expense? PRO already conceded that once external effects are blocked, shutting down computation adds “very little” [P4.3].
[C4.7] The reply that general-purpose agents have email and purchasing power simply assumes away the distinction between capability and authority. A swarm can tackle a thousand research questions without buying anything. Make operators prove containment before granting new powers. Don’t turn a case for protecting strangers into a legal obligation to rescue universities from wasting their own computing time.

## Turn 9: PRO Closing

- model: claude-fable-5-2-high
- raw_words: 191
- clipped_words: 191
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: [C4.3], [C4.2], [C4.1]
- missing_claim_id_refs: (none)

[P5.1] Look at where CON finished. To find a swarm that needs no human stop, CON had to seal it in a box: isolated network, nothing in, nothing out, compute that expires on its own, humans who refuse the next run [C4.3]. That is a swarm with no hands. The moment it gets hands, CON reaches for a human: "require the bank's freeze" [C4.2], let the operator "suspend even properly granted permissions" [C4.1], and where no gatekeeper exists, "require shutdown before deployment."
[P5.2] So the principle is conceded. Anything that can touch strangers must answer to a human who can stop it. What remains is the default, and that decides everything.
[P5.3] Under CON's rule, a regulator must correctly predict, in advance, which channels matter and which swarms are dangerous. When that prediction is wrong, and with emergent failures it will sometimes be wrong, nobody holds a brake. Under ours, the brake is already there. When our rule is wrong, a sealed university cluster carries a power cutoff it never uses.
[P5.4] One mistake costs a switch. The other costs the ability to correct every mistake that follows.
[P5.5] Guarantee the human. Don't hope for one.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 193
- clipped_words: 193
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] PRO’s closing turns on four words: “nobody holds a brake.” Suppose the regulator gets it wrong exactly as PRO fears. Every payment is authorized. Nobody anticipated how the agents would combine them. Whoever spots the pattern can still demand a freeze, because the law required that power before the first transfer.
[C5.2] The regulator never had to predict the pattern.
[C5.3] What if the agents try another channel? PRO has the default backwards. Every external permission starts denied. Operators must demonstrate how they’ll contain its effects before they get it.
[C5.4] If they can’t do that without a shutdown control, they don’t get permission without one. That puts the burden on operators to account for every channel, rather than asking regulators to guess which ones matter.
[C5.5] PRO prices the extra switch at almost nothing, then credits it with the entire value of having brakes. Look at what that switch actually adds. Once the bank freezes transfers, it lets someone stop reconciliation. Once researchers withhold flawed results, it lets someone save the remaining computing time.
[C5.6] Protecting strangers justifies giving humans enforceable power to stop the harm. It doesn’t justify making it illegal to let harmless work finish.
