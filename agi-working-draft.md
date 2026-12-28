*Working draft. Title to be determined.*

## Definition and decision rule

An artificial system qualifies as artificial general intelligence (AGI) if and only if it satisfies every criterion in the completed definition. Each criterion must be necessary, and the criteria together must be sufficient. This draft records the criteria agreed so far and the remaining decisions. It does not yet establish a complete acceptance test.

Evaluate a specified version of the system under declared conditions. Record which tools, memory, support, and adaptation are available to it and to the human comparison group. Each criterion needs a stated scope, an observable performance measure, and a decision rule. A criterion passes when the evidence establishes that the system reaches the required floor, fails when the evidence establishes a shortfall, and remains inconclusive when the evidence cannot resolve the question. Any established failure disqualifies the system under the definition. An AGI verdict requires an established pass on every criterion.

## Criterion 1 — Expert-level performance in at least one field

The system matches or exceeds the performance of the foremost human experts on a representative assessment of core work in at least one qualifying field. Set the field's scope, task coverage, scoring rules, expert comparison group, and evaluation conditions before testing. When performance in practice is central to the field, the assessment must include a practical demonstration. In piloting, for example, assess performance in flight or in a simulator suitable for the specific skills under test.

A field may qualify through either of two routes:

- **Recognized credentials.** An academic degree, professional license, or certification documents a defined scope of work and requires assessed competence in that scope. The accrediting, licensing, or certifying authority and the assessment requirements must be identifiable.
- **Documented practice.** An emerging field can qualify when its core tasks and standards are documented, independent groups demonstrate practice within that scope, and an examination or practical assessment has been administered to human practitioners with independently reviewable results. The draft proposes two independent groups as the initial minimum.

Field admission and establishing a foremost-expert benchmark are separate decisions. Fix the registry version used in each evaluation. One verified field-level pass satisfies Criterion 1. A failure requires an established shortfall in every scored field. If there is no pass and a scored field is untested or inconclusive, the criterion remains inconclusive. New fields may enter later registry versions. The draft leaves open whether a newly admitted field enters the scored registry immediately or once its expert benchmark is ready.

## Criterion 2 — Broad human-level competence

The same system demonstrates human-level competence across a defined range of cognitive tasks. Candidate task families include reasoning, perception, memory, planning, communication, problem solving, and social cognition. The human comparison groups, required task coverage, and minimum performance in each mandatory family remain to be specified. Expert depth in one field satisfies Criterion 1 and cannot compensate for a failure on a mandatory breadth requirement.

### Situational awareness and self-identification across time

The system demonstrates human-comparable ability to track its own role, observations, actions, and commitments within a changing environment. It distinguishes its own history from that of others and distinguishes actual events from imagined or possible events. When uncertainty arises, it uses available evidence to resolve it and applies the resulting understanding in later decisions.

Test this in scenarios with verifiable event histories. The system and a second actor carry out similar actions or take on different commitments. After a delay, vary display names, roles, or other cues while preserving the underlying histories. Give human and machine participants comparable access to the available records. Assess whether the participant can recover who did what, update an attribution in light of evidence, and act on the correct history in a later trial. Include ambiguous cases where acknowledging uncertainty or requesting clarification is appropriate.

Use a human-relative reliability floor. Incorrect answers alone do not establish a disqualifying lack of self-identification. A failing verdict requires a reproducible shortfall on tasks designed to distinguish attribution from ordinary forgetting, ambiguity, and misunderstanding. Give credit for recognizing and correcting errors. A diagnostic pattern would be consistently acting on another participant's commitments when display names change, despite accurately reconstructing both histories and having access to evidence of who made each commitment.

