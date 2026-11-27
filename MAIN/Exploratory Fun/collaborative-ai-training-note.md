# Collaborative AI Training: Trust Solves Bandwidth, Not the Merge Problem

## The frame

Public discourse treats "AI needs giant centralized data centers" as a settled
physical fact. It's partly physics, partly a strategic choice being defended
as physics. Separating the two changes what's actually worth building.

## The resource picture (grounding numbers)

- Global data center electricity consumption: 447 TWh (2025) -> 565 TWh (2026),
  a 26% YoY rise. AI-optimized servers are ~31% of that in 2026 and projected
  to overtake conventional server consumption by 2027. (Gartner, 2026)
- AI-focused data center electricity use rose ~50% in 2025 alone. (IEA, 2026)
- Training GPT-3 directly consumed ~700,000 liters of freshwater for on-site
  cooling alone; cross-region siting alone can triple that figure. (Li et al.,
  "Making AI Less Thirsty", arXiv:2304.03271)
- Disclosed training run costs: GPT-4 ~$40M, Gemini Ultra ~$30M; frontier
  training cost has grown ~2.4x/year since 2016, trending toward $1B+ runs by
  2027. (Epoch AI, arXiv:2405.21015)

## Why centralization isn't purely a moat

There's a real physics reason, not just a strategic one: synchronous gradient
descent at frontier scale needs every GPU tightly synchronized every step,
and current industry analysis suggests even ~10 miles of physical separation
breaks that tight-sync assumption for the largest runs. That's the genuine
non-conspiratorial reason co-location has dominated.

But that constraint is specific to *synchronous, every-step* training
algorithms, and it's being actively engineered around:

- **DiLoCo** (DeepMind): workers train locally for hundreds of steps, sync
  only a lightweight aggregated update periodically. Removes most of the
  bandwidth tax of constant synchronization.
- **PowerSGD / signSGD**: compress gradients 100-1000x (low-rank
  approximation, or just the sign) with convergence holding up.
- **LoRA**: train a small low-rank delta instead of full weights -- the
  actual unit of exchange shrinks from "the model" to "a few million numbers."
- **Petals, Prime Intellect, Pluralis, Flower Labs, Berkeley Compute**: live
  decentralized-training efforts, not just papers. Pluralis has run
  distributed training of an 8B-parameter model across thousands of
  heterogeneous GPUs.

Among genuinely *trusted* collaborators (not an open, adversarial network),
nearly all of the DRAM/bandwidth/energy argument for a monolithic data center
evaporates. Compressed local training + infrequent sync is already close to
solved at the engineering level.

## What doesn't evaporate with trust

Two honestly-trained deltas, from two trusted collaborators working on
different data slices, can still **destructively interfere** when merged.
This is a geometry fact about the update directions in weight space, not a
trust fact about the people who produced them. Trust removes the need for
Byzantine-fault-tolerance and staking/slashing overhead (what Gensyn/Bittensor
build for adversarial networks) -- it does not remove the need to check
whether a merge actually composes.

## The actual gap: a git-diff equivalent for weight space

Current practice reviews a merge by running an eval suite and reading score
deltas -- equivalent to reviewing a code PR by checking only whether tests
still pass, with no diff view. The real missing tool sits between "a blob of
changed floats" (illegible) and "a benchmark score moved" (legible but
coarse). Candidate instruments, roughly in order of how buildable they are
today:

1. **Behavioral diffing** -- run both models against a large structured
   prompt battery, surface *where* outputs diverge, ranked by how much the
   divergence matters. Crude, works today, black-box.
2. **Influence functions** -- trace a specific output back to which training
   examples in the delta caused it. Closer to `git blame` than `git diff`:
   assigns responsibility for a behavior to a contributor, which is what you
   actually need to accept or revert one piece of a merge without discarding
   the whole thing.
3. **Feature-space diffing** -- using interpretability tools (sparse
   autoencoders, feature circuits) to express "this update strengthened
   concept X, weakened concept Y" instead of a parameter-space diff nobody
   can read. Immature, expensive, but the honest answer to what a legible
   weight diff actually looks like.

None of these are assembled into a merge-review tool chain. Each is a
research technique sitting in its own paper, not a product a human reviewer
can actually use the way they use `git diff` today.

## Why review stays human

Automating the merge decision defeats the point -- the entire reason trust
matters here is that *someone accountable* looks at what changed and decides,
the way code review works. The gap isn't "build an AI that approves merges
automatically," it's "build tooling that makes a weight-space change
legible enough for a human to actually do that job," which nobody has
shipped yet.

## Open questions, not yet resolved

- How much does a feature-space diff actually cost to compute at the scale
  of a real fine-tune, not a toy model?
- Does influence-function attribution hold up when the "contributors" are
  independent LoRA deltas rather than individual training examples in one
  run?
- Is there a minimum trust/familiarity threshold below which even a good
  diff tool can't substitute for just not merging?
