# The Demarcation Problem of Triviality

*Artificial intelligence, historical contingency and the cybernetics of observing machines*

[Toward a Philosophy of AI](README.md) · Chapter 2 · Strata I, II, III, IV · 2027-01-01

> Working note · Exploratory · Parts I–II of XI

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

## II. Towards a more rigorous theory of triviality

### 4. Historical dependency as a minimal criterion

The most defensible minimal definition of cybernetic non-triviality is the existence of operationally relevant historical dependency.

Let $H_t$ represent the history of a system prior to the current operation, starting from a specified reset state.

$$H_t=(x_1,y_1,\ldots,x_{t-1},y_{t-1})$$

A deterministic system can then be described as:

$$y_t=F(x_t,H_t)$$

The machine is behaviourally trivial at the selected interface if all admissible histories produce the same output for the same current input:

$$\forall x,\forall h_1,h_2:\quad F(x,h_1)=F(x,h_2)$$

Conversely, a machine is behaviourally non-trivial if at least two admissible histories exist for which an identical present input produces different outputs:

$$\exists x,h_1,h_2:\quad F(x,h_1)\neq F(x,h_2)$$

Under these definitions, historical dependency becomes a counterfactual property. The decisive question is not whether a machine has a history. Every physical machine has a history.

The question is whether a different history could have produced a different present response under otherwise equivalent conditions.

#### The difference between possessing a history and depending on a history

Consider two neural networks of identical architecture trained independently. Their respective histories may be constitutive of their parameter configurations. Nevertheless, once their parameters are frozen, each may operate as a fixed transformation function.

A machine can therefore be historically constituted and operationally history-independent. These two properties are not contradictory.

A printed dictionary is historically constituted by centuries of linguistic evolution, editorial decisions and cultural transformations. Its entries do not change as a consequence of being consulted. The reader, of course, may change considerably.

Likewise, the history of an AI model’s construction does not automatically establish the historical dependency of its deployed operations.

> We must distinguish the history of the machine from history within the machine.

### 5. The stochasticity problem

Generative AI introduces an additional difficulty because its operations frequently involve probabilistic selection. A language model may define a conditional probability distribution rather than directly determining a unique output.

$$P_\theta(y\mid x)$$

Two identical prompts may consequently produce different responses, even when the model’s parameters remain unchanged. Does this make it a non-trivial machine?

Consider a hypothetical machine that generates an independent random number every time a button is pressed.

```text
Press 1 → 7
Press 2 → 3
Press 3 → 8
Press 4 → 2
Press 5 → 7
```

The machine is unpredictable at the level of individual outcomes. However, its probability distribution may remain entirely invariant.

$$P(Y_t=y\mid X_t=x,H_t=h)=P(Y_t=y\mid X_t=x)$$

Its previous operations do not influence the probability distribution governing its next operation. Such a machine is not trivial in the strict original deterministic sense, but it is memoryless.

I propose calling this case *stochastic triviality*, extending rather than simply reproducing von Foerster’s original terminology.

| | History-independent | History-dependent |
|---|---|---|
| Deterministic | Classical trivial machine | Deterministic non-trivial machine |
| Stochastic | Stochastically trivial machine | Stochastic non-trivial machine |

| Category | Example |
|---|---|
| Deterministic triviality | Frozen deterministic classifier |
| Stochastic triviality | Stateless generative model with independent sampling |
| Deterministic non-triviality | Stateful recurrent system with distinguishable states |
| Stochastic non-triviality | Adaptive probabilistic agent whose experience changes its action probabilities |

For stochastic systems, the relevant demarcation criterion becomes whether different operational histories produce different conditional probability distributions:

$$P(Y\mid x,h_1)\neq P(Y\mid x,h_2)$$

A variation in outcomes is not identical to a transformation of the conditions generating those outcomes. Nor does observing the same outcome twice establish that the conditions have remained unchanged. A coin can land heads before and after someone alters its balance.

This is particularly important for generative AI, where variability is frequently interpreted as evidence of creativity, learning, autonomy or non-triviality. None of these conclusions necessarily follows from output variability alone.

### 6. The state augmentation paradox

