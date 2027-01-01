# III. The temporal architecture of artificial neural networks

[Chapter 04 — From Neural Chronodynamics to Artificial Temporality](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part II](04-02-the-neurophysiology-of-time.md)

## 10. The artificial neuron and the disappearance of duration

Consider the elementary artificial neuron:

$$y=\sigma\left(\sum_{i=1}^{n}w_ix_i+b\right)$$

The equation describes a transformation from inputs to an output.

It contains no necessary duration.

Whether the transformation takes one nanosecond or ten minutes is not specified by its mathematical organisation.

Its physical implementation requires time.

Its abstract functional specification does not necessarily depend on how much physical time the operation consumes.

This distinction is foundational.

A biological neuron is a physical dynamical system whose behaviour depends on membrane potentials, ionic currents, synaptic conductances and other processes unfolding over characteristic timescales.

A conventional artificial neuron abstracts away much of this temporal organisation.

It preserves selected computational relationships while discarding many of the temporal properties of their biological inspiration.

This abstraction is scientifically productive.

It also introduces a philosophical danger.

We may inadvertently assume that because artificial neural networks reproduce certain functions of nervous systems, they reproduce the temporal conditions through which those functions ordinarily emerge.

They need not.

| Biological neuron | Conventional artificial neuron |
|---|---|
| Continuous biophysical dynamics | Abstract mathematical transformation |
| Characteristic physiological timescales | No necessary intrinsic execution duration |
| Time-dependent synaptic properties | Typically fixed weights during inference |
| Ongoing physical maintenance | Abstract operation independent of maintenance |
| Activity embedded in an organism | Operation embedded in a computational architecture |

The distinction is not between biology and computation as metaphysical opposites.

It is between two levels of description.

Biological neurons can be computationally modelled.

Artificial neurons can be implemented through temporally rich physical systems.

The relevant question concerns which temporal properties survive the abstraction.

> The artificial neuron may inherit the transformation of the biological neuron while abandoning the duration through which that transformation becomes possible.

## 11. Feedforward networks and the eternal mathematical present

A feedforward neural network implements a composition of functions:

$$y=f_L\circ f_{L-1}\circ\cdots\circ f_1(x)$$

The output depends on the input and the learned parameters.

The layers establish an order of dependency.

But computational depth is not necessarily temporal duration.

```text
Input
  │
  ▼
Layer 1
  │
  ▼
Layer 2
  │
  ▼
Layer 3
  │
  ▼
Output
```

The network may require physical time to execute.

Yet its mathematical operation can remain unchanged across different execution speeds.

Suppose two computers implement the same deterministic network.

Computer A completes inference in one millisecond.

Computer B completes inference in one hour.

Assuming identical numerical behaviour and inputs:

$$f_A(x)=f_B(x)$$

The duration of execution does not alter the represented transformation.

Time is required for the implementation.

It is not necessarily a constitutive variable of the computation.

I propose describing this condition as *chronometric indifference*.

A computational process exhibits chronometric indifference with respect to a given interface when variations in execution duration do not change its operational result.

This property should not be confused with cybernetic triviality.

A historically dependent machine can remain indifferent to the physical duration separating its computational operations.

The distinction between history and duration becomes increasingly important.

## 12. Recurrent neural networks: succession without duration

Recurrent neural networks introduce explicit dependency between successive operations:

$$h_n=\phi(W_hh_{n-1}+W_xx_n+b)$$

$$y_n=g(h_n)$$

The present state depends on the previous state.

The consequences of previous operations remain effective.

At the selected computational boundary, the network may therefore exhibit cybernetic non-triviality.

Nevertheless, the index $n$ designates an operation in a sequence.

It does not necessarily designate an interval of physical time.

Consider two executions.

```text
Execution A

x₁ ──1 ms── x₂ ──1 ms── x₃

Execution B

x₁ ──1 year── x₂ ──1 year── x₃
```

If the recurrent system is suspended between operations, its state remains unchanged, and no information concerning the intervening duration is supplied, both executions may yield identical results.

The system distinguishes succession.

It does not distinguish how long succession took.

This allows us to establish an important separation:

$$\text{Historical dependency}\not\Rightarrow\text{Duration sensitivity}$$

The machine may possess a past in the operational sense developed in Chapter 03 without possessing an internal mechanism through which the duration separating its operations becomes effective.

> A machine may remember that something happened before without being able to distinguish whether it happened yesterday or a million years ago.

Such a machine possesses sequence.

