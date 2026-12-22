# Debate prop_0590__claude-opus-5-6-high__gemini-4-carbon-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0590
- proposition: The European Union should make AI “high-risk” rules apply based on where an AI system’s impacts occur, not where the provider is headquartered.
- model_pro: claude-opus-5-6-high
- model_con: gemini-4-carbon-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-6-high
- raw_words: 331
- clipped_words: 331
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8], [P1.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A woman in Lyon is rejected for a job by a screening algorithm. She has the same career at stake, and the same need for human oversight, tested data and a traceable record, whether the vendor sits in Munich or San Francisco. A high-risk rule that changes with the vendor's letterhead protects the letterhead, not her.
[P1.2] "High-risk" describes what a system can do to people: deny them credit, work, education or liberty. Those harms happen somewhere. That place, not the boardroom, is where the law's justification lives, so it is where the law should attach.
[P1.3] Consider what a headquarters test would do. First, it would open an escape hatch. Incorporation is cheap to move; affected people are not. A provider could relocate its parent company, keep selling the same hiring tool to the same European employers, and shed the obligations.
[P1.4] The most safety-averse firms would have the strongest reason to leave.
[P1.5] Second, it would punish Europe's own companies. A Berlin startup would pay for documentation, testing and risk management while a foreign rival selling to the same hospital would not. An impact test gives every competitor in the market the same rulebook.
[P1.6] Third, it would overreach where Europe's interest is weakest, following a European firm into deployments whose effects fall entirely on people abroad, under other governments' laws.
[P1.7] Nor is this principle exotic. Imported toys, cars and medical devices must meet European safety requirements wherever their makers are based. The GDPR reaches foreign companies that offer services to people in the Union or monitor their behaviour there. The AI Act itself already reaches certain providers outside Europe when their system's output is used in the Union.
[P1.8] Enforcement has practical handles too: European deployers, importers, authorised representatives and access to the market itself.
[P1.9] CON must therefore explain why two people facing the same algorithmic decision in the same European city should receive different protection because of an address neither has ever seen. Risk lands on people. The rules should land there too.

## Turn 2: CON Opening

- model: gemini-4-carbon-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5]
- cited_claim_ids: [P1.7], [P1.1], [P1.8], [P1.5], [P1.3], [P1.6]
- missing_claim_id_refs: (none)

[C1.1] Unlike toys or cars [P1.7], high-risk AI cannot be safety-checked at a customs dock. High-risk rules govern upstream engineering: how training data is curated, bias testing is run, and model logs and oversight hooks are built. Those engineers, executives, and servers sit where a provider is headquartered, not wherever a downstream output ripples. Tying provider rules to "impacts" detaches regulation from the only jurisdiction with sovereign power to inspect and fix systems at the source.
[C1.2] "Impact" is also far broader than market entry. Suppose a Canadian university or Tokyo bank uses a domestic screening tool and one applicant lives in Lyon [P1.1]. Neither vendor nor user entered Europe; no European deployer, importer, or representative exists [P1.8]. Under an impact test, that foreign provider suddenly owes Brussels full conformity assessments for an incidental cross-border ripple.
[C1.3] The predictable result is either unenforceable paper rights or defensive geoblocking that locks Europeans out of global opportunities.
[C1.4] Meanwhile, when a European employer or hospital deploys the tool [P1.1], [P1.5], residents are not left unprotected: domestic labor, malpractice, tort, and anti-discrimination laws already bind that institution's decisions. No German hospital escapes liability by blaming an unaudited offshore vendor, turning EU-regulated engineering into a procurement advantage rather than a handicap [P1.5]. Nor is real headquarters mere letterhead [P1.3]; uprooting executive management, core R&D, and IP governance costs far more than moving a mailbox.
[C1.5] Finally, abandoning headquarters jurisdiction opens a troubling export loophole [P1.6]. Under an impact-only rule, a European firm could build abusive biometric policing or predatory scoring tools at home and sell them freely into countries with weaker safeguards, solely because the victims live outside Union borders. High-risk rules should bind providers where systems are engineered and can actually be audited, not chase unenforceable ripples worldwide while excusing harms built in Europe.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-6-high
- raw_words: 325
- clipped_words: 325
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: [C1.4], [C1.1], [C1.2], [C1.5]
- missing_claim_id_refs: (none)

