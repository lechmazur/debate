# Debate prop_0547__glm-5.4-high__grok-4.7-high__s0__tpl_placement_headroom_prod_20261115a

- topic_id: prop_0547
- proposition: Algorithmic “engagement-optimized” feeds on short-form video platforms increase adolescent anxiety and depression compared with chronological or non-personalized feeds.
- model_pro: glm-5.4-high
- model_con: grok-4.7-high
- side_swap: False

## Turn 1: PRO Opening

- model: glm-5.4-high
- raw_words: 335
- clipped_words: 335
- claim_ids: [P1.1], [P1.2], [P1.3], [P1.4], [P1.5], [P1.6], [P1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P1.1] A chronological feed shows you what people you chose posted, in order, until you run out. An engagement-optimized feed shows you whatever keeps you watching next—and those are not remotely the same experience for a developing brain. The proposition is that this difference increases adolescent anxiety and depression, and the case rests on three mechanisms the design itself guarantees.
[P1.2] First, the optimizer has no objective function for your wellbeing. Its sole target is retention—watch time, replays, shares. Content that provokes anxiety, envy, outrage, or body dissatisfaction reliably captures attention, so a well-tuned recommender delivers more of it. The famous TikTok weight-loss phenomenon illustrates the dynamic: a new account browsing ordinary content can be steered, within minutes, toward extreme dieting and appearance-focused material, because engagement data shows such content hooks viewers.
[P1.3] Nobody at the company decided to harm teen girls; the gradient descent did it for them.
[P1.4] Second, engagement feeds defeat satiety. A chronological feed has a bottom; you catch up and leave. An infinite, personalized stream removes every natural stopping cue and exploits variable-ratio reward schedules—the same schedule that makes slot machines compelling. Adolescents, whose impulse control is still maturing while their reward sensitivity is peaking, are precisely the population least equipped to resist.
[P1.5] The result is displacement of sleep, homework, and face-to-face relationships, all of which are established protective factors against depression.
[P1.6] Third, passive, algorithmically-curated scrolling functions as social comparison on tap: an endless parade of curated bodies, luxurious lives, and effortless popularity, selected precisely because it provokes a reaction. Upward social comparison is one of the most replicated pathways to depressed mood in adolescents, and the feed automates it.
[P1.7] Notice the proposition is comparative, not absolutist. Even granting that screens in general are contested terrain, the claim here is narrower and stronger: the same platform with a chronological or non-personalized feed is less harmful, because it lacks a retention-driven selector amplifying the worst content and lacks infinite supply engineered to your individual weaknesses. That design difference—not teenage weakness—is what raises anxiety and depression.

## Turn 2: CON Opening

