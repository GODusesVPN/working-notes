# IV. The comparative anatomy of biological and artificial time

[Chapter 04 — The Machine That Never Waited](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part III](04-03-the-temporal-architecture-of-artificial-neural-networks.md)

## 15. What happens between two events?

A pianist strikes the same key twice.

We record the identity of the key, the force of each stroke and their order. We omit the interval.

Have we recorded the rhythm?

The omission seems elementary. Yet it permits us to ask a more difficult question. For which systems would the second stroke itself constitute a different event because of the interval we omitted?

Consider three listeners, using the word *listener* here to designate a receiver of signals.

The first receives an ordered list of keystrokes. The second receives the same list accompanied by timestamps. The third receives each stroke as an impulse that disturbs a slowly relaxing circuit.

For the first, our omission is complete. For the second, the interval can be recovered by subtraction, provided the timestamps survive. For the third, the second stroke encounters what remains of the first.

Suppose each impulse adds one unit to a variable initially at zero. Between impulses the variable decays with a time constant $\tau>0$. Immediately after the second stroke its value is:

$$z_2=1+e^{-\Delta t/\tau}$$

The shorter the silence, the greater the residue.

This elementary circuit could be built from artificial components. It illustrates why the distinction we seek cannot coincide with the boundary between the living and the manufactured.

| Organisation | What survives the first stroke? | What makes the interval effective? |
|---|---|---|
| Ordered event record | An entry | Nothing in the record alone |
| Timestamped record | An entry and a clock reading | Comparison with another reading |
| Relaxing circuit | A disturbance | Its evolution before the next impulse |
| State-dependent neural network | A changed disposition to respond | The evolution of cellular and synaptic properties |
| Suspended numerical model of the circuit | A saved value | An advance of model time, possibly calculated on resumption |

The neural example draws on [Karmarkar and Buonomano’s investigation of state-dependent timing](https://pubmed.ncbi.nlm.nih.gov/17270738/). The comparison is mine. It does not imply that a single exponential decay adequately describes a nervous system.

Now suppose the second listener calculates the exponential from its timestamps. It can produce precisely the value obtained by the third.

We have constructed two systems that agree about the consequence of the silence. One underwent a relaxation. The other calculated what the relaxation would have produced.

Does the difference matter?

For the purpose of reporting the final value, perhaps not. But suppose we connect a bell to the circuit and arrange for it to ring when the residual activity falls below a threshold. We ask that the bell ring during the silence, before the pianist strikes again.

A calculation performed at the second stroke can tell us when the bell should have rung.

It cannot make the pianist hear it then.

> The equivalence of two accounts of an interval may disappear as soon as we ask what could have happened within it.

## 16. The temporal null interval

I propose calling an interval *temporally null* for a specified system, under specified conditions, when varying its duration makes no detectable difference to the operations under consideration.

The qualification is essential. We must say what we have included in the system, what we can observe and when we are permitted to observe it.

Let $P_d$ describe the evolution of a system during a pause of physical duration $d$ without new task input. Let $R(z,u)$ denote the observable response from state $z$ to a subsequent input sequence $u$.

For a fixed initial state and a family of admissible probes $U$, a pause is null relative to immediate resumption when:

$$R(P_d(z),u)=R(P_0(z),u)\quad\text{for every }u\in U.$$

This is a test of responses after resumption. It deliberately leaves out the bell.

A system might traverse an entire cycle and return to its starting state. An observer examining only the endpoints could mistake a completed revolution for immobility. A second observer recording the trajectory would not.

```text
                         elapsed physical time →
Suspended state          A ─────────────────── A
Cyclic state             A ─── B ─── C ─── D ─ A
Observed endpoints       A                     A
```

We must therefore distinguish a null interval for subsequent behaviour from an interval during which no relevant activity occurred. Neither description licenses a conclusion about experienced duration.

### Proposed experiment: the interrupted listener

Save the state of a numerical listener immediately after the first keystroke. Start four copies from that state. Vary the physical delay before the second stroke while preserving the order and intensity of the inputs.

1. **Suspension.** Freeze the state and withhold access to a clock. Resume at the next operation.
2. **Reconstruction.** Freeze the state but supply the elapsed interval on resumption. Calculate the residual activity analytically.
3. **Continuous operation.** Let the model advance with a physical clock throughout the pause. Permit it to ring the bell.
4. **Acceleration.** Advance the same model through the prescribed interval at ten times the physical rate. Record both the model time and the physical time of the threshold crossing.

Measure the state immediately before the second stroke, the response immediately afterwards and the physical time of any audible signal. Use an independent recorder. Repeat with a threshold that the uninterrupted listener crosses before the second stroke.

The following are predictions of the idealised model, not experimental findings.

| Condition | Residue at the second stroke | Bell in the physical environment |
|---|---|---|
| Suspension | Unchanged from the first stroke | Silent during suspension |
| Reconstruction | Corrected on resumption | No timely signal from the suspended listener |
| Continuous operation | Decayed | Sounds at the intended crossing, within timing error |
| Acceleration | Same if stopped at the same model endpoint | Sounds early if emitted immediately |

An engineer could delay the accelerated listener’s signal until the appropriate physical instant. This is a serious objection to any claim that the internal computation must occupy the interval it represents.

But notice where the waiting has gone.

The scheduler must retain the instruction, remain coupled to a clock and release the signal while the opportunity to intervene still exists. The calculation may finish early. The task of coordinating its result with the world remains.

We can now distinguish three quantities: the number of computational operations, the duration represented by the model and the physical time available for action. None alone tells us whether the pianist heard the bell before striking the key.

Restore the listener to its saved state and the experiment can begin again. Restore it after a public performance and something quite different becomes apparent.

We have restored the listener.

We have not restored the pianist’s opportunity to respond.

In what follows, the question will be whether there are conditions under which such a distinction matters to the machine itself. What would have to be true for something to be *too late* for it?
