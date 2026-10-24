# Ethical Considerations — Leave Me Alone (Team 20)

**Framework used:** Ethical Disclaimer (ethicsfordesigners.com), with a supplementary Normative Design Scheme section.

> Living document: updated at each project milestone (interview synthesis, low-fi prototyping, usability testing, tradeshow).

**Revision log**
- Early draft: framed around private reflection on boundary-related discomfort (Round 1 interviews).
- Rewritten for Feelio, a pair of connected emotion charms for couples, after the concept moved to shared emotion signalling and after Round 3 usability testing.
- Updated after Round 4 (refined prototype evaluation and survey) and the Week 12 tradeshow, where we asked visitors: "What ethical considerations does this raise from your domain?" Points that came from their written feedback are marked "(Tradeshow)" in Section 4.

---

## 1. The Current Situation Is...
*What's the problem today, before this design exists?*

Couples often misread each other's emotional states in everyday life. A partner who is quiet after work may simply be tired and want rest, but the other can read the silence as anger. One partner can also tell something is off but not why. Our research suggests couples tend to keep these matters between the two of them, and that phones and notifications can add friction to close relationships rather than reduce it. Misreadings that go unclarified can turn into arguments.

## 2. The Stakeholders Are...
*Who has an interest in, or is affected by, this design — both direct and indirect?*

- **Direct:** both partners using a pair of Feelio charms (each person is both sender and receiver)
- **Indirect:** people near a charm in public who may see its face or light; interview and testing participants, and the partners they describe but who are not present; the design team; future maintainers
- **Especially vulnerable:** users in unequal, coercive or unsafe relationships

## 3. Our Design Intentions Are...
*What do you want to change in the current situation, and why?*

To give two consenting partners a small, low-pressure way, through a pair of bag charms, to share how they feel and what they need, so each can choose how and when to approach the other, and misinterpretation is less likely to turn into conflict. Feelio is meant to be an optional aid. It is not meant to monitor a partner, to score a relationship, or to replace direct conversation.

---

## 4. Unethical Situations With Our Design...
*Imagine the design in use. What dark, wrong, or weird situations could arise?*

Brainstormed from team discussions, interviews, usability testing and tradeshow feedback.

**A. Pressure and control**
1. A partner expects constant emotional availability: not sharing, or not responding, is read as hiding something, as a signal about the relationship, or as dissatisfaction, and people feel obliged to check in when they would rather not. The light that signals a new update can also feel like a demand for an immediate reply, and there is currently no way to pause or mute it, which may worsen tension, especially between partners who are apart. (Raised in Round 3 and by several tradeshow reviewers.)
2. A controlling partner demands that the other keeps the charm on, updates it, or opens the privacy cover, using it to monitor or interrogate their mood. The charm could create or reinforce a power imbalance.
3. A shared emotional status is weaponised, for example "you said you were fine", or a sad status used to induce guilt or as evidence in an argument. (Raised in Round 3.)
4. Features that signal readiness to talk (the "I'd like to talk" option and the "Ready together" matching status) could be read as a request or expectation to talk, or lead someone to talk before they are ready. (Not yet observed in testing.)

**B. Misreading and limited expression**
5. Preset faces and messages flatten complex feelings and may over-simplify the complexity of relationships. A partner sees "stressed" and cannot tell whether it is about them, causing unnecessary worry or guilt. During an argument, one partner may want comfort while the other wants space, and an emotion alone does not make clear what each person needs; the same emotion may also be read differently by each partner. (Round 3; Tradeshow.)
6. Limited options (one emotion at a time, preset messages) push people to display a socially acceptable or approximate emotion instead of a genuine one, and preset messages may not match what people really feel, especially during a conflict. The signal then becomes less trustworthy. (Tradeshow.)
7. Faces and emotion labels may carry different meanings across cultures and individuals.
8. A sent update is ignored, unanswered, noticed late, or sent by mistake (for example, a misclick selects the wrong emotion), leaving the sender or the partner more confused than before. (Tradeshow.)
9. People feel judged for sharing negative emotions, so they share less or choose a more acceptable emotion. (Tradeshow.)

**C. Privacy and exposure**
10. A lost, borrowed or visible charm reveals someone's emotional state to others, and its light may show that an update has arrived. Privacy preferences varied among testers (Round 3).
11. Emotion data is exposed to people other than the pair. In our prototype, anyone connected to the same local server can see the shared state and act as either partner, because there is no login or encryption. In a real product, stored or transmitted emotional states could be leaked or accessed by others. (Tradeshow.)
12. After a breakup, or when a couple stops using Feelio, the charms stay linked and keep sharing emotional signals, and there is no clear way to exit. Relationships also grow more complicated over time, and it is unclear when and how a couple should decide to start using it. (Tradeshow.)

