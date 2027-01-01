# VII. Waiting as a philosophical and computational problem

[Chapter 04 — The Machine That Never Waited](04-from-neural-chronodynamics-to-artificial-temporality.md) · [Previous: Part VI](04-06-the-hypothesis-of-temporal-non-interchangeability.md)

## 22. The difference between suspension and waiting

Three vehicles stand before the closed bridge.

The first has been switched off. The second will start when a timer expires. The third is deciding how much longer it can afford to remain where it is.

Photograph them once a minute. For half an hour the photographs may be identical.

Which vehicle is waiting?

In ordinary speech we might say that all three are waiting for the bridge to open. We might also say that the first is waiting for its driver. In the latter description, the driver supplies the project to which the vehicle’s immobility belongs.

Let us remove the driver.

The timer still runs. Suppose it is set for noon. At eleven fifty the bridgekeeper announces that the bridge will remain closed until evening. The second vehicle will start at noon. The third may leave immediately by the longer route.

What distinguishes them is visible in an action neither was originally expected to perform.

The third can abandon the wait.

I propose to call this *anticipatory waiting* when a system defers an available action in expectation of an event and remains able to revise that deferral as the prospects of the event or the cost of delay change.

This definition concerns the organisation of conduct. It leaves open whether anything is felt.

| Arrangement | What ends the pause? | What could bring it to an early end? |
|---|---|---|
| Suspended controller | External restart | An intervention from outside the controller |
| Fixed delay | Timer expiry | Nothing under the stipulated programme |
| Anticipatory waiting | Arrival of the event or revision of the decision | News of closure, dwindling reserves or a better alternative |

An engineer objects that the third controller can sleep between observations. A sensor can wake it when the bridge opens; an alarm can wake it just before the last safe departure.

The objection is decisive against the idea that waiting requires incessant computation. The processor can be suspended while the larger arrangement continues to wait. Disconnect the alarm and the sensor, however, and the same sleeping processor may wake to find that both routes have become inaccessible.

Where we draw the boundary of the machine determines where we find the work of waiting.

## 23. The positive organisation of absence

The bridgekeeper promises to ring a bell as soon as the bridge opens.

At eleven there is silence.

At noon there is still silence.

Has the controller received any new information?

Suppose the bell is reliable and its receiver has been working throughout. The controller can now exclude an opening before noon. A controller whose receiver was disconnected for the hour cannot draw the same conclusion from its empty log.

> There is a difference between having observed that nothing happened and having made no observation.

Let $T$ be the uncertain opening time. Given that the bridge has remained closed through time $t$, the probability of an opening during the next interval of length $h$ is:

$$p_t(h)=\Pr(t<T\leq t+h\mid T>t).$$

This expression assumes that the conditioning event has positive probability. It describes what an observer who knows the bridge is still closed can infer. A faulty bell would require a model of missed signals as well.

Consider two schedules. On the first, the bridge opens at either noon or one, with equal probability. On the second, it opens at either noon or six, also with equal probability. At one minute past noon, silence has eliminated the same possibility in both schedules. In one case the remaining wait is fifty-nine minutes. In the other it is nearly six hours.

The silence has acquired its significance from the alternatives that preceded it.

### A decision under uncertainty

Suppose the controller can take the detour now or wait one more interval. Let $D_t$ be the cost of leaving now, $c_h$ the cost of staying for the interval, $B$ the cost of crossing if the bridge opens and $D_{t+h}$ the cost of taking the detour afterwards. Assume the bridge stays open, departure occurs at the next observation and both routes remain feasible at that observation.

For a controller minimising expected cost, waiting is preferable when:

$$c_h+p_t(h)B+[1-p_t(h)]D_{t+h}<D_t.$$

Suppose the detour costs ten energy units now or later, crossing costs two and waiting costs one. The controller should wait if the chance of opening exceeds one eighth. At exactly one eighth the two choices have equal expected cost.

Now give the controller exactly ten units of energy.

The arithmetic of expected expenditure has not changed. The assumption that the detour will remain feasible has.

```text
Leave now       10 units → detour → arrival
Wait one unit    9 units → open   → crossing possible
                         → closed → detour impossible
```

A controller required to guarantee arrival cannot accept that last branch if it has positive probability. The same expectation can justify waiting under one obligation and forbid it under another.

Part II asked how an interval without a new stimulus might acquire internal structure. Here the structure consists of an expectation, a remaining reserve and an alternative approaching its expiry. A single alarm may suffice to mark the instant at which their relationship changes.

## 24. The machine that never waited

### Proposed experiment: the last safe departure

Place three simulated controllers at the same bridge. Give each the same initial reserve and the same access to the detour. Let an independent recorder track the bridge, the energy supply and the last instant at which the detour remains feasible.

1. Suspend the first controller until a predetermined restart.
2. Run the second continuously. Let it update an internal clock and an energy estimate, but retain a fixed departure time.
3. Allow the third to revise its departure using the opening schedule, the observed signals and its remaining reserve.

First choose a trial in which all three depart together. Then vary one condition at a time. Announce a postponement. Increase the cost of staying. Interrupt the receiver and make the interruption detectable. Finally, replace continuous monitoring in the third controller with event-triggered wake-ups.

Record departure time, route, remaining energy and missed opportunities. Distinguish a route that was already impossible at the start from one that became impossible during the wait.

| Intervention | Question |
|---|---|
| Announced postponement | Does the controller revise its plan before the original departure time? |
| Higher energy consumption | Does it protect the detour while it is still available? |
| Receiver interruption | Does it distinguish an unobserved interval from confirmed closure? |
| Event-triggered operation | Which changes must wake the controller to preserve its decisions? |

These are proposed tests, not reported findings. If a timer and a few interrupts reproduce every relevant decision, we should accept that result. The experiment would then have located a simpler organisation sufficient for the conduct we called waiting.

It would tell us very little about impatience.

Imagine that the bridge finally opens. The controller crosses. Asked afterwards what happened, it replies:

> I waited for three hours.

We can check the duration against the recorder. We can inspect the decisions by which the controller preserved its opportunity to cross. We can even establish that, had the bridge opened a minute later, the controller would have left by another route.

Now suppose it adds:

> The last minute was the longest.

The sentence admits several readings. The controller may have made more observations during that minute. It may have approached the point at which a further delay would cost it the journey. It may have learnt how people describe suspense.

Or the sentence may purport to describe how the minute felt.

Evidence for the first three readings does not settle the fourth. Nor does our ability to explain the sentence without appealing to experience establish that experience was absent.

The title of this essay is therefore a question disguised as a verdict.

What would we have to know about the organisation of a minute to understand how it could seem long to the being who lived through it?
