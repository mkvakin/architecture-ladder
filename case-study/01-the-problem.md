# Case Study, Part 1: The Architecture Question

The system: a production messaging agent used in healthcare. People interact with it
through a chat channel. It holds open-ended conversations, administers structured
questionnaires, collects documents, obtains regulatory consent, and escalates to a human
when needed. It has been in production for years and it works.

Details identifying the organization, its code, its vendors, and its unpatched defects
have been removed. Quantities are real.

---

## 1. The symptom that started it

An engineer who knows the system well built a prototype of a different architecture for an
adjacent problem, over a few weeks. Afterwards they reported something that sounds like a
mood and turns out to be a measurement:

> While building the prototype, the architecture stayed in my head. Working on the
> production system, I have to relearn it every time.

The question worth asking is whether that is a fact about the person or a fact about the
architectures. It is a fact about the architectures, and the cause is specific.

---

## 2. Two ways to store behavior

**The prototype's control surface is closed.** There are exactly two ways to change what
it does at runtime: what a tool returns, and what the instructions say. Every behavior maps
to one of those two levers. A developer who remembers one sentence can answer any "how do
I make it do X?" question by asking which lever applies.

**The production system's control surface is open and enumerative.** Its inbound path
sorts each incoming message into one of about **34 terminal outcomes**, through **17
handlers**, gated by **13 predicates**. None of it is badly built. Every branch had a
reason and most have a test. But the list is open: it grows by one every time a new
situation appears, and no rule predicts its members.

The difference has a name worth being precise about:

- **Regenerable knowledge** can be rebuilt from a small rule when needed. You do not
  remember it; you derive it.
- **Recallable knowledge** cannot be derived, only remembered or looked up, because it is
  a specific case rather than a rule.

An architecture made of the first kind stays in your head. An architecture made of the
second kind cannot, no matter how good you are.

---

## 3. The worked example

One realistic message, traced through both architectures. A person is midway through a
structured questionnaire. Instead of answering question 3, they type:

> "wait, can you send me my mother's medication list?"

**In the prototype**, a developer answers in about ten seconds without opening a file. The
model receives the message. Either a tool exists for that request or it does not. If the
request should be deferred until the questionnaire finishes, that is one sentence in the
questionnaire-mode instructions. There is no branch to find, because there are no
branches.

**In the production system**, the developer must recall, or rediscover, a chain of six
specific facts:

1. The message is plain text, so the typed-payload stages do not apply.
2. A questionnaire is active, so the free-text stage routes into the questionnaire
   handler.
3. Inside it, an interpreter runs. It is keyword matching only.
4. If no keyword matches, **the question is treated as an answer** to question 3, fails
   validation, and increments a strike counter. Two strikes reach an exit-confirmation
   sub-state.
5. The general-purpose conversational component, the one that could actually have answered
   the request, is **never reached**, because it only runs when no questionnaire is
   active.
6. Even if it were reached, it could not know what question 3 was, because the two
   components do not share a transcript (see section 5).

Every step is a fact about that codebase. Not one is derivable from a principle. That is
the mechanism behind "I have to relearn it every time."

---

## 4. The system's own confession

Evidence that this is a structural property, not an outsider's impression: the codebase
contains a documentation section titled, approximately, *"behavioral invariants: do not
break, do not re-fix,"* whose opening line explains why it exists:

> They read as surprising, so engineers keep "fixing" them back into bugs.

That is an architecture recording, in its own documentation, that its correct behavior
looks wrong to a competent reader. Two representative entries:

- **An ordering rule**: a staleness check must run before a timer is refreshed. Reverse
  the two lines and a user trying to get unstuck refreshes the timer forever and stays
  stuck permanently. Protected by a test whose only job is to assert the order of two
  statements.
- **A single-site rule**: results from handlers must be merged in exactly one place,
  enforced by a test that greps the source to assert no second merge site exists.

Both are good engineering. Both are also symptoms. When correctness depends on statement
order, and a test must scan the source for a code shape, the code has stopped explaining
itself.

---

## 5. Why the bugs cluster where they do

The production system's defects are overwhelmingly **branch-interaction** bugs, and branch
interactions grow with roughly the square of the branch count.

A representative one. Results from handlers were merged by hand in eight places. Two of
those places merged one kind of result but forgot a second kind. The visible defect:

> If an answer arrived as a **button tap** or as a **file**, and a retry had been queued
> because a backend call failed, the retry was silently dropped.

Note the shape. Neither branch is wrong alone. The bug lives at the intersection of two
independent conditions: *how the answer arrived* and *whether a retry was pending*. With
17 handlers there are 136 such pairs, which is why the fix had to be structural rather
than local.

