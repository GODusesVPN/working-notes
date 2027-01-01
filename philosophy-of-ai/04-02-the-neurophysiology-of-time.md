# II. The neurophysiology of time

[Chapter 04 — From Neural Chronodynamics to Artificial Temporality](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part I](04-01-the-demarcation-problem-of-temporality.md)

## 4. Where is time in the brain?

If we open a human skull, we encounter no obvious organ corresponding to time.

We encounter neurons, glial cells, synapses, blood vessels, electrical activity, chemical gradients and interacting physiological systems.

There is no single anatomical structure whose operation exhausts the temporal organisation of the human being.

Neuroscientific investigations instead reveal multiple mechanisms operating across different temporal scales.

Research into interval timing distinguishes, among other mechanisms, neural population dynamics, ramping activity, oscillatory processes and state-dependent network computations. Different mechanisms may contribute to different temporal tasks. [Neural population clocks](https://pmc.ncbi.nlm.nih.gov/articles/PMC9561006/) · [Temporal scaling and computing time in neural circuits](https://pmc.ncbi.nlm.nih.gov/articles/PMC9773401/) · [Control Principles of Neural Dynamics Revealed by the Neurobiology of Timing](https://www.annualreviews.org/content/journals/10.1146/annurev-neuro-091724-015512)

| Temporal scale | Relevant physiological processes | Functional significance |
|---|---|---|
| Milliseconds | Membrane dynamics, synaptic transmission | Sensory discrimination |
| Tens to hundreds of milliseconds | Short-term synaptic plasticity, local circuit dynamics | Speech and temporal pattern recognition |
| Seconds | Population dynamics, sequential activity | Interval estimation and movement |
| Minutes to hours | Sustained physiological and cognitive processes | Task organisation and memory |
| Approximately 24 hours | Circadian regulation | Sleep–wake organisation |
| Years | Development, plasticity and ageing | Biographical transformation |

These scales should not be interpreted as independent clocks arranged inside the organism.

They constitute interacting levels of temporal organisation.

The brain must coordinate events separated by milliseconds while participating in the development of an organism whose transformations extend over decades.

The temporal organisation of biological intelligence is consequently plural.

A human being is not governed by one internal time.

A human being is constituted through the coordination of many temporal processes.

> The nervous system may not possess a single representation of time because it is already composed of multiple processes through which time becomes operational.

## 5. Time as a transformation of neural state

One of the most philosophically interesting developments in computational neuroscience is the possibility that neural systems can discriminate temporal intervals without relying exclusively on a dedicated central clock.

In 2007, Uma Karmarkar and Dean Buonomano investigated how the passage of short intervals might be encoded through changes in the internal state of neural networks.

Their work proposed that cortical networks can exploit time-dependent changes in cellular and synaptic properties. An incoming stimulus encounters a network whose current state depends on preceding stimulation.

The same stimulus can therefore produce different responses depending on when it arrives and what preceded it. [Karmarkar & Buonomano, Timing in the Absence of Clocks: Encoding Time in Neural Network States](https://pubmed.ncbi.nlm.nih.gov/17270738/)

Imagine two auditory stimuli.

```text
First stimulus                    Second stimulus
      │                                  │
      ▼                                  ▼
      ●──────────────────────────────────●
                 100 milliseconds
```

The first stimulus does not simply produce an instantaneous response that disappears without consequence.

It modifies the network.

When the second stimulus arrives, it encounters the consequences of the first.

If the interval changes, the network state encountered by the second stimulus changes.

```text
First stimulus
      │
      ▼
Modified neural state
      │
      ├── 50 ms ──► State A
      │
      ├─ 100 ms ──► State B
      │
      └─ 200 ms ──► State C
```

The interval becomes discriminable through the organisation of the system.

Consider a simplified dynamical system:

$$\frac{dz}{dt}=F(z(t),x(t))$$

Where:

- $z(t)$ represents the network state.
- $x(t)$ represents external stimulation.
- $F$ represents the organisation of neural dynamics.

Even in the absence of additional external stimulation:

$$\frac{dz}{dt}=F(z(t),0)$$

The internal state may continue to evolve.

Consequently:

$$z(t_1)\neq z(t_2)$$

The same subsequent stimulus may encounter a differently organised system.

This is an extraordinary cybernetic proposition.

The system need not explicitly calculate how much time has passed.

The passage of time can become effective through what the system has become.

> The brain may sometimes tell time by discovering what has happened to itself.

This is not a complete theory of temporal consciousness. It is a neurophysiological mechanism through which duration can become operationally available without requiring a separate symbolic representation of duration.

## 6. The memory of an interval that was never stored

Consider the philosophical implications of state-dependent timing.

During the interval between two stimuli, the neural network need not preserve an explicit chronological record.

It need not store:

```text
Stimulus 1 received at 12:00:00.000
Stimulus 2 received at 12:00:00.100
```

It may instead undergo transformations that make the second stimulus distinguishable according to its temporal relationship to the first.

The interval is not necessarily represented by an object within the system.

It is embodied in a difference between states.

We encounter here the distinction developed in the previous chapter between archival memory and cybernetic memory.

| Archival temporal memory | Dynamical temporal memory |
|---|---|
| Stores a timestamp | Retains a modified disposition |
| Preserves a representation | Preserves a consequence |
| Calculates elapsed duration | Discriminates through changing states |
| Can remain unchanged during an interval | Evolves during the interval |
| Time appears as information | Time appears through transformation |

State-dependent timing models are particularly interesting because the initial state of the network affects subsequent temporal discrimination. Experimental work has investigated how preceding contexts and reset intervals influence timing performance. [Modality-specific temporal constraints for state-dependent interval timing](https://www.nature.com/articles/s41598-018-28258-4) · [Spencer, Karmarkar & Ivry](https://ivrylab.berkeley.edu/files/organized_pubs_pdfs/2009_spencer_karmarkar_ivryphi.pdf) · [Testing the state-dependent network model](http://www.buonomanolab.com/Publications/Buono_PhilTrans_09.pdf)

The interval is not necessarily an isolated object.

It belongs to a temporal context.

What happened before the interval may influence how the interval becomes discriminable.

This suggests a more general proposition:

> An interval has no necessary obligation to leave behind a representation of itself. It may leave behind a different system.

## 7. Neural population clocks and the geometry of duration

Another approach investigates time through evolving patterns of activity across populations of neurons.

Rather than searching for a single neuron whose firing rate directly corresponds to elapsed time, researchers examine the changing organisation of entire neural populations.

Suppose the activity of a neural population is represented by:

$$
\mathbf r(t)=\begin{bmatrix}r_1(t)\\r_2(t)\\\vdots\\r_n(t)\end{bmatrix}
$$

Each component represents the activity of a neuron or neural unit.

At each moment, the population occupies a position in a multidimensional state space.

As activity evolves, the population traces a trajectory.

```text
Neural state space

       ▲
       │                    ● t₅
       │               ╭────╯
       │          ● t₄
       │        ╱
       │    ● t₃
       │     ╲
       │       ● t₂
       │      ╱
       │   ● t₁
       └────────────────────────►
```

Duration may become decodable from the location of the population along this trajectory.

Research on neural population clocks and neural sequences provides considerable support for the relevance of such mechanisms to interval timing. [Neural population clocks](https://pmc.ncbi.nlm.nih.gov/articles/PMC9561006/) · [Control Principles of Neural Dynamics](https://www.annualreviews.org/content/journals/10.1146/annurev-neuro-091724-015512)

The philosophical implication is subtle.

The temporal identity of the system may be distributed across relationships between many simultaneous activities.

At a particular moment, no individual neuron needs to encode the entire duration.

The population collectively establishes a temporally informative configuration.

The trajectory matters.

Its shape matters.

Its speed matters.

Its dependence on previous activity matters.

> Time becomes observable in the geometry of transformation.

This formulation does not reduce physical time to neural geometry.

It identifies a mechanism through which temporal differences become internally discriminable.

## 8. The elasticity of neural time

In a particularly significant study published in *Nature Neuroscience*, Jing Wang, Devika Narain, Eghbal Hosseini and Mehrdad Jazayeri investigated flexible timing in nonhuman primates trained to produce different temporal intervals.

They observed that patterns of neural activity in the medial frontal cortex could evolve along approximately similar trajectories at different speeds.

When longer intervals were required, the trajectories unfolded more slowly.

When shorter intervals were required, they unfolded more rapidly. [Wang et al., Flexible timing by temporal scaling of cortical responses](https://www.nature.com/articles/s41593-017-0028-6)

Schematically:

$$\mathbf r_{\text{slow}}(t)\approx\mathbf r_{\text{fast}}(\alpha t)$$

with:

$$0<\alpha<1$$

```text
Short interval

A ───── B ───── C ───── D

Long interval

A ────────── B ────────── C ────────── D
```

The organisation of the trajectory is partially preserved.

Its temporal unfolding changes.

More recent reviews emphasise the importance of understanding the mechanisms through which neural systems flexibly calibrate and control their own dynamics. [Temporal scaling and computing time in neural circuits](https://pmc.ncbi.nlm.nih.gov/articles/PMC9773401/) · [Control Principles of Neural Dynamics](https://www.annualreviews.org/content/journals/10.1146/annurev-neuro-091724-015512)

This suggests that biological timing is not exclusively a passive registration of external temporal conditions.

The nervous system can regulate the speed through which particular internal processes unfold.

We must nevertheless distinguish three properties:

1. The speed of neural activity.
2. The duration produced in a behavioural task.
3. The subjective experience of duration.

They may interact, but they are not interchangeable.

The observation that neural trajectories can be temporally scaled does not independently explain why time appears to accelerate during an enjoyable conversation or slow during an unpleasant medical procedure.

It does, however, establish an important possibility.

A nervous system can modify aspects of its internal temporal organisation without modifying the physical time of its environment.

The organism inhabits physical time while organising multiple internal temporalities.

## 9. Hippocampal time cells and the organisation of absence

Research into hippocampal time cells introduces another remarkable dimension.

Certain neurons become preferentially active at particular moments within a temporal sequence or delay.

Across a population, these cells can exhibit successive patterns of activity that help bridge temporally separated events.

Such activity has been studied in connection with memory, sequential organisation and interval representation. [Neural population clocks](https://pmc.ncbi.nlm.nih.gov/articles/PMC9561006/) · [Temporal scaling and computing time in neural circuits](https://pmc.ncbi.nlm.nih.gov/articles/PMC9773401/)

```text
Elapsed time     1    2    3    4    5    6

Neuron A         ███
Neuron B              ███
Neuron C                   ███
Neuron D                        ███
Neuron E                             ███
Neuron F                                  ███
```

Something happens within the nervous system during the absence of a new external event.

The interval is internally articulated.

The absence of stimulation does not necessarily imply the absence of neural organisation.

This is important because many artificial systems are defined primarily through the processing of incoming events.

A human nervous system, by contrast, can generate an evolving internal sequence during an interval in which its environment provides relatively little new task-relevant information.

The interval acquires internal structure.

The gap between events is not necessarily empty.

> The nervous system can organise the absence of an event as a positive temporal process.

This observation provides a neurophysiological starting point for the philosophy of waiting.
