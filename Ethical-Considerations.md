# Ethical Considerations - Feelio
**Framework used:** 
1. [Ethical Disclaimer](https://www.ethicsfordesigners.com/ethical-disclaimer?rq=Ethical%20Disclaimer)
2. [Normative Design Scheme](https://www.ethicsfordesigners.com/normative-design-scheme?rq=Normative%20Design%20Scheme) (Supplementary)

> Updated at each project milestone (interview synthesis, low-fi prototyping, usability testing, Stand-up Presentation, tradeshow).

**Revision log**
- Early draft: framed around private reflection on boundary-related discomfort (Round 1 interviews).
- Rewritten for Feelio, a pair of connected emotion charms for couples, after the concept moved to shared emotion signalling and after Round 3 usability testing.
- Updated after Round 4 (refined prototype evaluation and survey)
- Updated after the Week 12 tradeshow (points that came from visitors' written feedback are marked "Tradeshow" in Section 4).
---

# Framework - Ethical Disclaimer
## 1. The Current Situation Is...
*What's the problem today, before this design exists?*

Couples often misread each other's emotional states in everyday life. A partner who is quiet after work may simply be tired and want rest, but the other can read the silence as anger. One partner can also tell something is off but not why. Our research suggests couples tend to keep these matters between the two of them, and that phones and notifications can add friction to close relationships rather than reduce it. Misreadings that go unclarified can turn into arguments.

## 2. The Stakeholders Are...
*Who has an interest in, or is affected by, this design — both direct and indirect?*

- **Direct:** both partners using a pair of Feelio charms (each person is both sender and receiver)
- **Indirect:** people near a charm in public who may see its face or light; interview and testing participants; the design team; future maintainers
- **Especially vulnerable:** users in relationships with an unequal power dynamic

## 3. Our Design Intentions Are...
*What do you want to change in the current situation, and why?*

To give two consenting partners a small, low-pressure way, through a pair of bag charms, to share how they feel and what they need, so each can choose how and when to approach the other, and misinterpretation is less likely to turn into conflict. Feelio is meant to be an optional aid. It is not meant to monitor a partner, to score a relationship, or to replace direct conversation.

---

## 4. Unethical Situations With Our Design...
*Imagine the design in use. What dark, wrong, or weird situations could arise?*

Brainstormed from team discussions, interviews, usability testing and tradeshow feedback. The five themes (A–E) are used again in Section 5.

### A. Pressure and control

| # | Situation | Source |
|---|---|---|
| 1 | A partner expects constant emotional availability: not sharing, or not responding, is read as hiding something, as a signal about the relationship, or as dissatisfaction, and people feel obliged to check in when they would rather not. The light that signals a new update can also feel like a demand for an immediate reply, and there is currently no way to pause or mute it, which may worsen tension, especially between partners who are apart. | Round 3; Tradeshow (several reviewers) |
| 2 | A partner who holds more influence in the relationship demands that the other keeps the charm on, updates it, or opens the privacy cover, using it to monitor or question their mood. The charm could create or reinforce a power imbalance. | Team discussion |
| 3 | A shared emotional status is weaponised, for example "you said you were fine", or a sad status used to induce guilt or as evidence in an argument. | Round 3 |
| 4 | Features that signal readiness to talk (the "I'd like to talk" option and the "Ready together" matching status) could be read as a request or expectation to talk, or lead someone to talk before they are ready. | Not yet tested |

### B. Misreading and limited expression

| # | Situation | Source |
|---|---|---|
| 5 | Preset faces and messages flatten complex feelings and may over-simplify the complexity of relationships. A partner sees "stressed" and cannot tell whether it is about them, causing unnecessary worry or guilt. During an argument, one partner may want comfort while the other wants space, and an emotion alone does not make clear what each person needs; the same emotion may also be read differently by each partner. | Round 3; Tradeshow |
| 6 | Limited options (one emotion at a time, preset messages) push people to display a socially acceptable or approximate emotion instead of a genuine one, and preset messages may not match what people really feel, especially during a conflict. The signal then becomes less trustworthy. | Tradeshow |
| 7 | Faces and emotion labels may carry different meanings across cultures and individuals. | Team discussion |
| 8 | A sent update is ignored, unanswered, noticed late, or sent by mistake (for example, a misclick selects the wrong emotion), leaving the sender or the partner more confused than before. | Tradeshow |
| 9 | People feel judged for sharing negative emotions, so they share less or choose a more acceptable emotion. | Tradeshow |

### C. Privacy and exposure

| # | Situation | Source |
|---|---|---|
| 10 | A lost, borrowed or visible charm reveals someone's emotional state to others, and its light may show that an update has arrived. Privacy preferences varied among testers. | Round 3 |
| 11 | Emotion data is exposed to people other than the pair. In our prototype, anyone connected to the same local server can see the shared state and act as either partner, because there is no login or encryption. In a real product, stored or transmitted emotional states could be leaked or accessed by others. | Tradeshow |
| 12 | After a breakup, or when a couple stops using Feelio, the charms stay linked and keep sharing emotional signals, and there is no clear way to exit. Relationships also grow more complicated over time, and it is unclear when and how a couple should decide to start using it. | Tradeshow |

### D. Avoidance, substitution and over-reliance

| # | Situation | Source |
|---|---|---|
| 13 | The charm replaces direct conversation or care, and people rely on it too heavily instead of practising direct communication: partners send a face instead of talking, or use it to avoid a hard conversation. | Round 3; Tradeshow |
| 14 | A partner trusts Feelio's signal, or their reading of it, over what the other person actually says. | Tradeshow |

### E. Power dynamics and support

| # | Situation | Source |
|---|---|---|
| 15 | Feelio is used in a relationship with an unequal power dynamic, where shared emotional information gives the more powerful partner greater insight into, and influence over, the other. A design cannot change a partner's intentions or make them reflect on their own behaviour. | Team discussion |
| 16 | A user in distress comes to rely on Feelio as an outlet for their emotions, and it offers no pathway to professional mental health support. | Tradeshow |

---

## 5. We Take Responsibility For... / We Do Not Take Responsibility For...
*Team decision: which unethical situations fall within the project's ethical scope? Each block matches the theme with the same letter in Section 4, and the numbers in brackets refer to the situations in Section 4.*

### A. Pressure and control

| Responsibility | Our position |
|---|---|
| **We take responsibility for** | • **Not creating pressure to share or respond (#1, #3, #4)**<br>Sharing is optional, and "Just sharing" is always available as a need. Replies are supportive presets (e.g. "No rush", "Thinking of you"). The light is subtle rather than a notification; a reviewer noted it can still create an expectation of an immediate reply, so mute and pause controls are recorded as future work. The mood history feature was removed after the concern that it could be weaponised, so past states cannot be replayed as evidence. The prototype keeps only each partner's latest update.<br><br>• **Not reinforcing a power imbalance (#2, #15)**<br>We keep the handling of negative emotion deliberately abstract and avoid features that give one partner influence over the other (Decision Log D020). |
| **We do not take responsibility for** | • **The agreements couples make with each other (#1)**<br>Couples decide their own rules for how and when they use it. One tester suggested partners agree on boundaries when they start. |

### B. Misreading and limited expression

| Responsibility | Our position |
|---|---|
| **We take responsibility for** | • **Reducing confusion about unanswered updates (#8)**<br>Matching statuses confirm when an update has been acknowledged, so a sender is less likely to be left unsure whether their partner noticed.<br><br>• **Not encouraging a single mood or judgement (#5, #6, #9)**<br>The emotion set (nine emotions) is drawn from the feelings participants described in our interviews and includes both positive and difficult feelings. Reply options are supportive, which makes judgemental replies less likely. A "prompted care" feature was dropped because it risked feeling non-genuine (D014).<br><br>• **Reducing misuse of messages (#3, #6)**<br>Voice messages were replaced with preset messages (D021), lowering the risk of rude or hurtful messages being recorded and reused. One reviewer suggested letting users type their own text; we chose presets deliberately to lower the risk of misuse and data exposure, while recognising that this limits expression. |
| **We do not take responsibility for** | • **Whether a person shares truthfully (#6)**<br>Feelio shows what a partner chooses to show.<br><br>• **Cultural variation (#7)**<br>Our testing involved a small group, so we do not claim the faces and labels work across all cultures. |

### C. Privacy and exposure

| Responsibility | Our position |
|---|---|
| **We take responsibility for** | • **Privacy by design (#10, #11)**<br>A physical privacy cover hides the partner's emotion from people nearby. Some reviewers assumed the device stores personal messages. In our prototype, Feelio uses only preset emotions and messages: no free text, voice recordings, history, accounts or personal identifiers. Emotion data is held only in the server's memory during a session and is cleared when the server restarts or the demo is reset. |
| **We do not take responsibility for** | • **Production-level security and long-term use (#11, #12)**<br>This is a course prototype with no login, encryption or access control. Securing real data, and handling breakups or unlinking, are future work and would be required before any real-world use. |

### D. Avoidance, substitution and over-reliance

| Responsibility | Our position |
|---|---|
| **We take responsibility for** | • **Positioning Feelio as an aid, not a replacement (#13, #14)**<br>Our pitch and poster present it as support for conversation, not a substitute for it. Feelio gives information, while understanding and responding stay with the partner. |
| **We do not take responsibility for** | — |

### E. Power dynamics and support

| Responsibility | Our position |
|---|---|
| **We take responsibility for** | • **Not reinforcing unequal power dynamics (#15)**<br>See "Not reinforcing a power imbalance" in theme A (D020). Feelio is intended only for two partners who both choose to use it. |
| **We do not take responsibility for** | • **Resolving unequal power dynamics (#15)**<br>Feelio is not a safety, support or intervention tool. We take responsibility for not reinforcing such dynamics, not for resolving them, because a design cannot change a partner's intentions (D020). We state this honestly as a design constraint.<br><br>• **Providing mental health support (#16)**<br>Feelio is not a mental health or support service, and the prototype does not point users to professional help. A tradeshow reviewer identified this gap, and we record it below as future work. |
---

# Framework - Normative Design Scheme (Supplementary)
*Cross-checks our design goal against three ethical theories. There is no absolute answer; the aim is to use each theory to question and improve the design.*

### 1. Our design goal

| We want to... (the intention) | By doing... (the design) | In order to... (the effect) |
|---|---|---|
| Help couples recognise and clarify each other's emotional states and needs in everyday life. | Offer a pair of connected charms on which each partner chooses an emotion and a short preset message, sends it, and answers with supportive preset replies, with a privacy cover and no voice messages or mood history. | Let each partner choose how and when to approach the other, so misinterpretation is less likely to turn into conflict. |

### 2. Assessing the design goal
*Each theory below is answered in one block: the question, whether the design is morally right and why, and how we could change it. The table gives the verdicts at a glance.*

| | Virtue Ethics | Deontology | Consequentialism |
|---|---|---|---|
| **Verdict** | Mostly yes, with two risks. | Partly. | Uncertain, likely positive for mutual, healthy relationships, with clear limits. |
| **Main reason** | Small, optional sharing supports honesty. Limited options and avoiding direct conversation are the risks. | Autonomy and privacy are respected when both partners choose it. Pressure puts them at risk. | Fewer misreadings and a sense of connection, weighed against pressure, over-trust and exposure. Our evidence is small. |

### 2.1 Virtue Ethics

| Template question | Our answer |
|---|---|
| **The question** | Is the design morally right, judged by what a virtuous person would do? |
| **Is it morally right? Why (not)?** | **Mostly yes, with two risks.**<br><br>• **Honesty and moderation**<br>Sharing a feeling in a small, optional, low-effort way supports honesty without demanding long disclosure, and preset replies steer towards gentle responses rather than blame.<br><br>• **Justice**<br>Both partners have the same controls and the same options.<br><br>• **Risks to honesty and courage**<br>Limited options may push people to show a socially acceptable feeling instead of a genuine one (Section 4, #6 and #9), and the charm could let people avoid the courage needed for a direct conversation (#13 and #14). Tradeshow reviewers raised the same concern about over-reliance.<br><br>• **Who it appeals to**<br>People who want to communicate but find it hard to start, the group we targeted (D006). It may appeal less to people who prefer direct conversation, as one Round 3 participant said. |
| **How could we change it?** | • Keep sharing optional and keep "Just sharing" available.<br><br>• Present Feelio as a way to open a conversation rather than replace one.<br><br>• Avoid features that reward constant sharing.<br><br>• Weigh more expressive options (such as mixed emotions or typed text) against the risk of misuse. |

### 2.2 Deontology

| Template question | Our answer |
|---|---|
| **The question** | Does it abide by moral rules and serve people's duties? |
| **Is it morally right? Why (not)?** | **Partly.**<br><br>• **Duties we meet**<br>Respect for each partner's autonomy and privacy (voluntary use by two partners, a privacy cover, no history, no accounts); no deception about what the prototype does, since we state its limits; and informed consent, confidentiality and the right to withdraw for research participants.<br><br>• **Duties at risk**<br>Autonomy is weakened if one partner pressures the other to use it (#1 and #2). Tradeshow reviewers stressed that messages between partners must be fully voluntary and that the design should not pressure anyone to respond. Preset replies deliberately steer how partners respond, like a script built into the product. This supports kindness but limits free expression, so we state it openly.<br><br>• **If everyone used it**<br>If every couple used it by mutual choice, the norms it relies on (consent, privacy between partners, honesty) would be respected. Under pressure, they would not. Testers were divided on whether they would use it. |
| **How could we change it?** | • State clearly in our pitch and poster that Feelio is for two partners who both choose it.<br><br>• Make sure not sharing carries no visible penalty.<br><br>• Offer pause or mute controls.<br><br>• Keep the presets supportive. |

### 2.3 Consequentialism

| Template question | Our answer |
|---|---|
| **The question** | Does it produce the best outcomes for the stakeholders involved? |
| **Is it morally right? Why (not)?** | **Uncertain, likely positive for mutual, healthy relationships, with clear limits.**<br><br>• **Likely benefits**<br>Fewer misreadings, easier timing of conversations, and a small sense of connection through the day (some Round 3 participants valued this). In Round 4, five of six participants saw potential for positive communication. Some tradeshow reviewers also saw it as a way to break the ice after an argument. Sharing a message alongside an emotion responds to a Round 3 finding that an emotion alone does not explain its cause or what the person wants.<br><br>• **Likely harms**<br>Worry or guilt from unexplained negative updates, a perceived obligation to respond, confusion when an update is ignored or sent by mistake, conflicting needs during an argument, feeling judged, over-trust in the signal, weaponisation, and exposure of private feelings (Round 3; Tradeshow). Participants in Round 4 also identified possible misunderstandings.<br><br>• **By stakeholder**<br>Partners carry most of the benefit and the harm. Bystanders are little affected, and the privacy cover helps. Research participants face low risk with consent. Users in relationships with an unequal power dynamic may be worse off, and the design cannot fix this (D020).<br><br>• **Limits of our evidence**<br>Small tests only (a paper prototype in Round 3, a refined prototype and short survey in Round 4) plus informal tradeshow feedback. Long-term effects on relationships are unknown. |
| **How could we change it?** | • Test with real couples over a longer period, including during disagreements.<br><br>• Keep updates low-pressure.<br><br>• Add pause and mute controls, a way to unlink, and a pointer to professional support.<br><br>• Recheck this scheme whenever features change. |

### 3. What this scheme changed

- It supports keeping optional sharing, supportive presets, no mood history and the privacy cover.
- It highlights open risks: honesty (limited options), avoidance and over-reliance (substituting for conversation), and the lack of a pathway to professional support. We respond by framing Feelio as a conversation opener, stating that it is for voluntary, mutual use, and recording pause and mute controls, an exit, and a support pointer as future work.
- It highlights an evidence gap: longer-term testing would be needed to judge real effects on relationships.