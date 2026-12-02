# The Comma and the Catch-All

> No system of tuning or belief closes perfectly. What you can choose is where the remainder lives, and whether you can still see it.

The Pythagorean comma is a fact about numbers, and it reads like a lesson in epistemology. Stack twelve pure fifths (3 : 2) and you should arrive back where you started, seven octaves up. You do not. You overshoot by a ratio of 531441 : 524288, about 23.46 cents, a little under a quarter of a semitone. The circle of fifths is a spiral that only looks like a circle.

Bayesian reasoning with an incomplete hypothesis space has the same shape. You can make the space look closed. The cost of that is a remainder you can no longer see.

## Theses

1. **The remainder is structural, not a mistake.** The comma does not come from bad measurement. Powers of 3 never equal powers of 2, so no number of pure fifths ever lands on an octave. In the same way, unconceived hypotheses are not a failure of diligence. A finite list cannot exhaust a world that keeps producing explanations.

2. **Hiding the remainder concentrates it.** Pythagorean tuning keeps eleven fifths pure and dumps the whole comma into the twelfth. That is the "wolf" fifth, about 678.5 cents instead of 702, and it howls. A closed hypothesis space does the same: every explicit hypothesis looks clean until evidence arrives that none of them predicted. Then all the error lands at once, as a surprise the model cannot absorb.

3. **Tempering distributes the remainder on purpose.** Equal temperament narrows every fifth by one twelfth of the comma, about 1.96 cents, so the circle closes and every key is usable. Nothing is pure any more, but nothing howls either. This is a deliberate trade, not a discovery that the comma has gone away. A non-zero catch-all is the epistemic equivalent: every explicit hypothesis gives up a little absolute confidence, so that no future evidence is impossible.

4. **Ratios survive the temperament.** In equal temperament the octave stays exact and the relation between intervals stays legible; only the absolute pitch of each fifth moves. With a catch-all, Bayes factors between explicit hypotheses stay exactly the same, and only their absolute posterior mass is lowered. In both cases the remainder changes *how sure you are*, but it does not change *what the evidence favours*.

5. **Every temperament is a choice of what to sacrifice.** Quarter-comma meantone narrows its fifths by a quarter of a different comma, the syntonic comma (81 : 80, about 21.5 cents), to get pure major thirds, and it tolerates a wolf in remote keys. Equal temperament gives up pure thirds to get equal keys. The floor and the catch-all range in a Bayesian space are choices of the same kind. They should be exposed as parameters and justified, not presented as facts.

6. **A finer grid shrinks the remainder but does not remove it.** Fifty-three fifths come within about 3.6 cents of thirty-one octaves, much closer than twelve. Adding hypotheses works the same way: each new rival takes mass from the catch-all, but there is always room for one more. No hypothesis space, however large, is entitled to a catch-all of zero.

## Correspondences

| Tuning | Belief |
|---|---|
| Pure fifth (3 : 2) | An explicit hypothesis taken at face value |
| Octave (2 : 1) | The requirement that probabilities sum to 1 |
| Pythagorean comma | Mass on the unconceived |
| Wolf fifth | The surprise a closed space cannot absorb |
| Equal temperament | Reserving catch-all mass across the whole space |
| Meantone | Favouring some hypotheses and accepting a wolf elsewhere |
| 53-tone division | A larger hypothesis space with a smaller, but non-zero, catch-all |

## Where the analogy breaks

- **The comma is exactly known; the catch-all is not.** We can compute 531441 : 524288 to any precision. Nobody can compute the probability of the unconceived. That is why [open-minded-bayes](https://github.com/GODusesVPN/open-minded-bayes) treats the catch-all likelihood as a range rather than a single number.
- **Music closes the circle; open-minded reasoning should not.** Equal temperament succeeds because it does close the circle. A belief system that closes its circle has adopted a creed. The correspondence is about how the remainder is handled, not about the goal.
- **Ears adapt to temperament.** Listeners stop hearing the 1.96 cents. The risk for beliefs is the same habituation: a catch-all reserved so long ago that nobody remembers it is there.

## Where it connects

- In the novella [The Remainder at Dunhuang](the-remainder-at-dunhuang.md), the comma is the hinge of the plot: the place where the Pythagorean cosmos refuses to close and something else gets in.
- The `floor` and `catch_all_likelihood` parameters in [open-minded-bayes](https://github.com/GODusesVPN/open-minded-bayes) are the temperament settings of a hypothesis space.
- In [reflexive-bias-audit](https://github.com/GODusesVPN/reflexive-bias-audit), the choice of baseline is a temperament too: it decides where a verdict's discomfort gets heard.

## Open questions

- Is there a "well temperament" for belief, one that keeps some hypotheses nearly pure while still allowing every surprise?
- Can you tell from the outside whether a system has tempered its remainder or merely hidden it?
- If listeners habituate to the comma, what keeps a reasoner from habituating to the catch-all?
