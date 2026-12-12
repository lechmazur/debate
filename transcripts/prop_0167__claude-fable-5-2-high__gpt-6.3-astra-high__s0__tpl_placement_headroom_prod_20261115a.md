# Debate prop_0167__claude-fable-5-2-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0167
- proposition: Public agencies should be required to release taxpayer-funded software under open-source licenses unless a narrow national-security exception applies.
- model_pro: claude-fable-5-2-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-fable-5-2-high
- raw_words: 298
- clipped_words: 298
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8], [P1.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] When the public pays for a bridge, the public gets to drive on it. When the public pays for software, it too often gets a locked box, a renewal invoice, and a promise that everything inside works fine. That is the status quo this motion ends.
[P1.2] First, pay once, use everywhere. Thousands of agencies solve the same problems: permitting, benefits eligibility, court records, transit scheduling. Each one commissions its own version, and taxpayers fund the same code again and again. An open-source requirement turns one city's purchase into every city's starting point.
[P1.3] Code costs nothing to copy; only secrecy makes it expensive.
[P1.4] Second, accountability. Software now makes government decisions: who qualifies for benefits, how risk scores are calculated, how fraud is flagged. A rule written in statute can be read and challenged. The same rule written in closed code cannot.
[P1.5] When citizens are governed by logic they are forbidden to inspect, that is not a technical detail; it is a due process failure. Open code lets journalists, researchers, and affected people find errors before they ruin lives.
[P1.6] Third, leverage. Closed, custom code chains an agency to whoever wrote it. The vendor knows it, and prices accordingly. Open licensing means any competent firm can maintain, audit, or improve the system, so agencies buy service, not hostage release.
[P1.7] This must be a requirement, not an encouragement. Every individual procurement officer faces an easier path: accept the vendor's default terms. Left voluntary, the default wins. Only a rule flips the presumption.
[P1.8] And the motion is disciplined: it covers code taxpayers funded, not commercial products agencies merely license, and exempts genuine national-security systems. Obscurity was never real security; much of the internet's most trusted infrastructure runs on open code.
[P1.9] The question is simple: who should own what the public bought? The public.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] A tax agency should publish the rules that determine what you owe. It should be able to withhold the rules it uses to select returns for investigation. Both can be written into taxpayer-funded software. Neither is a national secret.
[C1.2] Suppose auditors commission a program that ranks suspicious refund claims. Its source reveals which combinations of discrepancies warrant a closer look. Publishing it lets organized fraud rings test fabricated claims against the actual screening logic, as often as they like, without ever contacting the agency. No password has leaked.
[C1.3] No software bug needs fixing. The program works exactly as intended.
[C1.4] That’s why PRO’s analogy to open internet infrastructure fails. A secure communications protocol is designed to withstand public knowledge of its design. Selective enforcement depends partly on uncertainty about where investigators will look.
[C1.5] Putting a few thresholds in a separate configuration file won’t conceal which patterns the code checks. Move all the consequential logic outside the release, and PRO’s promised transparency disappears with it.
[C1.6] Officials still owe taxpayers accountability. Require independent auditors to inspect the full system for discrimination, publish their findings, and give taxpayers reasons and appeal rights for adverse decisions.
[C1.7] Nor must procurement officers accept whatever terms vendors offer. Require delivery of source code and documentation, rights to modify it, and rights to share it with other agencies and competing contractors. Make open licensing the default, with departures publicly justified and independently reviewed. That flips the presumption PRO worries about while allowing agencies to demonstrate concrete risks beyond national security.
[C1.8] PRO can win every argument about opening transit schedulers and still lose this motion. What do taxpayers gain by denying an independent reviewer the power to protect the very screening system they paid for?

## Turn 3: PRO Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 313
- clipped_words: 313
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8]
- cited_claim_ids: [C1.7], [C1.5], [C1.8]
- missing_claim_id_refs: (none)