By contrast, the prototype's invariants are all about **session lifecycle**: do not
interrupt mid-sentence, fire the handoff exactly once, wait for a pause before injecting
an external event. There are a handful, and critically, **their count does not grow when
capabilities are added.** A tenth tool creates no new way for the session lifecycle to
break.

That asymmetry is the whole hypothesis:

> The current architecture accumulates complexity in proportion to the number of
> situations it has met. The proposed one accumulates complexity in proportion to the
> number of things that can happen to a session, which is a fixed, small list.

**That is a claim about a rate, so it cannot be settled by review.** Hence the ladder.

---

## 6. What is genuinely different

Three properties survive scrutiny.

### Language as a medium, not a protocol

The production system parses inbound language with at least six hand-written
micro-grammars: keyword tuples for corrections, cancellations, digressions and uploads; a
consent word list; a numeric-or-name category matcher; a strike counter; and a small
classifier for multi-turn dictation. Each is reasonable alone. Together they are a
partial, hand-built reimplementation of natural-language understanding sitting beside a
model that does it natively.

Concretely: someone answering "four... no wait, three" needs a correction keyword to
match. If it does not, the whole string fails validation and counts as a strike. In the
prototype, answers are stored in a dictionary keyed by question, so re-recording overwrites
and corrections work without a feature existing for them.

### Guard effects, not inputs

Both architectures agree that safety belongs in code rather than prompts. They disagree
about where the check sits.

- Guarding **inputs** means sorting an unbounded space of possible messages into outcomes
  before any understanding is applied. Input space is infinite, so the branch list can
  only grow.
- Guarding **effects** means the model may say anything, but can only *do* the things on a
  small fixed list, each of which is a validated checkpoint. The prototype's list is nine
  items long, and it does not grow when the conversation gets richer.

Guarding an infinite input space produces branch-interaction bugs. Guarding a finite effect
space produces lifecycle bugs, and the lifecycle is fixed-size. This is the strongest
structural argument for the redesign.

### One conversational locus

A hard structural fact about the production system: the stored conversation transcript is
read and written by exactly one component. The questionnaire runner, the document flow,
the consent flow, and the human-handoff flow neither read it nor write to it.

The consequence is mutual amnesia. Someone spends five minutes explaining that their
mother fell twice this week. An hour later the questionnaire asks whether their mother has
fallen recently. It cannot know. After they answer, the conversational component will not
know either. Both facts are in the database; neither is in the other's context.

So conversational richness has a ceiling that is not a prompt-quality problem. **No
component holds the whole conversation.**

---

## 7. The honest discounts

Four reasons not to over-read the prototype's elegance. Recording these is part of the
method: a comparison that only lists advantages is advocacy.

**Greenfield discount.** The prototype is four files, three questions, one user, no
tenancy, no translations, no delivery states, no regulatory templates. A large share of
the production system's 34 outcomes exists because of the channel: duplicate suppression,
typed message kinds, delivery-versus-read states, a time-boxed reply window, pre-approved
message templates. Moving the prototype's brain onto that channel does not delete any of
it. A fair estimate is that **about half the production complexity is channel law, not
paradigm choice** — which is exactly why the ladder needs an irreducible-complexity
register.

**Session discount.** The prototype's core resource is a live session with continuous
context. Real conversations here span days. Session-like behavior must be rebuilt on a
channel that has no sessions.

**Cost and auditability discount.** Today a structured answer costs **zero** model calls
and the question text on the wire is exactly the approved, translated, legally reviewed
string. Model-composed wording means a model call per message and per-user variance. For
clinical instruments this is not a style question: a validated questionnaire item that
gets paraphrased is no longer that item, and the score computed from it is invalid.

**Authorship discount.** The prototype was written by the person who found it easy to
remember; the production system was inherited along with its scar tissue. Some of the
asymmetry is authorship rather than architecture. The structural arguments in sections 5
and 6 are why most of it is probably architecture, but the discount is real.

---

## 8. What the ladder has to settle

The analysis produces a hypothesis and four open questions, which is precisely the state in
which a design document should stop and a ladder should start.

1. Does the branch count stop growing once the core mechanisms exist?
2. Does a component with no counterpart in the prototype (rendering model intent into
   pre-approved, translated, legally fixed message templates) turn out to be buildable
   without leaking conversational logic into it?
3. Do the six micro-grammars actually dissolve, or do they reappear under new names?
4. Can the transition be incremental, or is it a rewrite? A rewrite of a working system
   that serves patients is not a proposal worth making.

The ladder built to answer these is in [02-the-ladder.md](02-the-ladder.md).