**D. Avoidance, substitution and over-reliance**
13. The charm replaces direct conversation or care, and people rely on it too heavily instead of practising direct communication: partners send a face instead of talking, or use it to avoid a hard conversation. (Round 3; Tradeshow.)
14. A partner trusts Feelio's signal, or their reading of it, over what the other person actually says. (Tradeshow.)

**E. Unsafe relationships, support and research ethics**
15. Feelio is used inside an abusive or coercive relationship, where shared emotions give the controlling partner more information and power. A design cannot make a person who intends to control reflect on their own behaviour.
16. Someone in distress relies on Feelio, which has no pathway to wider professional mental health support. (Tradeshow.)
17. Interview and testing participants disclose sensitive relationship experiences; the partner they describe is identifiable but never agreed to be discussed; recordings or quotes are exposed.

> **To do:** revisit this list after any further testing or design changes.

---

## 5. We Take Responsibility For... / We Do Not Take Responsibility For...
*Team decision: which unethical situations fall within the project's ethical scope?*

**We take responsibility for:**
- **Not creating pressure to share or respond (1, 3, 4, 8).** Sharing is optional, and "Just sharing" is always available as a need. Preset replies are supportive and pressure-free (e.g. "No rush", "Thinking of you"). Matching statuses confirm when an update has been acknowledged, so a sender is less likely to be left unsure whether their partner noticed. The light is subtle rather than a notification, but a reviewer noted it can still create an expectation of an immediate reply, so we record mute and pause controls as future work. The mood history feature was removed after the concern that it could be weaponised, so past states cannot be replayed as evidence. The prototype keeps only each partner's latest update.
- **Not encouraging a power imbalance or judgement (2, 5, 6, 9).** We keep the handling of negative emotion deliberately abstract and avoid features that give one partner control over the other (Decision Log D020). The emotion set (nine emotions) is drawn from the feelings participants described in our interviews and includes both positive and difficult feelings, so the charm does not push a single mood. Reply options are supportive, which makes judgemental replies to a shared feeling less likely. A "prompted care" feature was dropped because it risked feeling non-genuine (D014).
- **Reducing misuse of messages (3, 6, 17).** Voice messages were removed from the final design in favour of preset messages (D021), lowering the risk of rude or hurtful messages being recorded and reused. One reviewer suggested letting users type their own text. We chose presets deliberately to lower the risk of misuse and data exposure, while recognising that this limits expression (item 6).
- **Privacy by design (10, 11).** A physical privacy cover hides the partner's emotion from people nearby. Some reviewers assumed the device stores personal messages. In our prototype, Feelio uses only preset emotions and messages: no free text, voice recordings, history, accounts or personal identifiers. Emotion data is held only in the server's memory during a session and is cleared when the server restarts or the demo is reset.
- **Positioning Feelio as an aid, not a replacement (13, 14).** Our pitch and poster present it as support for conversation, not a substitute for it. Feelio gives information, while understanding and responding stay with the partner.
- **Ethical conduct of our research (17).** Participants were informed that taking part is voluntary, that they can withdraw or skip questions at any time, and that audio is recorded only with permission, de-identified, and deleted after the semester. Round 1 interviews used a written information sheet and consent form; Round 3 testing used a verbal consent script.
- **Reporting honestly.** We state the limits of our small, early-stage tests and do not claim more than the evidence shows.

**We do not take responsibility for:**
- **Resolving abusive or coercive relationships (2, 15).** Feelio is not a safety, support or intervention tool. We take responsibility for not promoting this harm, not for fixing it, because a design cannot make someone who intends to control reflect on their behaviour (D020). We state this honestly as a design constraint. Feelio is intended only for two partners who both choose to use it.
- **Providing mental health support (16).** Feelio is not a mental health or support service, and the prototype does not point users to professional help. A tradeshow reviewer identified this gap, and we record it below as future work.
- **The agreements couples make with each other (1).** Couples decide their own rules for how and when they use it. One tester suggested partners agree on boundaries when they start.
- **Whether a person shares truthfully (6).** Feelio shows what a partner chooses to show.
- **Production-level security and long-term use (11, 12).** This is a course prototype with no login, encryption or access control. Securing real data, and handling breakups or unlinking, are future work and would be required before any real-world use.
- **Cultural variation (7).** Our testing involved a small group, so we do not claim the faces and labels work across all cultures.

**Future work suggested by reviewers (not in the current prototype):**
- Options for users to pause sharing, or to pause or mute incoming signals, so the charm supports healthy communication rather than making people feel watched or obliged to respond. (Tradeshow, two reviewers.)
- A clear way for a couple to unlink or exit when a relationship changes or ends. (Tradeshow.)
- A pointer to wider professional mental health support. (Tradeshow.)
- Longer-term evaluation with real couples, including during disagreements.

