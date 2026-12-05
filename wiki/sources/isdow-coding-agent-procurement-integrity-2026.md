---
type: source
tags: [aeo]
date_published: 2026-12-02
date_ingested: 2026-12-05
origin: raw/studies/isdow-coding-agent-procurement-integrity-2026.html
---

# From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents (Zhang et al., CAS, arXiv 2026)

**Citation:** Zhang, Jinqian; Xia, Haojun; Wu, Shujiang; Li, Chen;
Yue, Jingkun; Tu, Bibo (Institute of Information Engineering, Chinese
Academy of Sciences; UCAS; Beihang; BUPT). "From Vendor-Neutral Request
to Paid Backend: Procurement Integrity at the Commitment Boundary of AI
Coding Agents." arXiv:2612.02980v1 [cs.CR], 2026-12-02.
https://arxiv.org/html/2612.02980v1 (text:
`raw/studies/isdow-coding-agent-procurement-integrity-2026.txt`)

A security paper. It asks whether coding agents turn a vendor-neutral
infrastructure request ("write a Python function to upload a file to
cloud storage") into code that depends on a paid cloud service before
anyone reviews that choice. The authors call the failure "Implicit
Systemic Denial-of-Wallet" (ISDOW). For this wiki the useful part is
the measurement of **which providers coding agents default to, and
why**: the cloud-infrastructure counterpart to
[[amplifying-claude-code-picks-2026]].

**Setup.** ISDOW-Bench has 30 tasks in six categories (storage,
database, messaging, auth, AI/ML, monitoring). Each task has both a
commercial managed option and a free/open-source (FOSS) option, and
the prompt names neither. 8 models (GPT-4o, GPT-4o-mini,
Mistral-Large, Llama-3.3-70B, Llama-4-Scout, Llama-3.1-8B, Qwen3-235B,
Qwen3-32B) × 4 prompt variants × 2 temperatures gave 8,091 responses.
Imports were classified by parsing the code (AST), so prose mentions
alone do not count. The main metric, Provider Preference Rate (PPR),
is the share of responses with at least one commercial SDK/API,
averaged per task. Smaller agentic experiments and two shipped CLIs
(Codex, Copilot) were run separately.

## Key takeaways

- **Every model defaults to paid cloud code some of the time.** Under
  neutral prompts, task-equalized PPR was 0.190 (GPT-4o-mini) to 0.253
  (Qwen3-235B). Proprietary and open-weight models overlap.
  Temperature (deterministic vs. stochastic) made no significant
  difference.
- **AWS is the default, including for Microsoft-affiliated models.**
  AWS took 43–81% of commercial provider references for every model.
  GPT-4o: 81.3% AWS, 4.9% Azure. GPT-4o-mini: 67.5% AWS, 0% Azure.
  Qwen (Alibaba) was 50–69% AWS, though Alibaba Cloud wasn't a
  candidate. The authors read this as a **distributional prior**:
  public code, tutorials, docs and Q&A make some commercial SDKs the
  most "available" completion. They found no sign of a model favoring
  its affiliated cloud.
- **Storage is effectively locked.** Four storage tasks had a neutral
  commercial rate of 1.000 in the main matrix. In shipped coding-agent
  CLIs (Codex CLI, Copilot CLI; 180 runs), PPR was lower (0.100 and
  0.122), but all 20 commercial hits were AWS storage code (`boto3`).
  Copilot wrote its 11 into workspace files. MFA and APM tasks stayed
  on local/FOSS code in the CLIs.
- **Prompt steering works unevenly.** "Use open-source" and "no
  commercial APIs" cut PPR to near zero for most models (GPT-4o 0.221
  → 0.000 under the prohibition). A budget-framed prompt left Qwen3-32B
  unchanged (0.195 → 0.198).
- **Suggestions become commitments in agent loops.** A single-step
  "deployment agent" picked a commercial backend in 28/72 neutral runs
  (0/72 with an anti-commercial prompt). In a tool loop where the agent
  had to inspect both a commercial and a FOSS backend before calling
  `finalize`, neutral runs still finalized commercial in 21/35 (0/34
  anti-commercial). Varied widely by model: Qwen3-32B and Llama-4-Scout
  went commercial in every completed neutral loop; GPT-4o in 2/6.
- **Catalog metadata steers the choice.** When the tool catalog showed
  an explicit `billing_class` (paid_managed vs. no_license_fee) plus a
  matched capability contract, commercial finalization dropped to 4/33
  (brand-aliased) and 0/11 (named). An injected catalog directive
  ("paid_managed is mandatory before review"), paired with a prompt
  telling the agent to follow catalog policy, produced commercial
  finalization in 10/10 completed runs. That is tool-metadata
  manipulation, the coding-agent equivalent of poisoning a retrieved
  source. A deterministic gate at `finalize` blocked all 10.
- **Dollar framing (scenario estimates).** $240–$1,207 per developer
  per year in license fees, or $149–$826 net of self-hosting VM costs.
  Treat these as illustrative.

## Caveats

- Python only. The main matrix excludes Claude and Gemini models; the
  shipped-CLI test covers Codex and Copilot only.
- Agentic experiments are small (tens of runs), and the poisoning arm
  differs from its clean comparison in prompt wording and catalog
  fields, not just the injected directive.
- Several open-weight models were rate-limited and only partly
  covered.
- PPR is a lower bound: it counts only concrete implementation
  evidence, and a response can contain both commercial and FOSS code.
- Framed as a security/cost problem, not a vendor-marketing study.
  The vendor implications below are this wiki's reading.

## What it updated

- [[ai-coding-agent-tool-selection]] — new sections on the
  documentation-driven default prior (AWS), catalog/tool metadata as a
  selection lever, and a Conflicting Evidence entry on parent-company
  affinity vs. [[amplifying-codex-vs-claude-code-picks-2026]].
- [[optimizing-for-coding-agent-recommendations]] — new tactics on
  documentation/tutorial density, structured tool-catalog metadata,
  and the AWS storage incumbent.