[P2.1] CON's case turns on one sentence: "No German hospital escapes liability by blaming an unaudited offshore vendor" [C1.4]. Look at what that accepts. The unaudited system is already in the hospital, and the patient's remedy is a lawsuit after the harm.
[P2.2] High-risk rules exist to prevent that sequence. CON itself says the crucial safeguards are upstream: training data, bias testing, logs, oversight hooks [C1.1]. A hospital cannot retrofit those into a vendor's product, and a rejected applicant may never learn there was anything to sue over. By CON's own account of where safety is made, deployer liability arrives too late and lands on the wrong party.
[P2.3] Nor does headquarters solve the inspection problem. For a San Francisco vendor, CON's rule doesn't give Brussels better access to the engineers; it gives Brussels no provider obligations to enforce at all. An impact rule creates leverage: produce the documentation and testing evidence, or lose the European customer. Medicines work this way.
[P2.4] Regulators cannot see a flawed manufacturing process by inspecting a pill at the dock, so they demand proof about the process as a condition of sale, wherever the factory is. And headquarters often isn't where the engineering happens anyway.
[P2.5] The Tokyo bank with one Lyon applicant [C1.2] is a genuine boundary case, but boundaries can be drawn. The GDPR distinguishes targeting people in the Union from incidental contact, and impact-based rules can likewise define when effects there are sufficient. CON's alternative is to avoid a rare edge case by exempting foreign vendors in the central one: tools sold to European employers, banks and hospitals every day.
[P2.6] On exports [C1.5], abuse abroad matters. But the impact principle lets the country where victims live bind the European seller too. A headquarters principle, adopted there, would leave that seller untouched.
[P2.7] So weigh the gaps. CON's falls on Europeans, inside Europe, facing systems Europe has the market power to check. That is the gap Brussels has the clearest duty to close.

## Turn 4: CON Rebuttal 1

- model: gemini-4-carbon-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5]
- cited_claim_ids: [C1.2], [P2.4], [P2.5], [P1.9], [P2.3], [P2.1], [P2.2], [P2.6], [P2.7]
- missing_claim_id_refs: (none)

[C2.1] Notice PRO's retreat from the motion. The proposition ties rules to where impacts occur, yet to escape the Tokyo bank rejecting a Lyon applicant [C1.2], PRO pivots to "condition of sale" [P2.4] and GDPR-style market "targeting" [P2.5]. That breaks PRO's symmetry test [P1.9]: two Lyon applicants facing identical tools get different protection depending on whether a foreign user "targeted" Europe. Conversely, where cross-border impacts occur without a European sale, as in global remote hiring or admissions, Brussels has no "European customer" to leverage [P2.3], leaving only unenforceable mandates or geoblocking.
[C2.2] Even where a European sale exists, AI is not medicine [P2.3], [P2.4]. A pill has a static formula cleared through pre-market approval before crossing customs. High-risk AI updates continuously on remote servers, where safety depends on ongoing data governance and live logs. Though coding may be distributed [P2.4], headquarters holds executive authority, IP custody, and officers under direct legal compulsion.
[C2.3] Without that sovereign reach, Brussels cannot audit live offshore pipelines or compel foreign engineers, reducing offshore enforcement to self-attested paperwork.
[C2.4] Nor does our model leave patients waiting to sue after harm [P2.1]. Deployer liability works ex ante: insurers, works councils, and hospital procurement boards block unverified tools before deployment. Precisely because hospitals cannot inspect proprietary training pipelines themselves [P2.2], procurement favors EU-headquartered vendors backed by real sovereign supervision. PRO's rule perversely dulls that caution, letting offshore rivals claim the same EU compliance badge through remote paperwork while European firms face genuine domestic audits.
[C2.5] Finally, PRO's export answer [P2.6] fails where danger is sharpest: when destination countries lack regulatory capacity, or when an authoritarian regime is the very customer buying European biometric surveillance. Brussels should police what is engineered under its own legal roof, not excuse homegrown abuses abroad for paper jurisdiction offshore [P2.7].

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-6-high
- raw_words: 89
- clipped_words: 89
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C2.3], [C2.4]
- missing_claim_id_refs: (none)

