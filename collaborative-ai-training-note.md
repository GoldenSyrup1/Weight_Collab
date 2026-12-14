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
  bandwidth tax of constant synchronization. **Decoupled DiLoCo** (Apr 2026,
  arXiv:2604.21428) goes further and breaks the synchronous lock-step
  barrier itself -- partitions compute across independent "learners" that
  tolerate node failure without stalling the whole run, matching
  conventional training's benchmarked performance on Gemma 4 while
  maintaining much higher "goodput" under hardware failure. That's a
  separate advance from the original bandwidth-compression result, worth
  not conflating: DiLoCo solves communication volume, Decoupled DiLoCo
  solves the synchronous-barrier/fault-tolerance problem.
- **PowerSGD / signSGD**: compress gradients 100-1000x (low-rank
  approximation, or just the sign) with convergence holding up.
- **LoRA**: train a small low-rank delta instead of full weights -- the
  actual unit of exchange shrinks from "the model" to "a few million numbers."
- **Petals, Prime Intellect, Pluralis, Flower Labs, Berkeley Compute**: live
  decentralized-training efforts, not just papers. Pluralis's **Agora**
  system ran Pluralis-8B (8.6B params, 500B+ tokens) across heterogeneous,
  individually-owned, internet-connected GPUs at 63% of a centralized H100
  baseline's efficiency, converging within a small margin of a centralized
  reference run (arXiv:2607.13332). Worth noting this is stronger evidence
  than the "trusted collaborators" framing below needs: Agora is explicitly
  built for permissionless, adversarial networks ("Protocol Learning"), not
  just a trusted group -- the communication-efficiency result holds even in
  the harder case.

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

1. **Heuristic parameter-space merging** (TIES-Merging, arXiv:2306.01708;
   DARE) -- already shipped, cheapest option today. Trims low-magnitude
   deltas, resolves sign conflicts between contributors, merges only the
   aligned values. The gap: it's semantically blind. It resolves a sign
   conflict between "this contributor's update helps task A" and "this
   contributor's update undermines task B" exactly the same way it resolves
   pure noise -- there's no notion of what a parameter *means*, only whether
   its sign agrees with the others. This is the existing baseline the rest
   of this list is trying to improve on, not a reason to skip straight to
   interpretability.
2. **Behavioral diffing** -- run both models against a large structured
   prompt battery, surface *where* outputs diverge, ranked by how much the
   divergence matters. Crude, works today, black-box.
3. **Influence functions** -- trace a specific output back to which training
   examples in the delta caused it. Closer to `git blame` than `git diff`:
   assigns responsibility for a behavior to a contributor, which is what you
   actually need to accept or revert one piece of a merge without discarding
   the whole thing.
4. **Feature-space diffing** -- using interpretability tools (sparse
   autoencoders, feature circuits) to express "this update strengthened
   concept X, weakened concept Y" instead of a parameter-space diff nobody
   can read. Less immature than it first looks: OpenAI's Dec 2025 SAE
   latent-attribution work and the Apr 2026 "Feature Superposition
   Geometry" paper (arXiv:2605.00842) both use plain SAE diffing -- not
   joint crosscoders -- to localize emergent misalignment to specific
   features after fine-tuning. Crosscoders proper (a shared dictionary
   across base and fine-tuned models, Lindsey et al. 2024) are demonstrated
   on general model-diffing and cross-checkpoint feature tracking, not yet
   on this specific failure mode -- worth not conflating the two techniques
   when citing this as evidence. Still expensive and not merge-review
   tooling, but closer to shippable than "isolated papers" suggests.

None of these are assembled into a merge-review tool chain. The heuristic
merging methods ship today but ignore semantics; the rest are each a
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
  of a real fine-tune, not a toy model? Partial answer: a crosscoder/SAE
  dictionary trained once on base+fine-tune activation pairs can encode new
  merge candidates afterward without retraining, amortizing cost across
  merges. But that initial dictionary still needs a real activation-
  collection pass over representative data -- "cheap at inference time"
  isn't "free up front," and nobody's published the actual cost at
  real-fine-tune scale.
- Does influence-function attribution hold up when the "contributors" are
  independent LoRA deltas rather than individual training examples in one
  run? Still open. Activation patching / per-adapter causal tracing can
  identify which adapter's delta drove a specific output, which is useful
  but answers a narrower question ("who caused this one behavior") than
  whether influence-function attribution generalizes to this setting.
- Is there a minimum trust/familiarity threshold below which even a good
  diff tool can't substitute for just not merging?
