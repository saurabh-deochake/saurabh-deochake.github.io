---
layout: research
title: "LEASH: Zero-Trust Containment for AI Agent Swarms"
authors:
  - name: "Saurabh Deochake"
    affiliation: "SentinelOne, Mountain View, CA, USA"
date_published: "2026-11-14"
date_modified: "2026-11-14"
doi: "10.1145/3847352.3848103"
publisher: "ACM"
publisher_url: "https://dl.acm.org/doi/10.1145/3847352.3848103"
venue: "Proceedings of the 19th ACM Workshop on Artificial Intelligence and Security"
venue_type: "conference"
pages: "233-244"
bibtex_file: "/assets/bibliography/leash.bib"
abstract: >
  Autonomous AI agents increasingly spawn sub-agent swarms that carry derived credentials to APIs, databases, and production infrastructure. When an operator kills a misbehaving orchestrator, its descendants keep exercising valid credentials for minutes to hours, since every deployed revocation mechanism needs network connectivity to a central authority, unavailable precisely when the network is degraded or adversarial. This paper presents LEASH — Liveness-Enforced Authorization for Swarm Hierarchies, which applies the zero-trust principle of continuous verification to a delegation hierarchy without a reachable authority. A parent emits a signed, epoch-indexed liveness beacon every Δh seconds, where Δh is the beacon interval, and each child staples a fresh beacon into every authentication proof, and the enforcement point checks freshness using only cached public keys and a local clock. Revocation happens by omission: when beacons stop, all descendants fail closed within a bounded zombie window Wz ≤ Wmax + Δh + ε, where Wmax is the maximum beacon age and ε is the clock skew. Immediate-parent verification at O(1) and full-chain verification at O(d), where d is the hierarchy depth, extend this bound against compromised intermediates. We evaluate LEASH with real GPT-4o-mini agent swarms: 0.71% tool-call overhead, cascading revocation across a 49-agent four-level hierarchy within bound, and 295× less credential-theft exposure versus OAuth 2.0. Under prompt injection that bypasses application-layer guardrails, LEASH denies every post-revocation tool call, since enforcement sits below the LLM.
keywords:
  - AI agent security
  - agentic AI
  - zero trust architecture
  - credential revocation
  - multi-agent systems
  - prompt injection
  - LLM safety
  - access control
  - kill switch
bibtex: |
  @inproceedings{deochake2026leash,
    title = {LEASH: Zero-Trust Containment for AI Agent Swarms},
    author = {Deochake, Saurabh},
    booktitle = {Proceedings of the 19th ACM Workshop on Artificial Intelligence and Security},
    pages = {233--244},
    year = {2026},
    month = nov,
    doi = {10.1145/3847352.3848103},
    publisher = {ACM}
  }
---

## Abstract

Autonomous AI agents increasingly spawn sub-agent swarms that carry derived credentials to APIs, databases, and production infrastructure. When an operator kills a misbehaving orchestrator, its descendants keep exercising valid credentials for minutes to hours, since every deployed revocation mechanism needs network connectivity to a central authority, unavailable precisely when the network is degraded or adversarial. This paper presents LEASH — Liveness-Enforced Authorization for Swarm Hierarchies, which applies the zero-trust principle of continuous verification to a delegation hierarchy without a reachable authority. A parent emits a signed, epoch-indexed liveness beacon every Δh seconds, where Δh is the beacon interval, and each child staples a fresh beacon into every authentication proof, and the enforcement point checks freshness using only cached public keys and a local clock. Revocation happens by omission: when beacons stop, all descendants fail closed within a bounded zombie window Wz ≤ Wmax + Δh + ε, where Wmax is the maximum beacon age and ε is the clock skew. Immediate-parent verification at O(1) and full-chain verification at O(d), where d is the hierarchy depth, extend this bound against compromised intermediates. We evaluate LEASH with real GPT-4o-mini agent swarms: 0.71% tool-call overhead, cascading revocation across a 49-agent four-level hierarchy within bound, and 295× less credential-theft exposure versus OAuth 2.0. Under prompt injection that bypasses application-layer guardrails, LEASH denies every post-revocation tool call, since enforcement sits below the LLM.

