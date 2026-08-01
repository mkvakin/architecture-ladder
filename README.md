# The Architecture Ladder

**A method for evaluating a large architectural redesign before you commit to it.**

Some redesigns fail in a way that no design review catches. The new architecture is
coherent. Reviewers approve it. It ships. And then, over eighteen months, it slowly
becomes the thing it replaced: a growing pile of special cases, each individually
justified, collectively unlearnable.

This repository argues that the failure is not a failure of design skill, and not a
failure of review rigor. It is a **measurement problem**. Then it proposes a method that
measures the right thing, and works through a real case where the method was applied to a
production conversational agent.

---

## The claim, in three sentences

1. A design document describes an architecture's **state**. The thing that kills
   redesigns is a **rate**: how fast complexity accumulates on contact with reality. You
   cannot observe a rate from a single snapshot, so a document literally cannot carry the
   evidence needed to approve it.
2. Therefore, evaluate a redesign by **building it as a ladder of functional increments**,
   starting from something anyone understands and ending at the north star, measuring the
   same small set of numbers at every rung.
3. Then climb **one rung past the north star**, to a capability the design was never meant
   to support. An architecture that fits its target exactly may be overfit to it. The
   north star proves sufficiency; the extra rung proves headroom.

---

## Why design documents cannot settle this

A design document is reviewed for internal coherence, and a new design always has it.
Coherence is cheap before contact. The production system it replaces looks incoherent for
a reason: its irregularities are scar tissue from years of meeting requirements nobody
wrote down.

Four specific things a document cannot show you:

| What matters | Why a document misses it |
|---|---|
| The **rate** at which special cases accumulate | A document is one snapshot. Rates need repeated measurement. |
| The requirements you **forgot** | A document is written against remembered requirements. The forgotten ones are exactly the ones that bloated the old system. |
| Whether the design **generalizes** | A document is written to satisfy a fixed requirement list, so of course it satisfies that list. |
| Whether a person can **hold it in their head** later | Nobody can assess this about a design they just wrote. Familiarity is not simplicity. |

The last one deserves emphasis, because it is the symptom people usually notice first and
dismiss as subjective. "I keep forgetting how our own system works" is not a complaint
about memory. It is a measurement, and this method makes it a number
(see [METHOD.md](METHOD.md), the cold-read test).

---

## The method in brief

Build the redesign as a sequence of rungs. Each rung is a **working end-to-end system**,
not a layer or a module.

- **Rung 0** does something anyone understands, all the way through. In the case study
  here, that is "send a message, get a reply."
- **Each rung adds exactly one capability.** If it needs two, it is two rungs.
- **Rungs are ordered by falsification power**, meaning how much a bad result at that rung
  would prove the whole idea wrong. Not by ease. This makes being wrong cheap: a fatal
  flaw found at rung 3 costs three rungs, the same flaw found at rung 11 costs eleven.
- **Every rung ends with the same five measurements**, a pass/fail gate, and a written-in-
  advance statement of what result would end the project.
- **The top rung is the north star.**
- **One more rung goes past it**, to a capability chosen and sealed before the climb
  started, that appears in no design document.

The measurements separate two things that get conflated. Capability cost is **supposed**
to grow: more features, more tools, more code. Control cost is **not**: the number of
distinct ways a request can flow through the system, and the number of rules a reader
would get wrong on first reading. The hypothesis under test is always the same shape:
capability grows while control does not.

Full method, including the counting rules and the gates: **[METHOD.md](METHOD.md)**.

---

## The case study in this repository

A production messaging agent in healthcare, several years old, successful, and
increasingly hard to change. Inbound requests flowed through a deterministic router: one
function that sorted every incoming message into one of about **34 terminal outcomes**
across **17 handlers** and **13 gating predicates**.

Nothing about it was badly built. Every branch had a reason and most had a test. But
adding one new question type to a form cost **42 edit sites across three repositories**,
and the system's own documentation contained a section of behavioral invariants prefaced
with a warning that they "read as surprising, so engineers keep fixing them back into
bugs."

The proposed replacement inverts the control structure. The analysis of why, what is
genuinely better about it, and what is merely new, is in
**[case-study/01-the-problem.md](case-study/01-the-problem.md)**.

The 14-rung ladder built to test it, before committing to any migration, is in
**[case-study/02-the-ladder.md](case-study/02-the-ladder.md)**.

At the time of writing, the ladder is specified and not yet climbed. That is deliberate:
the method's whole point is that the specification of the test comes before the result,
including the conditions under which the idea would be abandoned.

---

## A second application, in another repository

The method has been applied again, to a deliberately different kind of problem:
**[robust-care-coordinator](https://github.com/mkvakin/robust-care-coordinator)** — a state
machine that sequences long-running care programmes, proposed as a design document with no
implementation and no incumbent.

It is worth reading as a check on whether anything here generalizes, because four things
differ:

| | The case study here | The second one |
|---|---|---|
| The decision | Whether to **replace** a working system | Whether to **build** one that does not exist |
| Why a toy is needed | The incumbent serves real people and must not be disturbed while a rival is evaluated | There is no incumbent. The toy **is** the design validation |
| What the toy costs to run | A model call per message, a real channel, a real phone, a person typing | Almost nothing. **Sixteen of its seventeen rungs run offline**, with no channel, no person and no model |
| What survives a pass | A design document; the toy's code is thrown away | The schema and the evaluator, which become the production migration |

Two of those differences change the method rather than merely the subject.

**The five numbers are not the same five.** [METHOD.md](METHOD.md) section 4 claims the exact
measurements will vary by domain, provided the separation between capability cost and control
cost survives. The second case study is the first real test of that claim: control-paths
against capability-surface is the right split for a request router and the wrong one for a
state machine, so it measures two growth axes — the cost of a new programme, and the cost of a
new kind of step — against two containment metrics — how far the condition vocabulary grew,
and how many surprising rules correctness cost. The separation holds. The specific five do
not carry over, and were not supposed to.

**The overshoot is three rungs, not one.** Section 6 requires climbing one rung past the north
star, into a capability the design was never drawn for. There, three real requests arrived
from outside the design, and they vary different things, owned by different people, with
different lifetimes — so they became three separate rungs, each able to fail without taking
the others down.

---

## What this is not

- **Not a claim that the new architecture is better.** The case study's conclusion is a
  test plan, not a verdict. If the ladder produces a negative result, that is a successful
  use of the method.
- **Not a general argument against design documents.** Write the document. It is how you
  find out what you think. The argument is that approving a *large* redesign requires
  evidence a document cannot contain.
- **Not appropriate for small changes.** The ladder costs real weeks. It is for redesigns
  whose failure mode is gradual bloat rather than immediate breakage, where the blast
  radius is a whole subsystem, and where the migration would be expensive to reverse.

---

## Repository map

| File | What it holds |
|---|---|
| [METHOD.md](METHOD.md) | The method itself, domain-independent. The reusable part. |
| [case-study/01-the-problem.md](case-study/01-the-problem.md) | The real architecture question, and how the two candidate paradigms differ. |
| [case-study/02-the-ladder.md](case-study/02-the-ladder.md) | The 14 rungs, their gates, and their kill criteria. |

The case study is anonymized. Company identifiers, file and symbol names, internal defect
identifiers, vendor configuration, and unpatched failure modes have been removed or
generalized. The quantities are real.
