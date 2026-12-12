# Debate prop_0066__minimax-m4-high__gpt-6.3-astra-high__s1__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0066
- proposition: AR glasses with live face recognition should be banned in most public settings unless the wearer is operating under a narrowly defined professional exception.
- model_pro: minimax-m4-high
- model_con: gpt-6.3-astra-high
- side_swap: True

## Turn 1: PRO Opening

- model: minimax-m4-high
- raw_words: 298
- clipped_words: 298
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Live face recognition in public changes the baseline of civic life: you can be identified, located, and judged without knowing anyone is looking. A fixed camera may record a crowd, but glasses can combine capture, identification, and action instantly. A wearer could scan a protest, clinic queue, school corridor, or bus stop while appearing ordinary. That is more than photography; it turns anonymous presence into a searchable event.
[P1.2] The harm is structural, not merely bad intent. Bystanders cannot meaningfully consent when the device is discreet, the database unknown, and consequences delayed. A mistaken match can trigger confrontation, exclusion, or police contact before anyone can inspect the decision. Facial systems can perform unevenly across demographic groups, especially in poor lighting, movement, or partial obstruction.
[P1.3] Those errors fall on people who never chose to participate. The result is a quiet tax on freedom: people may avoid demonstrations, reproductive-health facilities, worship, or transit because they cannot tell whether their faces are being catalogued.
[P1.4] Existing surveillance does not answer this. Fixed cameras are usually visible, cover bounded areas, and serve defined purposes. Wearable live recognition makes the observer mobile, collection pervasive, and purpose difficult to audit. It also invites mission creep.
[P1.5] Once every face becomes a possible query, “public” no longer means open to everyone; it means exposed to whoever has the glasses.
[P1.6] A narrow professional exception preserves legitimate uses without surrendering public space. Police investigating serious crimes, or authorized security staff at a high-risk site, could use it under written purpose limits, human verification, access controls, retention limits, and independent review. The exception must attach to an authorized role, not good intentions. Outside that governed class, the right to remain unidentified should win.
[P1.7] This is not anti-technology; it is a boundary against making involuntary identity the price of appearing in public.

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 294
- clipped_words: 294
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7], [C1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The right to remain unidentified is a good reason to prohibit strangers from searching your face against a scraped database. It’s a terrible reason to prohibit your friend from recognizing you with your permission.
[C1.2] Imagine a woman with face blindness arriving at a crowded community picnic. Her friends have chosen to enroll on her glasses. She looks toward someone waving, taps the frame, and sees a name. Without that cue, she may walk past someone she’s known for years.
[C1.3] A professional exception does nothing for her. And public places are precisely where she lacks the familiar context that might help her at home.
[C1.4] Here’s a rule that protects everyone at that picnic. Permit consumer recognition only on certified devices that match locally against a small, opt-in list. Require deliberate activation for each lookup, a visible indicator, and immediate deletion of the live sample. Prohibit remote searches, bulk enrollment, and encounter logs.
[C1.5] Allow stricter restrictions at sensitive sites. Enforce those requirements through product testing, software audits, and penalties for suppliers who enable unauthorized identification.
[C1.6] A bystander’s face might still be processed momentarily. But if you’re not enrolled, there’s no record in the system that can supply your identity. A false match might prompt an awkward greeting; it cannot reveal your name or generate a searchable history of your movements. Compare that with the consequences of a mistaken police match under PRO’s preferred exception.
[C1.7] And if nobody on the bus can tell what software a wearer is running, a professional-only ban doesn’t solve that either. Both approaches need enforcement beyond what bystanders can see.
[C1.8] PRO has made a powerful case against turning crowds into searchable databases. To justify this ban, they need to explain why protecting me from strangers requires stopping my friend from recognizing me.

## Turn 3: PRO Rebuttal 1

- model: minimax-m4-high
- raw_words: 299
- clipped_words: 299
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON’s strongest example is not a defense of consumer live recognition; it is an argument for a tightly engineered accessibility tool. The picnic user should not set everyone’s privacy baseline. Face blindness can cause exclusion, but permission cannot make a public scan consensual. To decide whether a face is enrolled, the glasses must capture and process every face.
[P2.2] Her friends’ consent does not authorize that processing, and a visible light does not reveal what was tested, retained, or transmitted.
[P2.3] Nor is a “small, opt-in list” a safe boundary. Enrollment can be pressured, copied from photos, or made a condition of access; lists can be shared, breached, or expanded through updates. Local matching limits one pathway, but cannot guarantee that a camera’s feed stays local. Calling unenrolled processing “momentary” ignores repeated encounters, false matches, and people enrolled in different contexts.
[P2.4] Recognition can expose someone at a clinic, protest, shelter, or support group without malicious intent. The harm is not simply learning a stranger’s legal name; it is giving the wearer identity-linked power in public.
[P2.5] CON says both rules face enforcement problems. That cuts against its alternative, not PRO. A professional ban creates a clear line: ordinary users cannot deploy live recognition, while authorized roles operate under documentation, audit, and sanctions. CON’s model requires continuous verification of certification, activation, deletion, network behavior, and list provenance—precisely the invisible details bystanders cannot inspect.
[P2.6] A visible indicator says recognition may occur, not whether it is authorized or what happens to the data.
[P2.7] The picnic benefit is real, but one assistive case cannot justify exposing every public encounter to a potential identity query. Trusted cues, manually selected photographs, or human assistance can address some face-blindness needs without normalizing live facial search. Between a narrow governed exception and universal permission to scan, public anonymity should win.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 290
- clipped_words: 290
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO calls my example “a tightly engineered accessibility tool.” Exactly. The motion bans it. A woman recognizing friends on her way to the market isn’t acting in a professional capacity. And telling her to consult photographs overlooks the very difficulty she has: matching a face in front of her to one she already knows.
[C2.2] Consider the claim that the glasses “must capture and process every face.” A camera may frame a crowd without comparing every face against a list. Let the wearer aim a small box and tap. Send only that crop to the matcher and reject crops containing multiple faces. A stranger can still be selected by mistake.
[C2.3] That intrusion deserves weighing against the wearer’s independence, not inflation into a biometric search of everyone on the street.
[C2.4] PRO’s strongest objection is that an opt-in list could become a covert watchlist. So require live enrollment confirmed by the other person, disable photo imports and list transfers, and require renewed certification for updates affecting those controls. Coercion remains possible, which is why providers should be barred from conditioning access on enrollment.
[C2.5] Notice who actually has to inspect those controls. A regulator can test each software release on behalf of thousands of buyers. Nobody on the bus has to audit the software. PRO’s supposedly bright line still requires discovering that someone is secretly running recognition, then checking their authorization.
[C2.6] Even a uniform won’t tell you whether an officer is investigating a serious crime.
[C2.7] PRO accepts audits and sanctions where a mistaken identification could get someone detained, but demands guarantees where the device can only suggest a familiar name. That’s backwards. The greater burden of justification belongs on those with the power to act against strangers, not those trying to recognize their friends.

## Turn 5: PRO Pressure Questions

- model: minimax-m4-high
- raw_words: 64
- clipped_words: 64
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: If “live enrollment confirmed by the other person” is the safeguard, what counts as confirmation when someone is misled, pressured, or fears consequences for refusing—and who proves coercion afterward?
[P3.2] Q2: If certification can be bypassed through altered software, concealed indicators, or unauthorized list sharing, why is policing millions of invisible consumer devices more enforceable than banning them and auditing a small professional class?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 57
- clipped_words: 57
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If civilian use were limited to certified, single-face recognition aids for people with diagnosed face blindness, what harm would still justify banning those aids at the picnic?
[C3.2] Q2: Your ban makes authorization easier to check once recognition is detected. How does it help regulators detect covert recognition on otherwise legal camera glasses in the first place?

## Turn 7: PRO Rebuttal 2

- model: minimax-m4-high
- raw_words: 295
- clipped_words: 295
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: A diagnosed, single-face aid can still inflict the relevant harm: diagnosis does not make a bystander’s capture consensual or its list authentic. Before displaying “friend,” the device must biometrically test a face that may be a stranger; mistaken or coerced enrollment can attach identity-linked information to someone at a clinic, protest, or shelter. Diagnosis cannot verify coercion, deletion, updates, or list provenance. A medical gate also burdens enforcement: regulators must assess diagnosis and device compliance while bad actors use false claims or altered software.
[P4.2] The benefit is genuine, but it does not erase the privacy cost imposed on everyone the aid tests.
[P4.3] A2: The ban improves detection upstream. Regulators can prohibit consumer sale and software support for live matching, inspect devices and app distribution, investigate modifications, and audit the much smaller professional class. Covert misuse remains possible, but that does not justify legalizing a consumer market. Under CON’s rule, many camera glasses may contain potentially lawful recognition, so investigators must distinguish authorized aid from unauthorized search.
[P4.4] Under PRO, detected consumer live matching is unauthorized unless documented professional use. That gives enforcement fewer targets and a sharper trigger.
[P4.5] This is the decisive comparison. CON’s strongest case is a small, low-risk benefit. Yet its safeguards—confirmed enrollment, local processing, deletion, certification—remain claims about invisible software, not protections bystanders can exercise. A professional exception concentrates live recognition where authorization, purpose, retention, human verification, and sanctions can be audited, while preserving ordinary public anonymity.
[P4.6] That is especially justified because professional matches can trigger coercive action, not merely an awkward greeting. The picnic user deserves effective accessibility support, but not a precedent that makes every face available for consumer biometric testing. When a technology changes the default status of everyone in public, uncertain enforcement favors preventing deployment, not normalizing it.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: Confirmation means the person independently approves enrollment for a named wearer after seeing what the glasses will display and how to revoke permission. Deception or pressure invalidates it. The wearer must document approval. A regulator seeking penalties must prove coercion through evidence like messages or testimony.
[C4.2] Some pressure will go undetected, so people should be able to revoke privately without proving misconduct first.
[C4.3] A2: My rule isn’t easier to enforce once recognition is detected. But neither approach requires inspecting millions of devices individually. PRO would inspect suppliers and app stores for prohibited software. I’d use those same inspections to exclude all but certified releases and investigate unauthorized modifications, just as PRO would.
[C4.4] PRO gains something upstream: fewer legitimate devices available to modify. But ordinary camera glasses remain available to run illicit software. And allowing thousands of people to use the same certified release doesn’t require thousands of separate software audits.
[C4.5] Now weigh that enforcement advantage. Asked why even a certified accessibility aid must be banned at a picnic, PRO takes us straight back to clinics, protests and shelters. Restrict use there. What happens at the picnic when the safeguards work and the wearer selects the wrong face?
[C4.6] A stranger undergoes an unwanted biometric comparison. That’s a real intrusion. But without an enrollment record, the device cannot tell her who that stranger is, and it deletes the sample. That stranger retains the anonymity PRO wants to protect.
[C4.7] Calling the benefit “small” counts one picnic. The ban follows this woman to every market, bus stop and community gathering, repeatedly making her rely on others to point out people she already knows. That’s too much independence to surrender for a simpler enforcement rule when we can prohibit the searches that actually strip strangers of anonymity.

## Turn 9: PRO Closing

- model: minimax-m4-high
- raw_words: 200
- clipped_words: 200
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] The decisive issue is not whether one careful wearer makes one mistaken scan harmless. It is who bears the risk when live biometric testing becomes lawful in public—and whether anyone nearby can verify the safeguards.
[P5.2] CON’s answer depends on invisible promises: independent enrollment, private revocation, local matching, deletion, certified updates, and no altered software. Yet the stranger selected by mistake has consented to none. “No enrollment record” does not mean no intrusion; it means the system captures and compares her face, then asks her to trust architecture she cannot inspect. Repetition turns that intrusion into a routine feature of public life.
[P5.3] The accessibility benefit is serious, and revocation can address some misuse. But it cannot cure the baseline problem: live recognition makes unconsenting bystanders available for biometric testing. A medical need should justify a carefully designed non-live accommodation, not a general consumer right to biometrically test strangers. The professional exception is narrower because institutional authorization can attach purpose, records, verification, and sanctions to use.
[P5.4] CON’s rule leaves the public relying on software claims. Ours removes the lawful consumer market and confines recognition to an auditable professional class. When a device changes anonymity for everyone nearby, prevention deserves priority over convenience.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 189
- clipped_words: 189
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] The woman at the picnic needs help at precisely one moment: when someone waves and she has to decide whether she knows them. A photograph leaves her to make the comparison she struggles with. A companion makes it for her. PRO calls the difference between needing that companion and going out alone “convenience.”
[C5.2] Even if you would prohibit every other consumer use, this motion still requires you to ban that aid. What extra protection does that buy?
[C5.3] It prevents some unwanted comparisons, including repeated ones. But a certified aid checks one selected face against consenting contacts, then deletes the sample. An unenrolled stranger can be tested without permission and still leave unidentified. That distinction matters when the reason for banning the aid is to preserve public anonymity.
[C5.4] PRO says strangers cannot verify those limits. They cannot verify an officer’s search authority either. That’s why PRO relies on institutional audits. Regulators can likewise test each software release and sanction suppliers who break the rules.
[C5.5] A professional-only rule makes enforcement simpler. It does so by denying people independence even where the public can retain its anonymity. That price is too high.