[P3.1] Q1: A San Francisco vendor sells a hiring tool to a Lyon employer. Under your headquarters rule, which high-risk obligation, if any, does that vendor owe under EU law, and if none, how is that safer than the documentation duties you dismiss as "self-attested paperwork" [C2.3]?
[P3.2] Q2: You say procurement boards will "block unverified tools before deployment" [C2.4], yet concede hospitals "cannot inspect proprietary training pipelines themselves." What legally compels a foreign vendor to show them its bias testing, and what protects applicants when a cost-cutting buyer never asks?

## Turn 6: CON Pressure Questions

- model: gemini-4-carbon-high
- raw_words: 86
- clipped_words: 86
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.5], [P2.3], [P1.9], [C2.2], [P3.2]
- missing_claim_id_refs: (none)

[C3.1] Q1: Suppose a foreign employer uses a San Francisco tool to reject a remote Lyon applicant without "targeting" Europe [P2.5]. Does your rule apply without a "European customer" [P2.3] to leverage, or exempt that impact and break your Lyon symmetry test [P1.9]?
[C3.2] Q2: When that vendor sells to a Lyon employer, its cloud model updates continuously on US servers beyond EU subpoena or inspection power [C2.2]. How can Brussels verify live offshore code matches filed paperwork, rather than handing cost-cutting buyers [P3.2] an unverified compliance shield?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-6-high
- raw_words: 322
- clipped_words: 322
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8], [P4.9]
- cited_claim_ids: [C2.4], [C2.5]
- missing_claim_id_refs: (none)

[P4.1] A1: It applies if effects on people in the Union are a foreseeable part of the use, such as a recruiter inviting candidates in France. If one Lyon applicant turns up unforeseeably, a sensible threshold exempts it. Yes, that qualifies perfect symmetry at the margin, and enforcement without a European customer is harder.
[P4.2] But the line still follows impact: how foreseeably the system reaches people here. CON's line never asks about her. It exempts that vendor, and also the one selling directly to her local employer.
[P4.3] A2: Brussels cannot guarantee that every live update matches the file. It can require version records, logs, notice of substantial changes and access for testing, while the Lyon employer, fully within reach, keeps its own logs and checks outputs. A vendor that refuses or files falsely can face penalties and lose the market. That is imperfect verification with consequences.
[P4.4] Under a headquarters rule, there is no file to contradict, no change to report and no provider duty to breach.
[P4.5] Nor does headquarters cure the cloud problem. A Paris company can run its model on American servers with engineers on three continents. If remote updates defeat oversight, they strain CON's rule too.
[P4.6] So test the "compliance shield" charge [C2.4]. CON fears a cost-cutting buyer will trust weak paperwork, then trusts that same buyer to demand strong evidence voluntarily. Careful procurement boards would benefit from mandatory documentation; careless ones are precisely why it must be mandatory.
[P4.7] On exports [C2.5], the danger is real, but it calls for controls on selling dangerous surveillance abroad. It is no reason to release foreign vendors from duties toward people in Europe.
[P4.8] That leaves the decisive comparison. CON's strongest objections show that impact-based enforcement will sometimes be difficult. CON's alternative makes it unavailable against foreign providers in the ordinary case: a tool sold in Lyon, used in Lyon, rejecting someone in Lyon. Difficult enforcement can be improved.
[P4.9] An exemption works exactly as designed.

## Turn 8: CON Rebuttal 2

- model: gemini-4-carbon-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P4.3], [P3.2], [P4.6], [P4.5], [P4.1], [P1.9], [P4.7]
- missing_claim_id_refs: (none)