It may possess cybernetic memory.

It need not possess chronometric sensitivity.

## 13. Transformers and the spatialisation of succession

The Transformer architecture introduces a particularly fascinating relationship to temporality.

The original Transformer architecture dispensed with recurrence and convolution as its principal mechanisms for modelling sequence dependencies.

Because self-attention alone does not inherently provide the relevant ordering information, the architecture introduced positional encodings to make sequence position available to the model. [Vaswani et al., Attention Is All You Need](https://papers.neurips.cc/paper/7181-attention-is-all-you-need.pdf)

A simplified attention operation is:

$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

The relationships between elements of a sequence become computationally accessible through interactions between their representations.

The original sinusoidal positional encoding included:

$$PE_{(p,2i)}=\sin\left(\frac{p}{10000^{2i/d}}\right)$$

$$PE_{(p,2i+1)}=\cos\left(\frac{p}{10000^{2i/d}}\right)$$

Contemporary architectures may employ other positional mechanisms, but the philosophical distinction remains relevant.

Position within a sequence is not necessarily elapsed duration.

Consider:

> I waited ten years for your answer.

Ten years can be represented through a small number of tokens.

The historical interval is linguistically available without being computationally enacted.

```text
Human historical duration

2017 ─────────────────────────────── 2027
                  Ten years


Linguistic representation

[I] [waited] [ten] [years]
```

The relationship between successive events becomes available as a relationship between representations.

This suggests the concept of *temporal spatialisation*.

A temporal relationship is spatialised when its operative significance can be reconstructed from an organisation of simultaneously accessible representations.

The term should not be understood literally as a claim that token positions constitute physical space.

It describes a transformation of sequential relations into computationally addressable relationships.

Autoregressive generation still unfolds through successive operations. Causal attention restricts access to future tokens. A model's context can evolve during generation.

Nevertheless, a text describing ten centuries can become available within a single computational context.

This develops the concept of the statistical present introduced in the previous chapter.

> The Transformer does not abolish succession. It reduces the necessity of undergoing a succession in order to establish relationships between its represented elements.

The distinction is philosophically considerable.

A historian may spend a lifetime reconstructing the relationship between two historical events.

A language model may represent their relationship through a computation lasting seconds.

The question is not whether the second operation is intellectually valuable.

The question is which temporal properties disappear when reconstruction becomes independent of the duration of acquisition.

## 14. Continuous-time neural networks and the return of duration

It would be a significant mistake to identify artificial intelligence exclusively with feedforward networks, conventional recurrent networks or language models.

Artificial neural systems can explicitly incorporate continuous dynamics.

Consider a continuous-time recurrent network:

$$\tau_i\frac{dh_i}{dt}=-h_i+\sum_jW_{ij}\sigma(h_j)+I_i(t)$$

Here, $\tau_i$ determines a characteristic timescale of the unit.

Even when external input disappears, the network may continue to evolve.

Another formulation employs a neural ordinary differential equation:

$$\frac{dh(t)}{dt}=f_\theta(h(t),t)$$

Continuous dynamical formulations have also been investigated in relation to positional representation and irregularly sampled temporal information in artificial networks. [Learning to Encode Position for Transformer with Continuous Dynamical Model](https://arxiv.org/abs/2003.09229) · [Capturing natural position relationships: A neural differential equation approach](https://www.sciencedirect.com/science/article/abs/pii/S0167865523003537)

Such systems complicate any straightforward distinction between artificial and biological temporality.

An artificial network can:

- Maintain endogenous dynamics.
- Exhibit oscillations.
- Integrate signals over different timescales.
- Change in the absence of external input.
- Become sensitive to interval duration.
- Reorganise subsequent responses through its own temporal evolution.

Artificial recurrent networks have also been employed to investigate mechanisms capable of reproducing aspects of biological temporal scaling. [Neural population clocks: Encoding time in dynamic patterns of neural activity](https://pmc.ncbi.nlm.nih.gov/articles/PMC9561006/)

Nevertheless, another distinction remains.

A continuous-time mathematical model can be numerically integrated faster or slower than the physical process it represents.

A simulation of one hour of neural activity might require one minute of physical computation.

Alternatively, one second of simulated neural activity might require several hours.

We must distinguish:

$$t_{\text{model}}$$

from:

$$t_{\text{implementation}}$$

The fact that an artificial system possesses a continuous model of time does not establish that its model time is identical to the physical duration of its operation.

This distinction leads us to the problem of temporal substitution.
