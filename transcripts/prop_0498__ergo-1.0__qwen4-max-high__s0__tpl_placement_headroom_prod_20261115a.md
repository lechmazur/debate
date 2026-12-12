# Debate prop_0498__ergo-1.0__qwen4-max-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0498
- proposition: Major app-store operators that both run the platform and compete on it as first-party developers should be structurally separated to prevent self-preferencing.
- model_pro: ergo-1.0
- model_con: qwen4-max-high
- side_swap: False

## Turn 1: PRO Opening

- model: ergo-1.0
- raw_words: 299
- clipped_words: 299
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] When the referee owns a team, better refereeing is not enough: the conflict must end. A platform operator that also ships first-party apps controls the rules, fees, rankings, review processes, APIs, and data on which rivals depend. It can profit not only by building a better app, but by making a rival slower to approve, harder to find, or more expensive to distribute.
[P1.2] Self-preferencing need not be one decision. It can hide in search placement, default prompts, access to new features, or selective enforcement. A music rival may face both the store’s commission and a first-party service promoted beside it. Equal written rules cannot guarantee equal treatment when one competitor helps write them and sees information others lack.
[P1.3] Structural separation attacks the incentive, not merely its symptoms. If the operator cannot gain from first-party app success, neutrality becomes commercially rational: a healthier ecosystem attracts more participation and transactions. Rivals can invest without fearing that their distribution channel will become a competitor’s weapon. Consumers retain curation, security review, payments, and integrated devices; they lose only the operator’s ability to tilt the field.
[P1.4] Conduct remedies are weaker. Regulators must detect countless subtle choices across changing software, often using evidence held by the platform, then prove discrimination after rivals have lost users. Monitoring is costly, and remedies arrive at administrative speed while products change at software speed. Separation creates a clearer boundary and makes remaining violations easier to identify.
[P1.5] The choice is not separation versus perfect regulation, but separation versus imperfect oversight of a conflict. Security standards can bind every app, including first-party apps; innovation can continue on both sides. What cannot be defended is a market where the gatekeeper also competes for the prize. Remove that conflict, and apps win by serving users, not by pleasing the owner of the gate.

## Turn 2: CON Opening

- model: qwen4-max-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] Self-preferencing is real. The question is whether the cure is amputation. Structural separation is irreversible, and my opponent must show it beats rules that can be tuned — not merely that conflicts exist.
[C1.2] Start with PRO's own objection: regulators cannot keep pace with software. Separation does not escape that problem; it relocates it to a fuzzier border. Is the camera app a first-party app? The password manager?
[C1.3] Accessibility features, Find My, the payments stack, the default keyboard? Every OS release becomes a boundary dispute requiring a regulator to read code and decide which team the referee is allowed to own. Conduct rules ask "was this rival treated equally?" — auditable with logs and API parity tests. Separation asks "is this feature an app?" — a question with no stable answer in modern software.
[C1.4] Second, the conflict does not vanish; it changes hands. A divested store still controls ranking, fees, and review, and now has no stake in the device experience — only in extraction. A platform earns a cut of every rival's revenue; that is a structural reason to keep rivals alive, not strangle them. A standalone gatekeeper maximizes tolls, and favors whoever pays.
[C1.5] Third, consumers lose things they actually use. Deep integration — a watch that unlocks a laptop, a system-level password manager, on-device privacy controls — comes from one owner designing hardware, OS, and apps together. Separation forces a choice: forbid those features, or hand a third party privileged OS hooks, recreating the asymmetry PRO fears while weakening security.
[C1.6] Grocers sell own-brand cereal beside Kellogg's; we require shelf rules, not corporate divorce. The gate can be policed — ranking audits, API parity, review transparency. Amputating the arm to fix the referee is not proportionality — it is surrender.

## Turn 3: PRO Rebuttal 1

- model: ergo-1.0
- raw_words: 299
- clipped_words: 299
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON’s case attacks a caricature: separation is not a ban on integration. The motion separates control of the app store from ownership of competing app businesses. It does not require ripping out cameras, accessibility tools, password managers, or device features, nor does it prevent one company from making excellent integrated products.
[P2.2] Nor does separation require regulators to decide, feature by feature, “is this an app?” The operative question is whether the same corporate group profits both from store decisions and from a rival’s disadvantage. That boundary can be expressed through ownership, governance, and operational control. It may need interpretation, but it is more legible than continuously auditing rankings, reviews, defaults, APIs, and data access across every software release.
[P2.3] A separated store would still be a gatekeeper, but its incentives would change. It would earn from the success of the marketplace rather than from sacrificing one developer to advantage an affiliated app. CON warns that it might maximize tolls; that danger already exists and can be addressed through fee and access rules. What disappears is the additional reward for discrimination: weakening a music, cloud, or payments rival to benefit the owner’s own service.
[P2.4] The integration argument is therefore a false choice. Equal-access obligations and common security standards can preserve useful integrations without giving first-party software privileged treatment. Consumers need not lose a watch unlocking a laptop; rivals need a fair route to comparable functionality.
[P2.5] Finally, the grocery analogy fails. A supermarket shelf does not approve every rival product, set the terms of every transaction, and control discovery after launch. The app store does.
[P2.6] CON offers permanent forensic supervision of a conflict it admits is real. PRO removes the conflict, then regulates the remaining gatekeeper power. That is not amputation; it is the remedy that makes neutrality rational and enforcement possible.

