# Case Study, Part 2: The Ladder

Fifteen rungs, built to answer the four questions left open by
[01-the-problem.md](01-the-problem.md). The ladder is specified here and not yet climbed.
That ordering is the point: the test, its gates, and the conditions for abandoning the
idea are all fixed before any result exists.

The system under construction is a toy messaging agent, running against a development
sender and a single test number, in its own project. The production system is never
touched until the final two rungs.

---

## Reading a rung

Each rung states what it adds, what "done" means, its gate, and, where it has real
falsification power, what result would end the project.

Measurements per rung, per [METHOD.md](../METHOD.md):

**B** control paths · **I** invariants · **T** touchpoints · **X** capability surface ·
**C** cold-read score (0 to 3)

Baseline from the production system: **B = 34**, **T = 42** edit sites for one new
question type, **C ≈ 0**.

Standing gate: ΔB ≤ 1, ΔI ≤ 1, T ≤ 5, C = 3/3. Kill rule: two consecutive failures, or C
at 1 or 0 twice.

---

## Sealed in advance

Written before rung 0, not revisited until the north star is reached.

> **The overshoot capability (rung 14): a person asks to change an answer they gave three
> days ago, in a questionnaire that was already submitted.**

It qualifies on all three counts from [METHOD.md](../METHOD.md) section 6: it appears in no
design document for this architecture; it is something real people do constantly, so a
product owner will eventually ask for it; and it is fixed now, before anyone knows what the
architecture will turn out to be good at.

"Sealed" means chosen in advance, not kept secret. Publishing it is fine. What must not
happen is choosing it at the end, when the architecture's strengths are known.

---

## The rungs

### R0 — Echo
**Adds**: the loop. Inbound webhook, one stored conversation, one reply.
Signature verification, duplicate suppression on message id, load thread, call model,
reply, save. Plus a headless harness so every later rung is developed without touching a
phone.
**Done when**: six turns hold context, a restart changes nothing, a replayed webhook
changes nothing.
**Gate**: baseline only. Expect B = 3, I = 0, X = 0. Run the cold-read test anyway, to
prove the instrument works before it has to carry weight.

### R1 — Tools
**Adds**: the effect wall, and the rule that a capability is a tool plus a paragraph.

Worth stating plainly, because it is where the two architectures first diverge: **nothing
routes to a tool.** No pattern is matched and no condition is evaluated by our code. The
model receives the tool schemas each turn and decides. The tool fires because the model
judged that its **description** fits what was said, which makes the description the entire
specification of when it runs.

That changes the failure mode in a useful way. A branch that matches wrongly is a *silent*
defect you hear about from a confused user. A description that is too vague is a *loud,
countable* one: write five utterances that should trigger it and five that should not, run
them, and count. Tune only the description, and record how many attempts it took, because
rung 3 depends on that lever being controllable.

**Done when**: both tools fire from natural conversation, trigger counts are recorded, and
a deliberately broken tool produces a spoken recovery rather than a crash.
**Gate**: ΔB = 0 (a tool must not add a control path), T = 2 for the *second* tool, X: 0 → 2.

### R2 — The long-lived thread
**Adds**: reconstruction across gaps of days. Trimming policy, and a way to age a thread
artificially so a three-day gap does not take three days to test.
**Done when**: behavior across a gap is characterized honestly, including what breaks when
trimming discards something that mattered.
**Watch for**: the point where summarization becomes necessary. If it does, that is a new
mechanism and becomes its own rung rather than being smuggled into this one.

### R3 — Two registers (the renderer) · HIGH falsification power
**Adds**: the component with no counterpart in the prototype. On a voice call the model's
output *is* the wire format. Here, model intent must become a message that may be required
to be a pre-approved, translated, legally fixed template.

**The question this rung settles first: who writes to the channel?** It is really three
questions wearing one coat.

| Question | Answer |
|---|---|
| Who decides an outbound happens **now**? (initiative) | Depends on mode: the model in open conversation, the engine inside a questionnaire. |
| Who chooses **the words**? (authorship) | Depends on register: approved template text was authored months ago by clinical and legal reviewers; free text is composed by the model. |
| Who **executes the send**? (write path) | Always the renderer. One function, one path out, no exceptions. |

So: one writer of bytes, two possible holders of initiative, never both at once. That is
all "mode" means here.

