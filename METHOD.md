# The Method

A procedure for deciding whether a large architectural redesign is worth committing to,
using evidence a design document cannot contain.

This file is domain-independent. For a worked application, see
[case-study/02-the-ladder.md](case-study/02-the-ladder.md).

---

## 1. The problem

You have a system that works. It is successful enough to have accumulated years of
requirements, and it has become expensive to change. Someone proposes a redesign that
would fix this. The redesign is plausible, and it is large.

The decision in front of you is not "is this design good?" Reviewers can answer that. The
decision is "**will this design still be good after it meets everything the current system
has already met?**" That is a different question, and the usual approval process cannot
answer it.

Redesigns of working systems rarely fail by not working. They fail by working, and then
gradually accumulating the same weight they were meant to remove, until the team is back
where it started with two years gone.

---

## 2. Why a design document cannot settle it

**A document describes a state. The failure is a rate.**

Complexity bloat is not a property an architecture has at a moment. It is a property of
how the architecture responds to new requirements over time. One snapshot cannot show a
derivative. No amount of review rigor extracts a rate from a static description, because
the information is not in there.

Three further reasons, each independent:

**Coherence is cheap before contact.** A new design is coherent because nothing has
happened to it yet. The system it replaces looks irregular because its irregularities are
the fossil record of real requirements. Comparing a fresh design to a weathered one and
concluding the fresh one is simpler is comparing an empty warehouse to a full one.

**Documents are written against remembered requirements.** The requirements that bloated
the current system are, by definition, the ones nobody anticipated. They will not be in
the document, so the document's complexity estimate is systematically optimistic, and
optimistic by exactly the amount that matters.

**Familiarity is mistaken for simplicity.** The author of a design cannot judge whether it
is easy to hold in the head, because they have just spent weeks holding it. The relevant
reader is someone six months later with no context, and that reader is not in the room.

---

## 3. The ladder

Build the redesign as a sequence of **rungs**. The output of the evaluation is not the
software. It is the measurements taken while building it.

### What a rung is

**A rung is a working end-to-end system, not a layer.** At the end of every rung, a real
request enters the real system and a real result comes out. Rungs are vertical slices, not
horizontal ones. "The persistence layer" is not a rung. "It can remember your name between
two conversations" is.

This matters because layers can be individually elegant and collectively unusable, and the
whole point is to measure the collective, repeatedly.

### Rung 0

Rung 0 does something **anybody would understand without explanation**, all the way
through, in the real substrate. Not a mock, not a diagram, not a skeleton.

The purpose is to establish the baseline measurements while the system is too small to
argue about, and to prove the measuring apparatus works before it has to carry weight.

### One capability per rung

If a rung needs two capabilities, it is two rungs. This is not tidiness. The measurements
attribute cost to a capability, and a rung that adds two of them produces a number you
cannot attribute, which is the same as no number.

### Ordering: by falsification power, not by ease

**Falsification power is how much a bad result at a rung would prove the whole idea
wrong.**

- **High**: a bad result means the architecture does not work, and the honest response is
  to stop.
- **Low**: a bad result means this piece was harder than expected, and the honest response
  is to keep going.

The distinction is not difficulty. It is **what a failure licenses you to conclude**.

Order the ladder so high-power rungs come as early as their dependencies allow. The reason
is purely economic: the cost of a negative result is the number of rungs you climbed
before finding it. A fatal flaw at rung 3 costs three rungs. The same flaw at rung 11
costs eleven. Ordering by falsification power minimizes the expected cost of being wrong,
and being wrong is a likely outcome that the method is supposed to make survivable.

This imposes an obligation. **Every high-power rung must carry a written "this ends the
project if..." statement, composed before the rung is built.** A hypothesis that no
possible result could contradict is not a hypothesis. If a rung has no such statement, it
cannot falsify anything, and it should be scheduled for its dependencies rather than
counted as evidence.

---

## 4. The instrument

Five numbers, recorded at every rung. The exact five will vary by domain; what must not
vary is the **separation between capability cost and control cost**.

