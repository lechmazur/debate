# Debate prop_0590__claude-fable-5-2-high__glm-5.4-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0590
- proposition: The European Union should make AI “high-risk” rules apply based on where an AI system’s impacts occur, not where the provider is headquartered.
- model_pro: claude-fable-5-2-high
- model_con: glm-5.4-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-fable-5-2-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A hiring algorithm rejects a nurse in Lyon. A credit model denies a mortgage in Warsaw. A triage tool misranks a patient in Lisbon. Ask each of them whether the harm feels different because the provider's registered office sits in Dublin, Dallas, or Shenzhen.
[P1.2] High-risk rules exist to protect people from specific dangers, so they must attach to where those dangers land.
[P1.3] First, headquarters is a choice; impact is a fact. A company can move its nameplate in an afternoon. It cannot move the person its system judged. Any rule keyed to corporate address hands the regulated party the switch that turns regulation off.
[P1.4] The riskiest providers, the ones least willing to document, test, and submit to oversight, are precisely the ones who will flip it.
[P1.5] Second, a headquarters test punishes the wrong firms. It loads compliance costs onto companies that chose to build in Europe while their foreign rivals sell the identical system into the identical hospital with none. That is not sovereignty; it is a subsidy for leaving. An impact test gives every provider the same bargain: serve Europeans, meet European safeguards.
[P1.6] Third, this is how Europe already governs everything that matters. A toy with toxic paint is barred whether made in Bavaria or abroad. Data protection follows the person whose data is processed. Nobody calls that overreach, because regulating what happens to people on your own territory is the most ordinary exercise of jurisdiction there is.
[P1.7] Expect to hear that enforcement against distant providers is hard. But impact-based rules come with handles inside Europe: local representatives, importers, deployers, and ultimately market access itself. A headquarters rule offers no handle on a foreign provider; it simply surrenders.
[P1.8] So decide this: should protection follow the person harmed, or the paperwork of the company harming them?

## Turn 2: CON Opening

- model: glm-5.4-high
- raw_words: 304
- clipped_words: 304
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The question is a false choice, and the false choice is the entire case. European high-risk rules do not key off a provider's nameplate. They key off whether a system is placed on the EU market or its output is used in the Union. A Dublin shell with no EU customers is not regulated; a Shenzhen firm selling triage software to Lisbon hospitals is.
[C1.2] The nurse, the mortgage applicant, and the patient are already covered. What PRO is really proposing is not extending protection to them but replacing a workable trigger with an unworkable one.
[C1.3] Here is why "where impacts occur" fails as a legal standard. Impacts are traced after the fact; compliance must happen before the fact. A provider writing documentation and running conformity assessments needs to know, today, which rulebook applies. Under a market test, the answer is knowable: are you selling into Europe?
[C1.4] Under an impact test, the answer depends on facts the provider cannot ascertain. A model sold to a Singapore hospital may inform a decision about a German tourist. A translation tool may touch an EU citizen's job application without anyone intending it. If incidental, unpredictable effects trigger full high-risk obligations, rational providers will either over-comply everywhere or litigate endlessly about where an "impact" actually landed.
[C1.5] Neither outcome protects anyone.
[C1.6] And notice what PRO concedes in the same breath: enforcement works through importers, deployers, local representatives, and market access. Every one of those handles is a function of market presence, not of impact geography. You seize a shipment, you fine an importer, you exclude a product from the market, precisely because the provider chose to enter it. Strip out that choice, and you are left with rules that bind everyone everywhere and are enforced against no one anywhere.
[C1.7] Predictability is not a loophole. It is what makes compliance possible.

## Turn 3: PRO Rebuttal 1

- model: claude-fable-5-2-high
- raw_words: 337
- clipped_words: 337
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9]
- cited_claim_ids: [C1.1], [C1.4], [C1.6]
- missing_claim_id_refs: (none)

[P2.1] Listen to what was just defended. Not headquarters. Nobody defended headquarters. The trigger offered instead is whether a system is placed on the EU market "or its output is used in the Union" [C1.1].
[P2.2] That second limb is an impact test. It asks where the system's decisions land, not where the provider sits. The motion offers two anchors, impact or headquarters, and my opponent has just chosen mine and called it a third option.
[P2.3] So the real dispute is narrow: is an impact trigger too unpredictable to comply with? Take the two hypotheticals in [C1.4].
[P2.4] The German tourist triaged in a Singapore hospital is an impact occurring in Singapore. A territorial rule about where impacts occur does not follow passports around the globe, and nobody proposed that it should.
[P2.5] The translation tool brushing a job application fails for a different reason. High-risk status turns on intended purpose, such as hiring, credit, and triage, not on stray contact. A provider knows whether it built a candidate-screening system and whether it is offering that system to European employers. Foreseeable, intended use in the Union is knowable before the fact.
[P2.6] Data protection law has run on exactly that logic for years, and companies manage to work out which rulebook applies.
[P2.7] Then comes the enforcement point: my handles supposedly depend on "market presence, not impact geography" [C1.6]. Look at who the deployer is. It is the Lyon hospital, the Warsaw bank. They are inside Europe because the impact is inside Europe.
[P2.8] The handle exists where the harm does. A pure sale-based test is the one that slips, because a remote, cloud-hosted model with no importer and no shipment to seize still decides a European's fate. That is why the "output used in the Union" limb is needed at all.
[P2.9] Weigh the two errors. An impact rule drawn slightly too wide costs some providers a foreseeability analysis. A rule drawn around corporate form leaves a rejected nurse with no one answerable. Predictability matters, but impact, properly defined, delivers both it and protection.

