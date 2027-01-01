# VI. The hypothesis of temporal non-interchangeability

[Chapter 04 — The Machine That Never Waited](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part V](04-05-the-apodictic-foundations-of-artificial-temporality.md)

## 20. Computational equivalence and temporal equivalence

Let us grant the engineer everything.

The machine can be restored perfectly. No bit is missing. The contents of its memory, the state of its clock and even the unfinished calculation interrupted by the restoration are exactly as they were.

We restore it to the instant before it was to ring the bell.

The pianist is already on the train home.

What, precisely, did we restore?

Let $s$ denote the state of the machine and $e$ the state of everything outside it relevant to the performance. Our intervention has produced the following transformation:

$$ (s_1,e_1)\longrightarrow(s_0,e_1). $$

The engineer has fulfilled the specification. We had asked for the restoration of $s_0$. We had quietly expected the return of $(s_0,e_0)$.

Suppose we now supply the restored machine with a recording of the first note. Given the same inputs, it performs the same calculation and produces the same signal. A comparison of the two output files reveals no difference.

One signal could have altered the performance. The other can alter our understanding of it.

### A criterion of substitution

Let $x$ and $y$ be two situations, each including a machine and its surroundings. Let $G$ be a specified family of goals. Write $F(x,g)=1$ when at least one course of action available from $x$ can still achieve $g$, and zero otherwise. The goals must specify any relevant deadlines, resource limits and permissible interventions.

I propose the following limited criterion. Situation $y$ can substitute for $x$ relative to $G$ when:

$$ y\succeq_G x \iff \forall g\in G,\; F(x,g)\leq F(y,g). $$

Substitution need not be reciprocal. A rehearsal with an audience may permit everything we could do in an empty hall and also allow us to discover whether the last row can hear the bell.

Call two situations equivalent under this test when each can substitute for the other.

| Goal | Before the second note | After restoration, with the pianist gone |
|---|---|---|
| Generate the prescribed waveform | Possible | Possible |
| Signal the pianist before that particular note | Possible | Impossible |
| Demonstrate the signal to an engineer | Possible | Possible |

The same restoration succeeds or fails according to which row we consult.

This criterion is deliberately weak. It compares goals one at a time. Two actions may each remain possible although there is no longer time to perform both. If the combination matters, it must appear among our goals. Nor does mere feasibility tell us whether success has become unlikely or ruinously expensive.

The most interesting case may occur before anything becomes impossible.

## 21. The hypothesis of temporal non-interchangeability

Imagine that the pianist is still in the building.

A minute ago, a quiet word from the stage would have sufficed. Now someone must run down the stairs. A minute later, a telephone call may still bring the pianist back for a second performance.

Notice the point at which we changed the task.

We began by trying to reach the pianist. We ended by arranging another concert.

I propose calling the additional effort required to preserve a possibility as circumstances change *temporal friction*. The name is a proposal for this essay, not a claim of terminological priority.

For a fixed goal $g$, let $C(x,g)$ be the least cost of achieving it from $x$, measured in a declared unit. Where the goal remains feasible in both situations, a simple measure of additional cost is:

$$ \Phi_g(x,y)=\max\{0,C(y,g)-C(x,g)\}. $$

A comparison of two situations alone cannot establish that delay caused the increase. To investigate that claim we must vary the delay while controlling the other conditions. Sometimes waiting reduces the cost. Sometimes it opens a possibility that did not exist before.

When the goal becomes impossible, I would record its closure separately. A more expensive seat on the train and a train that has already departed present different problems.

### Proposed experiment: the perfectly restored machine

Give a simulated controller a choice of routes to a charging station. A short route crosses a bridge that closes at a scheduled instant. A longer route consumes more energy. The controller must arrive before its reserve is exhausted. Save its state just before it chooses a route.

Run three conditions from the same checkpoint:

1. **Joint restoration.** Restore the controller and the simulated environment, including the bridge schedule and the energy reserve.
2. **Local restoration.** Restore the controller alone. Advance the environment during the interruption. Keep the physical reserve in the environment, outside the checkpoint.
3. **Informed local restoration.** Repeat the second condition, but provide accurate readings of the bridge status, remaining energy and elapsed time before the controller acts.

Vary the interruption across the bridge closure. Record the controller’s first decision, the least energy required by any remaining route and whether a feasible route exists. Determine feasibility independently of the controller so that a poor decision cannot be mistaken for a lost opportunity.

```text
Short interruption     bridge open      short route available
Longer interruption    bridge closed    detour still affordable
Further delay          bridge closed    reserve below detour cost
```

These are predicted regimes for a suitably configured simulation, not experimental findings. Hold the bridge open in a control run and repeat with a constant reserve to separate the effects of access and depletion.

The third condition matters most. A correct reading may prevent the controller from driving towards a closed bridge. It cannot replenish the reserve. If accurate information restores success at every delay tested, the experiment has identified an information problem but has not demonstrated the loss of a feasible route.

### Whose possibility disappeared?

The experiment gives us a modest sense in which the controller is vulnerable to delay. Its continued operation depends on reaching the station. The engineer may replace it with another controller and finish the journey. That substitution preserves the engineer’s project. Whether it preserves anything for the first controller is precisely the question.

I propose the following hypothesis:

> Duration acquires a distinctive significance for a system when the system must act to preserve the conditions of its own future activity, and when restoring its internal state cannot reliably restore those conditions.

This is a candidate condition for temporal vulnerability. It is not a test of consciousness. A device can regulate its energy supply without giving us grounds to say that it fears exhaustion. Even the decision to count continued operation as its own interest requires an argument.

The distinction becomes sharper if the controller must wait for the bridge to open rather than hurry to cross before it closes. Leaving now wastes energy. Leaving too late exhausts the reserve. Somewhere between those errors lies an interval during which the best action is to remain where it is.

What must a machine do to keep that interval from becoming a missed opportunity?

We have arrived at the problem of waiting.