- model: grok-4.7-high
- raw_words: 299
- clipped_words: 299
- claim_ids: [C1.1], [C1.2], [C1.3], [C1.4], [C1.5], [C1.6], [C1.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[C1.1] The proposition does not say phones are harmless, or that some videos can make a teenager feel worse. It says an engagement-optimized feed increases adolescent anxiety and depression relative to a chronological or non-personalized feed. That comparison is where the claim fails.
[C1.2] Retention is not a distress objective. A recommender keeps whatever holds the next swipe: jokes, music, sports, pets, tutorials, fandom. Anxiety, envy, and body panic can hook some viewers, but they are not what the system is guaranteed to select, and they are not what most watch time is. A new account steered into dieting content is usually an account whose early signals looked like interest.
[C1.3] Skip, not interested, and watch-time on other topics pull the model elsewhere. Non-personalized feeds cannot learn that aversion. They keep serving the same random mix, including the extremes a tuned feed has already learned to drop.
[C1.4] The satiety argument also misses the comparison. Infinite scroll and variable rewards live in the product, not in the ranking function. A chronological feed of active accounts has no real bottom either, and likes, comments, and streaks deliver the same intermittent hit whether the order is optimized or not. Sleep loss from staying up with videos is a feature of short-form video, not evidence that the optimizer uniquely produces depression.
[C1.5] Social comparison is, if anything, sharper on a chronological friends feed. What wounds is the classmate's body, party, or vacation, posted by people you chose. A page of strangers is easier to dismiss as performance. Highlight culture comes from users, not from ranking.
[C1.6] The design does not settle causation. Anxious teens already watch more, stay up later, and seek mood-matching content under any ranking. Personalization can surface support and comedy that chronological order will not prefer. The optimizer matches preference.
[C1.7] It does not manufacture depression.

## Turn 3: PRO Rebuttal 1

- model: glm-5.4-high
- raw_words: 336
- clipped_words: 336
- claim_ids: [P2.1], [P2.2], [P2.3], [P2.4], [P2.5], [P2.6], [P2.7]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P2.1] CON's case keeps sliding from the optimizer to the platform, but the proposition holds the platform fixed and varies only the ranking. So the real question is: given identical infinite scroll, identical streaks, identical variable rewards, does the engagement-optimized selector make things worse? Every mechanism says yes.
[P2.2] Take the claim that retention selects "jokes, music, pets." The optimizer doesn't select by category; it selects by signal strength. Content that provokes envy, outrage, or appearance anxiety reliably produces longer dwell, replays, and comments—the exact metrics the model maximizes. A calming tutorial gets a scroll; a clip that makes a teenager feel inadequate gets a rewatch.
[P2.3] When two videos compete, the provoking one wins the auction more often. That bias is small per swipe and enormous per hour, and teens spend hours. CON needs the optimizer to be neutral between harmful and benign content. It isn't, because human attention isn't.
[P2.4] The satiety point fails on the same comparison. A chronological feed of accounts you follow is finite in practice—you catch up, hit the bottom of the day, and leave. The "For You" feed has no bottom because it doesn't depend on your network at all; it manufactures supply matched to your measured weaknesses. Same scroll mechanics, structurally different exposure.
[P2.5] On social comparison: yes, a classmate's post stings. But the friends feed exists in both conditions—the algorithmic feed adds an endless, expertly filtered parade of idealized strangers on top. And adolescents demonstrably do compare against influencers; "it's just performance" is an adult's defense, not a fifteen-year-old's.
[P2.6] Finally, reverse causation cuts against CON. An anxious teen under chronological order sees whatever her hundred friends happened to post. Under personalization, her mood-congracent searching gets amplified into a spiral—"the optimizer matches preference" is precisely the pathology. Matching a depressed teen's pull toward despairing content is not benign; it's the mechanism by which the feed deepens the very distress that drew her in.
[P2.7] CON has shown short-form video is risky. The proposition only needs—and the design guarantees—that the engagement ranking makes it riskier.

## Turn 4: CON Rebuttal 1

- model: grok-4.7-high
- raw_words: 298
- clipped_words: 298
- claim_ids: [C2.1], [C2.2], [C2.3], [C2.4], [C2.5], [C2.6], [C2.7], [C2.8]
- cited_claim_ids: [P2.2], [P2.3], [P2.6]
- missing_claim_id_refs: (none)

[C2.1] Holding the platform fixed and varying only the selector does not make exposure worse. The answer to that comparison is no.
[C2.2] Dwell, replay, and comment are not a distress detector, despite [P2.2] and [P2.3]. A dance, a punchline, a song, or a skill clip produces those signals at least as often. Feeling inadequate is a common reason to swipe away, not to rewatch. Skip and not interested train the model off the clip that stung.
[C2.3] If provocation reliably won the auction, the typical hour would be bleak. It is not. Attention is not a one-way vote for pain, so ranking by attention is not a guarantee of more anxiety.
[C2.4] The bottom-of-the-feed point still smuggles supply through the ranking door. A non-personalized trending feed also has no network and no bottom. A chronological feed of hundreds of active accounts does not end the day. Finiteness tracks who is followed, not a refusal to rank.
[C2.5] Nor is the friends feed a free add-on both conditions share. If the main feed is chronological, the primary stream is the classmate, not an extra parade on top. The sting that tracks with mood is usually the person you see on Monday, not a stranger you can dismiss. A non-personalized viral page serves the same idealized bodies and never learns which ones this teen cannot stand.
[C2.6] That spiral, [P2.6], confuses matching with harm. Matching what an anxious teen dwells on matches comedy, music, and comfort as readily as despair. Sad clips are often used to regulate, not to deepen. Chronological order does not stop mood-congruent browsing.
[C2.7] She can still open the accounts that hurt and miss the ones that help, because time order will not prefer either.
[C2.8] With the scroll held fixed, a selector that also learns aversion does not raise anxiety or depression.