[P2.1] Notice how much ground just changed hands. CON concedes open licensing should be the default, that agencies should own and share their code, that the presumption should flip [C1.7]. The whole disagreement now rests on one refund-screening program, so let's test it.
[P2.2] First, what makes screening hard to game is rarely the code. Modern fraud detection is a generic engine fed by trained weights, thresholds, watchlists, and case data that change constantly. Those are operational data, like an investigator's files, not the software itself. Publishing the engine tells a fraud ring roughly what publishing a spam filter's code tells a spammer: not enough.
[P2.3] CON says that separation guts transparency [C1.5]. It doesn't. The public still sees how the system is built, what inputs it consumes, and whether it does what the agency claims. Every vendor-leverage and reuse benefit also survives intact.
[P2.4] Second, secrecy is a weaker shield than CON pretends. Fraud rings already probe screening by filing real claims and watching what bounces. Contractors and former staff carry the logic out the door. Detection that collapses once understood is already failing, just quietly.
[P2.5] Third, and decisive: look at what CON's exception actually protects. Enforcement-selection software is the most coercive code government runs. Fraud-flagging systems in more than one country have wrongly branded thousands of ordinary families as cheats, and the errors persisted for years precisely because the logic was shielded as an enforcement secret. CON's hired auditor checks the questions the agency lets it ask.
[P2.6] Open code lets the accused, and their lawyers, ask their own.
[P2.7] So to CON's closing question [C1.8]: taxpayers gain a rule the regulated cannot rewrite. "Concrete risks beyond national security" is a phrase every vendor's counsel will invoke for every contract. Fraud risk, cyber risk, and reputational risk will all qualify.
[P2.8] An exception that elastic simply rebuilds the locked box, with a review board stamped on the lid.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8], [C2.9]
- cited_claim_ids: [P2.2]
- missing_claim_id_refs: (none)

[C2.1] PRO’s defense of publication and its promise to the accused depend on two different versions of what gets published.
[C2.2] Suppose a benefits agency’s model gives an applicant’s neighborhood enormous weight. The published engine shows that postcode is an input. It cannot tell her lawyer whether that input barely mattered or drove the referral. PRO explicitly withholds the trained weights [P2.2].
[C2.3] Now suppose the agency writes the same scoring rule directly into the program. Suddenly the identical policy must be published. Why should either investigative confidentiality or a family’s ability to challenge government turn on how a programmer stores a number?
[C2.4] Give people facing adverse action and their lawyers enforceable access to the actual grounds for the decision, including relevant logic and records under protective orders where necessary. Empower independent auditors by statute to compel disclosure, choose their own questions and publish findings. The agency gets no veto.
[C2.5] PRO also mistakes imperfect secrecy for worthless secrecy. Filing real claims takes time, creates records and gives ambiguous feedback. A delayed refund doesn’t tell you which check triggered review. Publishing hard-coded selection rules removes those obstacles for every rule disclosed.
[C2.6] That matters even if other checks remain hidden.
[C2.7] Finally, vendor counsel can invoke anything. Winning an exemption is another matter. Require the agency to demonstrate to an independent reviewer how publishing specific code would materially compromise an active enforcement method, why partial disclosure won’t suffice and when protection should expire. Embarrassment fails that test.
[C2.8] The vendor must still deliver source code and let competitors maintain it.
[C2.9] PRO calls that a “locked box.” Yet the people who need access get it, including the accused. What PRO uniquely guarantees is that everyone else gets a copy, even when the agency has proved the harm.

## Turn 5: PRO Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 78
- clipped_words: 78
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.4], [C2.7]
- missing_claim_id_refs: (none)

[P3.1] Q1: Your access rights trigger only after adverse action, under protective orders [C2.4]. When thousands of families are wrongly flagged by the same flaw, who connects the pattern if each lawyer is gagged from comparing notes and no outsider may look?
[P3.2] Q2: Your exemption hearing [C2.7] features an agency arguing for secrecy over code nobody else can see. Who argues the other side, and what stops "active enforcement method" from swallowing every eligibility and risk-scoring system government runs?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 55
- clipped_words: 55
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.2]
- missing_claim_id_refs: (none)

[C3.1] Q1: If the flaw flagging thousands of families lies in the trained weights you withhold [P2.2], how could an outsider uncover that pattern from the published engine alone?
[C3.2] Q2: What stops an agency from moving every controversial screening rule into a table it calls “operational data” [P2.2], bypassing even the independent review you consider inadequate?

## Turn 7: PRO Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 330
- clipped_words: 330
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: [C2.5], [C2.4]
- missing_claim_id_refs: (none)

[P4.1] A1: Not always from the engine alone, and I won't pretend otherwise. But the engine shows which inputs the system consumes, how it handles data, and whether any bias check or human review exists at all. If the code reads postcode or nationality as a risk feature, every journalist and defense lawyer knows what to demand next, and they can say so publicly. Many real failures live exactly there, in design choices and plain bugs.
[P4.2] Under CON's model, outsiders start with nothing.
[P4.3] A2: The definition stops it. A rule that decides who gets flagged is decision logic whether it sits in a function or a table, and it gets published. Operational data means what changes case by case: learned weights, watchlists, investigative files. And an agency that cheats does so in the open, because the published engine shows a rule table being loaded from somewhere the public can't see.
[P4.4] Under my rule that evasion is visible. Under CON's, the same move happens inside a closed hearing.
[P4.5] Now notice what both questions have in common. Each complains that I disclose too little. That is a strange way to defend disclosing less. If withheld weights hurt the accused, the remedy is more openness, not a system where the engine is secret too.
[P4.6] And yes, I accept the cost CON presses in [C2.5]: hard-coded selection rules get published, and some fraudsters learn them faster. But static rules that fail once they are known were already leaking through probing and departing staff. Agencies will adapt by rotating data, which was always the sturdier defense.
[P4.7] Weigh that against what CON never answered. My Q1 asked who connects the pattern when thousands are wrongly flagged and every lawyer is under a protective order [C2.4]. CON's regime catches errors one family at a time, after the harm is done. Mine lets anyone find the flaw before the letters go out.
[P4.8] A marginally faster fraud ring is a cost; a secret machine wrongly accusing citizens is a scandal.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 285
- clipped_words: 285
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7], [C4.8]
- cited_claim_ids: [P4.3]
- missing_claim_id_refs: (none)