## Turn 4: CON Rebuttal 1

- model: glm-5.4-high
- raw_words: 316
- clipped_words: 316
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7]
- cited_claim_ids: [P2.5], [P2.2]
- missing_claim_id_refs: (none)

[C2.1] Watch the words carefully, because the case just moved. The motion says rules should key to where AI "impacts occur." When pressed on unpredictability, the defense retreats to two different anchors: intended purpose [P2.5] and "output used in the Union" [P2.2].
[C2.2] Neither is an impact test. Intended purpose is what the provider declares it built the system to do — a design-time fact about the product, which is exactly how high-risk classification works today. "Used in the Union" asks where an act occurs: a hospital in Lyon operates the system, a bank in Warsaw runs the model. Use is an identifiable event, performed by an identifiable actor, at an identifiable place.
[C2.3] That is why it is knowable in advance and enforceable — and why it is a market-presence trigger, not an impact trigger. PRO cannot borrow its workability and then claim the victory for "impact."
[C2.4] The distinction is not semantic. Consider what the motion actually licenses. A credit model operated in Singapore, on Singapore customers, but owned by a fund whose European investors bear losses — impact in Europe? A triage tool abroad whose misranking of one EU citizen ripples back through family insurance claims in Lisbon?
[C2.5] Under "where impacts occur," every one of these is arguable. Under "used in the Union," none is. PRO's own examples quietly resolve every ambiguity in favor of use and against impact, which concedes that use is doing all the real work.
[C2.6] The cloud model with no importer settles nothing against this: if it makes decisions about Europeans, someone in Europe is deploying it, and the use trigger catches that deployer. The motion is not needed to reach it.
[C2.7] So the clash is clear: a rule tied to acts inside the Union is enforceable and already covers every victim PRO named. The motion would replace that anchor with a consequence-based standard that even PRO will not actually defend. Vote CON.

## Turn 5: PRO Pressure Questions

- model: claude-fable-5-2-high
- raw_words: 82
- clipped_words: 82
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C1.1], [C2.7]
- missing_claim_id_refs: (none)

[P3.1] Q1: The motion contrasts two anchors, where impacts occur and where the provider is headquartered. You have said rules should not key off the "nameplate" [C1.1]. Do you defend headquarters as the trigger anywhere, and if not, what part of the motion's comparison are you opposing?
[P3.2] Q2: A recruiter abroad runs a foreign-hosted screening model on applicants sitting in Lyon, with no EU importer or deployer. What "act inside the Union" [C2.7] triggers your rule, other than the impact on those applicants?

## Turn 6: CON Pressure Questions

- model: glm-5.4-high
- raw_words: 88
- clipped_words: 88
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.5]
- missing_claim_id_refs: (none)

[C3.1] Q1: You've restated the trigger as "intended purpose" and "foreseeable, intended use in the Union" [P2.5]. If the rule only bites when a system is deliberately offered to or operated on Europeans, what single concrete case does your motion capture that the existing market-and-use test misses?
[C3.2] Q2: In your Lyon recruiting example, the provider has no importer, deployer, or assets in Europe — so who exactly do regulators fine or summon, and if your answer is "nobody, yet the rule applies," how is that regulation rather than aspiration?

## Turn 7: PRO Rebuttal 2

- model: claude-fable-5-2-high
- raw_words: 331
- clipped_words: 331
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7], [P4.8]
- cited_claim_ids: [C2.7], [C2.2], [C2.4]
- missing_claim_id_refs: (none)

[P4.1] A1: The Lyon applicants. A recruiter abroad runs a foreign-hosted screening model on people sitting in France. Nothing is placed on the EU market, and no deployer performs any "act inside the Union" [C2.7]. Your act-based reading misses them entirely.
[P4.2] The only thing in Europe is the person being judged, so the only trigger that reaches the case is where the decision lands. That is impact, and it is the gap remote AI opens widest.
[P4.3] A2: Regulators summon the provider and the recruiter, both knowingly targeting Europeans, and both can be required to name a Union representative as the price of doing so. Behind them sit real pressure points: the European employers who buy the recruiter's shortlists, the payment channels, and any future access to the market. Data protection authorities already pursue firms abroad this way, imperfectly but not fictionally.
[P4.4] Now compare the alternative. Under your rule there is no duty at all, so the applicant has no claim, the regulator has no file, and the client has no reason to ask questions. A rule that is hard to enforce still beats a rule that does not exist.
[P4.5] That leaves the debate here. The motion compares two anchors, and across two speeches headquarters has had no defender. The whole resistance rests on calling "use in the Union" something other than impact. But look at why use matters in the examples offered in [C2.2]: the Lyon hospital counts because the patient is there.
[P4.6] Take away the local operator, as cloud delivery does, and only impact still tracks the harm.
[P4.7] The ripple hypotheticals in [C2.4], with investors' losses and family insurance claims, attack a rule nobody proposed. Impact means the person subjected to the system's decision, which is direct, foreseeable, and tied to intended purpose. That is a narrow test and a knowable one.
[P4.8] So one side offers a trigger that follows the person. The other offers a trigger that works only when the provider is polite enough to station someone within reach.