| Symbol | Name | What it measures |
|---|---|---|
| **B** | Control paths | Distinct ways a request can finish. The size of the control structure. |
| **I** | Invariants | Rules a competent reader would plausibly break while "improving" the code. |
| **T** | Touchpoints | Edit sites required to add this rung's capability. |
| **X** | Capability surface | Extension points the system offers: tools, plugins, handlers, whatever the architecture's unit of capability is. |
| **C** | Cold-read score | Whether a stranger can predict where a change goes. |

**X is supposed to grow. B and I are not.** This is the entire hypothesis of any
complexity-reducing redesign, stated numerically: *capability rises while control stays
flat*. A rung that adds a capability by adding an extension point is evidence for the
design. A rung that adds a capability by adding a control path is evidence against it.

If your architecture has no natural analogue of X, that is itself a finding. It means
capability and control are the same axis in your system, which is the condition this
method exists to detect.

### Counting rules

These must be mechanical, or the numbers drift with mood.

**B, control paths.** Count one for every distinct way handling a request can finish, where
"distinct" means the caller or the user could tell the difference.

- *Counts*: a rejection, a normal completion, a silent drop, an error fallback.
- *Does not count*: **which extension point was used.** Ten tools reachable through one
  "the system acted" path is **one** path, not ten. This is the most important rule in the
  method, because it is the whole distinction between X and B.
- *Does not count*: different content along the same path.

**I, invariants.** Count one per rule that needs a comment or a structural test to survive
contact with a future maintainer. The test to apply: **would a competent reviewer who did
not write this delete it, reorder it, or simplify it?** If yes, it is an invariant. If it
merely reads naturally, it is not.

A useful signal that a codebase is drowning in these: a documentation section whose title
is some variant of "do not 'fix' these."

**T, touchpoints.** Count distinct edit sites, including configuration and deployment
entries. Count a test only when the capability cannot be trusted without it.

Measure T for the **second** instance of a pattern, never the first. The first tool drags
the whole tool dispatcher along with it; the second one measures what adding a tool
actually costs.

**X, capability surface.** Count extension points. Nothing else.

**C, cold-read score.** See below.

### The cold-read test

This turns "I keep forgetting how our system works" from a complaint into a number. It is
the primary instrument, because it measures the thing that actually degrades a team's
velocity.

1. **Before** a rung is built, write three questions of the form *"where would I add X?"*
   and seal them. They must concern capabilities that rung does **not** build, so nobody
   can build toward the test.
2. **After** the rung is done, hand the codebase and the questions to a reader with no
   prior context. A person works; an LLM agent with a fresh context window works and is
   cheaper and more repeatable.
3. Score one point per question answered **correctly from the architecture's rules**,
   without having to enumerate the code to find the answer.

The scoring distinction is the whole test. An answer that reasons from a principle scores.
An answer that had to find a specific branch to be right does not, **even if it is
correct**. The first kind of knowledge is regenerable; the second must be memorized. A
system made of the second kind is a system that will be forgotten and mislearned by
everyone who joins.

---

## 5. Gates and the kill rule

**Per-rung gate.** A rung passes when all hold:

- ΔB ≤ 1
- ΔI ≤ 1
- T ≤ some small fixed number for a capability of this kind
- C = 3/3

**Global kill rule.** Stop the project, and write up the negative result, when either:

- two consecutive rungs fail the gate, or
- C falls to 1 or 0 twice.

The kill rule must be written down **before the first rung**, because its function is to
be binding at the moment when abandoning the work feels most expensive. A kill rule
invented after a bad result is not a kill rule, it is a negotiation.

**A negative result is a successful outcome of this method.** It cost weeks and produced a
defensible decision, instead of costing a migration and producing the same decision later.

### The irreducible-complexity register

Some complexity exists under any architecture: protocol requirements, regulatory gates,
platform constraints, physics. Rungs that import this will add control paths, and that is
correct.

The rule that keeps this from swallowing the method: **each such path must be written into
a register file with a one-line justification of why no architecture removes it, and
anything not in the register counts against the gate.** Without this, every inconvenient
number gets relabeled as unavoidable, and the instrument measures nothing.

