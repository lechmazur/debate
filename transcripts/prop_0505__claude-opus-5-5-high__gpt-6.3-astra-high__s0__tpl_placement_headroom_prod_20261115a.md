# Debate prop_0505__claude-opus-5-5-high__gpt-6.3-astra-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0505
- proposition: Privacy law should prohibit training commercial AI systems on identifiable personal communications without opt-in consent.
- model_pro: claude-opus-5-5-high
- model_con: gpt-6.3-astra-high
- side_swap: False

## Turn 1: PRO Opening

- model: claude-opus-5-5-high
- raw_words: 296
- clipped_words: 296
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7], [P1.8], [P1.9]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] Your emails, texts, and DMs were written for chosen readers. Converting them into training data, without asking, turns a conversation into a sellable asset. That is the practice this motion bans, and it should be banned for three reasons.
[P1.2] First, consent was never given. When you message your doctor or your sister, you agree to a service delivering that message. You did not agree to have your grief, your diagnosis, or your affair absorbed into a product sold to strangers. Burying a training clause in terms of service nobody reads is not consent; it is extraction with paperwork.
[P1.3] Opt-out regimes make this worse. They rely on defaults most people never change, which is exactly why companies prefer them.
[P1.4] Second, the harm is not hypothetical. Large models can memorize and reproduce chunks of training data, and researchers have coaxed models into emitting phone numbers, addresses, and verbatim text. Once private communications are inside model weights, there is no reliable delete button. You cannot recall a secret from a model the way you delete an email.
[P1.5] Prevention at the training stage is the only control that works.
[P1.6] Third, the chilling effect. If every private message might become training material, people self-censor: journalists' sources, abuse survivors, patients. Private communication is the infrastructure of trust. Treat it as free raw material and that trust collapses.
[P1.7] Notice how narrow this rule is. It covers identifiable personal communications used for commercial training. Companies can still train on public web text, licensed data, synthetic data, properly de-identified material, and anything users genuinely opt into. If a product is valuable, ask people; many will say yes.
[P1.8] The only business model this blocks is one that depends on people not knowing.
[P1.9] CON must defend that model. The question is simple: who owns your private words?

## Turn 2: CON Opening

- model: gpt-6.3-astra-high
- raw_words: 293
- clipped_words: 293
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] You know two people named Alex. One is your divorce lawyer. The other coaches your daughter’s soccer team. Just before you email the coach your financial records, your mail app asks, “Did you mean the other Alex?”
[C1.2] A commercial email app can train a small model on your device to learn which subjects you normally discuss with which recipients. Neither the messages nor the model leave your phone for training. Nobody sells your words. Yet the proposition prohibits that training by default because those are identifiable personal communications.
[C1.3] PRO’s substitutes miss the point. Public text and synthetic messages can teach a system what financial records look like. They cannot teach it which Alex you discuss money with. Replacing names with codes doesn’t anonymize the history when the app can link each code back to a real person.
[C1.4] Why not ask? Because PRO is right about one thing: most people stick with defaults. Require affirmative enrollment and people who skip a setup prompt lose a safeguard they may never think to seek until after a breach. And whose consent counts?
[C1.5] Your correspondence contains both sides of the conversation. Giving every correspondent a veto makes even your own device’s use of that history depend on their permission.
[C1.6] Draw the legal line at purpose and exposure. Require explicit permission before a provider can repurpose private correspondence for a general model sold to strangers. Allow narrowly tailored protective training by default under enforceable conditions: local processing, no export, clear notice, a simple off switch, and deletion of the learned profile on demand.
[C1.7] PRO’s memorization argument explains why we should keep secrets out of shared models. It cannot explain why privacy law should make it harder for your phone to keep those secrets out of the wrong inbox.

## Turn 3: PRO Rebuttal 1

- model: claude-opus-5-5-high
- raw_words: 334
- clipped_words: 334
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7], [P2.8], [P2.9], [P2.10]
- cited_claim_ids: [C1.6]
- missing_claim_id_refs: (none)