## Research problem

The paper addresses the “zombie agent” problem: when an operator stops an orchestrator, its sub-agents can continue using still-valid derived credentials for minutes to hours. Existing revocation mechanisms — OCSP, certificate revocation lists, W3C Bitstring Status Lists, and short-lived certificates — all require network connectivity to a central authority, which may be unavailable exactly when containment matters most. LEASH therefore turns revocation into a liveness condition: a parent emits a signed, epoch-indexed beacon, children staple a fresh beacon into every authentication proof, and the enforcement point checks freshness using only cached public keys and a local clock.

## Key contributions

- The paper formalizes the zombie-agent problem as a containment failure, using a Dolev–Yao threat model that distinguishes behavioral compromise (misalignment or operator-controlled shutdown) from cryptographic compromise (key exfiltration).
- It presents the LEASH protocol, with a two-sided freshness check, immediate-parent verification at O(1) and full-chain verification at O(d) for hierarchy depth d, and a child-bound Merkle variant for sound selective revocation.
- It proves a bounded-window guarantee (Wz ≤ Wmax + Δh + ε) and partition tolerance, and analyzes selective-revocation soundness and defense against a compromised intermediate.
- It evaluates LEASH on real GPT-4o-mini agent swarms and microbenchmarks, reporting 0.71% tool-call overhead, a 49-agent four-level cascade within bound, 295× less credential-theft exposure than OAuth 2.0, and zero post-revocation tool calls under prompt injection that bypasses guardrails.

## Methodology

LEASH uses standard cryptographic primitives — ECDSA, HMAC, SHA-256, and BIP-32 key derivation — and formalizes the protocol around a signed beacon, a child-bound credential, and a local freshness check. The paper proves three results: a bounded zombie window, partition tolerance, and selective-revocation soundness. Empirically, the authors implement LEASH in Python and Rust and evaluate it on GPT-4o-mini agent swarms performing file I/O, code review, SQL, and shell commands, plus protocol microbenchmarks. The recommended parameters are a beacon interval Δh of 10 seconds and a maximum beacon age Wmax of 30 seconds, giving a worst-case bound of 41 seconds at 1 second of clock skew.

## Evaluation and findings

The evaluation reports 0.71% end-to-end tool-call overhead (about 6.5 ms of authentication cost per tool call). In the zombie demonstration, five workers under an OAuth 2.0 bearer token executed 175 tool calls over 44.7 seconds, while under LEASH they executed 48 calls over 11.9 seconds, within a 20-second bound. A four-level, 49-agent hierarchy (1 root, 3 coordinators, 15 workers, 30 sub-workers) was denied within the 20-second bound at every level. Under a prompt injection that bypasses application-layer guardrails, the baseline guardrail completed 20 tool calls after revocation, whereas LEASH denied every post-revocation call. Credential-theft exposure was reduced by 295× relative to a one-hour OAuth 2.0 token. The paper notes limitations: the experiments run in a controlled, sandboxed setting with a local tool server acting as a single enforcement point, and the 295× figure assumes a one-hour token lifetime.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper's artifacts are publicly available at [Zenodo (DOI 10.5281/zenodo.22775673)](https://doi.org/10.5281/zenodo.22775673). They include a Rust reference implementation of key derivation, beacon generation, and VerifyAuth (with an actix-web PEP), a Python reference implementation of about 1,200 lines for LangChain-, CrewAI-, and OpenAI-SDK-style agents, 22 numbered experiment scripts (exp1–exp22) with raw JSON outputs, and a Rust criterion benchmark harness. A README maps each experiment number to the paper section and table/figure it produces. The paper states that no dataset, human-subject data, or proprietary model is involved; the only external dependency is API access to GPT-4o-mini.