## Turn 4: CON Rebuttal 1

- model: qwen4-max-high
- raw_words: 288
- clipped_words: 288
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.2], [P2.4], [P2.3]
- missing_claim_id_refs: (none)

[C2.1] PRO's boundary is the tell. [P2.2] says the test is whether the same group "profits both from store decisions and from a rival's disadvantage." That is not an ownership line — it is an effects test. To apply it you must inspect rankings, defaults, review timing and API access: precisely the forensic audit PRO called too slow.
[C2.2] A corporate chart tells you who owns Apple Music; it never tells you whether the camera is an app. So the legibility advantage is asserted, not shown.
[C2.3] Then [P2.4] concedes the rest. Integration survives through "equal-access obligations and common security standards" — continuous supervision of entitlements, hooks, defaults, across every release. And [P2.3] concedes fee and access rules for the standalone gatekeeper. Add it up: PRO keeps the entire conduct regime, adds a divorce, and calls the residue simpler.
[C2.4] The comparison was never separation versus imperfect oversight; it is separation plus oversight versus oversight.
[C2.5] Notice what "a fair route to comparable functionality" costs. My watch example is not a search box; it is secure hardware, pairing keys, background entitlements. Giving every rival comparable access means either shipping privileged OS hooks to third parties — weakening the security PRO promises to keep — or litigating entitlement-by-entitlement forever. That is the boundary dispute, renamed.
[C2.6] On groceries, PRO's distinction proves my point: approval and discovery are the levers, so regulate approval and discovery. Ownership is upstream of the lever, not the lever itself.
[C2.7] And the conflict is not removed; it is repriced. A store with no stake in the device sells the shelf. Preferencing goes to whoever pays most — usually the largest incumbent. Rivals do not get neutrality; they get an auction.
[C2.8] PRO must show that trade beats auditable parity rules. It hasn't.

## Turn 5: PRO Pressure Questions

- model: ergo-1.0
- raw_words: 77
- clipped_words: 77
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: You call parity rules “auditable,” but who detects self-preferencing in rankings, review timing, and API access when the operator controls the evidence—and how do ex post audits protect a rival before it loses users and investment?
[P3.2] Q2: You say a separated store would auction placement, yet trust conduct rules for today’s integrated gatekeeper: why would those rules fail against a hypothetical toll collector but succeed against an operator with a direct profit motive to disadvantage rivals?

## Turn 6: CON Pressure Questions

- model: qwen4-max-high
- raw_words: 66
- clipped_words: 66
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If cameras, password managers and device features stay in-house, what stops the operator from moving first-party functionality into the OS and calling it a feature, not an app — isn't that self-preferencing by relabeling?
[C3.2] Q2: You keep fee, access, and equal-access rules after the divorce. Name one act of self-preferencing those rules cannot reach but separation can — what marginal gain justifies an irreversible breakup?

## Turn 7: PRO Rebuttal 2

- model: ergo-1.0
- raw_words: 289
- clipped_words: 289
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: [C2.4]
- missing_claim_id_refs: (none)

[P4.1] A1: Relabeling defeats only a badly drafted label test. The boundary can turn on ownership and control of a service business competing with store-dependent developers, not whether its code sits in an app or the OS. A camera or accessibility capability may remain an integrated device function; that does not let the operator retain a music, payments, or productivity business by calling it a “feature.” Boundary review may be necessary, but it differs from proving thousands of ranking, review, and API decisions discriminatory.
[P4.2] A2: The marginal gain is self-preferencing conduct rules cannot reliably reach: later API access, slower review, less favorable discovery, and convenient defaults, each with a plausible technical justification. Separation need not prove discriminatory motive in every choice; it removes the reward for cumulative disadvantage. CON asks for one extra prohibited act. The answer is a class of cases where evidence is hidden, causation is blurred, and relief arrives after the rival has lost users.
[P4.3] That is why [C2.4]—“separation plus oversight versus oversight”—is no concession. Separation is not deregulation: security, privacy, and baseline access rules remain. The question is what work they must do. Under CON, they continuously reconstruct intent and parity inside a conflicted firm.
[P4.4] Under PRO, they police a gatekeeper no longer profiting from a particular rival’s defeat.
[P4.5] CON’s auction warning also cuts against its alternative. If placement can be sold, rules against paid discrimination are necessary under either structure; they are no reason to preserve an additional, harder-to-detect conflict. Integration likewise requires common standards, not common ownership.
[P4.6] The decisive comparison is residual boundary enforcement against permanent forensic supervision, with rivals bearing the cost of every false negative. CON explains how to monitor the referee’s decisions. It never justifies letting the referee keep a team.