[P2.1] Start with what CON has conceded. In [C1.6], they agree providers need "explicit permission before a provider can repurpose private correspondence for a general model sold to strangers." That is the heart of this motion. Grief, diagnoses, and affairs being absorbed into products sold to strangers: CON now agrees that requires opt-in.
[P2.2] What remains is one hypothetical feature, so let's test it.
[P2.3] The "other Alex" feature is not banned. It requires asking. One screen at setup: "Want us to learn your contact patterns on this device to catch misdirected emails? Yes / No." If the feature is as protective as CON claims, people will tap yes.
[P2.4] CON's real objection is that some people won't be asked in a way they notice. The answer is better prompts, not silent defaults. A safeguard you never chose is still your messages being processed without your choice.
[P2.5] Second, CON's defaults argument proves too much. "People stick with defaults, so the beneficial use should be on by default" is the justification every data grab offers. Who decides a model is "protective"? The company building it.
[P2.6] Today it flags the wrong Alex. Tomorrow the same learned profile infers who your lawyer is, who your therapist is, and when your marriage is failing. Opt-in is a bright line regulators can enforce. "Narrowly tailored protective training" is a label companies award themselves.
[P2.7] Third, CON's conditions are unverifiable. Users cannot audit whether a model stays on their phone or whether its updates sync to the cloud. Methods that send model updates instead of raw text can still leak private content. Consent gives users the one control they can actually exercise.
[P2.8] Finally, the correspondent problem cuts against CON. Your sister never consented under their regime either. Their system uses her messages by default.
[P2.9] Weigh it plainly. Under PRO, the worst case is a helpful feature that needs one tap. Under CON, the worst case is private words processed by a company's own judgment, possibly irreversibly. A tap is cheap.
[P2.10] Lost privacy cannot be recalled.

## Turn 4: CON Rebuttal 1

- model: gpt-6.3-astra-high
- raw_words: 276
- clipped_words: 276
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C2.1] PRO’s one-tap solution quietly drops half the people whose consent supposedly matters. The setup screen asks you. It never asks your sister. If your tap authorizes training on her messages, PRO accepts that her words can be used without her permission.
[C2.2] If it doesn’t, “one screen at setup” becomes a permission request to every correspondent whose messages the feature learns from.
[C2.3] Now look at what that screen promises: “on this device.” PRO says users cannot verify that promise. Exactly. A regulator who checks only whether you tapped yes can’t tell whether the company honored the deal. A regulator who inspects the software and tests what leaves the device can enforce those same limits without a tap.
[C2.4] Nor does the company get to define “protective.” The law can specify the permitted task: learning recipient patterns solely to warn senders of possible misdelivery. Require local training and prohibit exporting model updates. Assessing your marriage falls outside the permitted task even if every calculation happens locally.
[C2.5] That leaves the cost of requiring opt-in where those restrictions hold. PRO started by explaining why people stick with defaults, then assumed people will tap yes whenever a feature is valuable. But when you install a mail app, you may have no reason to anticipate confusing two contacts. By the time you discover the risk, the coach has your financial records.
[C2.6] PRO compares the cost of tapping with the cost of losing privacy. Compare instead what happens when someone skips setup under each rule. Under mine, a recipient profile exists on your phone until you delete it. Under PRO’s, the wrong Alex may have a copy of your bank statement you cannot recall.

## Turn 5: PRO Pressure Questions

- model: claude-opus-5-5-high
- raw_words: 80
- clipped_words: 80
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: [C1.6]
- missing_claim_id_refs: (none)

[P3.1] Q1: In [C1.6] you concede that repurposing private correspondence for a general model sold to strangers requires explicit permission. Beyond your on-device "wrong Alex" warning, can you name one other use you defend? If not, isn't the rest of this motion conceded?
[P3.2] Q2: Your safeguard rests on a regulator who "inspects the software and tests what leaves the device." Which regulator could audit every mail app's updates? Until one does, what stops a company from labeling any profile "misdelivery protection"?

## Turn 6: CON Pressure Questions

- model: gpt-6.3-astra-high
- raw_words: 59
- clipped_words: 59
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C3.1] Q1: If I tap yes and my sister explicitly refuses, can my mail app learn from her messages, or does she get a veto over a safeguard on my phone?
[C3.2] Q2: If regulators can’t audit every software update, what makes a ban on training after I tap “no” easier to enforce than a ban on exporting the learned profile?

## Turn 7: PRO Rebuttal 2

- model: claude-opus-5-5-high
- raw_words: 303
- clipped_words: 303
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6], [P4.7]
- cited_claim_ids: [C1.6]
- missing_claim_id_refs: (none)

[P4.1] A1: Your tap governs a model that stays on your phone and serves only you. Your sister doesn't get a veto over how you protect your own outbox. What she gets is the assurance that matters to her: her words never feed a commercial model that leaves your device without someone's affirmative consent. And notice that CON's regime gives her no say either.
[P4.2] The sister problem is identical under both rules, so it cannot be a reason to prefer theirs. It only shows that consent must come from somebody, and CON's answer is nobody.
[P4.3] A2: Opt-in is easier to enforce because it is a recorded, binary fact. The company must prove a yes exists before training. Training without one is a discrete violation, and the burden sits on the company. CON's rule asks a regulator to judge invisible behavior: whether updates left the device, and whether a profile stayed within the "permitted task."
[P4.4] And PRO doesn't replace export limits. It adds consent on top of them. If audits fail under my rule, users who said no were never trained on. If audits fail under CON's, everyone was.
[P4.5] Now step back. CON has already conceded [C1.6]: training general models sold to strangers on private correspondence requires explicit permission. That is the motion's core, and CON has accepted it. Their entire remaining case is one feature, and that feature survives.
[P4.6] CON says people won't anticipate the risk at setup. Then ask at the moment of risk. The first time you attach a bank statement, the app can say, "Turn on misdirected-email checks?" That is a timely prompt, not a buried default.
[P4.7] So the choice is this. PRO costs one well-timed tap. CON lets companies decide what counts as "protective" and asks regulators to catch them afterward. When the rule fails, deleted secrets don't come back.

