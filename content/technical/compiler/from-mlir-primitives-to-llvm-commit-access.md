+++
title = "From MLIR Primitives to LLVM Commit Access"
author = ["Yi-Ping Pan (Cloudlet)"]
description = "What worked for me when joining LLVM/MLIR: breaking the IR down to Operations, Attributes, TableGen, and the parser, working with reviewers, and treating after-hours bug fixes as practice."
date = 2026-12-12
draft = false
[taxonomies]
  tags = ["mlir", "llvm", "compiler", "tablegen", "open-source"]
  categories = ["compiler"]
[extra]
  toc = true
+++

Quick update first. I disappeared for over a month. Work was busy, I did some
side programming, and I got my LLVM membership. I also went to Phu Quoc Island,
Vietnam, with my best friend, and started running training.

I have a long list of topics in my head, but I picked this one first. The reason
is that I went to a talk recently, and after it I chatted with some ambitious,
eager-to-learn CS students. They wanted to get into open source. Two of them
were specifically interested in LLVM, but did not know where to start.

This is not a lecture. I am just sharing what I did.


## Start from Primitives {#start-from-primitives}

I come from an EE (Communications) and CS background, so I was trained to learn
systems from their basic building blocks. Reading _Zen and the Art of Motorcycle
Maintenance_ stuck with me for the same reason: that Socratic habit of tearing a
problem down to its smallest pieces, understanding each piece on its own, and
building back up.