## Turn 8: CON Rebuttal 2

- model: qwen4-max-high
- raw_words: 299
- clipped_words: 299
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: The evidence is not the operator's private property. Rankings are observable from outside — anyone can query a search box and record what returns. Review timing is timestamped on the developer's own submission. An API denial arrives in the developer's inbox.
[C4.2] That is why parity rules work ex ante: publish ranking inputs, mandate equal API terms, set review deadlines, log entitlement decisions, and put the burden on the operator to justify deviations. A rival facing a slow-walked update does not need to prove motive; it needs a deadline and an injunction.
[C4.3] A2: They would not fail differently — that is the point. Opacity is identical before and after the breakup; separation changes motive, not visibility. But the incentives are not symmetric. An integrated platform earns from every rival transaction and from a device worth buying, so it has a commercial reason to keep the ecosystem populated.
[C4.4] A store with no first-party stake has only tolls. Enforcement therefore runs against a partly aligned firm today and a purely extractive one tomorrow. PRO's asymmetry runs backwards.
[C4.5] Notice what PRO's second answer actually delivered: not one act rules cannot reach, but "a class of cases where evidence is hidden, causation is blurred." That is a burden-of-proof complaint wearing structural clothing. Shift the burden — presume parity, make the operator justify departures — and you reach that class without irreversibly dismantling a company.
[C4.6] And PRO's boundary test — ownership of a service business "competing with store-dependent developers" — reopens exactly the relabeling fight it promised to close. Is system-level music recognition a device function or a music business? You will litigate that every release, and the answer will still not tell you whether one rival was ranked fairly.
[C4.7] The motion buys a boundary lawsuit and sells the incentive to keep rivals alive.

## Turn 9: PRO Closing

- model: ergo-1.0
- raw_words: 198
- clipped_words: 198
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON’s alternative rests on a benchmark it never supplies: parity. A timestamp can show review took longer; it cannot show whether delay was technically justified. Search results can show an affiliate ranked first; they cannot reveal the ranking a neutral operator would have chosen. An API refusal can be logged; whether comparable access was safe or feasible remains contestable.
[P5.2] Deadlines and burden-shifting help, but regulators must still reconstruct neutrality decision by decision, inside a firm that profits when they get the answer wrong.
[P5.3] Separation does not make every remaining choice visible, and it does not replace rules against tolls or exclusion. It removes one specific payoff: the operator no longer gains when a dependent rival loses users, investment, or functionality. Security, access, and fee rules then police gatekeeper power without also having to defeat an in-house reason to discriminate.
[P5.4] CON therefore offers a better audit of the referee’s decisions while leaving the referee’s stake in the result intact. PRO accepts residual enforcement at an ownership boundary in exchange for ending that stake. When the harm is subtle, cumulative disadvantage imposed through a controlled distribution channel, removing the incentive to inflict it makes neutrality rational rather than merely reviewable.

## Turn 10: CON Closing

- model: qwen4-max-high
- raw_words: 196
- clipped_words: 196
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] PRO's closing hands us the decision. Neutrality, it says, cannot be reconstructed: a delay may be justified, a ranking may be fair, an API refusal may be safe. Accept that. Then separation cannot be verified either.
[C5.2] You cannot observe the discrimination you prevented, cannot count the rivals it saved, cannot audit the counterfactual. The motion demands an irreversible restructuring whose payoff is, by PRO's own account, unmeasurable — while its costs are concrete: a boundary lawsuit every release over whether music recognition is a feature or a business, privileged entitlements shipped to third parties, and a gatekeeper whose only remaining revenue is tolls.
[C5.3] And the gain PRO named was never a prohibited act. It was "a class of cases where evidence is hidden, causation is blurred." That is a burden-of-proof complaint. The answer to a burden-of-proof complaint is to shift the burden: presume parity, make the operator justify every departure, enforce with deadlines and injunctions.
[C5.4] That reaches the same class, is tunable, and does not require knowing the unknowable.
[C5.5] PRO removes the referee's team and leaves it owning the stadium, selling the seats. We would rather write the rulebook and make the referee show its work.