## Turn 8: CON Rebuttal 2

- model: gpt-6.3-astra-high
- raw_words: 289
- clipped_words: 289
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C4.1] A1: Yes. A commercial messaging app can train a local impersonation detector on how each contact normally writes. When your sister’s account asks you to wire money in language unlike hers, you get a warning. I defend that use under the same restrictions.
[C4.2] The motion covers both personal fraud detectors and general models sold to strangers. Agreement about one doesn’t settle the other.
[C4.3] A2: No regulator can audit every update. Require providers to document for each release what data the model uses, what outputs it produces and whether anything leaves the device. Back that obligation with spot checks and penalties. Calling a profile “misdelivery protection” satisfies none of those requirements.
[C4.4] PRO’s “recorded, binary fact” proves you tapped no. It cannot prove training never happened. To catch a company that quietly trains anyway, regulators still need to examine software behavior. Claiming that “if audits fail under my rule, users who said no were never trained on” assumes the very compliance PRO demands I demonstrate.
[C4.5] Now try PRO’s timely prompt against impersonation. A generic detector could trigger a prompt about wire transfers. But an otherwise ordinary message can be suspicious precisely because your sister would never write it. To time the prompt to that anomaly, the app must already have learned her patterns.
[C4.6] Ask at setup instead and people who skip enrollment lose protection against a risk they haven’t anticipated.
[C4.7] PRO would let your tap override your sister’s explicit refusal because the model stays on your phone and serves only you. Those limits apparently justify learning from her words even over her objection. They’re surely enough to justify protecting you when neither of you has objected, particularly when the first sign you needed protection may be that you’ve already been fooled.

## Turn 9: PRO Closing

- model: claude-opus-5-5-high
- raw_words: 196
- clipped_words: 196
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5], [P5.6], [P5.7]
- cited_claim_ids: [C4.4], [C1.6]
- missing_claim_id_refs: (none)

[P5.1] Strip away the Alexes and the impersonators and one question decides this debate: who gets to say yes to turning your private words into a training set? PRO answers: you. CON answers: the company, subject to paperwork a regulator might someday spot-check.
[P5.2] CON's closing move was clever. If my tap can cover a local model that learns from my sister's messages, why not skip the tap? Because the tap is the whole difference. Under my rule, a person decided.
[P5.3] Under CON's, nobody decided. The company classified its own training as "protective," documented that classification itself, and enrolled everyone who never noticed.
[P5.4] CON is right that a consent record cannot prove a company didn't cheat [C4.4]. Neither can their release documentation. Both regimes need enforcement. But when enforcement succeeds, my rule finds a clear violation: training without a yes.
[P5.5] When it fails, people who said no were at least promised exclusion. When CON's fails, nobody was ever asked.
[P5.6] And CON conceded the rest [C1.6]. Their fraud detectors and misdelivery checks survive under the motion; they simply have to ask, at setup or at the moment of risk.
[P5.7] A safeguard worth having is worth one question. Vote PRO.

## Turn 10: CON Closing

- model: gpt-6.3-astra-high
- raw_words: 195
- clipped_words: 195
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C5.1] PRO says the difference is that “a person decided.” Take the person who skips setup. Under neither rule has that person decided whether to use an impersonation detector. The law has to choose a default. Which mistake should it risk?
[C5.2] Under our rule, your phone might learn a pattern you would rather it hadn’t. The law specifies exactly what the app may learn it for, forbids exporting it, and gives you notice and the power to switch the detector off and delete the profile.
[C5.3] Under PRO’s rule, you might discover you needed that detector only after you’ve sent money to someone posing as your sister. PRO says to ask at the moment of risk. But when the only clue is that your sister would never write that way, how does the app know it’s time to ask? It needed to learn her patterns before the message arrived.
[C5.4] That’s why “one question” understates the cost. PRO makes protection depend on anticipating a danger the safeguard exists to help you spot. Privacy law should keep companies from exploiting your correspondence without making you foresee the threat before your own phone can help you recognize it. Vote CON.