The deepest formal difficulty concerns the possibility of transforming a non-trivial machine into a trivial machine through a change in description.

Consider once again:

$$y_t=F(x_t,z_t)$$

$$z_{t+1}=G(x_t,z_t)$$

We can define an extended input and an extended output:

$$x'_t=(x_t,z_t)$$

$$y'_t=(y_t,z_{t+1})$$

The entire operation can now be represented as:

$$y'_t=T(x'_t)$$

where

$$T(x,z)=(F(x,z),G(x,z))$$

The non-trivial machine has apparently become a trivial transformation. Its state-dependent behaviour has been absorbed into an expanded definition of the input.

```text
NON-TRIVIAL DESCRIPTION

              ┌── retained state z ───┐
              ▼                       │
Input x ──► [ F, G ] ──► next state ──┘
              │
              ▼
           Output y
```

```text
STATE-AUGMENTED DESCRIPTION

Input (x,z) ───────► [T] ───────► Output (y,z')
```

What has changed? Neither the physical machine nor the mathematical operations. What has changed is the boundary separating input from internal state.

This gives rise to what I propose calling the *state augmentation paradox*:

> Every deterministic non-trivial machine with a sufficient state description can be represented as an invariant one-step transformation if its relevant internal state is incorporated into the description of its input.

However, this does not eliminate the machine’s operational non-triviality. The state-augmented transformation describes a single transition. It does not explain away the fact that the machine itself produces, retains and reintroduces its state into subsequent operations.

Return to the alternating switch. If I tell you its phase before every press, you can predict every output. But who keeps track of the phase? In the first diagram the machine does. In the second, the diagram leaves that work unaccounted for.

A transition function is not equivalent to the temporally extended system that recursively executes that function. The distinction is therefore between:

1. The invariance of the transition law.
2. The variability of the state.
3. The historical dependency of the resulting trajectory.

A machine may possess an invariant law of transformation while generating a historically contingent trajectory. This bears directly on the familiar argument that AI cannot be non-trivial because it is ultimately based on mathematical functions.

Mathematical determination does not exclude historical dependency. Equally, mathematical reducibility to a function does not eliminate the temporal organisation of the system being described.

### 7. The observer and the system boundary

The state augmentation paradox introduces an explicitly second-order cybernetic problem. Who determines what constitutes an input? Who determines what constitutes an internal state? Who determines where the machine begins and ends?

A machine cannot be classified without first distinguishing it from its environment. This distinction is performed by an observer.

Consider a conversational AI system.

```text
Environment
  Human
    │
    ▼
  ┌───────────────────────────────────────┐
  │ Conversational system                 │
  │                                       │
  │ Conversation history, memory,         │
  │ instructions and retrieval            │
  │                  │                    │
  │                  ▼                    │
  │    ┌────────────────────────────┐     │
  │    │ Language model             │     │
  │    │ Fixed parameters θ         │     │
  │    └────────────────────────────┘     │
  └───────────────────────────────────────┘
```

Different observers may legitimately identify different machines.

| Observer | Selected system | Relevant state or configuration |
|---|---|---|
| Mathematician | Parameterised transformation | Fixed parameters |
| Machine-learning researcher | Training process | Parameters and optimiser state |
| Software engineer | Inference service | Session and execution state |
| User | Conversational assistant | Interaction history |
| Organisation | AI-supported decision system | Documents, decisions and procedures |
| Sociologist | Human–technology interaction | Institutional and communicative history |

The resulting classifications need not coincide. The question *Is AI a trivial machine?* is therefore incomplete unless accompanied by a specification of the system under observation.

I propose representing triviality as an indexed predicate:

$$\mathcal{T}(S\mid B,\tau,I,O,R)$$

| Symbol | Meaning |
|---|---|
| $S$ | System under investigation |
| $B$ | System boundary |
| $\tau$ | Temporal scale |
| $I$ | Input specification |
| $O$ | Output specification |
| $R$ | Reset and intervention conditions |

Triviality is evaluated relative to this specification. This does not imply that the distinction is arbitrary or merely subjective. Once the system boundary and observational conditions have been specified, historical dependency can be investigated empirically and mathematically.

The observer determines the question. The organisation of the observed system constrains the answer.
