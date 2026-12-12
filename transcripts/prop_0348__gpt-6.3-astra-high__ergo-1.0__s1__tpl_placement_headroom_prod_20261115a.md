# Debate prop_0348__gpt-6.3-astra-high__ergo-1.0__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0348
- proposition: Health systems should let patients use approved AI symptom-checking and triage tools as a front door to routine care rather than discourage them.
- model_pro: gpt-6.3-astra-high
- model_con: ergo-1.0
- side_swap: True

## Turn 1: PRO Opening

- model: gpt-6.3-astra-high
- raw_words: 287
- clipped_words: 287
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Patients already make a triage decision before they speak to a clinician: Can this wait, and whom should I call? Discouraging approved AI tools leaves many people making that decision alone. Health systems should offer them a better option alongside phone and in-person access.
[P1.2] Picture a shift worker who gets home after the clinic closes and wants a routine appointment for a painful knee. An approved tool can ask what happened, whether she can bear weight, and whether the joint is hot or swollen. If she reports fever and a hot, swollen knee, it can direct her to urgent assessment tonight. If her answers instead point to routine care, it can offer a booking and send her answers ahead.
[P1.3] Either way, she gets a next step without spending tomorrow’s break on hold.
[P1.4] That’s where conversational AI earns its place over a standard booking form. Someone who types “my knee’s acting up again” may never think to mention a fever. A tool can turn that vague description into focused follow-up questions, then let the patient correct the summary before it reaches a clinician.
[P1.5] The real danger is false reassurance. Approval should require testing against clinician triage across patient groups, escalation to human review when answers are ambiguous, and explicit advice on what changes warrant urgent help. Patients should always be able to bypass the tool. Health systems should track missed urgent cases and unnecessary referrals and withdraw tools that perform poorly.
[P1.6] Judge this policy by whether more patients reach appropriate care in time, including those who struggle to call during office hours. Comparing a fallible tool with an instantly available nurse misses the people whose actual alternative is a search engine, a guess, or another night of waiting.

## Turn 2: CON Opening

- model: ergo-1.0
- raw_words: 293
- clipped_words: 293
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The decisive issue is not whether an app can sometimes ask useful questions. It is whether a health system should endorse it as the front door to care. That changes the tool’s role from optional advice to infrastructure, and it makes the system responsible for every patient who is wrongly reassured, delayed, or diverted.
[C1.2] Routine symptoms are not reliably routine at presentation. Headache, abdominal pain, or knee swelling can signal minor illness or emergency; the difference may depend on examination, observations, records, and a patient’s ability to describe what matters. A conversational interface can sound thorough while missing the decisive fact, and its fluent summary may anchor the receiving clinician. Safety-netting does not solve this: people reassured into delay may not recognize deterioration or be able to return.
[C1.3] The access argument also cuts the other way. A front door that requires a smartphone, connectivity, digital confidence, and fluent symptom description can exclude older patients, disabled patients, migrants, and people with low literacy. Meanwhile, false alarms do not disappear; they become appointments and urgent referrals, consuming the capacity the tool was meant to save. When demand rises, a supposedly optional tool can quietly become the expected route.
[C1.4] Approval based on average performance is not enough. Health systems must protect the patient whose atypical presentation falls outside the test set, and they must prove performance in their own population before shifting responsibility onto it. Auditing missed emergencies afterward is not prevention.
[C1.5] Keep clinician-led triage accountable for prioritization, and use technology for booking, information gathering, and clearly bounded administrative support. Patients should not be discouraged from seeking care because an approved algorithm appeared to offer a safe shortcut. The system should make human assessment easier to reach, not place a fallible filter between symptoms and care.

## Turn 3: PRO Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 282
- clipped_words: 282
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON would let software collect “fever” and “hot, swollen knee” after hours and book a routine appointment. What happens between that booking and the first clinician reading those answers? That interval is the hole in CON’s safety case. If an approved tool can reliably flag that combination and advise urgent assessment tonight, withholding that warning can itself cause dangerous delay.
[P2.2] An endorsed recommendation to wait carries weight. So set a higher bar for recommending routine care than for raising an alarm. Where testing shows a particular class of symptoms is difficult to triage remotely, route that whole category to human assessment. That protects even patients whose individual cases look deceptively simple.
[P2.3] And clinicians can receive the patient’s own answers without seeing the tool’s provisional judgment. Why invite the anchoring CON fears?
[P2.4] CON says auditing missed emergencies afterward comes too late. So test locally before launch. Run the tool alongside existing intake without showing patients its recommendations. Compare both sets of decisions against subsequent clinical findings.
[P2.5] Look specifically for missed urgent cases within each patient group and count the unnecessary referrals local services would have to absorb. Where evidence is thin, withhold approval for that use. CON makes a compelling argument against approval on averages, but none against letting patients use tools that meet that tougher standard.
[P2.6] Finally, notice how quickly CON turns “a front door” into “the front door.” Make continued use conditional on maintaining direct phone and in-person access, measured by actual waiting times. If staff diversion makes queues worse, the system must fix it. But a patient who needs the phone gains nothing from making a shift worker join that same queue tomorrow for advice she could safely get tonight.