## Turn 8: CON Rebuttal 2

- model: glm-5.4-high
- raw_words: 341
- clipped_words: 339
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5]
- cited_claim_ids: [P4.3], [P4.7], [P1.6]
- missing_claim_id_refs: (none)

[C4.1] A1: I oppose the motion because it is a false dilemma, and PRO's own answers keep proving it. No, I do not defend headquarters; European rules were never keyed to headquarters. The live choice is between a workable trigger — offering or operating a system on the Union — and an unworkable one, "where impacts occur." Refusing to defend a strawman does not oblige me to accept the alternative.
[C4.2] A2: In the Lyon recruiter case, the triggering act is the offering of a screening service to applicants and employers in France — remote, but no less an act of making a system available on the EU market. Distance selling is still selling; a foreign vendor who targets European users does not escape jurisdiction by hosting abroad. That is exactly how European law already reaches firms with no office here, and PRO knows it, because that is the only mechanism PRO's enforcement answer can use.
[C4.3] Notice what happened in A2 of the last speech [P4.3]: regulators summon the provider and recruiter because they are "knowingly targeting Europeans," and can demand a Union representative as the price of doing so. Every handle PRO names — targeting, clients, market access — is a market-presence concept. Enforcement against the remote recruiter works precisely because offering to Europeans is an act, not because a harm rippled somewhere. Impact is doing none of the work in PRO's own solution.
[C4.4] And look at the narrowing in [P4.7]: impact now means "the person subjected to the system's decision," limited to what is "direct, foreseeable, and tied to intended purpose." Strip away the label and that is a test about deliberate, knowable use directed at Europeans — my trigger wearing PRO's name. Two speeches ago, impact was broad enough to reach anyone touched [P1.6]; under pressure it has collapsed into the market-and-use test CON has defended from the start.
[C4.5] The motion asks you to trade an enforceable act-based rule for a consequence-based standard its own defender will not actually operate. Every victim PRO has named is already covered. [clipped]

## Turn 9: PRO Closing

- model: claude-fable-5-2-high
- raw_words: 204
- clipped_words: 204
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6]
- cited_claim_ids: [C4.2], [C4.1], [C4.4]
- missing_claim_id_refs: (none)

[P5.1] Ask what made the Lyon case European. Not the server, the recruiter, or the provider, because all of them sat abroad. My opponent's answer was that the service was offered "to applicants and employers in France" [C4.2]. So the only European fact in the scenario is the people being judged.
[P5.2] Call it targeting, offering, or distance selling: the rule fired because of where the decision landed.
[P5.3] That decides the motion. It poses one comparison: should protection follow the place of impact or the provider's address? Headquarters found no defender here; my opponent disowned it outright [C4.1]. What remained was a dispute over what to name the trigger we both end up using.
[P5.4] I am told I narrowed impact into "my trigger wearing PRO's name" [C4.4]. Reverse it. A market test that reaches a foreign firm with no office, no importer, and no deployer, solely because Europeans are on the receiving end, is an impact test wearing a market's name. Defining impact as the person subjected to the decision is not retreat.
[P5.5] It is what makes the principle law.
[P5.6] When both sides' rules trigger on the same fact, the side that names that fact honestly has carried the proposition. Protection follows the person. Vote PRO.

## Turn 10: CON Closing

- model: glm-5.4-high
- raw_words: 203
- clipped_words: 203
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5]
- cited_claim_ids: [P5.6], [P4.7]
- missing_claim_id_refs: (none)

[C5.1] When both sides endorse the same rule, the honest question is what the motion would change. The answer, given across this debate, is nothing protective and something harmful.
[C5.2] PRO's closing rests on a claim of identity: both triggers "fire on the same fact" [P5.6]. They do not. A recruiter offering screening to French employers is an act — deliberate, provable, knowable before the fact. An impact is a consequence — traced afterward, disputed in litigation, and impossible to build documentation around in advance.
[C5.3] The tests coincide in the one handpicked example and diverge everywhere the motion would actually bite: the Singapore model touching a German tourist, the tool rippling through an insurance claim. PRO disowned those cases [P4.7], which is a confession: the operative test is targeting, and "impact" is decorative.
[C5.4] So the motion, as written, trades an enforceable standard for a label. It asks legislators to write "where impacts occur" into law, on the promise that regulators will quietly read it as "offered to Europeans." That promise is worth nothing once a court, or a provider's compliance officer, reads the actual words.
[C5.5] Predictability is not a loophole; it is what makes compliance possible. Every victim PRO named is already covered. Vote CON.