**The tempting error, worth naming**: that the model must hold the pen in order to be the
single conversational locus, and therefore every outbound must be a model tool call.
Believing that pushes the design toward making the model paraphrase clinical questions.
The single-locus property does not come from the model authoring the words. It comes from
the model **knowing everything that was written** — which is why writing every send back
into the conversation context is an invariant rather than a convenience.

**The fork experiment**: take ten clinical question texts, four of them verbatim items from
a validated instrument. Send each both ways. For model-authored sends, count how many
arrive word for word, and record every deviation, plus added cost and latency.

**Done when**: both registers work through one write path, the write-back keeps the model
coherent, someone who types an answer instead of tapping a button is handled, and the fork
experiment has produced numbers.
**Ends the project if**: the renderer needs to know what the conversation is about. If
keeping the thread sensible requires the renderer to make conversational decisions, the
architecture has leaked at the exact seam it was built to create.

### R4 — One turn, one message
**Adds**: exactly one outbound per inbound, enforced at the single write path, plus a
guard that fires a fallback if a turn would end in silence.
**Done when**: the deliberate race, where the model wants to speak and the renderer sends a
template in the same turn, produces exactly one message, proven from the log.
**Gate**: ΔB = 0. Turn ownership should be a property of the write path, not a new control
path.

### R5 — Engine-driven questionnaire · HIGH falsification power
**Adds**: the form engine. The central comparison of the entire ladder.

The engine owns the sequence; the model owns the interaction. Initiative belongs to the
engine, so the approved question text goes out verbatim and asking costs **zero** model
calls, matching production today. The model is invoked to interpret what comes back.

Then the adversarial script. These five behaviors are exactly what the production system's
six micro-grammars exist to handle:

| Input | Production system needs | Should need here |
|---|---|---|
| "four... no wait, three" | a correction keyword match | nothing; re-recording overwrites |
| "can you send me my mother's medication list?" | a question keyword match, else it becomes a failed answer and a strike | nothing; the model answers or defers |
| "I don't want to continue" | a cancel keyword match | nothing; the model calls an exit tool |
| "seventeen" to a 0-to-4 scale | validation plus a strike counter plus an exit-confirm sub-state | the validation wall re-asks |
| answering question 2 inside question 1's answer | not handled; becomes an invalid answer | the model records both |

Run each ten times. **Count how many required a new control path.**

**Done when**: twenty clean runs produce valid submissions and all five behaviors are
handled.
**Gate**: ΔB ≤ 1. **ΔB = 0 is the result that makes the rest of the ladder worth climbing.**
**Ends the project if**: any of the five needs a control path. If corrections need keyword
matching here too, the redesign bought nothing in the place where most of the current
complexity lives.

### R6 — Media
**Adds**: an inbound photograph as an injected event plus one classification tool.

This tests a specific claim: that modality was silently doing disambiguation work. On a
voice call, a photograph is obviously not part of the call. On one channel it could be an
answer to the current question, a response to an earlier request, or unprompted. The
production system pays for this with a four-way branch.
**Ends the project if**: the three situations need three code paths anyway. Then the
collapse to one channel costs exactly what it appeared to.

### R7 — Quiescence · HIGH falsification power
**Adds**: a proactive queue and one rule: **a proactive message waits for a quiet moment;
if the current activity's timer expires first, finalize it and send.**

The claim under test is that this one rule replaces **six** control paths in the production
system, which currently handles "something arrived while the user was busy" with six named
outcomes, several of which ask the user to resolve a scheduling conflict they did not
create.
**Ends the project if**: more than two rules are needed to cover the four situations. Then
this is six cases wearing a different hat.

### R8 — The doorway (irreducible complexity)
**Adds**: identity, consent, and the stop keyword, all evaluated **before** the model sees
anything.

**This rung is expected to add control paths, and that is correct.** It is the rung that
proves the instrument is honest. Every path added here goes into the
irreducible-complexity register with a one-line justification of why no architecture
removes it. Anything not justified there counts against the gate.
**Done when**: the model is provably unreachable in all three blocked states, shown from
the log.

### R9 — The safety floor
**Adds**: a deterministic crisis check plus model-driven escalation, converging on one
latched exit.

