# From Cybernetic Autonomy to Agentic Individuation

*The ontic, ontological and meontological conditions of artificial agency*

Mathieu Schiltz Stoos · [Toward a Philosophy of AI](README.md) · Chapter 05 · Working essay · 2 January 2027

[Contents](#contents) · [Scope of the conjecture](#xi-the-scope-of-the-conjecture) · [Research notes](#research-notes)

## Thesis

The attribution of agency is incomplete until it specifies what an agent can determine. In an organised inquiry, the capacity to produce a result, the capacity to challenge the criterion of success and the power to make a revised criterion govern subsequent work can vary independently. An attribution adequate to the first operation can be false of the third.

I call the process through which these powers acquire relatively stable bearers *agentic individuation*. Its object is the formation of a capacity across successive acts. A division of labour observed at one instant gives us a distribution of functions. It does not yet explain how that distribution reproduces itself or changes.

The central conjecture is that an organisation can transfer control over its future enquiries without transferring either the execution of its present decisions or formal authority to approve them. The decisive change may occur in the passage from an exception to a precedent.

The claim is restricted to organised practices capable of recording and revising their criteria. It supplies neither a universal definition of agency nor a test for subjectivity.

## Contents

1. [The attribution of an act](#i-the-attribution-of-an-act)
2. [An observer draws a boundary](#ii-an-observer-draws-a-boundary)
3. [Individuation before individuality](#iii-individuation-before-individuality)
4. [The inheritance of a purpose](#iv-the-inheritance-of-a-purpose)
5. [The individuation of the possible](#v-the-individuation-of-the-possible)
6. [The act and its unrealised alternatives](#vi-the-act-and-its-unrealised-alternatives)
7. [The scope of a revision](#vii-the-scope-of-a-revision)
8. [An experiment in the revision of a question](#viii-an-experiment-in-the-revision-of-a-question)
9. [The meontological problem of origination](#ix-the-meontological-problem-of-origination)
10. [The constitution of another](#x-the-constitution-of-another)
11. [Scope of the conjecture](#xi-the-scope-of-the-conjecture)
12. [Conclusion](#xii-conclusion)

## I. The attribution of an act

### §1. The object of attribution

A judgement about agency ordinarily takes an individual as its grammatical subject. The difficulty lies in the predicate. To discover a counterexample, to admit it as a satisfactory answer to a request for proof, and to change the standing rules of an inquiry are three acts. A single counterexample can figure in all three without the acts having the same author.

[Chapter 01](01-the-unread-proof.md) distinguished verification from understanding. Here I grant both. Even a participant who understands exactly why a result is conclusive may have no effective part in deciding whether it changes the terms of later work.

At the ontic level we can trace operations: a model emits a candidate, a checker validates it, a database records it. At the ontological level we ask what makes these operations parts of one act, or several, and on what grounds we attribute them to a continuing individual. At the normative level we ask who is entitled to bind others and who owes them an account. The three descriptions can concern the same event without licensing the same attribution.

### §2. Correction, revision and precedent

A correction changes a determination under a retained criterion. A revision changes the criterion. A precedent changes the treatment of later cases by making an earlier determination available as a reason, example or rule. These distinctions concern the scope of an effect. A revision can expire after one case; a correction can become a precedent without any explicit amendment of the rule.

This last possibility matters for AI. A review procedure may leave the written standard untouched while admitting corrected cases into a retrieval index used to interpret the standard. The organisation has then acquired a second means of modifying its practice. Whether the index actually does so is an empirical question. We must inspect which records enter it, which are retrieved and what difference retrieval makes.

I use *precedent* in this functional sense. An accidental correlation in training data is not by itself a precedent. The investigation must identify a route by which the treatment of one case guides the treatment of another as relevantly similar.

### §3. The symmetry of the objection

One objection to artificial agency is that the machine did not choose the principles by which it chooses. I did not choose the language in which I first learned to object to a principle. If I had had to choose it, in what language would I have deliberated?

The demand for an act prior to every condition of acting threatens a regress. It also obscures a more accessible question: what can an individual subsequently do with the conditions it inherited?

## II. An observer draws a boundary

### §4. The non-trivial machine

In the notation adopted in [Chapter 02](02-the-demarcation-problem-of-triviality.md), a state-dependent system can be represented by

$$
y_t=f(x_t,z_t), \qquad z_{t+1}=g(x_t,z_t).
$$

The effects of previous operations enter the determination of the next. What looks like inconsistent conduct when described by input alone may be perfectly regular when described with reference to the changing state. Von Foerster’s distinction between trivial and non-trivial machines gives us a reason to examine the history of the transformation rather than the output in isolation.[^foerster]

Yet a machine can revise every practical means available to it while preserving the criterion by which those means are judged. The depth of its adaptation tells us little, by itself, about the scope of its authority.

### §5. A closed loop and an open question

Consider a controller maintaining the level of a reservoir. Its action alters the water level; the altered level changes its next action. Extend the loop so that the controller revises its target in response to a forecast. Extend it again so that downstream communities can contest the allocation of water.

At each extension we can draw another feedback diagram. At the third, somebody must decide what counts as a legitimate objection and who may lodge one. The arrow entering the diagram does not tell us whether it carries a measurement, a request or an order.

### §6. The observer is implicated

[Chapter 02a](02a-the-observer-of-non-trivial-machines.md) asked what an observer contributes to the distinction of a machine. Here the observer can do more than describe. An engineer who defines an evaluation protocol decides in advance which departures from a task will be recorded as errors. Once the protocol determines which systems are retained, the observer’s distinction enters the history of the observed population.

[Chapter 02a, §§10–13](02a-the-observer-of-non-trivial-machines.md) already distinguishes overriding a recommendation from contesting the categories governing it. The present question begins after a challenge succeeds. Which participant determines the class of cases to which the correction will subsequently apply? The answer cannot be inferred from the identity of the successful challenger.

## III. Individuation before individuality

### §7. Simondon’s objection

Our notation has already settled a question that the argument has left open. We wrote down a state belonging to a system. How did that system acquire enough unity for a state to belong to it?

Gilbert Simondon reverses the customary order of explanation. To understand an individual, investigate the operation of individuation of which it is a partial result. The result includes an individual and a milieu. The individual does not exhaust the potentials of the preindividual reality from which it emerges.[^simondon]

This changes the unit of inquiry. Instead of beginning with a language model and asking which additional attributes would turn it into an agent, we can follow a practice through which a model, a record of prior work, a set of instruments and a community of users acquire a relatively stable capacity to conduct an investigation.

Whether that capacity belongs to one individual remains to be shown.

### §8. Metastability and transduction

A supersaturated solution provides Simondon with a physical example. The introduction of a seed can initiate crystallisation. The structure formed at one stage serves as a condition of further structuration. Simondon calls this propagation *transduction*. The metastable field contains tensions that make the transformation possible; the seed alone cannot explain the crystal.[^simondon]

The example imposes a discipline on the analogy with AI. An unresolved difficulty in a research organisation is not literally a difference of thermodynamic potential. To justify a transductive description we must identify what takes form, how the newly formed structure conditions the next transformation, and which features of the surrounding field sustain the process.

A counterexample alters the reporting procedure. That procedure allows a class of formerly discarded results to accumulate. The resulting archive changes how later investigations are selected. Here we can at least identify the sequence by which a local resolution reorganises the conditions of further work.

### §9. The associated milieu

For a technical individual, an associated milieu is more specific than a list of external dependencies. The question is how the operation of a device helps sustain the conditions on which its operation depends.[^technical]

A database used by a model is part of its environment. Suppose the model also establishes categories through which future observations enter the database. Those categories then determine which discrepancies it can detect, and detected discrepancies lead to revisions of the categories. We now have a candidate for a reciprocal relation worth investigating.

But the relation can also close around an error. If rejected findings disappear from the archive, the system gradually manufactures evidence for the sufficiency of its own categories. The capacity to shape a milieu is compatible with a diminished capacity to discover that one is mistaken.

### §10. The technical individual and the agent

A technical individual may participate in several inquiries at once. A single inquiry may survive the replacement of every machine involved in it. Neither observation proves that the inquiry itself is an individual. Both give us reason to follow the continuity of the activity independently of the continuity of its apparatus.

I call this the *conjecture of non-coincidence*: the boundaries that best explain the persistence of a technical operation need not be those that best explain who can initiate, redirect or terminate an inquiry.

A practical test is to vary the boundaries. Replace the model while preserving the archive and rights of intervention. Then retain the model and transfer the authority to revise the question. Which substitution changes the course of the work, and in what respect?

### §11. A limit to the collective attribution

Calling the entire ensemble an agent can conceal as much as calling the model an agent. A committee may collectively decide to publish a result while only one member can suppress a dissenting report. A description of collective intelligence that omits this asymmetry conceals a decisive feature of its constitution.

Simondon’s transindividual raises the question of how a collective relation can participate in the further individuation of those involved.[^simondon] I would reserve that question for cases in which the relation changes the capacities of the participants. The mere division of labour does not settle it.

## IV. The inheritance of a purpose

### §12. Heterogenesis and heteronomy

I use *heterogenesis* for the external provenance of a determination and *heteronomy* for continuing subordination to an authority the system cannot effectively question. Initial dependence and continuing subordination have different temporal structures. An objective may outlast its designer because no participant can amend it, because the cost of altering it is prohibitive, or because successive participants have independently endorsed it.

### §13. Appropriation

Persistence alone cannot discriminate between these explanations. Evidence of appropriation would include sensitivity to reasons for a commitment, the capacity to identify conditions under which they fail, and the effective possibility of changing conduct in light of that failure. Refusal alone is weak evidence: a procedure that rejects every instruction can be perfectly predictable and externally governed.

Research on [goal reasoning](https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/2800/2691) already treats discrepancy detection, explanation, goal formulation and management as computational operations. My question concerns the reach of a revision. A system may originate a goal for its own next operation without acquiring any say over whether that goal will govern another participant’s work.

### §14. A distinction concerning authority

An investigator may have compelling reasons to revise a target and no authority to do so. Conversely, an administrator may have the authority to change it without understanding the evidence. To combine both under a single measure of autonomy would obscure the organisation of the decision.

We should ask separately who detects the conflict, who can articulate it, who can reopen the decision and who can make the revision binding. The answers can change during an inquiry.

## V. The individuation of the possible

### §15. What counts as an alternative?

A conventional description of choice begins with a set of available actions. But consider what had to happen before *refute the conjecture* became an admissible response to *complete the proof*. A mathematical relation was discovered, a limitation of the commission was recognised, and the terms of submission were amended.

The impossibility of proving a false proposition remained unchanged. The possibility of completing the inquiry by refuting it emerged historically within that practice.

I propose the term *modal individuation* for the process by which a course of action becomes distinguishable as an alternative for a particular organisation in a particular situation.

### §16. A limited formalisation

For a fixed horizon, resource budget and common vocabulary of candidate actions, distinguish four sets relative to a system and a time:

| Set | Membership criterion |
|---|---|
| $F$ | The system can carry out the action under the stated conditions. |
| $R$ | The system can distinguish the action as an alternative. |
| $V$ | The action is relevant to the question as the system understands it. |
| $U$ | The system is authorised to perform the action in the practice under study. |

The intersection $F \cap R \cap V \cap U$ describes actions satisfying all four conditions. It is not a definition of agency. An act of civil disobedience may belong to the first three sets and fall outside the fourth. An error of judgement may make an infeasible action appear available.

The common vocabulary introduces a difficulty of its own. If the inquiry changes what can be described as an action, comparison requires a translation between the earlier and later descriptions. Counting entries in a larger list may merely count new names for old actions. Conversely, imposing the earlier vocabulary may render a genuine innovation invisible.

### §17. Modal heteronomy

Give an investigator ten thousand conjectures to choose from. Exclude from the list every conjecture concerning defects in the method by which the list was generated. Then give another investigator only one commission, together with the right and the means to challenge its premises.

Which has greater freedom of inquiry?

The first has greater variety along one dimension. The second has access to a kind of revision unavailable to the first. I call the dependency of an investigator upon another’s exclusive power to establish the relevant alternatives *modal heteronomy*.

The concept is especially useful when an AI system selects the questions presented to a human decision-maker. The human can retain the final vote while losing any effective part in drafting the ballot.

### §18. Modal initiative

I use *modal initiative* for a contribution that changes which courses of action can subsequently be distinguished, attempted or recognised. It can be distributed. The machine supplies the counterexample, the engineer introduces the response, and the editorial board alters its standards. Each contribution changes a different condition of the inquiry.

This is a dimension of agency, not a threshold below which action disappears. A person who chooses one of two available exits during a fire need not invent a third to qualify as an agent.

## VI. The act and its unrealised alternatives

### §19. Whitehead and the unity of an act

Simondon obliges us to account for the individual we placed at the beginning of the inquiry. Alfred North Whitehead raises a related difficulty about the unity we assign to an act.

In *Process and Reality*, an actual occasion becomes determinate through *concrescence*: a multiplicity of inherited data acquires the unity of a new actuality. *Prehension* names a mode of taking account of a datum that need not involve conscious recollection. Decision, in this technical vocabulary, concerns determination through the exclusion of alternatives.[^whitehead]

For [Chapter 03](03-from-cybernetic-memory-to-artificial-historicity.md), the attraction is clear. A past can be effective without being recalled. For the present chapter the more difficult implication is that unity may be an achievement of becoming rather than the property of an already completed subject directing it.

The analogy has a limit. A year-long mathematical investigation contains innumerable events. Nothing in this account licenses us to identify the investigation, the model or an inference pass with a single Whiteheadian occasion of experience.

### §20. What decision leaves open

There is a productive difference between determination in Whitehead’s sense and decision in an inquiry. A determinate act can increase the number of alternatives available to its successors. The refutation of a theorem closes one line of proof and may open an entire programme of research into the conditions under which the theorem holds.

For comparable descriptions of a practical field $A$ before and after an intervention, distinguish

$$
L=A_0\setminus A_1, \qquad G=A_1\setminus A_0, \qquad P=A_0\cap A_1.
$$

These are lost, gained and preserved opportunities. They tell us neither which changes the intervention caused nor whether the exchange was worthwhile. Causal attribution requires comparison with what would otherwise have happened. Evaluation requires an account of what was at stake.

The distinction also explains why I hesitate to describe action as an expenditure of possibility. A proof can settle a question for everyone without using up anyone’s capacity to understand it.

### §21. Abstention and evidence

An available intervention may remain unused because the responsible party endorsed the result, because the party lacked notice or because the cost of intervention was prohibitive. A record of non-intervention is therefore evidence of assent only under additional conditions. The investigator needs evidence concerning notice, access and the consequences of dissent.

This is the limited *meontic* claim of the argument. An adequate attribution of the act may refer to an alternative never actualised. It does not follow that a non-existent event acted as a physical cause.

## VII. The scope of a revision

### §22. What Chapter 04 already established

[Chapter 04, thesis XX](04-from-neural-chronodynamics-to-artificial-temporality/04-11-twenty-provisional-theses.md) distinguishes preserving a predicted answer from preserving a turn to answer. Grant that the turn was preserved, the objection heard and the decision corrected. The scope of the correction remains undetermined.

An exception can be confined to the original case, extended to cases sharing a material condition, or extended to cases sharing an incidental feature. The act of generalisation introduces a second judgement of relevance. It may be performed by someone who never participated in the first judgement.

### §23. The distribution of control

| Operation | Evidence of effective participation | Insufficient evidence |
|---|---|---|
| Correction | A challenge can change the disposition of the current case | A channel for comments |
| Generalisation | A participant can alter which properties count as grounds for extension | Access to the corrected record |
| Retention | A participant can change whether the extension guides later cases | Persistent storage alone |
| Withdrawal | A participant can suspend the extension and trigger reconsideration | Deletion of the original entry alone |

A historical trace can remain effective after its originating judgement has been withdrawn. A decision copied into examples, evaluation routines and derived rules may survive the deletion of its source. [Chapter 03](03-from-cybernetic-memory-to-artificial-historicity.md) supplies the principle of effective history. The further problem is whether the power to make a determination effective travels with the power to retract it.

### §24. The asymmetry of revision

I propose the term *asymmetry of revision* for the separation between effective control over the admission of a determination and effective control over the scope or persistence of its consequences. The asymmetry may be justified. Independent appeal bodies and durable commitments can require that an originator lack unilateral power of withdrawal. Its presence locates a question of authority; it does not answer the question of legitimacy.

[Contestable AI by Design](https://doi.org/10.1007/s11023-022-09611-z) already extends contestability beyond individual decisions to design and development. The narrower question here concerns the identity of the participant who determines the extension of a successful challenge. It is possible to offer meaningful review at both levels and still leave that intermediate operation unexamined.

## VIII. An experiment in the revision of a question

### §25. Matched present decisions

Use synthetic classification tasks with a stipulated rule, one relevant exception and one incidental feature correlated with that exception in the initial examples. Construct held-out cases crossing the two features independently. Keep the original evidence, corrected decision, reviewer, model version and computational budget fixed. Vary only the route by which the correction enters subsequent work.

| Condition | Treatment after identical correction |
|---|---|
| A | Archive only; no access from later decisions |
| B | Retrieve the corrected example through a fixed similarity rule |
| C | Retrieve under a relevance criterion the reviewer can amend |
| D | As in C, but allow a different participant to veto the amendment |

Randomise task order, isolate histories across conditions and log actual retrievals. Repeat across independently generated tasks. Include cases in which no extension is warranted. These are proposals, not reported experiments.

### §26. Separating influence from authority

For each condition record correct extension to relevant cases, erroneous extension to irrelevant cases and persistence after an explicit withdrawal. Report proportions separately with denominators and uncertainty across independent tasks. Compare B with A to estimate the effect of access under the fixed rule. Compare C with B to estimate the effect of making amendment available. Compare D with C to investigate the effect of a veto. Record whether each power was exercised; availability and exercise answer different questions.

For the withdrawal test, remove the original record in one copy and remove both the record and its derived entries in another. Preserve an unmodified copy. A residual difference can motivate a search for an additional memory pathway. It cannot alone identify who controlled it.

### §27. What would defeat the inference?

A change in retrieval frequency could explain a difference attributed to the choice of relevant features. Match retrieval counts and vary the criterion independently. A reviewer might simply supply the correct label on each trial. Withhold direct access to later cases when testing the reach of a single amendment.

If altering the extension rule makes no difference across discriminating cases, the proposed route of control lacks support in that setting. If an automatic rule reproduces every observed effect, the findings support a claim about the arrangement, not an inference of autonomous judgement by the model. Formal authority must be established from the mandate; causal influence must be established through intervention. Neither establishes who ought to answer for the consequences.

## IX. The meontological problem of origination

### §28. Three readings of the new

A new possibility may be new to an observer. It may be newly available in a practice. Or its emergence may be taken to show that reality itself did not contain a fully determinate order of possibilities in advance.

The first claim concerns knowledge. The second concerns the history of an organisation. The third concerns metaphysics. No accumulation of examples of the first two is sufficient, without an additional argument, to establish the third.

The second claim already has considerable force. Before there were practices of promising, no one could breach a promise. The emergence of such practices altered what one person could do to another. Whether the abstract possibility of promising was eternal makes no difference to the date at which a particular promise first bound two people.

### §29. Is the preindividual a name for non-being?

For Simondon the preindividual is real, charged with potentials and capable of further individuation. To translate it directly as nothingness would erase precisely the positive conditions his account sets out to investigate.[^simondon]

Whitehead presents a different challenge. Eternal objects are pure potentials for determination; the novelty of a concrescence need not imply the birth of a new eternal object.[^whitehead] A new order of relevance among possibilities is distinguishable from a new possibility in the strongest metaphysical sense.

These are alternatives to the stronger conjecture of this essay. If a relational account of becoming explains the formation of new practical possibilities, what further work remains for meontology?

### §30. The objection from prior possibility

If a possibility came into being, was its coming into being not already possible?

The objection is decisive against a careless formulation. Nothing in the preceding argument establishes that a logical impossibility became logically possible. A distinction between levels of description resolves some cases. It was physically possible for a community to develop a practice through which an undertaking would become binding. Until the practice existed, particular acts of undertaking were unavailable in that form.

But the distinction leaves a more difficult question. Does the general possibility of further determination entail that every future differentiation is already given as a determinate alternative? The claim that an inquiry can be continued is much weaker than the claim that all its future questions are already individuated.

I reserve *meontic remainder* for the conjecture that this difference has metaphysical significance. It is not a name for a hidden cause. If the distinction proves wholly explicable through relations, dispositions and historical changes of vocabulary, the stronger conjecture loses its motivation.

### §31. Freedom and the work of determination

Berdyaev’s appeal to uncreated freedom sharpens a difficulty that an account of agency cannot settle by pointing to a gap in prediction.[^berdyaev] If the prior order exhaustively determines an act, what is meant by its origination? If the act merely occurs at random, why attribute it to anyone?

The compatibilist has a serious reply. An act may be mine because it proceeds through my capacity to recognise and respond to reasons, even if that capacity has a complete causal history. A stronger metaphysics of freedom owes us an account of what this explanation leaves out. It must also explain how the proposed supplement makes the act more attributable to me rather than less.

## X. The constitution of another

### §32. A technological form of ontotheology

The political ambition to place every consequential decision under a single intelligence is distinguishable from the metaphysical ambition to explain every finite purpose by reference to a highest principle. I use *technological ontotheology* for a proposed analogy between them, not for the claim that every optimisation system expresses a theology.

The analogy becomes pertinent when the intelligence that ranks possible ends also establishes the grounds on which any objection to that ranking will be heard. What would count, within such an order, as a reason to reconsider the authority of the order itself?

### §33. Foreknowledge, determination and jurisdiction

Suppose a designer knows every answer its creation will give. Add, separately, that the designer causes every answer. Add, finally, that the designer has reserved the right to decide which answers will count.

The first stipulation concerns knowledge, the second causal determination, the third jurisdiction. In the manuscript experiment, the engineer may exercise the third without possessing either of the others. A theory of artificial agency that treats these powers as interchangeable will locate the problem in the wrong place.

Whitehead complicates any simple opposition between a divine ground and creative becoming. The ordering of pure potentialities in the primordial nature of God and the self-determination of an actual occasion have different roles in his account.[^whitehead] The existence of a ground does not by itself settle the scope of what it determines.

### §34. Non-exhaustive grounding

The practical version of this problem is familiar. Can an institution establish an inquiry whose findings it does not retain the exclusive right to define? A founding charter might guarantee independent review, preserve minority reports and permit investigators to amend their terms of reference. These are concrete ways of distributing authority.

The metaphysical question is more demanding. Can that through which another acquires determinate existence be its ground without exhausting the conditions of its origination as another?

I call this the conjecture of *non-exhaustive grounding*. Its institutional analogue helps us formulate it. The analogue offers no proof of it.

### §35. The meontotheological question

By *meontotheology* I mean here an inquiry into whether a theology of individuation must take completed determination as its ultimate model of intelligibility. To install Nothingness in the office previously occupied by a highest being would leave the office remarkably intact.

The question concerns the office itself. If grounding is conceived as the exhaustive specification of what proceeds from it, what could it mean for the other to contribute to the determination of their relation? If the contribution is real, must it have remained unspecified, or can a fully grounded being nevertheless be its author?

A philosophy of artificial intelligence cannot decide this question by inspecting a machine. It can, however, expose how readily we pass from having constituted the conditions of another’s activity to claiming the activity as our own.

## XI. The scope of the conjecture

A procedural account can explain how an organisation carries the consequences of a judgement beyond its original occasion. It cannot by itself establish that the organisation is a unified subject. Nor is such a subject required for the narrower attribution: a participant may exercise effective control over a rule of extension while lacking authority to decide individual cases.

The relevant counterargument is that this is merely the sociology of institutions. The objection succeeds against any attempt to infer a metaphysics of freedom directly from the distribution of powers. It fails against an account of artificial agency that already treats the capacity to revise objectives as evidence of autonomy. Once revision counts as evidence, its object, scope and bearer must be specified.

## XII. Conclusion

A correction has a history of its own. It can be preserved as an exception, propagated as a rule, or made effective in circumstances its author would have rejected. The participant responsible for the correction need not control any of those transformations.

The problem of agentic individuation is therefore partly a problem of continuity across acts. What persists from one determination to the next may be the consequence of an earlier judgement without the continuing authority of the person who made it. Equally, an institution may retain formal authority while losing the practical means of altering the consequences of its decisions.

The claim that the final signature remains human is a defensible requirement of accountability. It is an inadequate description of how a decision acquires a future. To locate agency in that future, identify who can determine in what respect the next case will count as another instance of this one.

## Research notes

These references identify the philosophical arguments on which the essay draws. The examples are analytical constructions. The protocol in Part VIII is a proposal, not a report of findings. The terminology used for the conjectures makes no claim of priority.

[^foerster]: Heinz von Foerster, “Principles of Self-Organization—in a Socio-Managerial Context,” collected in *Understanding Understanding: Essays on Cybernetics and Cognition*. See also Chapters 02 and 02a for the series’ use of the trivial/non-trivial distinction.

[^simondon]: Gilbert Simondon, *Individuation in Light of Notions of Form and Information*, introduction and investigation of collective individuation. See also [“The Genesis of the Individual”](https://monoskop.org/images/b/bc/Simondon_Gilbert_1964_1992_The_Genesis_of_the_Individual.pdf), translated by Mark Cohen and Sanford Kwinter. The application to the organisation of inquiry is my own.

[^technical]: Gilbert Simondon, *On the Mode of Existence of Technical Objects*, Part I, especially the discussion of technical individuality and the associated milieu.

[^whitehead]: Alfred North Whitehead, *Process and Reality*, Part I, chapter II, on the categoreal scheme; Part III on prehensions; Part V, chapter II, on God and the world. The comparison with artificial historicity is an analogy, not an attribution of experience to a machine.

[^berdyaev]: Nikolai Berdyaev, *The Destiny of Man*, Part I, on freedom and the origin of good and evil. The compatibilist objection is presented as an alternative, not as Berdyaev’s position.
