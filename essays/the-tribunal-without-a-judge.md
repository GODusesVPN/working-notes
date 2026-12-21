# The Tribunal Without a Judge

*Duhem, Quine and the epistemology of the machine*

Mathieu Schiltz Stoos, working note, December 2026

---

## I. A scandal that became an architecture

Some philosophical theses age into common sense. Others age into machinery. The Duhem–Quine thesis seems to have done both.

Pierre Duhem, a physicist writing in 1906, noticed what every experimentalist knows and few theories of method admit: an experiment never interrogates a single hypothesis. It interrogates a group of them, including the theory of the instrument, the idealisations of the setup and the background physics that turns a deflected needle into a fact. When the prediction fails, logic informs us that the group contains an error. It is silent about where the error lies. Duhem did not conclude that science is arbitrary. He concluded that the choice of what to sacrifice belongs to *bon sens*, the trained discernment of the physicist, a faculty that reasons with what Pascal called the reasons reason does not know.

Quine, in 1951, removed the limits. "Our statements about the external world face the tribunal of sense experience not individually but only as a corporate body." Any statement may be held true come what may, provided we adjust enough elsewhere; even logic belongs to the web, only deeper in. Where Duhem had a physicist's discernment, Quine put pragmatic virtues: conservatism, simplicity, the least mutilation of what we already believe. Eighteen years later he went further and proposed that epistemology become "a chapter of psychology", an empirical study of how a creature gets from meagre input to torrential output.

A genealogical remark belongs here. Each step in this lineage moves the act of judgement further from the person who judges. Duhem's judge is a person with good sense; Quine's is a set of virtues any rational agent should share; naturalised epistemology turns the judge into a process to be described. The thesis that the evidence never decides alone arrives, by its own logic, at the question of whether anyone decides at all.

Machine learning answers that question in practice, and its answer should trouble us.

## II. The web made literal

Quine's web was a metaphor. A trained neural network is very nearly its literal realisation: billions of parameters with no proposition stored anywhere, every output a product of the whole. When a model answers wrongly, there is no false belief to locate and remove, only a corporate body that faced the tribunal and lost. Holism, for the engineer, is no longer a thesis to be defended. It is the default condition of the artefact.

Training is the revision of this web under the pressure of recalcitrant data. Here the analogy turns uncanny. Quine's web is revised *by someone*, a scientist who weighs which adjustment will cost least. Gradient descent also revises the whole web in response to error. It distributes the blame across every parameter by a rule, the chain rule, and no part of the process weighs what ought to be given up. The revision occurs; the judgement of the revision has no address.

Let me call this **revision without a reviser**. It is perhaps the most precise description of what learning has become.

## III. Underdetermination as a resource

A dialectical reversal follows. For philosophy of science, underdetermination was a scandal: if the evidence cannot decide between rival theories, what entitles us to call one of them knowledge? For machine learning, underdetermination is the condition of learning at all. Countless weight configurations fit the same training data equally well. What selects among them is inductive bias, meaning the architecture, the optimiser, the initialisation and even the order in which the data arrive. Without that bias there would be no generalisation, and without underdetermination nothing would be left for the bias to do.

The pragmatic virtues have therefore not disappeared. They have migrated into settings. Simplicity reappears as a regularisation term, and conservatism as a small learning rate. Minimal mutilation reappears as fine-tuning that is penalised for drifting from the base model. What Quine treated as the conscience of the inquirer now lives in a configuration file, frequently with its defaults unchanged.

An aphorism suggests itself, and I offer it with the caution aphorisms deserve: *the epistemic virtues did not die; they were parameterised.*

## IV. The instrument interrogated by its own instruments