I learn other things the same way. In [Emacs Internal #2](@/technical/emacs/emacs-02.md), I took Emacs apart down
to its core and saw that its Lisp runtime stands on just 7 atoms. In [my notes on
tensors](@/murmur/2026-06-29-tensors.md), I tried to strip machine learning down to one mental picture: data
flowing through a sequence of operations to produce an output.

MLIR is no different. The first time I opened the MLIR codebase, the dialects,
passes, and layers of macros were easy to get lost in. My first step is usually
to read [Maintainers.md](https://github.com/llvm/llvm-project/blob/main/mlir/Maintainers.md). Before taking a machine apart, it helps to look at a
high-level map: how the project is split into modules, and who maintains what.

With that map, I start peeling MLIR back to its primitives. The core IR is
actually more compact than it looks, and it comes down to two main axes:

-   **Structure and control flow** (`Operation`): Everything in MLIR is an op. An
    operation can own nested `Region` and `Block` structures, and attach
    compile-time metadata through `Attribute` fields.
-   **Dataflow and types** (`Value`): SSA values represent data flowing through the
    IR, and every `Value` carries a `Type`.

What made it hard for me early on was not these core concepts. It was the
engineering infrastructure on top: `TableGen` for generating boilerplate across
operations and attributes, and LLVM's own C++ idioms, like `StorageUniquer` for
interning `Type` and `Attribute` instances. Once those bottom-level primitives
click, and `TableGen` and LLVM's C++ conventions get layered on top one by one,
syntax that looked unreadable starts to make sense.[^fn:1]


## Stacking the Blocks: From Attributes to the Parser {#stacking-the-blocks-from-attributes-to-the-parser}

An `Attribute` is immutable compile-time data. For many common cases (those
implementing `TypedAttr`, like `IntegerAttr` or `DenseElementsAttr`), it really
is `Type + Data`. That sounds trivial, but the design is very clean: it draws a
hard line between compile-time metadata and runtime SSA `Value` instances,
interns every instance through `StorageUniquer` for O(1) pointer equality, and
lets any dialect define custom attributes without touching MLIR core.

The next piece stacked on top is **attribute constraints**. A constraint just
defines the condition under which an attribute is valid. Conceptually, it is a
predicate returning a boolean. In TableGen (`OpBase.td`), these are composed
using `Pred` and `CPred` (small C++ boolean expressions embedded in TableGen
definitions). When `mlir-tblgen` runs, it expands those predicates into
verification logic, such as `verifyInvariantsImpl()`, to enforce invariants
automatically.[^fn:2]

```tablegen
// mlir/include/mlir/IR/CommonAttrConstraints.td
class IntMinValue<int n> : AttrConstraint<
    CPred<"::llvm::cast<::mlir::IntegerAttr>($_self).getInt() >= " # n>,
    "whose minimum value is " # n>;
```

Next comes the **parser**. Once the data representation and its validation rules
are in place, the IR still needs a way to turn textual syntax into in-memory
objects and back. TableGen's declarative `assemblyFormat` handles most standard
syntax out of the box. Dropping down to a custom C++ parser and printer is only
needed when a dialect requires syntax that `assemblyFormat` cannot express.

In [#249402](https://github.com/llvm/llvm-project/pull/249402), I ran into a bug in `OperationParser` where nested non-isolated
regions shared one SSA value table, so a forward-referenced `Value` could still
get resolved to a definition inside a nested or sibling region that did not
enclose the use. When parsing later failed on a custom-parsed op like
`tensor.generate`, destroying the unattached region crashed with `"operation
destroyed but still has uses"`. Giving each region scope a monotonic ID let the
parser reject escaping forward references at parse time instead of waiting for
dominance verification.

I did not memorize the whole codebase before starting, not even the full details
of `Operation`'s contiguous memory layout. For me, tracing just one path end to
end, from core data to TableGen constraints to the verifier and parser, was
enough to read most dialects and take on a first real contribution.


## The Rules of Open Source: Reviewers' Time Is Precious {#the-rules-of-open-source-reviewers-time-is-precious}

In open-source communities, reviewers' time is scarce. Even full-time maintainers
sponsored by a company have their own roadmaps and deadlines, and many others
are squeezing reviews in around a day job, family chores, and personal errands.
On top of that, there are always far more people writing code than reviewing it.

So the mindset is not "what can I get out of this?" A better mindset is: can I
help patch a codebase I like, care about, use at work, or just find interesting?
While patching it, I also train my understanding of the architecture and my
judgment on code and design decisions.

One step further is doing higher-level reviews on unfamiliar code written by
others: whether what they are doing makes sense, or even taking part in
architectural decisions. These things can level up your ability and your
judgment.

How does this look in practice? When you feel ready and confident enough to do
something, you can ask AI to crawl public issues that match your level and
interests. Then you patch other people's code, and patch your own technical and
communication skills along the way.

But this is training, not a way to farm PRs for a resume.
We have to hold ourselves to a standard: make our code as easy as possible for
reviewers to inspect, and make sure we give more back to the community than we
take from it.

I have seen a counterexample, no names mentioned. Someone spun up an AI and
opened random PRs across every module: a bit of Clang, a bit of LLVM, a bit of
MLIR, a bit of LLD, PRs everywhere. You can tell right away this person is
just messing around. They probably spent little time, while reviewers had to
spend real time checking whether the code was correct and whether the reasoning
held up. I think that is irresponsible.[^fn:3]


## From Claiming an Issue to Opening a PR {#from-claiming-an-issue-to-opening-a-pr}

After you pick your first issue, you can leave a comment on it: "If no one is
currently working on this, I would like to work on this issue."

Once you claim it, try to open a PR within a reasonable window, roughly 1 to 3
weeks, or a month at most.

If you find you cannot finish in a short time, post an update in the issue with
what you have found so far. The simplest version:

-   The error message reported in the issue can be reproduced.
-   I suspect the problem is in this area, and this is what debugging turned up.
-   I already have a fix in mind and am working on it.

That way, even if it drags on, people know you are still active on it.

When you feel ready, open the pull request. One thing to note: LLVM's default
workflow squashes each PR into a single commit, so your PR description becomes
the actual commit message.[^fn:4] Writing a clear commit message is a big part of
working with reviewers. It should walk them through your fix, show that the
change follows LLVM's conventions, and give them confidence that the logic is
sound.

Basic communication etiquette does not need a special mention. But one practical
tip: if the files you are modifying were written by a certain person, or you are
fixing a bug from a recent change, and that person was not automatically added
as a reviewer, you can ping them with `@` to ask for a review, or ask an
existing LLVM member to add them to the reviewer list.

After the review is approved, someone with commit access also needs to merge the
pull request for you.

After landing several PRs and building trust, you can request LLVM commit access
(membership). They process requests in batches, with a hard minimum of three
merged PRs; if you do not feel very confident yet, it is also fine to land a few
more before requesting.[^fn:5]

Getting membership is not the end. With membership, you can assign things to
yourself and merge your own requests, but it is just the beginning.


## Why I Avoid AI One-Shots {#why-i-avoid-ai-one-shots}

If you really want to train yourself, try not to let AI tools one-shot the
problem for you. The thing we want most is learning. Learning and getting
stronger means walking through those detours and potholes yourself.

I read the surrounding code. Not understanding it on the first or second pass is
fine; do more iterations. Over time, I get faster at locating where the bug
comes from, and then I stop and think: what should the reasonable behavior be,
in theory?

Some fixes need to be solved at the source, not by writing an `if` where the
crash happens and returning an error. Patching a leak at the back end does not
help when everything else upstream is already flooding.

Once I have located the problem and know the expected behavior, I make myself
come up with two or three different fixes, to train my problem-solving ability
and technical judgment. Because when some conditions differ just a little, the
fix can be completely different. For example, erasing from a `vector` via an `iterator` looks very different
depending on whether a `pass` removes only one element or potentially multiple
ones; in the second case, iterator invalidation changes the whole approach.
Small details like this also need practice.

At work, sometimes we have to deliver fast and ship a lot of production stuff
quickly, so we lean heavily on AI and established frameworks to generate code we
can verify quickly and trust. Only after hours do you get to do
these things that look counterproductive: looking here and there, poking around,
stepping into many potholes, wasting several weeks, and finally fixing a
complete bug, solving it at the root.


## Practice and Learning Are Two Different Things {#practice-and-learning-are-two-different-things}

I recently started running training, and I heard someone online say: "Slow down.
Really slow down, and you will actually be faster." I think that makes a lot of
sense.

The same simple movement, the first time, the second time, the third time, each
repetition feels a bit different, and you see details you did not notice before:
which muscle is unusually tight, or whether your posture is aligned.

Programming is the same. Practice and learning are two different things.
Learning looks fast, but actually, real understanding takes a very, very large
number of repetitions. This is my personal experience, because I am not a
particularly clever person.

When I am completely stuck, I grab a pen and paper to draw out the structures
and dependencies. Most of the time I just sit there feeling dumb =), unable to
grasp the problem, come up with a fix, or even recall the first principles
behind it, trying three or four angles until it starts to click. That is also
why I would rather spend three weeks on one bug than send ten PRs in a day.

So I try to cherish the time I spend writing code. Sometimes I am very grateful
for my job. I do not know why, I just am.


## Closing: Let's Write Compilers Together {#closing-let-s-write-compilers-together}

Some very fundamental MLIR primitives still have quite a few bugs, issues that
need to be solved at the core of MLIR. But there are few people sending
PRs, and few reviewers.

So the more people come write compilers together, the better.

Slow down. Really slow down, and you will actually be faster.

---

<br>

**Footnotes**

[^fn:1]: [LLVM Coding Standards](https://llvm.org/docs/CodingStandards.html) and [LLVM Programmer's Manual](https://llvm.org/docs/ProgrammersManual.html). I still keep both open when writing LLVM C++: the Coding Standards lay out style and naming rules, and the Programmer's Manual covers core helpers like `isa<>`, `cast<>`, `SmallVector`, and `DenseMap`.
[^fn:2]: [MLIR Operation Definition Specification (ODS)](https://mlir.llvm.org/docs/DefiningDialects/Operations/). Where `OpBase.td`, `Pred` and `CPred` constraints, generated verifiers, and `assemblyFormat` are documented.
[^fn:3]: [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html). The project's actual rule on this: a human has to stay in the loop, read and own every line submitted, and avoid "extractive contributions" that burn reviewer time.
[^fn:4]: [LLVM GitHub User Guide](https://llvm.org/docs/GitHub.html). LLVM uses GitHub's "Squash and merge" workflow, so the PR title and description become the final commit message on `main`.
[^fn:5]: [LLVM Developer Policy: Obtaining Commit Access](https://llvm.org/docs/DeveloperPolicy.html#obtaining-commit-access). Requires at least three merged PRs and approval from two existing LLVM contributors on the request issue.