## Turn 5: PRO Pressure Questions

- model: glm-5.4-high
- raw_words: 81
- clipped_words: 81
- claim_ids: [P3.1], [P3.2]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P3.1] Q1: CON says "not interested" and swipe-away train the optimizer off harmful clips. But that defense requires exactly the impulse control adolescents lack. Why should we believe a fifteen-year-old scrolling at midnight reliably skips what stings, rather than rewatching it?
[P3.2] Q2: You've argued the optimizer is neutral between helpful and harmful content. But a chronological feed is indifferent by design, while engagement ranking actively promotes whatever maximizes dwell. What mechanism makes the actively tuned feed no worse than the indifferent one?

## Turn 6: CON Pressure Questions

- model: grok-4.7-high
- raw_words: 76
- clipped_words: 76
- claim_ids: [C3.1], [C3.2]
- cited_claim_ids: [P2.2], [P2.4]
- missing_claim_id_refs: (none)

[C3.1] Q1: You treat longer dwell as proof the provoking clip wins [P2.2]. A punchline or skill clip produces the same signals. What shows the optimizer prefers the clip that raises anxiety, rather than whatever merely holds attention?
[C3.2] Q2: [P2.4] treats a bottomless For You supply as optimization. A non-personalized feed is also bottomless and cannot learn aversion. Once supply is fixed, what makes the tuned selector raise anxiety rather than drop clips this teen already rejects?

## Turn 7: PRO Rebuttal 2

- model: glm-5.4-high
- raw_words: 318
- clipped_words: 318
- claim_ids: [P4.1], [P4.2], [P4.3], [P4.4], [P4.5], [P4.6]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P4.1] A1: The question assumes I must show provocation always beats punchlines. I don't. The claim is narrower and sufficient: the optimizer is blind to the difference between engagement-with-delight and engagement-with-distress, because dwell, replay, and shares are the only signals it sees. A punchline and a clip that makes a teen feel ugly can produce identical metrics—and when they do, the system promotes them identically, with zero counterweight for harm.
[P4.2] But the teen's responses are asymmetric: swiping away from a stinging clip requires the impulse control adolescents are known to lack, while rewatching is passive. Distressing content also generates the comments, quote-reactions, and share-to-mock that punchlines rarely do. So even on CON's own signaling story, harmful clips get at least equal distribution with no filter—and for vulnerable teens, better.
[P4.3] A2: Fix the supply as bottomless and the comparison gets cleaner, not murkier. A non-personalized feed serves harmful content at its ambient rate—the same mix to everyone. A tuned feed takes that mix and concentrates whatever holds this particular viewer, converting base-rate exposure into individualized exposure. For the teen whose weakness is appearance anxiety, the optimizer doesn't drop those clips; it detects the extra half-second of dwell CON's "not interested" button never gets pressed over, and serves more.
[P4.4] Indifference yields the average. Optimization yields this teen's personal maximum of whatever grips them—grief included.
[P4.5] Zoom out and the whole debate reduces to one asymmetry CON has never answered: the chronological feed's harms are random, and the optimized feed's harms are targeted. Random exposure sometimes misses you; a retention model never does. CON must show the tuned selector is harmless for the teens it learns best—the vulnerable ones—and has offered only the claim that teens reliably self-correct with their own clicks. They don't.
[P4.6] A system built to exploit the gap between what grips a teenager and what helps them raises anxiety and depression relative to one that was never aiming at all.

## Turn 8: CON Rebuttal 2

- model: grok-4.7-high
- raw_words: 300
- clipped_words: 300
- claim_ids: [C4.1], [C4.2], [C4.3], [C4.4], [C4.5], [C4.6], [C4.7]
- cited_claim_ids: [P3.1], [P4.2], [P3.2], [P4.1], [P4.3]
- missing_claim_id_refs: (none)

