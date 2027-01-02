# Research review archive

MohammadReza Halakoo · AI R&D Engineer

Public research notes adapted from my published LinkedIn reviews. These are brief engineering perspectives, not claims of authorship of the underlying papers. Research-reported findings and practical questions are distinguished; no independent replication is implied. Each entry points to the original review and its cited paper.

## Enterprise Text-to-SQL: evaluate business correctness beyond table selection

**Published on LinkedIn:** 2027-01-02

Mukesh Kumar Singh's ERP Text-to-SQL study (arXiv:2612.28376v1) combines expert-reviewed business vocabulary, sparse/dense retrieval, a structured intent contract, deterministic SQL compilation and a locally trained 3B model. Table 7 reports 92% exact table selection and 98% revision-filter correctness for the hosted comparison and local runs, on 50 held-out questions from the studied ERP domain. Local column overlap remained 75% and 73%, respectively; both runs suffered entropy collapse. These are reported benchmark measurements, not independently replicated business-answer accuracy or evidence of cross-module generalization.

My engineering takeaway: test result equivalence, required filters, read-only authorization and explicit abstention separately from syntactic validity. Compare the same held-out queries under matched policies and an independent verifier, with realistic schema ambiguity and column/filter mismatches. Do not equate exact table selection with a correct business answer or treat free-tier training as a general production cost guarantee.