## Turn 4: CON Rebuttal 1

- model: ergo-1.0
- raw_words: 299
- clipped_words: 299
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] The choice is not between an instant algorithmic warning and answers sitting unread until an appointment. Red-flag answers can trigger immediate clinician review now; dangerous symptoms can be escalated without asking software to decide who may safely wait. PRO’s knee example supports rapid escalation, not algorithmic clearance. Those are different decisions.
[C2.2] A tool may reliably recognize one alarming combination yet still miss the subtler presentation in which routine advice causes harm.
[C2.3] That is why the proposed asymmetric threshold does not rescue the model. If every difficult symptom category goes to a human, the tool’s safe routine-care role shrinks toward the easiest cases; if it remains broad enough to relieve pressure, it must make consequential judgments under uncertainty. Hiding its provisional label may reduce anchoring, but it does not remove the patient’s reliance on the recommendation.
[C2.4] Nor does a silent local trial test the actual policy. It can compare outputs with later findings; it cannot show what happens once patients are told they may wait. Reassurance changes behavior: some will not call again when symptoms evolve, and others will treat an algorithmic summary as a clinical assessment. That reassurance effect exists only after deployment.
[C2.5] The relevant comparison is deployed front door versus accessible human triage, not software in isolation versus a hypothetical queue.
[C2.6] Finally, “a front door” still carries institutional endorsement. Optional access does not make the advice neutral, and preserving phone lines on paper does not preserve capacity if false alarms and defensive referrals consume it.
[C2.7] The decisive asymmetry is that an unnecessary referral costs capacity, while a wrongly deferred emergency can cost function or life. PRO’s benefits—structured questions, immediate red-flag escalation, and prepared summaries—are achievable without delegating the decision to wait. CON wins because the remaining convenience does not justify making fallible reassurance an official route into care.

## Turn 5: PRO Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 63
- clipped_words: 63
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: When no red flag triggers after hours, does every patient still get immediate clinician review, or do patients with the subtle emergencies you’re worried about decide for themselves whether to wait?
[P3.2] Q2: If a supervised live trial showed that optional AI triage got patients to appropriate care sooner without increasing missed emergencies or lengthening phone queues, what would still justify discouraging it?

## Turn 6: CON Pressure Questions

- model: ergo-1.0
- raw_words: 73
- clipped_words: 73
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: Your silent trial cannot measure what happens once patients are told they may wait. How can you establish that this reassurance will not delay subtle emergencies or deter re-access before making it an official route into care?
[C3.2] Q2: If difficult symptom categories and ambiguous answers all go to humans, what consequential routine-care decisions remain for the AI—and what evidence shows those decisions save enough capacity to offset false alarms and duplicate reviews?

## Turn 7: PRO Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 288
- clipped_words: 288
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: A silent trial can’t measure reassurance. Before general rollout, run a supervised live pilot. Randomly offer some patients the AI route alongside usual care; others retain usual care alone. Patients see the advice, clinicians can intervene, and every safety override counts as a potential failure.
[P4.2] Follow up with both groups, including people who never call back. Check whether patients whose symptoms worsened sought help, how long they waited, and what subsequent assessment found. If the evidence can’t rule out a clinically significant increase in dangerous delays, don’t expand that use.
[P4.3] A2: Take a patient with familiar, unchanged knee pain wondering whether to call tonight. After focused questioning, the tool can recommend a routine appointment and book it without a separate nurse call. That’s a consequential timing decision. I can’t claim net staffing savings without local data.
[P4.4] Compare total clinician time across both groups, counting false alarms, repeat contacts and duplicate reviews against calls avoided.
[P4.5] But why must a better service also save staff time? If patients reach appropriate care sooner with the same staffing, without lengthening phone queues or increasing missed emergencies, that alone justifies offering it.
[P4.6] Now apply CON’s distinction between red flags and subtle emergencies. Immediate clinician review of red flags does nothing for the patient whose answers trigger none. Unless every such patient gets prompt human review, someone still decides whether to wait. Often it’s the patient, alone.
[P4.7] Institutional endorsement matters precisely because it can change that decision. It can persuade someone planning to wait to seek care tonight, just as it can wrongly reassure someone who would have called. CON rightly puts enormous weight on a missed emergency. Give it exactly the same weight when it happens to someone left to triage herself.