A genuine advantage of text over voice appears here and is worth measuring: in the voice
prototype the safety monitor ran beside the call on a transcript lagging by roughly 215
milliseconds, so there was a window in which the model spoke before the check completed.
On a text channel the message is already fully present, so the check runs **before** the
model sees it.

### R10 — Three languages
**Adds**: multilingual operation, model-composed in the conversational register and
template-selected in the transactional one.
**Gate**: ΔB = 0.
**Ends the project if**: language multiplies control paths instead of parameterizing them.
Three languages times a growing branch count is the shape of an unmaintainable system, and
it is far better to learn that here.

### R11 — The adversarial audit · HIGH falsification power
**Adds**: nothing. Throws reality at what exists.

Ten scripted situations drawn from the production system's real, documented failure modes:
a duplicate delivery; a stale action token from weeks ago; a send attempted outside the
reply window; the stop keyword mid-questionnaire; an activity whose timer expired while the
user was away; two overlapping questionnaires; a human taking over mid-conversation; a
backend error with a retry queued while the next answer arrives as a button tap; an empty
message; an unrecognized payload.

This is the broadest single test in the ladder, because it imports accumulated reality
wholesale instead of waiting to rediscover it.
**Gate**: **ΔI ≤ 3 across all ten.** The loosest gate in the ladder and the most
informative. Ten real-world nasty cases costing three or fewer new invariants is strong
evidence for the hypothesis; costing eight is strong evidence against it.
**Ends the project if**: ΔI exceeds 5. At that point the new architecture is accreting
surprising rules at the same rate as the old one, and the difference was cosmetic.

### R12 — North star
**Adds**: nothing new. Everything at once, in one continuous conversation: cold contact,
consent, open conversation, a questionnaire that waits for a quiet moment, a correction and
a digression mid-questionnaire, a photograph, a crisis phrase, escalation, and a human
taking over.

**The payoff measurement**, and the one to show anyone asking why this was worth doing:
when the questionnaire asks whether the person's mother has fallen recently, **does the
system already know they said so twenty minutes earlier?** In the production system the
answer is structurally no. If it is yes here, that is the most visible user-facing gain in
the whole proposal, and it fits in one screenshot.

**Gate**: the final table, reported against the baseline.

### R13 — The graft (transition proof)
**Adds**: the migration path. Run the new core beside the production router for exactly one
form and one test number, against the real data store, with everything else untouched.

**What it proves**: that the transition can be incremental. Without this, the proposal is a
rewrite, and a rewrite of a working system that serves patients is not a proposal worth
making.

### R14 — The overshoot rung (headroom test)
**Adds**: the capability sealed before rung 0 — **retroactive correction**. Someone asks to
change an answer they gave three days ago, in a questionnaire that was already submitted.

Nothing in the architecture was designed for this. It crosses the seam the architecture
deliberately creates, between the live conversation and the durable record, in the
direction nobody planned for: backwards.

**Score it with the same five numbers, and compare against a mid-ladder rung such as R6.**

| Result | Conclusion |
|---|---|
| Costs about the same as a normal rung | The architecture generalizes. Strongest single piece of evidence the ladder can produce. |
| Costs more but passes the gate | Acceptable. Record where the friction was: that is where the next redesign will begin. |
| Fails the gate | The architecture is shaped to its requirement list. It will work, and it will need replacing. |

The third outcome is the dangerous one, because without this rung it is invisible: a
redesign that passes the north star and fails the overshoot rung looks like a complete
success right up until the first requirement nobody anticipated.

---

## What the ladder proves, and what it skips

**Proves**: whether control complexity stops growing while capability keeps rising;
whether the renderer is buildable without leaking conversational logic; whether the
micro-grammars dissolve or reappear; whether one rule replaces six; whether one shared
transcript removes the mutual amnesia; whether the transition can be incremental; and
whether the architecture has headroom past its own target.

**Deliberately skips**: real user data, multi-tenancy, operational tooling, production
scale, template approval workflows, and any change to the production system before R13.

**What a positive result licenses**: not a migration. It licenses writing a design
document whose evidence section is the measurement table, and putting *that* through
normal review. The ladder does not replace design. It supplies the one thing design
documents cannot contain.

**What a negative result licenses**: closing the question with evidence and hardening the
existing system instead. That is a real outcome, and cheaper here than anywhere else.