[Original LinkedIn review](https://www.linkedin.com/feed/update/urn:li:activity:7545054274054160384/) · [Primary source, Table 7](https://arxiv.org/html/2612.28376v1)

## HarnessTax: measure the harness, not just the model

**Published on LinkedIn:** 2027-01-01

HarnessTax (arXiv:2612.05657v1) compares agent harnesses across eight models and four coding benchmarks. In the reported Claude Fable 5 Terminal-Bench 4.0 comparison, Claude Code used 2.1× the cost of Pi without a statistically detectable success difference. This is not proof of equivalence, a universal saving or an independent replication. A useful engineering follow-up is to ablate tool schemas and subagent routing separately while keeping the model, task set and independent verifier fixed; report success and cost per verified successful task together.

[Original LinkedIn review](https://www.linkedin.com/posts/mohammadreza-halakoo_agenticai-llmoptimization-harnessengineering-share-7544701755234607104-HxpU/) · [Primary source](https://arxiv.org/abs/2612.05657v1) · [Kaggle companion lab (synthetic CPU teaching exercise, not replication)](https://www.kaggle.com/code/asheghsadwarrior/harness-cost-per-verified-task-synthetic-lab)

## Adaptive FCCA: allocate the rank budget where it matters

**Published on LinkedIn:** 2026-12-31

Mishra, Qian, Post and Knill (arXiv:2609.29800v1) study task-calibrated adaptation matrices: they freeze the selected subspaces and train the smaller cores, then distribute rank under a shared parameter budget. Table 2 reports Persian FLEURS WER of 15.74% for AR-FCCA, compared with 16.20% for fixed FCCA and 16.16% for LoRA-8, while full fine-tuning remains lower at 14.20%. The Persian gain has no significance marker. An evaluation suitable for deployment would measure speaker-disjoint noisy and dialect cohorts, CER, peak VRAM and real-time factor along with WER. Parameter count alone does not measure end-to-end cost; this is a proposed test, not a reproduced result.

[Original LinkedIn review](https://www.linkedin.com/pulse/adaptive-fcca-can-whisper-learn-more-same-parameter-budget-halakoo-orlye/) · [Primary source](https://arxiv.org/abs/2609.29800v1)

## RepeatMem: distinguish retrieval relevance from evidence completeness

**Published on LinkedIn:** 2026-12-30

An and Kim (arXiv:2612.34253v1) build an auxiliary posting index at memory-write time and compile retrieval scope as Boolean operations over indexed keys. On three benchmarks and three memory systems, the authors report better top-ten recall in all nine configurations and improved complete-set coverage in eight. Appendix A.5 identifies a fixed-budget fusion failure that can eject evidence previously retrieved. A useful follow-up would preserve source IDs across ranking, evaluate complete-set recall as well as answer accuracy, and verify that scope expansion respects authorization and deletion boundaries. Timing and model-judge findings are study-specific, not independent production measurements.

[Original LinkedIn review](https://www.linkedin.com/pulse/when-retrieval-isnt-enough-repeatmem-scope-complete-agent-halakoo-701ue) · [Primary source](https://arxiv.org/abs/2612.34253v1)

## MemoraX: memory quality begins at write time

**Published on LinkedIn:** 2026-12-29

You et al. (arXiv:2612.37536v1) investigate dedicated memory writers based on Qwen3.5-9B. On three internal monitoring sets, the authors report a 52.1% decrease in serialized memory tokens for Efficient Writer relative to Quality Writer, alongside a 3.13-point drop in mean offline QA. The reported compression is not an end-to-end inference cost or latency measurement. For a controlled follow-up, hold retrieval and the answer model fixed; compare writer variants on critical-fact retention, source attribution, stale-record handling and tokens per successful answer. This is a proposed evaluation, not independent replication.

[Original LinkedIn review](https://www.linkedin.com/posts/mohammadreza-halakoo_agenticai-llmoptimization-memoryengineering-share-7542064878195245056-mdIi/) · [Primary source](https://arxiv.org/abs/2612.37536v1)

## Angle-Scheduled Muon: a fixed learning rate is not a fixed relative step

**Published on LinkedIn:** 2026-12-28

Huang et al., arXiv:2612.34357v1, specify the optimizer update-to-weight norm ratio independently of weight growth (Eq. 6–7). Their Table 1 FineWeb comparisons report mean validation NLL 3.2017 versus 3.1728 at 127M, and 3.0086 versus 2.8725 at 300M, over three seeds. Log matrix-level relative updates, model loss, elapsed time and peak memory under matched token, seed and hyperparameter budgets; larger-model performance remains an open question. These results are the authors’ measurements, not independent replication.

[Original LinkedIn review](https://www.linkedin.com/posts/mohammadreza-halakoo_llmoptimization-aiengineering-deeplearning-share-7543206804135116800-qFfB/) · [Primary source](https://arxiv.org/abs/2612.34357v1) · [Kaggle companion lab (synthetic CPU test, not replication)](https://www.kaggle.com/code/asheghsadwarrior/asm-relative-update-size-synthetic-lab)

## Skill Lock-In: a skill registry needs an exit policy

**Published on LinkedIn:** 2026-12-27

Proposed practical gate: pair comparable tasks under fixed model, budget and verifier; log both skill-assisted and control outcomes; use independent executable tests for safety-critical regressions, and route inconclusive candidates back to review. Cost per valid result is an additional engineering metric, not a claim evaluated by this paper. Keep provenance and a rollback link. In one controlled optimistic-feedback comparison, the authors report retirement of 16/18 deliberately harmful skills versus 2/18 by the count baseline. This is condition-specific; held-out gains were not established.

[Original LinkedIn review](https://www.linkedin.com/feed/update/urn:li:share:7542834100793921536/) · [Primary source](https://arxiv.org/abs/2612.38463v1) · [Kaggle companion lab (synthetic, native CPU run successful)](https://www.kaggle.com/code/asheghsadwarrior/paired-skill-audit-a-synthetic-teaching-lab)

## WebsiteBench: visual fidelity is not workflow correctness

**Published on LinkedIn:** 2026-12-26

This new preprint evaluates browser-only reconstruction of 70 full-stack websites with 46,916 hidden checks and a 16-hour per-task bound. Across the eight tested models, overall pass rates were 7.3–26.1%; the leading model passed 71.2% of single-request checks and 21.8% of browser workflow checks. These are reported results on a constrained benchmark, not independent replication or a universal ranking.

A practical release checklist: verify critical end-to-end journeys, authorization boundaries, persistent state, and recovery after partial failure; record pass/fail evidence separately from screenshots. Measure successful workflows, not just visual similarity.

[Original review](https://www.linkedin.com/feed/update/urn:li:share:7542535970164822016/) · [Primary source](https://arxiv.org/abs/2612.39766v1) · [Benchmark](https://website-bench.com/)

## QDA: checkpoint storage versus deployment quality

**Published on LinkedIn:** 2 days before 2026-12-26 (relative timestamp observed)

Compare storage with quality and latency; the reported 40% storage saving on GLM-5.3-Flash is not a VRAM or throughput measurement. Evaluate held-out accuracy, p95 latency and cost per valid answer.

[Original review](https://www.linkedin.com/feed/update/urn:li:share:7541493194543427585/) · [Primary source cited in review](https://arxiv.org/abs/2611.23388v1)

## When AI agents fail: the model or the harness?

**Published on LinkedIn:** 2026-12-23

Model rankings can change across harnesses in reported experiments. Hold tasks, budget and model constant and test valid completion, tokens per successful task, latency and recovery.

[Original review](https://www.linkedin.com/pulse/when-ai-agents-fail-model-harness-mohammadreza-halakoo-jszje/) · [Primary source cited in review](https://arxiv.org/abs/2610.32483v1)

## Open ASR Leaderboard: what should Persian Whisper actually measure?

**Published on LinkedIn:** 2026-12-22

Evaluate representative speech across utterances, long meetings, speakers and noise. Fine-tuning does not guarantee improvement. Use comparable WER/CER, speed and robust validation.

[Original review](https://www.linkedin.com/pulse/open-asr-leaderboard-what-should-persian-whisper-actually-halakoo-ngr8e/) · [Primary source cited in review](https://arxiv.org/abs/2510.06961v4) · [Kaggle companion lab (synthetic, unexecuted)](https://www.kaggle.com/code/asheghsadwarrior/persian-asr-evaluation-wer-and-cer-lab)

## ProAct: agentic lookahead in interactive environments

**Published on LinkedIn:** 2026-02-07

Grounded search trajectories and a Monte Carlo critic motivate multi-turn reinforcement learning. Broader real-world tool tasks need separate validation.

[Original review](https://www.linkedin.com/pulse/proact-agentic-lookahead-interactive-environments-halakoo-2tive/) · [Primary source cited in review](https://arxiv.org/abs/2602.05327)

## Spatia: spatially aware representations

**Published on LinkedIn:** 2025-12-27

Explicit geometric relationships can improve spatially sensitive tasks; measure overhead and generalization to unseen layouts before deployment.

[Original review](https://www.linkedin.com/pulse/spatia-learning-spatially-aware-representations-better-halakoo-pcp8e/) · [Primary source cited in review](https://arxiv.org/abs/2512.15716)

## DentalGPT: domain-specific multimodal reasoning

**Published on LinkedIn:** 2025-12-15

Reported specialist benchmark gains motivate further work, not clinical use. Clinical validation, human oversight and reproducibility remain important.

[Original review](https://www.linkedin.com/pulse/dentalgpt-can-domain-specific-mllms-finally-reason-like-halakoo-7tzie/) · [Primary source cited in review](https://arxiv.org/abs/2512.11558)

## DAComp: end-to-end data agents

**Published on LinkedIn:** 2025-12-09

Assess data engineering and analysis as a lifecycle, not just toy SQL. Verify pipeline integrity and metric correctness with human review.

[Original review](https://www.linkedin.com/pulse/dacomp-can-llm-data-agents-really-handle-end-to-end-halakoo-nrqje/) · [Primary source cited in review](https://arxiv.org/abs/2512.04324)

## Qwen3-VL: unified vision–language modeling

**Published on LinkedIn:** 2025-12-08

OCR, charts, images and video offer one modeling interface. Real deployment requires latency, hardware and reproduction evidence.

[Original review](https://www.linkedin.com/pulse/qwen3-vl-how-far-can-unified-visionlanguage-model-go-halakoo-gu5re/) · [Primary source cited in review](https://arxiv.org/pdf/2511.21631)

## PaperDebugger: in-editor LLM agents for academic writing

**Published on LinkedIn:** 2025-12-07

Multi-agent critique and literature tools can suggest auditable patches; early telemetry is not controlled quality evidence. Protect manuscript privacy.

[Original review](https://www.linkedin.com/pulse/paperdebugger-can-in-editor-llm-agents-finally-fix-academic-halakoo-mwy2e/) · [Primary source cited in review](https://arxiv.org/abs/2512.02589)

## Agent0-VL: self-checking vision–language agents

**Published on LinkedIn:** 2025-12-02

Solver–verifier loops use tools to ground checks and repair. Test tool reliability, latency, sandboxing and generalization beyond math-focused tasks.

[Original review](https://www.linkedin.com/pulse/agent0-vl-can-vision-language-agents-teach-themselves-halakoo-ytubf/) · [Primary source cited in review](https://arxiv.org/abs/2511.19900)

## Reuse and validation

- Use the original LinkedIn permalink as the deduplication key. Publish only after verifying the original post was public and author-owned.
- Include the paper/model source, a limitation, and a practical next experiment. Do not copy copyrighted paper text or employer data.
- For a reproducible notebook, provide self-contained public or synthetic inputs, transparent evaluation, expected outputs and dependencies; state whether execution was performed. No promotional-only notebook or vote requests.
- Maintain source links, corrections and dates. Research-review notes are not financial, medical or clinical advice.

[Portfolio](https://mohammadrezahalakoo.github.io/) · [Hugging Face](https://huggingface.co/MohammadReza-Halakoo) · [Kaggle](https://www.kaggle.com/asheghsadwarrior)