## Turn 8: CON Rebuttal 2

- model: ergo-1.0
- raw_words: 298
- clipped_words: 298
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: No. Universal immediate clinician review is not CON’s promise. A patient without obvious red flags may still decide to wait, but should be able to reach clinician-led assessment and deterioration advice. The difference is between choosing to wait while human care remains accessible and being officially told that waiting is safe.
[C4.2] A2: If a supervised live trial demonstrated faster appropriate care, no additional missed emergencies, and no damage to phone access—for a defined use, with follow-up of patients who never called back—there would be no CON case for discouraging that use. But that does not establish this motion. Beating an under-resourced usual-care queue does not show that AI clearance beats using the same supervision to make human triage accessible. Nor does one successful use validate an approved front door across routine symptoms.
[C4.3] That concession narrows the clash. PRO now offers a supervised pilot, not evidence that the policy is ready. Their remaining example—familiar, unchanged knee pain booked routinely without a nurse call—is precisely an algorithmic decision to wait. Structured questions and immediate booking can be provided without that decision.
[C4.4] Red-flag escalation can occur immediately without declaring everyone else safe.
[C4.5] PRO says missed emergencies among patients left to self-triage matter equally. Agreed. That is why CON prioritizes accessible human assessment and rapid escalation. But it does not follow that endorsing fallible reassurance prevents more delays than it causes.
[C4.6] A patient who would otherwise seek help, but is wrongly reassured, disappears from the phone queue; her delayed presentation may never be counted as a triage success.
[C4.7] The choice is not technology versus abandonment, but whether to delegate reassurance. CON captures structured intake, booking, and escalation without that delegation. PRO’s capacity case remains unproven, and its safety case depends on future trials. Discouraging an approved triage front door remains justified.

## Turn 9: PRO Closing

- model: gpt-6.3-astra-high
- raw_words: 194
- clipped_words: 194
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON concedes that if a defined use gets patients to appropriate care sooner without more missed emergencies or worse phone access, there is “no CON case for discouraging that use.”
[P5.2] Why should that concession fail to settle the question? Because, CON says, success with one use cannot justify approval across routine symptoms. Of course it can’t. A health system can approve a tool for familiar, unchanged knee pain without authorizing it to assess unexplained abdominal pain.
[P5.3] The patient who gets advice on whether she needs care tonight and books a routine appointment has used AI as a front door to care.
[P5.4] CON’s strongest remaining objection is that the clinicians supervising that service might accomplish more answering phones. Then give the comparison group those same clinician hours for human triage. Follow up with patients who never call back, so dangerous delays count against whichever route caused them. Require the AI option to earn approval on those terms.
[P5.5] Once it does, discouraging patients from using it means asking them to wait longer for no demonstrated safety gain. CON has given us a reason to draw approval boundaries carefully, and none to turn patients away within them.

## Turn 10: CON Closing

- model: ergo-1.0
- raw_words: 195
- clipped_words: 195
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The decisive issue is the one function PRO still cannot justify: official algorithmic reassurance. Structured questions, red-flag escalation, booking, and summaries are not in dispute; CON can provide them without telling a patient she may safely wait. That final judgment is where irreversible harm becomes possible, and it is the only part of PRO’s front door that uniquely requires this policy.
[C5.2] PRO’s closing turns a conditional concession into general victory. A narrow, successful supervised trial would justify that tested use, not AI triage across routine symptoms. Nor does beating an under-resourced queue establish value. The relevant test is against clinician-led access given the same supervision and resources.
[C5.3] Until that comparison shows added benefit, PRO asks systems to endorse reassurance first and discover its behavioral effects later.
[C5.4] So the choice is not technology or abandonment. It is whether convenience requires delegating the decision to wait. PRO has shown that patients can benefit from better intake; it has not shown they need fallible clearance to obtain those benefits. When the distinctive gain is unproven and the distinctive error can hide deterioration until help comes too late, health systems should not make algorithmic reassurance an official front door.