[C4.1] A1: Independent auditors connect the pattern. Give them access before deployment to the full model, including weights, and require them to test it against historical cases and publish group-level results. Lawyers can compare notes. Protective orders need cover only sensitive investigative details, not the fact that families from one neighborhood keep getting flagged.
[C4.2] A2: A public-interest advocate with access to the complete code argues for disclosure before the independent reviewer. The agency must show how releasing each disputed portion would materially compromise an active enforcement method. Eligibility rules determine what people are entitled to, so they stay public. Even within screening systems, publish everything separable, including the inputs used, unless the agency proves that specific harm.
[C4.3] Protection expires unless renewed on fresh evidence.
[C4.4] So outsiders can get precisely the lead PRO values: postcode is an input. They also get evidence of how often comparable families in different neighborhoods are flagged. Which gives a journalist a stronger starting point?
[C4.5] PRO’s new definition of operational data collapses on its own example. Learned weights need not change “case by case” [P4.3]. The same weight can govern every family for months. An engine loading a table looks much the same whether it contains learned coefficients or handpicked ones.
[C4.6] Seeing that a table exists tells outsiders nothing about whether withholding it was lawful.
[C4.7] Meanwhile, rotating case data cannot conceal a fixed rule about which discrepancies trigger scrutiny. Publishing that rule turns uncertain guesses into unlimited private testing.
[C4.8] PRO would force agencies to publish screening rules even where disclosure demonstrably helps fraudsters, yet let them withhold consequential weights without any comparable showing. Put the burden of proof where it belongs: on the agency seeking confidentiality, whatever form its decision logic takes.

## Turn 9: PRO Closing

- model: claude-fable-5-2-high
- raw_words: 198
- clipped_words: 198
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.1], [C4.2], [C4.5]
- missing_claim_id_refs: (none)

[P5.1] Strip away the detail and one question remains: when government software wrongs people, does discovery depend on permission?
[P5.2] CON's entire answer is a chain of appointees. An auditor the state selects, a reviewer the state empowers, an advocate the state admits to the room [C4.1][C4.2]. Every link may work. But if any link is captured, underfunded, or incurious, the failure is silent, because nobody outside the chain can check the checkers.
[P5.3] That is how fraud-flagging scandals lasted years: oversight existed, and it looked where it was pointed.
[P5.4] My rule has gaps; CON spent two speeches finding them, and withheld weights are the real one [C4.5]. But notice the remedy CON's critique implies: add audits and burden-shifting on top of a published engine. Nothing in the motion forbids that. What the motion supplies is the floor no agency can negotiate away: code that anyone can read without asking.
[P5.5] So compare failure modes. Mine hands some fraud rings a shortcut through static rules, a cost I conceded. CON's costs citizens the only safeguard that doesn't depend on the government choosing its own watchdogs well.
[P5.6] Transparency by permission is a favor. Transparency by right is a rule. Vote for the rule.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 183
- clipped_words: 183
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] Accept PRO’s invitation to put the same audits on both sides. What, then, does this mandate add?
[C5.2] Under either approach, a journalist can inspect published code showing that postcode matters, compare flagging rates across neighborhoods, and interview families entitled to know why the agency acted against them. If the auditor declares the system fair, outsiders have evidence to challenge that verdict without asking permission.
[C5.3] The hard case is the handful of lines revealing exactly which discrepancies trigger investigation. PRO’s strongest argument is that an outsider might spot a flaw in those very lines that every watchdog missed.
[C5.4] But even when the agency proves that disclosure would materially compromise an active enforcement method, PRO requires publication. Calling this a “shortcut” understates the difference between filing real claims and guessing why they failed, and privately testing unlimited variations against the actual rule before submitting one.
[C5.5] A confidentiality order expires unless the agency proves its case again. Publication cannot be reversed. When the harm is demonstrable and citizens already have independent means to challenge government decisions, why deny taxpayers even that narrow, temporary protection? Vote CON.
