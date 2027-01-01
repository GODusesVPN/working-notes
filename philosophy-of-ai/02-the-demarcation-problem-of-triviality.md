# The Demarcation Problem of Triviality

*Artificial intelligence, historical contingency and the cybernetics of observing machines*

[Toward a Philosophy of AI](README.md) · Chapter 2 · Strata I, II, III, IV · 2027-01-01

> Working note · Exploratory · Parts I–XI

> At what point does a machine cease to be trivial? Is triviality a property of the machine, a property of its description, or a property of the relationship between the machine and its observer?

## Contents

- [I. The problem of triviality](#i-the-problem-of-triviality)
- [II. Towards a more rigorous theory of triviality](#ii-towards-a-more-rigorous-theory-of-triviality)
- [III. A typology of triviality in artificial intelligence](#iii-a-typology-of-triviality-in-artificial-intelligence)
- [IV. Different kinds of non-triviality](#iv-different-kinds-of-non-triviality)
- [V. Can non-triviality be measured?](#v-can-non-triviality-be-measured)
- [VI. The Luhmannian problem: technical versus semantic non-triviality](#vi-the-luhmannian-problem-technical-versus-semantic-non-triviality)
- [VII. Second-order cybernetics and the trivialisation of the observer](#vii-second-order-cybernetics-and-the-trivialisation-of-the-observer)
- [VIII. The demarcation problem reconsidered](#viii-the-demarcation-problem-reconsidered)
- [IX. Provisional theses](#ix-provisional-theses)
- [X. Open research questions](#x-open-research-questions)
- [XI. Provisional conclusion](#xi-provisional-conclusion)
- [Selected theoretical literature](#selected-theoretical-literature)
- [Possible continuations](#possible-continuations)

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

## III. A typology of triviality in artificial intelligence

### 8. Artificial intelligence is not a homogeneous cybernetic category

The expression *artificial intelligence* encompasses systems with fundamentally different operational architectures. The relevant distinction is not between AI and non-AI, but between different organisations of information processing, state retention, adaptation and environmental coupling.

#### 8.1 Symbolic AI and expert systems

Consider a conventional rule-based expert system:

```text
IF condition A
AND condition B
THEN conclusion C
```

With a fixed knowledge base, fixed rules and no persistent working memory, such a system can be represented as:

$$y=f_K(x)$$

Here $K$ represents its knowledge base. Its reasoning may involve hundreds of thousands of rules, complex inference chains and computationally expensive searches. Nevertheless, if its rules and knowledge remain invariant between operations and the inference procedure is deterministic and reset, it remains a trivial machine at the query-response boundary.

However, symbolic AI is not inherently trivial. A symbolic agent capable of modifying its knowledge base, retaining beliefs, revising previous conclusions or recording environmental changes may operate non-trivially.

The distinction between symbolic and connectionist AI is therefore orthogonal to the distinction between trivial and non-trivial machines.

#### 8.2 Classical supervised machine learning

A trained predictor can generally be represented as:

$$\hat{y}=f_\theta(x)$$

Examples include linear regression, decision trees, random forests, support vector machines, feedforward neural networks and image classifiers.

During training, its parameters change in response to information. During ordinary frozen inference, they do not. The machine therefore moves between two distinct cybernetic configurations.

```text
TRAINING

Data → Prediction → Error → Parameter update
           ▲                       │
           └───────────────────────┘

NON-TRIVIAL LEARNING PROCESS
```

```text
DEPLOYMENT

Input → Frozen stateless model → Output

TRIVIAL INFERENCE PROCESS
```

This suggests a useful distinction between *genetic non-triviality* and *operational non-triviality*. Genetic here refers to genesis: the historical dependency of a machine’s formation. Operational non-triviality refers to the historical dependency of its ongoing execution.

A trained model may be genetically non-trivial while operationally trivial. Machine learning can therefore be understood, in certain configurations, as a non-trivial process for producing trivial machines.

> Machine learning does not necessarily produce a learning machine. It may produce a machine that has learned.

#### 8.3 Recurrent neural networks

Recurrent neural networks introduce an explicitly evolving hidden state.

$$h_t=\phi(W_xx_t+W_hh_{t-1}+b)$$

$$y_t=g(h_t)$$

The present operation depends on previous operations through the hidden state. Even if all parameters remain frozen, the network’s retained state changes during execution.

Such architectures provide a relatively straightforward example of operational non-triviality, provided the hidden state persists across the observations being compared and affects a response.

However, when an entire sequence is treated as a single input and the hidden state is reset before every sequence, the same network can be described as a fixed sequence-to-output transformation. Once again, the temporal unit of observation determines the relevant classification.

#### 8.4 Large language models and transformers

Large language models present a more interesting configuration because several distinct operations are frequently conflated under the label *the model*.

At the level of next-token prediction, a frozen autoregressive model defines a conditional distribution:

$$P_\theta(x_{t+1}\mid x_1,\ldots,x_t)$$

Given a fixed token sequence and a fixed model configuration, this distribution can remain invariant. At this level, historical information is represented within the supplied input. The model need not retain an independent history between calls.

During generation, however, previously generated tokens become part of the context conditioning subsequent tokens.

$$c_{t+1}=c_t\oplus y_t$$

$$y_{t+1}\sim P_\theta(\cdot\mid c_{t+1})$$

```text
Initial context
      │
      ▼
Token prediction ◄──────┐
      │                 │
      ▼                 │
Generated token         │
      │                 │
      ▼                 │
Extended context ───────┘
```

The model’s output modifies the conditions of its subsequent output. This recursion does not necessarily modify the weights of the model. The generative trajectory can nevertheless be non-trivial at the token-by-token level, even though the underlying next-token transformation remains fixed.

We must distinguish at least five different objects:

| Object | Potential classification |
|---|---|
| Frozen deterministic transformer forward pass | Trivial |
| Fixed next-token probability function | History-independent given complete supplied context |
| Sampling operation | Potentially stochastically trivial |
| Autoregressive generation process | State-dependent across generation steps |
| Persistent conversational assistant | Potentially non-trivial across interactions |

The statement that an LLM is a non-trivial machine is consequently neither universally correct nor universally incorrect. It is insufficiently specified.

#### 8.5 In-context learning

In-context learning complicates the distinction between learning and inference. A language model may adapt its responses to examples provided within its context without permanently modifying its parameters.

```text
In this conversation, use the following terminology:
A = organisational memory
B = institutional forgetting

How does A interact with B?
```

The model may subsequently operate according to a conceptual vocabulary that was introduced moments earlier. At the level of parameter transformation, no learning need have occurred. At the level of behaviour, adaptation has occurred.

| Type of adaptation | What changes? |
|---|---|
| Parametric learning | Model weights |
| Contextual adaptation | Information conditioning inference |
| Recurrent adaptation | Internal activation or hidden state |
| Memory-based adaptation | Retained external information |
| Environmental adaptation | Conditions encountered by the system |
| Meta-learning | Mechanisms governing adaptation |

In-context learning therefore demonstrates that functional adaptation does not necessarily require structural modification of the underlying model. A machine may adapt its behaviour without modifying its long-term architecture.

This introduces a distinction between *structural plasticity* and *operational plasticity*. To test which occurred, remove the examples and start a fresh session. The answer given while the examples were visible cannot settle the question.

#### 8.6 Retrieval-augmented generation

[Retrieval-augmented generation](https://huggingface.co/docs/transformers/model_doc/rag) combines a trained language model with an external information source, allowing the system to condition its responses on retrieved documents without necessarily retraining its parameters.

$$d_t=R(x_t,K_t)$$

$$y_t=F_\theta(x_t,d_t)$$

Here $K_t$ represents the external knowledge base. Three configurations must be distinguished.

**Static retrieval.** The knowledge base is fixed.

$$K_{t+1}=K_t$$

A deterministic retrieval and generation pipeline may remain trivial at the query-response boundary. The presence of a database does not establish historical dependency.

**Externally updated retrieval.** The knowledge base changes because humans or other systems modify it. The same question may consequently produce different answers. However, the observed variation may reflect environmental change rather than the AI system’s own operational history.

**Recursively updated retrieval.** The system stores its own outputs, user interactions or previous decisions and subsequently retrieves them.

$$K_{t+1}=G(K_t,x_t,y_t)$$

This configuration introduces a more direct form of historical dependency. [Research on conversational agents with long-term memory](https://arxiv.org/abs/2406.00057) illustrates the distinction between retrieval from static information repositories and retrieval from the history of previous conversations.

The most interesting case is one in which the AI system becomes a producer of the information on which its subsequent operations depend.

> The machine is no longer merely consulting an archive. It participates in the constitution of its own archive.

#### 8.7 Reinforcement learning

Reinforcement learning introduces a distinction between a learning agent and a deployed policy. A fixed policy may select actions deterministically or probabilistically:

$$a_t=\pi(s_t)\qquad\text{or}\qquad a_t\sim\pi(\cdot\mid s_t)$$

The policy itself may be trivial when supplied with a complete state description. Nevertheless, the agent’s actions alter its environment.

$$s_{t+1}=E(s_t,a_t)$$

Consequently, in the deterministic case:

$$s_{t+1}=E(s_t,\pi(s_t))$$

Even a fixed policy can participate in a historically contingent closed-loop system. If the agent additionally modifies its policy through experience, another level of historical dependency emerges.

We must therefore distinguish policy execution, environmental feedback, policy adaptation and agent–environment coupling. An AI system does not have to learn continuously in order to participate in a non-trivial process.

#### 8.8 Continual learning

Continual learning systems provide a particularly clear example of non-triviality because they modify their operational dispositions over time.

$$\theta_{t+1}=U(\theta_t,x_t,y_t,r_t)$$

The system’s present parameters reflect its accumulated operational history. Two initially identical systems exposed to different sequences of experience may develop different responses to the same subsequent input.

Here, history is not merely retrieved or temporarily represented. It is sedimented into the structure of the machine. This might be called *plastic non-triviality*.

#### 8.9 Agentic AI

An agentic AI system may combine a language model, persistent memory, environmental observations, planning mechanisms, tool execution, feedback, goal representations, evaluation procedures and adaptive strategies.

Its relevant operational state may be represented as:

$$z_t=(m_t,p_t,g_t,b_t,\theta_t)$$

Here $m_t$ represents memory, $p_t$ plans, $g_t$ goals, $b_t$ beliefs or working representations, and $\theta_t$ model parameters.

Its actions and subsequent state become:

$$a_t=F(x_t,z_t)$$

$$z_{t+1}=G(z_t,x_t,a_t,r_t)$$

Such a system may exhibit multiple forms of non-triviality simultaneously. However, an agent that follows a fixed objective and modifies only its means should not automatically be confused with a system that determines its own ends.

Adaptive instrumental autonomy is not identical to normative autonomy. A machine may become increasingly sophisticated in deciding how to accomplish something without acquiring the capacity to determine why that objective ought to be pursued.

#### 8.10 Multi-agent AI

Multi-agent systems introduce distributed historical dependency. Individual agents may possess relatively simple or invariant operational rules. Nevertheless, their interactions can produce collective trajectories that depend on communication history, previous coordination, resource allocation, environmental modifications, mutual adaptation, shared memory and interaction sequences.

A multi-agent system may consequently be non-trivial even when each individual component is implemented as a memoryless transformation, provided the organisation of their interaction retains relevant state.

Non-triviality need not reside in any individual component. It may reside in the relations between components.

### 9. Comparative taxonomy of AI systems

These are architectural ideal types rather than universal properties of every implementation.

| AI system | Operational memory | Changes weights during use | Historical dependency | Cybernetic classification |
|---|---|---|---|---|
| Fixed stateless expert system | None | No | No | Trivial |
| Static decision tree | None | No | No | Trivial |
| Frozen feedforward network | None | No | No | Trivial |
| Frozen stateless image classifier | None | No | No | Trivial |
| Stateless stochastic generator | None | No | No | Stochastically trivial |
| Frozen LLM forward pass | No retained session state | No | No, given full input | Trivial |
| Autoregressive generation | Generated context | No | Within generation | Operationally non-trivial |
| Stateful RNN | Hidden state | No | If state affects output | Non-trivial |
| Conversational LLM | Conversation history | Not required | Across turns | Contextually non-trivial |
| Static RAG | Read-only archive | No | Not necessarily | Potentially trivial |
| Adaptive RAG | Writable archive | Not required | If updates affect retrieval | Mnemonically non-trivial |
| Neural network training | Parameters and optimiser | Yes | Yes | Structurally non-trivial |
| Continual learning | Persistent parameters | Yes | Yes | Plastically non-trivial |
| Fixed reinforcement-learning policy | Not necessarily | No | Not necessarily | Potentially trivial |
| Learning reinforcement agent | Experience and policy | Potentially | Yes | Adaptively non-trivial |
| Persistent AI agent | Plans and memory | Optional | Generally | Recursively non-trivial |
| Multi-agent system | Distributed state | Optional | Potentially | Relationally non-trivial |
| Human–AI collaboration | Distributed history | Optional | Generally | Sociotechnically non-trivial |

A transformer, neural network or symbolic system does not constitute a particular type of cybernetic machine independently of its operational organisation.

## IV. Different kinds of non-triviality

### 10. Towards a multidimensional framework

Rather than treating non-triviality as a single undifferentiated category, I propose distinguishing several dimensions. These are proposed analytical concepts, not an established taxonomy attributable to von Foerster.

#### 10.1 Operational non-triviality

The present operation depends on the machine’s previous operations.

$$y_t=F(x_t,z_t)$$

This constitutes the minimal cybernetic criterion when reachable differences in state affect behaviour. A recurrent neural network retaining its hidden state is one example.

#### 10.2 Mnemonic non-triviality

The machine retains information about its previous interactions and makes that information selectively available to subsequent operations.

$$m_{t+1}=U(m_t,x_t,y_t)$$

Consider an AI assistant retrieving previous conversations. The central issue is not storage capacity but the operational relevance of retained information. A machine that records everything but never consults its records is not non-trivial by virtue of that archive alone.

#### 10.3 Plastic non-triviality

The system modifies persistent structural parameters governing its future behaviour.

$$\theta_{t+1}=U(\theta_t,e_t)$$

Whereas mnemonic non-triviality retains representations of previous events, plastic non-triviality incorporates the consequences of previous events into the structure of future operations. An online learner may retain the effect of a correction long after the example itself has been discarded.

#### 10.4 Recursive non-triviality

The system’s outputs become conditions of its subsequent operations.

$$y_{t+1}=F(x_{t+1},y_t,z_t)$$

Examples include autoregressive text generation and iterative AI-assisted planning. Recursive non-triviality is particularly significant when a system produces the representations through which it subsequently interprets its environment.

#### 10.5 Environmental non-triviality

The system modifies its environment, and the modified environment conditions its subsequent behaviour.

$$E_{t+1}=G(E_t,a_t)$$

$$a_{t+1}=F(E_{t+1})$$

Consider a robot rearranging objects that it subsequently encounters. Memory may be externalised into the environment rather than retained inside the agent.

#### 10.6 Relational non-triviality

Historical dependency emerges through the coupling of multiple systems. Neither component necessarily contains the complete relevant state.

Examples include human–AI collaboration, multi-agent coordination, AI-supported scientific research and organisational decision systems. The relevant memory is distributed across the relations constituting the interaction.

#### 10.7 Epistemic non-triviality

The observer cannot adequately reconstruct or anticipate the behaviour of a system from the information available. A frozen neural network may exhibit this property despite being operationally trivial.

Strictly speaking, this is not necessarily cybernetic non-triviality in the minimal formal sense. It describes an epistemic relationship between an observer and an observed system. Its inclusion is useful precisely because contemporary discussions of AI frequently confuse epistemic limitations with structural properties.

#### 10.8 Semantic non-triviality

A system transforms not merely its responses but the interpretative distinctions through which something becomes meaningful or relevant.

This introduces a stronger philosophical criterion. It would concern whether a machine can modify its own horizons of significance, rather than merely recombine representations within externally constituted conditions.

The question is no longer *Can the system learn a new answer?* but:

> Can the system transform the conditions under which something counts as a question?

Whether contemporary AI possesses semantic non-triviality in this stronger sense remains contested. It cannot be established merely by demonstrating linguistic flexibility.

#### 10.9 Reflexive non-triviality

A system modifies its operations through representations of its own operations. A hypothetical example would be an AI system that:

1. Observes its own decision-making processes.
2. Constructs a representation of its limitations.
3. Evaluates its evaluation criteria.
4. Modifies those criteria.
5. Changes the procedures through which future evaluations occur.

This is stronger than merely producing a linguistic description of itself. A system that generates the sentence “I was wrong” does not necessarily possess an operational mechanism capable of revising the conditions that produced the error.

Reflexivity must be distinguished from the simulation of reflexive discourse.

#### 10.10 Normative non-triviality

The strongest proposed dimension concerns the constitution and revision of ends. We can distinguish between machines that modify outputs, strategies, learning procedures, evaluation criteria, objectives or the conditions of objective formation.

These transformations are not equivalent. A system capable of changing its objectives according to a higher-order objective may nevertheless remain governed by externally determined normative premises.

This raises a recursive problem: who determines the criteria according to which the machine determines its own criteria?

At what point, if any, does externally programmed adaptation become autonomous normativity? This question exceeds the original formal distinction between trivial and non-trivial machines, but it becomes unavoidable when cybernetics is extended towards a philosophy of artificial agency.

### 11. A multidimensional model rather than a hierarchy

These dimensions should not necessarily be arranged as a linear progression. A system may exhibit considerable plasticity without reflexivity. A system may exhibit epistemic opacity without historical dependency. A system may generate self-descriptions without possessing normative autonomy. A system may possess extensive memory without modifying its own parameters.

A possible representation is therefore a vector rather than a scalar:

$$\mathbf{N}(S)=(N_{op},N_{mem},N_{plastic},N_{rec},N_{env},N_{rel},N_{ep},N_{sem},N_{ref},N_{norm})$$

The coordinates follow the order of §10. They stand for questions to investigate, not ten calibrated quantities that can be added together.

| Dimension | Frozen classifier | Conversational LLM | Continual learner | Persistent AI agent |
|---|:---:|:---:|:---:|:---:|
| Operational | — | ✓ | ✓ | ✓ |
| Mnemonic | — | ✓ | Variable | ✓ |
| Plastic | — | — | ✓ | Variable |
| Recursive | — | ✓ | Variable | ✓ |
| Environmental | — | Variable | Variable | ✓ |
| Relational | Contextual | ✓ | Contextual | ✓ |
| Epistemic opacity | Possible | Possible | Possible | Possible |
| Semantic autonomy | Not established | Not established | Not established | Not established |
| Reflexive modification | — | Limited or variable | Variable | Variable |
| Normative autonomy | Not established | Not established | Not established | Not established |

This avoids conflating technical development with a presumed progression towards consciousness. It also avoids interpreting every increase in computational sophistication as an increase in cybernetic non-triviality.

## V. Can non-triviality be measured?

### 12. From philosophical distinction to operational criterion

The demarcation problem becomes scientifically productive when translated into a question of measurement. How could one establish whether the history of a machine contains information relevant to its future behaviour?

An initial possibility is conditional mutual information. Let $X_t$ represent the present input, $Y_t$ the present output and $H_t$ the relevant operational history. We may define a measure of predictive historical dependency:

$$N_H=I(Y_t;H_t\mid X_t)$$

Expanding, with $H(\cdot)$ denoting entropy:

$$N_H=H(Y_t\mid X_t)-H(Y_t\mid X_t,H_t)$$

How much uncertainty about the machine’s response disappears when we know its history in addition to its present input?

If $N_H=0$, knowledge of the observed history provides no additional predictive information under the tested distribution. If $N_H>0$, the history contains information relevant to predicting the output beyond the information provided by the current input.

#### An illustrative comparison

Imagine three machines, each receiving the same input repeatedly.

| Machine | Output sequence |
|---|---|
| A | 0, 0, 0, 0, 0, 0 |
| B | 1, 0, 1, 0, 1, 0 |
| C | 1, 1, 0, 1, 0, 0, … independently sampled fair bits |

Under their stipulated operating rules:

| Property | A | B | C |
|---|---|---|---|
| Output variability | None | High | High |
| Historical dependency | None | Present | None |
| Predictability from history | Already predictable | Complete | No improvement |
| Cybernetic classification | Trivial | Non-trivial | Stochastically trivial |

Machine B illustrates deterministic non-triviality. Machine C illustrates stochastic unpredictability without non-triviality.

Under balanced sampling of the alternating states, knowledge of the previous output provides one bit of information about the next output of machine B, whereas it provides none for machine C. These are consequences of the stipulated rules, not estimates from six observations.

Entropy alone cannot constitute a measure of non-triviality. What matters is the organisation of uncertainty across time.

#### Limitations

Conditional mutual information is not, by itself, a definitive test of intrinsic machine memory. A positive value may result from unobserved environmental variables, changes to the model version, external database updates, shared temporal correlations, incomplete input specification or selection bias in the observed trajectories.

Conversely, a zero value may result from insufficient variation in the histories being examined. If every observed session begins in the same state and ends after one turn, even a machine with an excellent memory may appear memoryless.

A predictive measure must therefore be distinguished from an interventional criterion.

### 13. A connection to computational mechanics

A particularly promising theoretical connection can be established with computational mechanics, especially the work of James P. Crutchfield and Cosma Rohilla Shalizi on causal states and ε-machines.

Within this framework, [two histories are considered equivalent](https://arxiv.org/html/nlin/0006025) when they generate the same conditional probability distribution over possible futures. Causal states group together histories that are predictively equivalent.

$$h_1\sim h_2\iff P(\mathrm{Future}\mid h_1)=P(\mathrm{Future}\mid h_2)$$

For an AI system with controllable inputs, the corresponding extension would compare future output distributions under the same possible future input sequences. It matters that we compare whole futures: two histories might yield the same answer to *Are you ready?* and different answers to the next question, *What did I ask you to remember?*

This offers a powerful reformulation of von Foerster’s distinction. The relevant question is not how much history the machine stores. The relevant question is how many operationally distinguishable pasts the machine possesses.

A trivial machine, under an appropriate fixed input-output description, requires only one predictive historical state. A non-trivial machine requires at least two.

> Memory is not the quantity of information retained about the past, but the organisation of past differences that continue to make a difference to the future.

The computational mechanics framework also introduces statistical complexity, commonly expressed as the entropy of the causal-state distribution:

$$C_\mu=H(S)$$

Here $S$ denotes the predictive causal state. An input-driven application must also say how inputs and thus visits to states are distributed.

This provides a possible starting point for distinguishing the physical size of a machine, the number of its parameters, its storage capacity, its computational complexity, its effective historical organisation and its predictive memory requirements.

A billion-parameter static model could possess enormous representational complexity while requiring no retained interaction state at the chosen interface. A two-state alternating machine could possess almost no representational complexity while requiring one bit of predictive memory under balanced operation.

The number of parameters is therefore a poor proxy for cybernetic non-triviality.

### 14. A proposed experimental protocol

An operational demarcation procedure could be organised around controlled divergence of histories.

#### Experiment A: Historical divergence

Create two initially equivalent instances of a system. Expose them to different histories $H_A\neq H_B$. Then present the same current input $X_A=X_B$. Compare the output distributions $P_A(Y\mid X)$ and $P_B(Y\mid X)$.

For example, teach one assistant that *A* denotes organisational memory and the other that *A* denotes institutional forgetting. Ask both to define *A*. Counterbalance the assignments across fresh sessions, keep the model version and retrieval corpus fixed, and repeat each condition with independent draws. Decide before observing the responses how paraphrases will be scored.

A statistically reliable difference provides evidence of historical dependency, provided alternative explanations are controlled. At the user interface, the final question is identical. At the model interface, the supplied conversations may differ. That distinction is part of the result.

#### Experiment B: State reset

Repeat the experiment after selectively resetting components.

| Reset condition | Question investigated |
|---|---|
| Conversation context | Is the dependency contextual? |
| Persistent memory | Is the dependency mnemonic? |
| Retrieval database | Is the dependency archival? |
| Hidden activation state | Is the dependency recurrent? |
| Model parameters | Is the dependency plastic? |
| Environment | Is the dependency environmentally mediated? |
| Human participant | Is the dependency relational? |

The objective is to localise the mechanisms carrying historically relevant differences. Human participants cannot literally be reset; compare independent groups or counterbalanced sequences instead.

#### Experiment C: Persistence

Introduce a controlled historical difference and investigate how long it remains operationally relevant.

$$N_H(k)=I(Y_{t+k};H_t\mid X_{t:t+k})$$

Use a common, predetermined sequence of intervening inputs. If later prompts are chosen in response to earlier answers, conditioning on them changes the question.

```text
Historical influence: illustrative duration
│
│██████████████████████  Persistent learning
│██████████████          Long-term memory
│████████                Conversational context
│███                     Transient internal state
│                        Stateless transformation
└────────────────────────────────────────────── Time
```

The diagram is conceptual rather than empirical. Different machines may exhibit rapid forgetting, indefinite retention, selective retrieval or delayed reactivation of historical influences.

The resulting question is no longer simply whether a machine is non-trivial. How is it non-trivial? Through which mechanisms? Over which temporal horizon? Under which interventions? With respect to which observable variables?

This would transform a qualitative philosophical distinction into a research programme.

## VI. The Luhmannian problem: technical versus semantic non-triviality

### 15. Is artificial intelligence only quasi-non-trivial?

An emerging debate within sociological systems theory addresses precisely the ambiguous position of AI. In the [discussion of Dirk Baecker’s position](https://pure.au.dk/ws/files/434167431/AI_as_Technology.pdf), AI appears as a non-trivial technology because its operations depend on internal configurations, historical states and recalibration rather than straightforward input-output determination.

Jesper Tække develops this distinction further in [*Generative AI—the Transgression of Technology*](https://doi.org/10.1002/sres.70045), arguing that generative AI occupies an intermediate position between classical technological determinacy and the semantic openness of psychic and social systems. He proposes the concept of a quasi-non-trivial technology.

This distinction is particularly productive because it identifies two fundamentally different problems.

- *The cybernetic problem:* Does the system’s operational history influence its subsequent operations?
- *The sociological and semantic problem:* Does the system participate in the autonomous constitution of meaning?

These questions should not be conflated. A machine can clearly satisfy the first without satisfying the second. The minimal cybernetic concept of non-triviality does not require a theory of consciousness. Nor does it require the autopoietic reproduction of communications or thoughts.

#### A possible conceptual disagreement

I would nevertheless question whether *quasi-non-triviality* is the most appropriate term for resolving the problem. If a machine genuinely possesses operationally relevant historical dependency, then it is not merely quasi-non-trivial according to the minimal structural criterion. It is non-trivial.

Its failure to exhibit semantic autonomy does not diminish its operational non-triviality. It indicates that semantic autonomy constitutes another analytical dimension.

Consequently, it may be more precise to describe particular AI systems as:

> Operationally non-trivial, semantically heteronomous machines.

That is a proposed interpretation, not a deduction from their architecture. The distinction preserves von Foerster’s formal insight without prematurely attributing to artificial systems the characteristics of human consciousness.

### 16. Non-triviality, operational closure and autopoiesis

A further distinction must be established between non-triviality and autopoiesis. Within the systems-theoretical debate surrounding AI, the presence of feedback and state-dependent operations is distinguished from the stronger claim that a system reproduces itself through its own constitutive operations.

| Concept | Central question |
|---|---|
| Non-triviality | Does previous operation condition subsequent operation? |
| Recursion | Does the result of an operation enter further operations? |
| Adaptation | Does the system modify its behaviour in response to conditions? |
| Self-organisation | Does organised structure emerge from internal interactions? |
| Operational closure | Are operations constituted through a network of operations of the system itself? |
| Autopoiesis | Does the system reproduce the network of processes constituting its own organisation? |
| Autonomy | To what extent does the system determine its own conditions of operation? |
| Consciousness | Is there subjective experience? |

These concepts are neither synonymous nor necessarily successive developmental stages. Contemporary AI may exhibit recursion, adaptation, operational historical dependency and forms of self-organisation without thereby satisfying the stronger criteria of autopoiesis.

This is important because the language used to describe artificial intelligence frequently promotes an inflation of categories. An AI system that corrects an output becomes *self-correcting*. A system that evaluates a previous response becomes *self-reflective*. A system that generates a plan becomes *autonomous*. A system that retains information becomes *self-aware*.

Each transition risks importing a stronger philosophical property than the operational evidence warrants. The function of cybernetic analysis should be to resist this inflation without reducing artificial intelligence to an undifferentiated category of mechanical calculation.

## VII. Second-order cybernetics and the trivialisation of the observer

### 17. The machine that changes its observer

The most significant consequence of artificial intelligence may not be the non-triviality of the artificial system considered independently. It may be the transformation of the observer who interacts with it.

Consider a conventional instrumental relationship:

```text
Human intention → Tool → Result
```

The tool is understood as an intermediary between a previously constituted intention and its realisation. A more adequate model of generative AI interaction is:

```text
Human interpretation
        │
        ▼
Question formulation ◄──────────┐
        │                       │
        ▼                       │
Artificial generation           │
        │                       │
        ▼                       │
New conceptual possibilities    │
        │                       │
        ▼                       │
Modified interpretation ────────┘
```

The user does not necessarily possess a fully constituted objective before the interaction begins. The interaction contributes to the formulation of the objective itself.

$$H_{t+1}=F(H_t,A_t)$$

$$A_{t+1}=G(A_t,H_{t+1})$$

Here $H_t$ denotes the relevant human cognitive state rather than the history variable of §12, and $A_t$ the operational state of the artificial conversational system. The equations are schematic: each participant encounters a communication, not the other’s entire state.

The output of the artificial system modifies the interpretative conditions under which the human produces subsequent inputs. The questions asked later become partially dependent on the answers generated earlier. Artificial intelligence thereby enters the recursive organisation of inquiry.

This is especially evident in philosophical writing, scientific hypothesis formation, organisational problem formulation, policy development, software design, educational processes and creative experimentation.

This chapter itself began with a question: *Is AI a non-trivial machine?* The answer distinguished several objects to which the word *machine* might refer. The next question concerned the legitimacy of that very distinction. What had been offered as a way of answering the question became the object of inquiry.

The artificial system participates not merely in the production of answers but in the transformation of the space of possible questions.

### 18. The paradox of human trivialisation

Von Foerster’s distinction was never exclusively concerned with technological machines. Its wider significance concerns how historically contingent human beings are treated within institutions that demand predictable responses. His [account](https://attachments.are.na/14480101/0e462ec9925c4ed2eb0ebe3f7a259a02.pdf?1640573175) contrasts the expected reliability of technical devices with the much more problematic ambition of rendering living beings similarly predictable.

This raises an inversion of the contemporary AI debate. Much attention is devoted to the possibility that artificial machines are becoming increasingly non-trivial. Less attention is devoted to the possibility that humans are becoming increasingly trivialised through their interaction with artificial systems.

Consider an organisation implementing AI-assisted decision-making. Initially:

```text
Situation → Human interpretation → Deliberation → Decision
```

After extensive integration:

```text
Situation
    │
    ▼
Algorithmic classification
    │
    ▼
AI recommendation
    │
    ▼
Human validation
    │
    ▼
Decision
```

The human may formally retain decision-making authority while progressively losing practical responsibility for framing the problem.

The critical transformation occurs when the human ceases to ask *How should this situation be interpreted?* and begins to ask *Is there any reason not to accept the system’s interpretation?*

The human remains nominally in the loop. However, the loop may increasingly determine the human’s operational role.

This suggests a distinction between the presence of human intervention and the preservation of human non-triviality. A human-in-the-loop architecture does not necessarily guarantee meaningful human judgement. Here *trivialisation* names a narrowing of the institutional role, not a claim that the person has literally become a memoryless function.

From a second-order cybernetic perspective, the question becomes:

> Does the introduction of AI increase or decrease the capacity of the observing system to revise its own distinctions?

### 19. An organisational example: AI-supported human resources

Consider a hypothetical public administration evaluating professional competencies. The initial system contains a competency framework, personnel records, training histories, performance evaluations, job descriptions and organisational objectives.

An AI system identifies competency gaps and recommends training programmes. At first, the system may appear to implement a straightforward transformation:

$$\text{Employee profile}\rightarrow\text{Training recommendation}$$

However, the recommendations influence which training programmes employees attend. The completed training programmes modify subsequent employee profiles. Those modified profiles influence future recommendations. The aggregate results influence the organisation’s understanding of its competency needs. That understanding influences revisions to the competency framework.

```text
Competency framework ◄──────────┐
          │                     │
          ▼                     │
Employee classification         │
          │                     │
          ▼                     │
AI recommendation               │
          │                     │
          ▼                     │
Training participation          │
          │                     │
          ▼                     │
Modified employee profile       │
          │                     │
          ▼                     │
Organisational statistics       │
          │                     │
          ▼                     │
Framework revision ─────────────┘
```

Even if the underlying AI model remains completely frozen, the organisational system may become historically contingent through its own interventions.

A further risk emerges when the categories used by the system begin to determine the organisational reality that the system subsequently measures. For example:

1. The system prioritises digital competencies.
2. Employees disproportionately receive digital training.
3. Digital competencies become increasingly documented.
4. Other competencies become less visible.
5. The system interprets the resulting data as evidence of the centrality of digital competencies.
6. Future recommendations reinforce the original classification.

The system begins to reproduce the conditions under which its earlier distinctions appear empirically justified. This is not merely an issue of inaccurate prediction. It is a problem of recursive constitution.

The machine participates in producing the reality against which its predictions are subsequently evaluated. A training register may accurately report every course completed and still be a poor source of independent evidence about what staff needed before the recommendations were made.

In this situation, the principal cybernetic object is not the algorithm. It is the organisation observing itself through the categories of the algorithm.

### 20. The cybernetics of epistemic dependency

A similar mechanism can occur in intellectual work. Suppose a researcher repeatedly consults an AI system to identify relevant concepts, select authors, generate hypotheses, evaluate arguments, structure investigations and formulate conclusions.

Over time, the researcher may increasingly organise their own conceptual vocabulary around distinctions suggested by the system. Those distinctions subsequently influence the prompts supplied to the system. The AI then generates responses within an increasingly familiar conceptual environment. A recursively stabilised intellectual framework develops.

```text
AI-generated distinctions ◄─────┐
           │                    │
           ▼                    │
Human conceptual vocabulary     │
           │                    │
           ▼                    │
Subsequent prompts              │
           │                    │
           ▼                    │
Reinforced distinctions ────────┘
```

Such a process could produce two opposite effects.

#### Epistemic amplification

The system introduces distinctions that would otherwise remain unavailable. It increases conceptual variety, exposes assumptions and enables alternative descriptions.

#### Epistemic contraction

The system progressively stabilises a restricted conceptual vocabulary. Alternative distinctions become less likely to be considered, not because they have been refuted, but because they cease to be generated or requested.

The central question is therefore not whether AI makes human beings more intelligent. It is whether the recursive coupling between human and artificial systems expands or contracts the variety of distinctions available to the observer.

A system capable of producing an enormous variety of textual outputs might nevertheless contribute to a reduction in conceptual variety. Conversely, a relatively simple artificial system might stimulate highly non-trivial human reflection.

The intelligence of the instrument and the intelligence of the resulting interaction are not identical properties.

## VIII. The demarcation problem reconsidered

### 21. Is triviality ontological, epistemological or methodological?

Three possible positions emerge.

#### Position A: Ontological triviality

Triviality is an intrinsic property of the machine. The machine either possesses historically relevant internal states or it does not. This position provides conceptual clarity but struggles with changes in system boundaries, temporal scales and levels of description.

#### Position B: Epistemological triviality

Triviality concerns the observer’s capacity to predict or explain the machine. A machine is trivial insofar as its operations can be reconstructed by the observer. This position acknowledges epistemic limitations but risks confusing ignorance with historical dependency. An observer’s inability to understand a fixed function does not transform that function into a stateful system.

#### Position C: Operational-relational triviality

Triviality concerns the organisation of a specified system relative to an explicitly established observational and operational framework. The observer establishes:

- What counts as the machine.
- What counts as the environment.
- What counts as an input.
- What counts as an output.
- What counts as the same machine over time.
- What counts as a relevant historical difference.

Within that framework, the existence of historically dependent behaviour constitutes a structural question. This third position appears the most defensible. It preserves the distinction between objective operational constraints and observer-dependent descriptions. It avoids both naive realism and unrestricted relativism.

Triviality is neither simply discovered in the machine nor freely invented by the observer. It is established through a relation between the organisation of the system and the distinctions through which that organisation becomes observable.

### 22. The problem of identity through transformation

A further difficulty concerns the identity of the machine. When a learning system modifies its parameters, are we observing the same machine in a different state, or a different machine?

$$M_t=f_{\theta_t}$$

$$M_{t+1}=f_{\theta_{t+1}}$$

If a machine is identified exclusively with its current transformation function, then parameter updates may produce a succession of different trivial machines. If the machine is identified with the learning process that generates these functions, then we are observing a single non-trivial machine whose transformation varies over time.

```text
Description A:

M₁ → M₂ → M₃ → M₄

Succession of trivial machines
```

```text
Description B:

┌──────────────────────────────┐
│      Learning system         │
│                              │
│   θ₁ → θ₂ → θ₃ → θ₄          │
│                              │
└──────────────────────────────┘

One non-trivial machine
```

Which description is correct? Both may be correct for different purposes. However, neither is innocent.

Identifying the machine with its current parameters privileges a static conception of identity. Identifying the machine with its continuous transformation privileges a processual conception of identity.

The demarcation problem of triviality therefore intersects with a more general metaphysical problem:

> What persists when a system changes the conditions of its own behaviour?

Artificial intelligence makes this question technically concrete. A model may be retrained, fine-tuned, connected to external memory, updated through user interactions or embedded in a continuously evolving organisation. Its identity cannot always be adequately established through a snapshot of its current computational structure.

### 23. The triviality of laws and the non-triviality of trajectories

A final conceptual distinction concerns the relationship between laws and trajectories. Consider a system described by:

$$z_{t+1}=G(z_t,x_t)$$

The transformation law $G$ may remain invariant. The sequence of states generated through its recursive application may nevertheless be historically contingent.

$$z_0,z_1,z_2,\ldots,z_n$$

A fixed rule does not imply a fixed trajectory. A determined transition does not imply a history-independent operation. A formal description does not imply practical predictability. A programmed system does not necessarily constitute a trivial machine.

This provides a response to one of the most common reductive arguments concerning artificial intelligence:

> AI is ultimately only executing mathematical operations.

The statement may be correct at a particular level of description. It does not resolve the cybernetic question.

The relevant issue is how these operations are organised across time, how their results are retained, how the system is coupled to its environment and how previous operations become conditions of future operations.

The non-triviality of a system need not originate in a violation of its laws. It may originate precisely in their recursive application.

## IX. Provisional theses

1. **Triviality is not simplicity.** Computational complexity and cybernetic triviality constitute independent dimensions.
2. **Non-triviality is not indeterminism.** A machine may be entirely deterministic while exhibiting historically contingent behaviour.
3. **Unpredictability is not sufficient.** Epistemic opacity, randomness and practical unpredictability do not independently establish structural non-triviality.
4. **Historical dependency is the minimal structural criterion.** A machine is operationally non-trivial when different admissible histories can produce different responses or response distributions under equivalent present inputs.
5. **History must be operationally relevant.** The mere existence of stored information or a historical process of construction does not establish present operational non-triviality.
6. **Non-triviality is indexed to system boundaries.** The same technological artefact may contain trivial components while participating in non-trivial configurations.
7. **Non-triviality is temporally indexed.** A system may be trivial at the level of a single computational operation and non-trivial at the level of a sequence of interactions.
8. **Learning and inference must be distinguished.** The process of constructing an artificial intelligence may be non-trivial even when its deployed transformation is trivial.
9. **Non-triviality can be distributed.** Historically relevant state may reside in the environment, an archive, a human participant or an organisational relationship rather than within an individual computational component.
10. **Technical non-triviality does not imply semantic autonomy.** A machine may exhibit extensive historical dependency without possessing subjective experience, autonomous meaning or self-constituted normativity.
11. **The observer participates in the demarcation.** The distinction between input, state and environment presupposes an act of observation, although the resulting classification remains constrained by the operational organisation of the system.
12. **Artificial intelligence may trivialise its observers.** The introduction of increasingly adaptive technological systems may simultaneously reduce the operational variety, interpretative independence and reflexive capacity of the human systems interacting with them.
13. **The relevant unit of analysis may be the interaction.** The most consequential forms of artificial non-triviality may emerge not within artificial intelligence itself, but within recursively coupled human–machine systems.
14. **The demarcation problem is also a problem of identity.** Whether adaptation constitutes a changing machine or a succession of machines depends on the criterion through which the identity of the system is maintained across time.
15. **Non-triviality is not necessarily desirable.** Predictability, reproducibility and stability are indispensable in many technical and administrative contexts. The relevant question is not how to maximise non-triviality, but where to preserve, constrain or cultivate it.

## X. Open research questions

### Formal and computational questions

1. Can cybernetic non-triviality be formally reconstructed through predictive causal states?
2. Can a meaningful measure of non-triviality be developed that remains invariant under equivalent changes of mathematical representation?
3. How can structural historical dependency be distinguished experimentally from unobserved environmental variation?
4. What is the relationship between statistical complexity, computational irreducibility and cybernetic non-triviality?
5. Can different temporal scales of historical dependency be represented through a unified mathematical framework?

### Epistemological questions

6. Is the apparent non-triviality of contemporary AI primarily a consequence of its architecture or the limitations of its observers?
7. Does the distinction between synthesis and analysis provide a more adequate framework for understanding AI explainability than the conventional distinction between transparent and opaque models?
8. Can an observer establish the absence of historical dependency in a sufficiently complex black-box system through finite observation alone?
9. Is trivialisation an unavoidable condition of scientific modelling?
10. Does every explanatory model trivialise certain dimensions of the system it describes?

### Philosophical questions

11. At what point does operational adaptation become a transformation of the conditions of adaptation?
12. Can semantic autonomy emerge from recursively organised technical non-triviality?
13. Is there a meaningful distinction between simulated reflexivity and operational reflexivity?
14. Does the capacity to modify objectives constitute autonomy if the conditions of objective modification remain externally determined?
15. Can a machine become an observer in the second-order cybernetic sense without possessing consciousness?

### Sociotechnical questions

16. Does the integration of AI increase the variety of organisational responses or progressively standardise them?
17. Under what conditions does human–AI collaboration amplify rather than contract epistemic variety?
18. Can AI-supported institutions preserve the capacity to question the classificatory systems on which their decisions depend?
19. How can an organisation observe the transformations produced by its own use of artificial observation?
20. Who observes the observer when observation itself is technologically mediated?

## XI. Provisional conclusion

The original cybernetic distinction between trivial and non-trivial machines remains remarkably productive for understanding contemporary artificial intelligence. Its contemporary relevance, however, may consist less in its capacity to classify machines than in its capacity to expose the limitations of classification itself.

Artificial intelligence demonstrates that deterministic construction, operational historical dependency, computational complexity, epistemic opacity, adaptation and semantic autonomy constitute different problems. Their frequent coexistence should not obscure their conceptual independence.

A frozen neural network may be trivial. The process that produced it may be non-trivial. The generative process into which it is integrated may be recursive. The conversational system surrounding it may be historically contingent. The human interacting with it may undergo conceptual transformation. The organisation deploying it may recursively modify the reality it attempts to observe.

There is no contradiction between these descriptions. The contradiction emerges only when the word *machine* is used as though it designated a single, self-evident and ontologically stable object.

The demarcation problem of triviality consequently requires a transition from a philosophy of technological objects towards a philosophy of operational configurations.

The principal question is no longer what kind of object artificial intelligence is. It is what kind of recursively organised relationship comes into existence when artificial intelligence becomes a condition of subsequent observation, communication and action.

Perhaps the most important historical development is not that machines have ceased to be trivial. It is that societies increasingly organise their own non-trivial operations through technological systems whose triviality and non-triviality are distributed across different levels of observation.

And perhaps the most consequential inversion of the artificial intelligence debate is the following:

> We have spent considerable effort asking whether machines can become sufficiently non-trivial to resemble human beings.
>
> We have devoted considerably less attention to whether human beings, in adapting themselves to increasingly sophisticated machines, become sufficiently trivial to resemble their technological descriptions.

## Selected theoretical literature

### Cybernetics and the theory of machines

- Heinz von Foerster, [*Perception of the Future and the Future of Perception*](https://attachments.are.na/14480101/0e462ec9925c4ed2eb0ebe3f7a259a02.pdf?1640573175). The conceptual starting point for the distinction between trivial and non-trivial machines.
- Heinz von Foerster, *Understanding Understanding: Essays on Cybernetics and Cognition* (2003). The wider epistemological framework of observing systems and cybernetic constructivism.
- Klaus Krippendorff, [*On Constructing People in Social Inquiry*](https://repository.upenn.edu/bitstreams/1fc7def4-f082-4fff-b86e-fd006fe87415/download). Machine descriptions, analytical determinability and the construction of human subjects.
- Rudolf Kaehr, [*Towards Abstract Memristic Machines*](https://www.vordenker.de/rk/rk_Towards-Abstract-Memristic-Machines_2010.pdf) (2010). History-dependent computation and von Foerster’s classification.

### Computational mechanics

- Cosma Rohilla Shalizi and James P. Crutchfield, [*Information Bottlenecks, Causal States, and Statistical Relevance*](https://arxiv.org/abs/nlin/0006025). Predictive equivalence, representation and historical dependency.
- Cosma Rohilla Shalizi and collaborators, [*An Algorithm for Pattern Discovery in Time Series*](https://arxiv.org/abs/cs/0210025). Identification of predictive states and operational reconstruction of historical dependency.

### Artificial intelligence and systems theory

- Jesper Tække, [*Generative AI—the Transgression of Technology*](https://doi.org/10.1002/sres.70045) (2026), *Systems Research and Behavioral Science*. Technological non-triviality, stochasticity and semantic openness.
- [*AI as Technology – From Organizational Programmes to Technological Decision Premises*](https://pure.au.dk/ws/files/434167431/AI_as_Technology.pdf). The debate surrounding Baecker, Luhmann and quasi-non-trivial technology.
- Nick Alonso, Tomás Figliolia, Anthony Ndirango and Beren Millidge, [*Toward Conversational Agents with Context and Time Sensitive Long-term Memory*](https://arxiv.org/abs/2406.00057) (2024). Static retrieval and historically constituted conversational memory.

## Possible continuations

- *The Trivialisation of the Observer: Artificial Intelligence and the Automation of Judgement*
- *From Cybernetic Memory to Artificial Historicity*
- *The State Augmentation Paradox: Can Every Non-Trivial Machine Be Trivialised?*
- *Artificial Intelligence as an Epistemic Environment*
- *Second-Order Artificial Intelligence: The Observation of Artificial Observers*
- *The Industrialisation of Non-Triviality*
- *The Machine That Produces Its Own Evidence: Recursive Classification and Organisational Reality*
- *From Operational Non-Triviality to Normative Autonomy*