The thesis returns with full force at the frontier where we try to understand these systems from inside. A claim that some feature in a model "represents" deception, a city or the concept of a number never meets the evidence alone. It arrives together with the probe that detects it, the sparse dictionary that isolated it, the baseline of the ablation and the dataset on which all of these were calibrated. Recent work has shown that interpretability methods can produce persuasive explanations for networks that were never trained, and it calls for controls specific to each kind of claim ([Is AI Interpretability Out of Control?](https://arxiv.org/html/2612.10031v1)). Likewise, a model that verbalises its internal states accurately has not yet shown introspection. Only decorrelated interventions and causal ablations can separate the report from the auxiliary assumptions that make it look faithful ([arXiv 2612.07921](https://arxiv.org/pdf/2612.07921)).

This is Duhem's laboratory rebuilt in weights. The theory of the mind of the machine stands or falls with the theory of the instruments with which we observe it, and those instruments are often themselves small learned models. The microscope has been built from the same material as the specimen.

## V. A thought experiment: the twin networks

Imagine two networks trained on the same data and identical in every output we can elicit, across every benchmark and every prompt we can devise. Internally they differ: different seeds, different weights, different decompositions into features.

Do they believe the same things?

The behaviourist answer is yes, since belief is whatever the outputs settle. The internalist answer is no, since belief is a matter of the structure that produces the outputs. Quine's own answer, by way of the indeterminacy of translation, was that the question may have no fact of the matter. Yet we will soon have to decide practically whether to trust one twin's explanation of itself over the other's, and whether to grant one of them a moral standing we deny the other. The philosophical indeterminacy will not prevent the practical decision. It will only ensure that the decision is made without being named.

## VI. The proof that relocates its holism

Formal proof seemed to escape all of this. In a proof assistant such as Lean, each inference is checked in isolation by a small trusted kernel, the most local verification ever devised. The machine-generated proofs of late 2026, some of them millions of lines long, show where the holism went. Once the derivation is certified, trust migrates to the formal *statement* and its definitions. That is why mathematicians prefer statements built on the human-curated Mathlib library over freshly introduced code ([Quanta](https://www.quantamagazine.org/updates/transformation/among-a-new-set-of-huge-ai-generated-proofs-evidence-of-intentional-obfuscation/)). Verification is local; meaning remains holistic. Whether the theorem says what we take it to say is settled, once more, by a corporate body: the library, the kernel, the conventions and the community that maintains them.

Holism expelled from the derivation returns at the boundary. This may be a general law of formalisation.

## VII. Where the judge went

I must now turn the argument against itself. Perhaps the judge was never where Duhem placed it. Fleck's thought collectives, Kuhn's paradigms and the sociology of the laboratory all suggest that *bon sens* was always distributed across training, institutions, instruments and tacit consensus. On that view the machine has removed nothing. It has only made visible an absence that was always there.

The objection is strong, and I accept half of it. Judgement was always distributed. What was never distributed away is answerability. Distributed as it was, the physicist's good sense ended in someone who could be asked *why this hypothesis and not that one*, and who could be wrong in a way that counted as error. In earlier notes I called the model positionless: it can output falsehood and cannot err, because nothing in it stands where saying and being come apart. Duhem–Quine gives that thesis a second form. A model can be revised; it cannot decide what to revise, because the decision has no location.

The tribunal is still in session. Evidence still faces it as a corporate body, and something must still be given up when it rules against us. The open question is who exercises the residual good sense: the engineer through defaults, the benchmark through its construction, the company through its secrecy, or a public whose judgement has been kept in training.

## VIII. Unfinished

I do not know whether *bon sens* can be cultivated *with* such systems the way an experimentalist learns the temperament of an instrument, or whether it atrophies like any unexercised faculty. I do not know whether the choice of a model's defaults should be treated as a public, even constitutional, decision. Nor do I know whether this essay, written at a time when drafts answer back, has escaped the condition it describes.

Duhem gave the last word to the good sense of the physicist, and Quine gave it to the pragmatic choices of the scientist. We have built webs of belief that revise themselves without anyone choosing what to give up.

A tribunal without a judge still pronounces verdicts. It just cannot be appealed.
