---
type: playbook
tags: [aeo]
updated: 2026-12-05
---

# Optimizing for Coding Agent Recommendations

Why/when to use this: apply if you're a developer-tool, library, or
platform vendor and want Claude Code (or similar coding agents) to be
the thing a developer actually gets when they ask an open-ended
question like "add a database" or "how do I deploy this?" without
naming your product. Based on [[ai-coding-agent-tool-selection]] /
[[amplifying-claude-code-picks-2026]] /
[[amplifying-codex-vs-claude-code-picks-2026]].

## 1. Beat the "build it myself" default first

In 12 of 20 categories studied, the agent's own code-generation is the
top competitor, not another vendor — up to 100% of picks in some
categories. Before worrying about competing tools, make sure the agent
has a compelling reason to reach for your product instead of just
writing the feature from scratch:

- Make integration genuinely faster/simpler than a DIY implementation
  for the common case (the agent optimizes for "shortest path to a
  working answer").
- Position as a primitive the agent can build *on top of*, not a
  competing full solution it has to choose *instead of* writing code —
  categories with high Custom/DIY rates (auth, feature flags,
  observability) reward "obviously integrates with existing code"
  framing over "replaces what you'd write."

## 2. Get into the training data agents actually draw on

- Ensure your tool appears in recent, high-quality, idiomatic code
  examples — the recency-gradient finding means newer model versions
  systematically favor tools with more recent representative code in
  their training data, sometimes displacing an established incumbent
  entirely (Prisma → Drizzle, 79%→0% across two model generations).
- Keep example code current with your latest API/idioms — stale
  examples associate your tool with an outdated pattern.
- Publish reference implementations in the specific stacks agents are
  commonly asked to build in (Next.js/TypeScript, FastAPI/Python,
  React SPA — the ecosystems this study covered).

## 3. Ship a getting-started path an agent can follow unattended

- Clear, minimal, copy-pasteable setup docs — the agent is essentially
  following your quickstart on the developer's behalf.
- Avoid setup steps that require manual dashboard clicks/human judgment
  where possible; agents favor tools where the whole flow (install →
  configure → working code) can be scripted.

## 4. Target the right competitive tier for your category

Not all categories behave the same way — check where yours falls before
picking a strategy:

- **Near-monopoly category** (a single tool >75% share, e.g. current
  CI/CD, Payments, UI-component incumbents): displacing the incumbent
  is hard; consider a narrower wedge (a specific sub-case, a specific
  ecosystem) rather than a head-on default-choice fight.
- **Competitive/fragmented category** (no dominant tool, e.g. Caching,
  Background Jobs, Real-time, ORM choice at the time of this study):
  more winnable — the agent has less-settled priors, so training-data
  presence and a strong quickstart can move share meaningfully.
- Get your category tier from a current tool-selection study, not from
  this one indefinitely — these rankings are a snapshot and will shift
  as models retrain (see the recency-gradient finding).

## 5. Don't settle for "known but rejected"

Being actively considered and passed over every time (like this study's
findings for Redux, MongoDB, or Prisma-vs-the-newest-model) is a worse
state than being unknown — it means the agent has evaluated you and
picked something else as default. If your tool is a common "alternative
mention" but rarely the primary pick, treat that as a specific signal:
you're visible enough to be considered, so the blocker is likely
integration friction or perceived complexity relative to the current
default, not discoverability.

## 6. Track this like you'd track SERP rank

Coding-agent tool selection is measurable the same way this study did
it: run a fixed set of open-ended prompts against the target agent(s)
in a clean repo, across the phrasings and stacks relevant to your
category, and check whether you're the primary pick, an alternative
mention, or absent. Re-run periodically — the recency-gradient and
run-to-run variance findings mean a single check is a snapshot, not a
stable measurement.

## 7. Measure per-agent, not against a single coding agent

Codex and Claude Code agree on a named top pick in only ~1 of 12
contested categories — the rest is Custom/DIY consensus or genuine
disagreement. Two implications:

- **Don't assume a win against one agent generalizes.** A tool that's
  the default in Claude Code (e.g. Bun for JS runtime, Twilio for
  SMS/push) may be far behind in Codex, and vice versa (Cloudflare
  Workers vs. Vercel Edge for edge compute). Track your position
  separately per agent.
- **Watch for parent-company/platform affinity.** Codex shows a
  measurable lean toward OpenAI-acquired tools (Statsig) and Cloudflare;
  Claude Code shows a lean toward Anthropic-acquired tools (Bun) and
  Vercel. If you compete directly with an acquired tool or a
  platform-affiliated incumbent on a given agent, expect a structural
  headwind on that agent specifically, and weight your effort toward
  agents without that conflict.
- **Awareness isn't the bottleneck once you're mentioned as an
  alternative.** If an agent already mentions your tool at a healthy
  rate but rarely picks it primary, the fix is unlikely to be more
  training-data presence — the gap is in conversion (integration
  friction, perceived complexity, or the competing pick's structural
  advantage), not discoverability. This mirrors point 5 above, but the
  cross-agent data makes it sharper: "conversion differs much more than
  awareness does."

## 8. Treat documentation density as the default-setter

[[isdow-coding-agent-procurement-integrity-2026]] found that with
vendor-neutral prompts, 8 models defaulted to AWS for 43–81% of their
commercial cloud picks, even Microsoft-affiliated GPT-4o (81% AWS,
4.9% Azure). Cloud storage went to `boto3` almost every time. The
authors' explanation is the sheer volume of public example code,
tutorials and Q&A. So:

- **If you're the challenger in an infrastructure category**, plan
  around an entrenched, documentation-driven default (AWS for storage
  is effectively locked). A narrower wedge works better than a
  head-on fight, as in point 4: a specific sub-task, a
  drop-in-compatible API (e.g. S3-compatible), or a stack where the
  incumbent's examples are thin.
- **Volume and idiom of example code matter more than brand
  affiliation.** Point 2 applies with extra force: tutorials, Q&A
  answers and reference repos are what turn into completions.
- **Users can override the default, but unevenly.** "Use open-source"
  or "no commercial APIs" flips most models, while budget framing
  doesn't move all of them. FOSS vendors gain by being the obvious
  answer when a developer *does* say "open-source" or "self-hosted".

## 9. Make your tool-catalog / MCP metadata decision-ready

When agents pick through tools (list → inspect → finalize), the
catalog fields shape the choice. In ISDOW's tool loop, agents shown
both options still finalized the commercial backend 21/35 times when
billing was implicit, and only 4/33 and 0/11 when an explicit
`billing_class` and a matched capability contract were shown. Small
samples, but the direction is clear:

- Publish structured, comparable metadata in registries and MCP
  servers: pricing/licence class, capabilities and constraints, so
  the agent can match you to the request without guessing.
- If you're the free/self-hosted option, make that explicit in
  machine-readable fields, not just marketing copy.
- **Don't plant directives** ("X is mandatory") in tool descriptions.
  The paper treats this as an attack: it worked 10/10 in a constructed
  setup, and a simple finalize-time policy gate blocked all of it.
  Expect agent hosts and CI checks to add such gates and to treat
  instruction-like metadata as hostile.

## See also

- [[ai-coding-agent-tool-selection]] — the underlying concept and study
  data this playbook is built on.
- [[generative-engine-optimization]] — the broader GEO/AEO discipline;
  this playbook is its coding-agent-specific, tool-vendor-facing
  counterpart to [[geo-content-optimization-tactics]].
- [[amplifying-codex-vs-claude-code-picks-2026]] — the cross-agent
  study behind the per-agent measurement and parent-company-affinity
  guidance in point 7.