---

## Supplementary: Normative Design Scheme
*Cross-checks our design goal against three ethical theories. There is no absolute answer; the aim is to use each theory to question and improve the design.*

**Our design goal:**
- **We want to** help couples recognise and clarify each other's emotional states and needs in everyday life,
- **By doing** this through a pair of connected charms on which each partner chooses an emotion and a short preset message, sends it, and answers with supportive preset replies, with a privacy cover and no voice messages or mood history,
- **In order to** let each partner choose how and when to approach the other, so misinterpretation is less likely to turn into conflict.

**Virtue Ethics** — *Is the design morally right, judged by what a virtuous person would do? Why/why not?*
> Mostly yes, with two risks.
> - *Honesty and moderation:* Sharing a feeling in a small, optional, low-effort way supports honesty without demanding long disclosure, and preset replies steer towards gentle responses rather than blame.
> - *Justice:* Both partners have the same controls and the same options.
> - *Risks to honesty and courage:* Limited options may push people to show a socially acceptable feeling instead of a genuine one (Section 4, items 6 and 9), and the charm could let people avoid the courage needed for a direct conversation (items 13 and 14). Tradeshow reviewers raised the same concern about over-reliance.
> - *Who it appeals to:* People who want to communicate but find it hard to start, which is the group we targeted (D006). It may appeal less to people who prefer direct conversation, as one Round 3 participant said.
> - *How we could change it:* Keep sharing optional and keep "Just sharing" available, present Feelio as a way to open a conversation rather than replace one, avoid features that reward constant sharing, and weigh more expressive options (such as mixed emotions or typed text) against the risk of misuse.

**Deontology** — *Does it abide by moral rules and serve people's duties?*
> Partly.
> - *Duties we meet:* Respect for each partner's autonomy and privacy (voluntary use by two partners, a privacy cover, no history, no accounts); no deception about what the prototype does, since we state its limits; and informed consent, confidentiality and the right to withdraw for research participants.
> - *Duties at risk:* Autonomy is weakened if one partner pressures the other to use it (items 1 and 2). Tradeshow reviewers stressed that messages between partners must be fully voluntary and that the design should not pressure anyone to respond. Preset replies deliberately steer how partners respond, like a script built into the product. This supports kindness but limits free expression, so we state it openly.
> - *If everyone used it:* If every couple used it by mutual choice, the norms it relies on (consent, privacy between partners, honesty) would be respected. Under pressure, they would not. Testers were divided on whether they would use it.
> - *How we could change it:* State clearly in our pitch and poster that Feelio is for two partners who both choose it, make sure not sharing carries no visible penalty, offer pause or mute controls, and keep the presets supportive.

**Consequentialism** — *Does it produce the best outcomes for the stakeholders involved?*
> Uncertain, likely positive for mutual, healthy relationships, with clear limits.
> - *Likely benefits:* Fewer misreadings, easier timing of conversations, and a small sense of connection through the day (some Round 3 participants valued this). In Round 4, five of six participants saw potential for positive communication. Some tradeshow reviewers also saw it as a way to break the ice after an argument. Sharing a message alongside an emotion responds to a Round 3 finding that an emotion alone does not explain its cause or what the person wants.
> - *Likely harms:* Worry or guilt from unexplained negative updates, a perceived obligation to respond, confusion when an update is ignored or sent by mistake, conflicting needs during an argument, feeling judged, over-trust in the signal, weaponisation, and exposure of private feelings (Round 3; Tradeshow). Participants in Round 4 also identified possible misunderstandings.
> - *By stakeholder:* Partners carry most of the benefit and the harm. Bystanders are little affected, and the privacy cover helps. Research participants face low risk with consent. Users in unsafe relationships may be worse off, and the design cannot fix this (D020).
> - *Limits of our evidence:* Small tests only (a paper prototype in Round 3, a refined prototype and short survey in Round 4) plus informal tradeshow feedback. Long-term effects on relationships are unknown.
> - *How we could change it:* Test with real couples over a longer period, including during disagreements, keep updates low-pressure, add pause and mute controls, a way to unlink, and a pointer to professional support, and recheck this scheme whenever features change.

**What this scheme changed**
- It supports keeping optional sharing, supportive presets, no mood history and the privacy cover.
- It highlights open risks: honesty (limited options), avoidance and over-reliance (substituting for conversation), and the lack of a pathway to professional support. We respond by framing Feelio as a conversation opener, stating that it is for voluntary, mutual use, and recording pause and mute controls, an exit, and a support pointer as future work.
- It highlights an evidence gap: longer-term testing would be needed to judge real effects on relationships.