Write the register as you go. Justifying a path months later is indistinguishable from
inventing a justification.

---

## 6. The rung past the north star

The last rung of the ladder is not the north star. It is **one capability beyond it**,
chosen from outside the design's scope.

### Why

Every architecture looks clean at the exact moment it finishes doing what it was designed
to do. That proves the design satisfies its requirements, which was never seriously in
doubt: the requirements are what it was drawn from. It does not distinguish between two
very different things:

- an architecture that **generalizes**, and
- an architecture that is **overfit** to a fixed requirement list, and will need another
  redesign as soon as the list changes.

Since the reason you are replacing the current system is that *it* could not absorb new
requirements cheaply, shipping a replacement with the same defect is the specific failure
this whole exercise is meant to prevent. The north star proves **sufficiency**. The extra
rung proves **headroom**, and headroom is the actual thing you are buying.

### How to choose it

Three rules, all of which exist to stop you from picking something flattering:

1. **It must appear in no design document.** If the architecture was drawn with this
   capability in mind, it tests nothing.
2. **It must be plausible, not fantastical.** Something a reasonable product owner might
   genuinely ask for in the next two years. An absurd requirement fails for reasons that
   say nothing about the architecture.
3. **It must be sealed before rung 0.** Write it down, commit it, do not look at it again
   until the north star is reached. Choosing the overshoot capability at the end, when you
   know the architecture's shape, guarantees you choose one it happens to be good at.

### How to read the result

Score it with the same five numbers, and compare against an ordinary mid-ladder rung.

| Result | Meaning |
|---|---|
| Costs about the same as a normal rung | The architecture generalizes. This is the strongest single piece of evidence the method can produce. |
| Costs noticeably more, but passes the gate | Acceptable. Record where the friction was; that is where the next redesign will start. |
| Fails the gate | The architecture is shaped to its requirement list. It will work, and it will need replacing. Say so plainly in the write-up, because this result is invisible to every other form of review. |

A redesign that passes the north star and fails the overshoot rung is the most dangerous
result in this method, because without the overshoot rung it looks like a complete
success.

---

## 7. Anti-gaming rules, collected

A method whose measurements can be argued with does not produce decisions. These five
rules are what make the numbers binding:

1. **Sealed cold-read questions**, written before the rung.
2. **Sealed overshoot capability**, written before rung 0.
3. **Written kill rule**, before rung 0, in a file that is not edited afterward.
4. **The irreducible-complexity register**, justified per entry, as you go.
5. **Second-instance measurement** for T, so mechanism cost is never counted as capability
   cost.

Add one discipline: **log what you dropped**. If a rung was descoped, a case skipped, a
scenario not run, record it in the result. Silent truncation reads as "covered
everything," and the write-up is the only artifact anyone will read later.

---

## 8. When not to use this

The ladder costs real weeks. It is the wrong tool when:

- The change is small, or reversible, or confined to one module.
- The failure mode is immediate breakage rather than gradual bloat. Tests catch that.
- The decision is already made for external reasons (a vendor is shutting down, a
  regulation changed). Then you are not evaluating, you are planning.
- Nobody will honor the kill rule. If the redesign is politically committed, the ladder
  produces expensive theater. Better to skip it and be honest about what is happening.

It is the right tool when the redesign spans a subsystem, the migration would be painful
to reverse, and the argument in its favor is essentially "this will be simpler," which is
a claim about a rate, and therefore a claim that must be measured rather than reviewed.

---

## 9. Running one: the short version

1. Write the hypothesis in one sentence, in the form "capability will grow while control
   stays flat."
2. Choose the five numbers and their counting rules.
3. Write the kill rule. Seal the overshoot capability.
4. Decompose the north star into rungs, one capability each, each a working end-to-end
   slice.
5. Reorder by falsification power, subject to dependencies.
6. For every rung: seal three cold-read questions, write the "this ends the project if..."
   line, build it, measure, record.
7. Climb the overshoot rung. Measure it against a mid-ladder rung.
8. Publish the table either way.