[C4.1] A1: Leaving a clip that stings does not require the impulse control adolescents lack. Impulse control is spent resisting something wanted. Aversion is cheaper: a grimace, a faster thumb, a short dwell. [P3.1] and [P4.2] reverse that, treating rewatching pain as the passive default and skipping as heroism.
[C4.2] Reward-sensitive teens linger on jokes, songs, and skills, and bail on what makes them feel ugly. The same immaturity that loses to pleasure does not lose to punishment. A flinch versus a replay is a dwell gap the model already sees. PRO's case works only if distressing clips systematically out-dwell delightful ones.
[C4.3] That asymmetry is asserted, not shown.
[C4.4] A2: The mechanism is selection on hold and exit, with supply held fixed. An indifferent feed serves harmful clips at the ambient rate to everyone, including the teen who rejects them, and never stops [P3.2]. A tuned feed downweights the exit and concentrates the hold. That becomes a personal maximum of grief only if grief is what she holds.
[C4.5] [P4.1] concedes the blindness: identical metrics get identical promotion, with no extra vote for distress. Identical treatment is neutrality, not a harm premium. [P4.3] needs an extra half-second of distressed dwell that the thumb does not give. Targeting raises anxiety only if the target is the harmful clip rather than the gripping one.
[C4.6] A retention model misses whatever fails to grip. It never misses you only if harm is the grip.
[C4.7] With scroll and supply fixed, ranking by attention is not ranking by distress. The proposition needed a selector that prefers anxiety over delight, and a teenager who cannot look away from pain. Neither holds. A feed that drops what this teen rejects, and does not prefer pain when the signals match, does not increase anxiety or depression relative to one that was never aiming.

## Turn 9: PRO Closing

- model: glm-5.4-high
- raw_words: 215
- clipped_words: 215
- claim_ids: [P5.1], [P5.2], [P5.3], [P5.4], [P5.5]
- cited_claim_ids: (none)
- missing_claim_id_refs: (none)

[P5.1] CON's final position is that ranking by attention is not ranking by distress. But the proposition never required the optimizer to prefer anxiety—it required the optimized feed to be worse for adolescents, and three asymmetries CON has left standing deliver that verdict.
[P5.2] First, blindness plus targeting is not neutrality. An indifferent feed exposes every teen to harm at the ambient rate; a tuned feed concentrates whatever grips this particular teen. For the anxious or appearance-focused adolescent, mood-congruent gripping content is precisely the harmful kind. CON's answer—that grief only dominates if grief is what she holds—concedes the mechanism and merely hopes vulnerable teens hold something else.
[P5.3] The reverse-causation point makes that hope incoherent: the teens most at risk are the ones whose distress most reliably grips.
[P5.4] Second, harmful clips carry an engagement premium CON never dismantled: comments, shares, quote-reactions, debate. Punchlines get laughs; provocation gets interaction—and interaction is the currency the model maximizes.
[P5.5] The decisive comparison is this: a chronological feed's harms are random and sometimes miss you; an optimized feed's harms are aimed at your measured weaknesses and never do. A design that guarantees every vulnerable teen a personalized supply of whatever holds them—including their despair—raises anxiety and depression relative to one that was never aiming at all. That is the proposition, and it stands.

## Turn 10: CON Closing

- model: grok-4.7-high
- raw_words: 194
- clipped_words: 194
- claim_ids: [C5.1], [C5.2], [C5.3], [C5.4], [C5.5], [C5.6]
- cited_claim_ids: [P5.1], [P5.2], [P4.1], [P5.4]
- missing_claim_id_refs: (none)

[C5.1] [P5.1] concedes the optimizer need not prefer anxiety. [P5.2] then still needs the gripping content, for the anxious teen, to be the harmful kind. That premise was never shown. Concentration follows the hold and the exit.
[C5.2] Despair gets more only if despair is what she holds. A song or a joke gets more if that is the hold, and the sting gets less. [P4.1] granted identical metrics get identical promotion. That is neutrality, not a harm premium called aiming.
[C5.3] [P5.4] does not close the gap. Comments and quote-reactions were named as provocation's special currency, never shown to outrun the dwell and replays delight already produces. Interaction is not a vote for distress unless that imbalance is real.
[C5.4] Nor does reverse causation make the alternative incoherent. The teen most at risk still flinches. Aversion is the cheap response: shorter dwell, a faster thumb. The model sees it.
[C5.5] A chronological or non-personalized feed does not. It keeps the rejected clip at the ambient rate.
[C5.6] The comparison fails where the proposition lives. Ranking by attention, without a shown preference for pain, does not increase adolescent anxiety or depression relative to a feed that never learns the exit.
