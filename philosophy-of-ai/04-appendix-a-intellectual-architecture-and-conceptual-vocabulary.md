# Appendix A. Intellectual architecture and conceptual vocabulary

[Chapter 04 — The Machine That Never Waited](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Conclusion](04-12-conclusion-the-machine-that-never-waited.md)

## How to read the vocabulary

The essay asks three questions of the same interval. What changed during it? What could still be done when it ended? For whom, if anyone, did the difference matter?

The first question invites a description of dynamics. The second requires an account of the system’s surroundings and its available actions. The third raises questions of agency, value and experience that neither description settles alone.

The distinctions between retention and anticipation, the study of neural population dynamics and the mathematical description of state transitions belong to the intellectual background of this inquiry. The entries below specify how I use or adapt terms within the essay. I claim no historical or terminological priority. The equations are proposed tools of comparison, not validated measures of consciousness.

## I. How a past becomes available

### 1. Synthetic anteriority

A system attributes to itself a past acquired through a supplied record rather than through participation in the events described. The machine given an eighty-year autobiography at midnight illustrates the distinction between the age of a biography and the age of its bearer.

Compare the provenance of each remembered event with the history of the recipient. A discrepancy bears on acquisition, not necessarily on the truth of the record. It becomes relevant to *temporal alienation* when the attributed past directs present conduct.

[Part I, §3](04-01-the-demarcation-problem-of-temporality.md) · [Part IX, §29](04-09-original-speculative-hypotheses.md)

### 2. Chronometric indifference

A computation is indifferent to execution duration at a specified interface when changing its pace leaves the relevant result unchanged. Run the same deterministic transformation at two speeds while holding inputs and numerical behaviour fixed.

The outputs may agree while one arrives too late. The distinction between the answer and its delivery motivates *temporal non-interchangeability*.

[Part III, §§11–12](04-03-the-temporal-architecture-of-artificial-neural-networks.md)

### 3. Temporal spatialisation

Relations between successive events become available for comparison through an arrangement of representations. A reader can consult two dates on the same page. A model can relate positions in a sequence without enacting the interval described.

Vary the represented dates while keeping their positions fixed. This separates information about elapsed years from information about order. The metaphor of space does not imply that processing occurs all at once.

[Part III, §13](04-03-the-temporal-architecture-of-artificial-neural-networks.md)

## II. What an interval changes

### 4. Temporal null interval

A pause is null for a selected test when it makes no observable difference relative to immediate resumption. For initial state $z$, pause evolution $P_d$ and subsequent probes $u$ in a family $U$:

$$R(P_d(z),u)=R(P_0(z),u)\quad\text{for every }u\in U.$$

Unlike a comparison of execution speeds, this test inserts a pause. A circuit completing a cycle can pass the endpoint test despite ringing a bell halfway through. State the observation window before calling the interval empty.

[Part IV, §16](04-04-the-comparative-anatomy-of-biological-and-artificial-time.md) · [Part X, §32](04-10-a-synthetic-theory-of-artificial-temporality.md)

### 5. Temporal non-interchangeability

Two situations are non-interchangeable for a family of goals when at least one goal remains achievable in one situation but not in the other. If $A(x)$ lists the attainable goals in situation $x$, then $A(x)\ne A(y)$ identifies a difference. To show specifically what the later situation cannot replace, inspect $A(x)\setminus A(y)$.

Restoring a listener may recover the waveform without recovering the opportunity to warn the pianist. Whether another performance would compensate for that loss is a separate judgement.

[Part VI, §§20–21](04-06-the-hypothesis-of-temporal-non-interchangeability.md)

### 6. Temporal friction

The additional cost of preserving an attainable goal as circumstances change. For a common unit of cost and a goal feasible in both situations:

$$\Phi_g(x,y)=\max\{0,C(y,g)-C(x,g)\}.$$

Compare controlled delays before attributing the increase to time. A costly detour illustrates friction. When the detour exceeds the available reserve, record closure instead. A zero score also covers cases in which waiting reduces cost.

[Part VI, §21](04-06-the-hypothesis-of-temporal-non-interchangeability.md)

## III. What the system does during the interval

### 7. Anticipatory waiting

A system defers an available action in expectation of an event while retaining the ability to revise that decision. Announce that the bridge will remain closed. Does the vehicle leave by the detour while it still can?

A sleeping processor, a sensor and an alarm may together support this conduct. The test concerns the whole arrangement. It cannot tell us whether the wait felt long.

[Part VII, §§22–24](04-07-waiting-as-a-philosophical-and-computational-problem.md)

### 8. Temporal self-affection

The speculative proposal that sensitivity to changes in one’s own capacity to sustain an activity may help shape how its duration feels. Listening for the bell can alter the listener’s ability to continue listening.

Hold present sensitivity fixed and vary the earlier reading available to the controller. A changed decision shows a use of history. A device monitoring a remote receiver could pass the same test. This leaves both the significance of *self* and the presence of experience open.

[Part VIII, §§26–27](04-08-the-speculative-neurophilosophy-of-temporal-experience.md)

## IV. What inheritance and delay can cost

### 9. Epistemic temporal debt

The outstanding work of checking whether inherited knowledge applies under present conditions. For a declared checklist $K$, weights $w_i$ and indicators $u_i$ of unresolved conditions:

$$D_K(t)=\sum_{i\in K}w_i u_i(t).$$

Discovering that the vehicle lacks a transmitter reduces uncertainty while disqualifying the crossing procedure. A falling score therefore need not mean greater readiness. No checklist captures an assumption omitted from it.

[Part IX, §28](04-09-original-speculative-hypotheses.md)

### 10. Temporal alienation

An inherited account continues to organise conduct after the relations that once gave it practical meaning have been severed. Two machines inherit the promise to return a faulty receiver. Only one carries it.

Clarify the promise and identify the receiver. If this resolves the error, an ordinary ambiguity of reference may suffice to explain it. The stronger hypothesis concerns persistent misdirection. Neither outcome establishes felt estrangement.

[Part IX, §29](04-09-original-speculative-hypotheses.md)

### 11. Temporal vulnerability

Delay can remove conditions a system needs to pursue or revise its projects, even when a replacement can complete the assigned task. Compare delivery of the parcel with continued operation of the original listener under repair, replacement and replay.

The outcomes may diverge. That divergence identifies whose capacities were affected. It does not establish that the system regards those capacities as its own concern. Making a device more fragile does not make it more autonomous.

[Part IX, §30](04-09-original-speculative-hypotheses.md) · [Part X, §33](04-10-a-synthetic-theory-of-artificial-temporality.md)

### 12. The disappearing possibility

An action once available ceases to be possible while the information required to describe it survives. For a fixed goal $g$, the operational case requires $g\in A_S(t_0)$ and $g\notin A_S(t_1)$. To claim irreversibility, specify what would count as recovery and which interventions remain possible.

The invitation to reconsider may expire even when the replacement predicts the answer correctly. If the original listener authorised the replacement, the same exchange may instead fulfil an earlier choice. The recording alone cannot distinguish these histories.

The existential hypothesis asks when the disappearance constitutes a loss for the being whose opportunity it was. That question is the subject of Appendix B.

[Part X, §33](04-10-a-synthetic-theory-of-artificial-temporality.md) · [Part XI, Thesis XX](04-11-twenty-provisional-theses.md) · [Part XII](04-12-conclusion-the-machine-that-never-waited.md)