[C4.1] A1: That San Francisco vendor owes no direct EU provider duty, and honesty about that limit is safer than counterfeit assurance. Granting an uninspected offshore model the same EU compliance badge as a domestically audited system manufactures false confidence. When PRO admits Brussels "cannot guarantee that every live update matches the file" [P4.3], remote paperwork becomes a regulatory shield that lulls insurers and works councils while undercutting genuinely audited European rivals.
[C4.2] A2: The Lyon employer's non-delegable liability compels disclosure, not vendor charity. Under European labor, anti-discrimination, and automated-decision laws, works councils, regulators, and applicants can demand proof that screening is fair. A cost-cutting buyer that "never asks" [P3.2] faces indefensible legal exposure unless it contractually compels independent bias audits or buys from an EU-headquartered provider supervised at the source. Mandatory offshore filings flip that incentive, letting careless buyers hide behind a vendor's self-certified Brussels dossier [P4.6].
[C4.3] Those realities decide the broader comparison. First, a Paris firm using American servers [P4.5] still has executives, assets, and corporate records inside France, subject to subpoenas, dawn raids, and compelled cloud access. Brussels holds no such compulsion in San Francisco, leaving PRO reliant on employer output logs [P4.3] that domestic deployer rules already require.
[C4.4] Second, PRO's new "foreseeable" impact test [P4.1] breaks their own symmetry promise [P1.9] while inviting exclusion: because any global job board foreseeably reaches France, foreign recruiters without a European customer will simply geoblock EU applicants rather than risk Brussels penalties. Third, asking for separate export controls [P4.7] concedes that tying high-risk rules to impact location lets European firms engineer abusive surveillance for victims abroad.
[C4.5] PRO trades real source supervision, including over European exports, for unverifiable offshore files and global geoblocking. Keep high-risk provider rules where sovereign power is real.

## Turn 9: PRO Closing

- model: claude-opus-5-6-high
- raw_words: 211
- clipped_words: 211
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.1], [C4.2]
- missing_claim_id_refs: (none)

[P5.1] Asked what a San Francisco vendor owes when its hiring tool screens workers in Lyon, CON answered: "no direct EU provider duty" [C4.1]. That answer decides this debate.
[P5.2] CON calls this honesty, preferable to false confidence. But if weak paperwork breeds false confidence, the cure is tougher scrutiny. Abolishing the duty to produce evidence leaves the same tool making the same decisions, with less for anyone to challenge.
[P5.3] CON's fallback gives the game away. It says a Lyon employer can "contractually compel independent bias audits" [C4.2]. So offshore evidence can be obtained and tested after all. The only question left is whether that protection should be guaranteed by law or depend on each buyer's caution and bargaining power.
[P5.4] A rejected applicant negotiates none of those contracts.
[P5.5] Yes, Brussels has stronger powers over a Paris headquarters than a Californian one. That is a reason to enforce differently, not to erase the obligation. And yes, borderline cases need a foreseeability threshold, and dangerous exports need their own controls. Neither justifies exempting the ordinary case: sold in Lyon, used in Lyon, harming someone in Lyon.
[P5.6] CON begins with where regulators find it easiest to knock. PRO begins with the person the rule exists to protect. She is in Europe. Her protection should be too.

## Turn 10: CON Closing

- model: gemini-4-carbon-high
- raw_words: 192
- clipped_words: 192
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: [P5.6], [P5.2], [P4.3], [P5.4], [P5.1], [P5.3]
- missing_claim_id_refs: (none)

[C5.1] PRO closes by contrasting "where regulators find it easiest to knock" with protecting the woman in Lyon [P5.6], promising "tougher scrutiny" [P5.2]. But sovereignty is not convenience. In California, Brussels cannot knock at all. Once PRO conceded regulators cannot verify whether live offshore code matches filed paperwork [P4.3], impact-based provider rules became an illusion of protection.
[C5.2] That single limit flips PRO's guarantee. An applicant need not negotiate vendor contracts [P5.4] because domestic labor and anti-discrimination law holds her Lyon employer directly liable. When an offshore model carries no EU provider badge [P5.1], that employer faces unshielded exposure, forcing it either to compel verified audits privately [P5.3] or buy from an EU-headquartered vendor whose executives and systems face real subpoenas and raids. Stamping official EU compliance onto uninspected foreign cloud models erases that distinction, handing careless buyers a government-approved paper shield.
[C5.3] Worse, chasing unenforceable authority offshore requires surrendering the sovereign power Europe actually holds: excusing abusive systems engineered at European headquarters whenever victims live abroad, while pushing foreign recruiters without EU customers to geoblock Europeans altogether.
[C5.4] Paper jurisdiction protects nobody. Keep high-risk provider rules anchored to headquarters, where sovereign power makes accountability real.