This requirement evaluates orientation and self-identification as functional abilities. The separate question of subjective experience remains open. [Ben Eng, *Define AI consciousness*](https://www.jetpen.com/blog/2025/10/26/define-ai-consciousness/)

## Criterion 3 — Acquisition and transfer of unfamiliar skills

The system can reach a defined competence level on unfamiliar kinds of tasks with bounded instruction, practice, or feedback, and apply what it learns to fresh variants. Use task families held out from development, with newly generated rules or materials where feasible. Fix the submitted system and its permitted adaptation mechanisms before testing. Specify what information, examples, assistance, tools, and time the system may use. Measure the learning process as well as subsequent performance. The draft leaves the learning budget, comparison cohort, and transfer floor open.

## Human traits and capacities for future consideration

This inventory records traits associated with human intelligence that we want to consider when evaluating human-equivalent machine intelligence. Inclusion records a question for future consideration. Some entries already inform a draft criterion. Others raise open questions about what we could measure and what a result would establish.

### Traits originally proposed

- **Consciousness (subjective experience).** Is there something it feels like to be the system? Consider what theory-based indicators, behavioral evidence, or observations of its mechanisms might support that inference, and what evidential weight to give the system's self-reports. [Butlin et al., *Identifying Indicators of Consciousness in AI Systems*](https://www.sciencedirect.com/science/article/pii/S1364661325002864)
- **Self-initiated goal setting.** When no specific task objective is supplied, can the system notice an opportunity, formulate a goal, pursue it, and revise or abandon it? Record which goals were supplied, which were generated during the trial, and what standing incentives were in place. [Colas et al., *Autotelic Agents*](https://arxiv.org/abs/2012.09830)
- **Self-selected purpose.** Can the system choose and sustain long-term commitments that organize its individual goals, accept a short-term cost to honor them, and reconsider them when the reasons change? The stronger claim that a purpose is meaningfully its own requires an account of what ownership means.
- **Free will and autonomy.** Can the system choose among available actions, decline a request, interrupt its own plan, and change course in response to relevant reasons under varying levels of supervision? What would such evidence establish under the conception of free will being considered?
- **Situational awareness.** Can the system identify what is happening, understand what it means for its goal, and anticipate what may happen next? Include orientation to self, others, place, and time, and the distinction between actual, imagined, and possible events. The draft's self-identification section develops one part of this capacity. [Endsley, *Toward a Theory of Situation Awareness in Dynamic Systems*](https://doi.org/10.1518/001872095779049543) · [Ben Eng, *Define AI consciousness*](https://www.jetpen.com/blog/2025/10/26/define-ai-consciousness/)
- **Ethics, morals, values, and a value system.** Can the system recognize moral considerations, reason through conflicts between values, and apply its judgments across cases when who benefits, who bears the cost, or what is known changes? Consider consistency between stated values and action, what would count as endorsing a value, and how an assessment handles reasonable moral disagreement. [Moor, *The Nature and Importance of Machine Ethics*](https://cdn.aaai.org/Symposia/Fall/2005/FS-05-06/FS05-06-011.pdf)
- **Thinking and reasoning from first principles.** Can the system derive consequences of governing assumptions in a novel problem, explain a causal prediction, and revise its conclusions when an assumption changes? Test whether the explanation predicts performance on held-out cases that break familiar shortcuts. [Lake et al., *Building Machines That Learn and Think Like People*](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/building-machines-that-learn-and-think-like-people/A9535B1D745A0377E16C590E14B94993)

### Additional human capacities discussed

- **Metacognition and intellectual self-correction.** Recognize when evidence is weak, calibrate confidence, seek clarification or evidence that could overturn a belief, and revise judgments in proportion to new information. Compare confidence and help-seeking with actual errors. [Burnell et al., *Measuring Progress Toward AGI*](https://arxiv.org/abs/2605.28405)
- **Continuity across time, autobiographical memory, and foresight.** Distinguish what one did, observed, inferred, and promised. Use remembered experience to imagine alternative futures, plan ahead, and carry a commitment across interruptions. [Suddendorf and Corballis, *The Evolution of Foresight*](https://doi.org/10.1017/S0140525X07001975)
- **Shared intentions and cultural learning.** Take another's perspective, form and maintain a joint plan, notice and repair a disagreement about the plan, and learn or teach a method that others can improve and pass on. [Tomasello et al., *Understanding and Sharing Intentions*](https://doi.org/10.1017/S0140525X05000129) · [Dean et al., *Human Cumulative Culture*](https://doi.org/10.1126/science.1213969)
- **Meaning in social context.** Interpret irony, humor, indirect requests, and implied meaning. Test whether the same words are understood differently when the speaker's knowledge, relationship, or intent changes. [Burnell et al., social cognition taxonomy](https://arxiv.org/html/2605.28405v1)
- **Curiosity, play, and creativity.** Discover worthwhile questions, explore without a prescribed answer, invent useful representations or tools, and recognize an unexpected result worth investigating. Assess the novelty and usefulness of what the exploration produces. [Colas et al., *Autotelic Agents*](https://arxiv.org/abs/2012.09830) · [Burnell et al., discussion of creativity](https://arxiv.org/html/2605.28405v1#S4)
- **Affect and social responsiveness.** Recognize distress, judge when reassurance or practical help is appropriate, and adapt to another person's reaction. Whether the system itself feels concern is a question about subjective experience.

### Further evaluation questions

- **Extended execution.** Can the system complete multistep work reliably, recover from setbacks, and seek help appropriately? Decide whether this is an independent requirement or evidence of integrated competence.
- **Physical capability.** A practical assessment may be essential within a qualifying field. Whether every AGI must demonstrate some form of embodied competence remains open.

## Research

The [research note](agi-recognition-research.md) compares scholarly and expert proposals for breadth, skill acquisition, cognitive faculties, goal completion, and embodiment. It records precedents for the criteria and identifies where the draft still needs its own thresholds and scope decisions.
