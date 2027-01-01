# VIII. The speculative neurophilosophy of temporal experience

[Chapter 04 — The Machine That Never Waited](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part VII](04-07-waiting-as-a-philosophical-and-computational-problem.md)

## 25. From neural temporal discrimination to phenomenal duration

The last minute was the longest.

Suppose the driver says this as the bridge opens. We show her the recording. The last minute lasted exactly sixty seconds.

She agrees. What did she think we were disputing?

There are at least three questions we could have asked her:

- How many seconds elapsed?
- Which of the two intervals lasted longer?
- How quickly did the time seem to pass?

The recording settles the first question. It gives us a standard against which to assess her answer to the second. What would count as correcting her answer to the third?

By *phenomenal duration* I mean duration as it appears to someone. The driver need not have made a mistake about the clock for the final minute to have seemed interminable.

Recall the [state-dependent account of interval discrimination](https://pubmed.ncbi.nlm.nih.gov/17270738/) discussed in Part II. A second stimulus encounters a network modified by the first. Recall also the [study of temporal scaling in cortical activity](https://www.nature.com/articles/s41593-017-0028-6). A population can traverse similar trajectories at different speeds during a timing task.

These findings give us ways to investigate how an interval influences a response and how an organism regulates the timing of an action. Neither study establishes what made the driver’s minute seem long. In particular, a slower neural trajectory does not, by itself, tell us whether time seemed to pass more slowly.

Return to the pianist. Let the first note sound again. Just before the second note, interrupt the performance.

A listener familiar with the piece may hear the interruption as a hesitation. Someone who believed the piece had ended may already be preparing to applaud.

What is present in the hesitation?

The first note has ceased. Yet it still belongs to the phrase we are hearing. The second has never sounded. Yet there is already a place at which we miss it.

I shall call the continuing presence of the just-past *retention*, and the orientation towards what is about to occur *anticipation*. These are descriptions of the listener’s situation. They do not identify a particular neural circuit.

> The silence begins as the distance between two notes. It becomes a hesitation when the second note is late.

## 26. The hypothesis of temporal self-affection

There is a moment in a long wait when I discover that I am listening for the bell with an intensity I did not possess when I arrived.

The sound I was expecting has not changed. My readiness to hear it has.

I can now notice a second change. The effort of listening has begun to tire me. I ask someone else to take my place.

Here the act of waiting has altered one of the conditions under which I can continue to wait.

I use *temporal self-affection* to propose a particular relation for investigation. I make no claim to have coined the expression. The hypothesis is that one contribution to the felt passage of time may arise when a subject becomes sensitive to changes in its own capacity to sustain an activity as that activity unfolds.

The qualification matters. A melody can seem to flow effortlessly. Fatigue is a useful example because it makes the relation conspicuous, not because every experience of duration must be exhausting.

### A minimal model

Let $x_t$ denote the available observations of the surroundings, $b_t$ the system’s bodily or operational condition and $a_t$ its activity. Suppose:

$$b_{t+1}=F(b_t,a_t,x_t).$$

An observer might infer how long the system has been active from the depletion of a reserve. That tells us what the observer can discover. What can the system itself do with the change?

Let $m_t$ be an internal estimate of how its capacity has changed relative to an earlier point $t_0$. Consider a controller organised as follows:

$$m_t=H(b_t,b_{t_0}),\qquad a_t=\pi(x_t,b_t,m_t).$$

The reference condition matters. Two listeners may now have equally sensitive receivers. One has just recovered from interference. The other has deteriorated rapidly from a much better state. Only the second has reason, on that evidence, to suspect an impending failure.

```text
Activity → change in capacity → estimate of change
    ↑                                  │
    └────── revision of activity ──────┘
```

In this model the system can respond differently to the same present condition according to how it arrived there. To establish that it actually uses the estimate, we would have to intervene on it and observe what changes.

There is an obvious objection. An engineer could implement the entire loop in a device that monitors the wear of a bearing.

I accept the objection. The equations describe a functional relation that could be present in an ordinary instrument. They do not explain why a change should be felt. The speculative step is the suggestion that this relation might help organise the experience of a subject already capable of feeling.

That is a different claim from the assertion that installing the loop creates a subject.

## 27. Can an artificial system experience the passage of time?

Suppose the vehicle at the bridge has two receivers. Listening continuously improves the chance of detecting a faint signal but gradually reduces the sensitivity of the active receiver. Switching receivers takes time. During the switch a brief signal may be missed.

The controller must decide when to interrupt its own vigilance.

### Proposed experiment: the changing listener

Give three simulated controllers the same signal schedule, switching cost and receiver dynamics. Vary the rate of deterioration independently of elapsed time.

| Controller | Information available |
|---|---|
| Clock | Elapsed time and incoming signals |
| Condition | The same observations plus current sensitivity |
| Change | The same observations plus an earlier sensitivity reading and its time |

Prevent the first two controllers from reconstructing withheld readings through an unrecorded memory channel. Give all three the same objective: minimise missed signals and unnecessary switches.

Construct paired trials with identical elapsed time, current sensitivity and incoming signals but different earlier readings. In one series, make recent deterioration predictive of future deterioration. In a control series, randomise the future rate independently of the past.

Record when each controller switches, which signals it misses and how often it interrupts listening unnecessarily. Then exchange the earlier readings between paired trials without altering the simulated receivers.

If the third controller changes its decision when the readings are exchanged, we have evidence that the supplied history influences its conduct. If its advantage disappears when the future rate is randomised, we have a reason to attribute the earlier advantage to the predictive value of that history. These are proposed interpretations, not reported results.

The experiment has a revealing limitation. We could supply the same readings to a fourth controller supervising a receiver on the other side of the river. It might make precisely the same decisions.

What, then, justified our use of the word *self*?

We could point out that the first controller depends on its receiver for the observations by which it governs its own journey. The remote supervisor might lose a channel without losing its way. This gives us a practical distinction between monitoring an instrument and monitoring a condition of one’s own agency. It still leaves open what either arrangement feels like.

### The testimony of the machine

Imagine that the controller asks us to relieve it.

> I can still hear the bell if it rings. I cannot keep listening like this much longer.

We can inspect the receiver. We can test the prediction. We can ask whether the request would have occurred if the deterioration had been reversed.

Suppose every answer favours the controller. We would have good reason to take its warning seriously. Would we also have reason to believe that listening had become burdensome for it?

A theory that treats such testimony as conclusive must explain why a device trained to reproduce the words would qualify. A theory that dismisses it simply because a machine produced it must explain what property of an artificial origin excludes experience.

I do not know whether the controller felt the last minute pass.

I do know that we have given it two very different ways of learning that the minute mattered. It can consult a record of what happened to its receiver. Or it can discover, in trying to hear the next signal, that it can no longer hear as it once did.

The record can be copied to another machine in an instant.

What else travels with the copy?
