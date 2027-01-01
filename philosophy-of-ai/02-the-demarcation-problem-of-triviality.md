# The Demarcation Problem of Triviality

*Artificial intelligence, historical contingency and the cybernetics of observing machines*

[Toward a Philosophy of AI](README.md) · Chapter 2 · Strata I, II, III, IV · 2027-01-01

> Working note · Exploratory · Part I of XI

> At what point does a machine cease to be trivial? Is triviality a property of the machine, a property of its description, or a property of the relationship between the machine and its observer?

## Abstract

Ask a conversational assistant the same question twice and it may give two different answers. Ask it in two different conversations and it may give exactly the same answer. Neither experiment, on its own, tells us whether the machine remembers anything.

Contemporary artificial intelligence invites a reconsideration of Heinz von Foerster’s distinction between trivial and non-trivial machines. Originally developed within cybernetics to distinguish invariant input-output relationships from historically contingent systems, this distinction encounters considerable conceptual difficulties when applied to machine learning, generative artificial intelligence, autonomous agents and human–machine interactions.

Artificial intelligence occupies a peculiar position. It can be mathematically determined yet epistemically opaque, computationally reproducible yet behaviourally unpredictable, architecturally fixed yet contextually adaptive. It may exhibit properties traditionally associated with non-trivial machines without necessarily possessing autonomy, consciousness, intentionality or semantic closure.

This working note proposes that the classification of artificial intelligence as trivial or non-trivial constitutes a *demarcation problem* within cybernetics. The difficulty consists not merely in identifying which machines are non-trivial, but in establishing the conditions under which such a distinction can meaningfully be made.

The central hypothesis is that triviality should be understood as a relational and operational property, indexed to a particular system boundary, temporal scale, level of description and observational framework, rather than as an unconditional ontological property of a technological artefact.

A further hypothesis is that artificial intelligence makes it possible to deploy on an industrial scale systems whose triviality at one level of organisation coexists with their non-triviality at another, and whose integration into human cognitive and social processes recursively transforms the conditions of their own observation.

## I. The problem of triviality

### 1. The classical cybernetic distinction

In [*Perception of the Future and the Future of Perception*](https://attachments.are.na/14480101/0e462ec9925c4ed2eb0ebe3f7a259a02.pdf?1640573175), Heinz von Foerster introduces the distinction between trivial and non-trivial machines as a means of describing fundamentally different functional relationships.

The term *machine* does not necessarily designate a physical apparatus. It designates an abstract functional organisation of operations. A biological organism, a computer, an educational institution or a social interaction may consequently be investigated through the conceptual vocabulary of machines.

The trivial machine is characterised by an invariant relationship between input and output.

$$y=f(x)$$

The non-trivial machine introduces an additional dimension: its internal state.

$$y_t=F(x_t,z_t)$$

$$z_{t+1}=G(x_t,z_t)$$

The first equation describes the driving function (*Wirkungsfunktion*), while the second describes the state transition function (*Zustandsfunktion*).

The decisive difference is that the operations of the non-trivial machine may alter the conditions of its subsequent operations.

Von Foerster’s [classical distinction](https://archive.cybsoc.org/heinz.htm) can be reconstructed as follows.

| Property | Trivial machine | Non-trivial machine |
|---|---|---|
| Synthetically determined | Yes | Yes |
| Historically dependent | No | Yes |
| Analytically determinable | Yes, classically | Generally problematic |
| Predictable | Yes, classically | Generally problematic |
| Input-output relationship | Invariant | State-dependent |
| Internal state | Functionally irrelevant | Functionally relevant |
| Previous operations | Non-constitutive | Potentially constitutive |

The distinction is particularly interesting because both machines can be deterministic. Non-triviality is not equivalent to randomness. Neither does it presuppose freedom, consciousness, intelligence or intentionality.

A non-trivial machine may be determined in its construction while remaining difficult or impossible to reconstruct through observation alone.

This introduces a distinction between two epistemically different activities:

- *Synthesis*: constructing a machine from known operational principles.
- *Analysis*: reconstructing the operational principles of a machine from its observable behaviour.

The possibility of the first does not necessarily guarantee the feasibility of the second. This asymmetry constitutes one of the central epistemological problems of contemporary artificial intelligence.

We may know how we constructed a system without being able to provide a satisfactory account of everything that system does.

### 2. Triviality is not simplicity

One of the first conceptual obstacles is the ordinary meaning of the word *trivial*. In everyday language, triviality implies simplicity, insignificance or intellectual unimportance. In cybernetics, a trivial machine may be extraordinarily complex.

Consider three machines:

1. A deterministic image classifier containing several billion parameters.
2. A calculator performing elementary arithmetic.
3. A switch that alternates between two states every time it receives a signal.

The first two can be trivial machines. The third can be non-trivial.

Consider the alternating switch:

$$y_t=z_t$$

$$z_{t+1}=1-z_t$$

| Operation | Input | Internal state | Output |
|---|---:|---:|---:|
| 1 | 1 | 0 | 0 |
| 2 | 1 | 1 | 1 |
| 3 | 1 | 0 | 0 |
| 4 | 1 | 1 | 1 |
| 5 | 1 | 0 | 0 |

The same input produces different outputs because of a transformation of the machine’s internal state.

This machine is non-trivial according to the structural criterion of historical dependency, although its behaviour is perfectly comprehensible and easily predictable once its phase and rule are known.

By contrast, a frozen neural network may implement a function so complex that no human observer can intuitively reconstruct its behaviour, despite its input-output relationship being invariant.

This produces a first paradox:

> The simplest machine may be non-trivial, while the most sophisticated machine may remain trivial.

The distinction between triviality and non-triviality must therefore be separated from the distinction between simplicity and complexity.

It also exposes a tension within von Foerster’s original characterisation. Historical dependency does not logically entail unpredictability. The two frequently coincide in sufficiently complex systems, but they are not equivalent.

This tension provides the first indication of a demarcation problem.

### 3. The demarcation problem

The expression *demarcation problem* is borrowed here from the philosophy of science. Whereas the classical demarcation problem concerns the distinction between science and non-science, the cybernetic demarcation problem concerns the distinction between trivial and non-trivial modes of operation.

Its central question is:

> Which necessary and sufficient conditions must a system satisfy in order to qualify as a non-trivial machine?

Several possible criteria immediately present themselves.

| Proposed criterion | Demarcation difficulty |
|---|---|
| Unpredictability | Random generators and opaque functions may be unpredictable without historical dependency. |
| Complexity | A complex function may remain invariant. |
| Memory | Stored information may have no influence on subsequent operations. |
| Feedback | Feedback does not necessarily produce persistent state dependency at the selected boundary. |
| Learning | Learning may occur during construction but cease during deployment. |
| Adaptation | Adaptation can occur within a predetermined operational space. |
| Self-reference | Recursive operations need not involve semantic self-reference. |
| Autonomy | A system can be historically dependent without determining its own objectives. |
| Intelligence | Elementary state machines can already be non-trivial. |
| Consciousness | Consciousness is not required by the formal cybernetic model. |

None of these criteria, taken independently and without further specification, provides an entirely satisfactory general solution.

The difficulty is that the term *non-triviality* appears to accommodate several distinct phenomena:

- Historical contingency.
- Epistemic opacity.
- Computational unpredictability.
- Operational recursion.
- Structural adaptation.
- Semantic openness.
- Autonomous self-organisation.

These properties may coexist, but they do not necessarily imply one another.

The first task of a theory of triviality must consequently be to disaggregate them.
