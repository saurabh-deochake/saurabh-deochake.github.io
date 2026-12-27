---
layout: research
title: "Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms"
authors:
  - name: "Saurabh Deochake"
date_published: "2026-05-20"
date_modified: "2026-05-20"
doi: "10.48550/arXiv.2605.20704"
publisher: "Cornell University"
publisher_url: "https://arxiv.org/abs/2605.20704"
arxiv_id: "2605.20704"
pdf_url: "https://arxiv.org/pdf/2605.20704"
pdf_rights_confirmed: true
venue: "arXiv preprint arXiv:2605.20704"
venue_type: "preprint"
pages: "NA"
bibtex_file: "/assets/bibliography/heartbeat-bound-hierarchical-credentials.bib"
abstract: >
  Autonomous AI agents that spawn sub-agent swarms create a safety gap: existing credential revocation mechanisms, OAuth 2.0 introspection, OCSP, and W3C Status Lists, require network connectivity to a central authority, leaving "zombie agents" executing privileged operations for minutes to hours after operator shutdown. We present Heartbeat-Bound Hierarchical Credentials (HBHC), a cryptographic protocol that binds credential validity to periodic parent liveness proofs. Verifiers enforce freshness using only a cached public key and local clock; no network round-trip is required. When heartbeat generation ceases, all descendant credentials become unusable within a deterministically bounded window Wz ≤ Wmax + Δh + ε, conditional on bounded clock skew and parent keys held in secure enclaves. Evaluation at the protocol layer and with real LLM-backed agent swarms (GPT-4o-mini) demonstrates a 90× reduction in the zombie window over OAuth 2.0, 0.26 ms full authentication in Rust, 18,000+ verifications per second under concurrent HTTP load, and stable per-verification latency from 10 to 10,000 agents. Real-agent experiments show 0.71% end-to-end overhead on tool calls, zero post-revocation tool calls under prompt injection that bypasses application-layer guardrails, and cascading revocation across a 49-agent four-level hierarchy within the theoretical bound.
keywords:
  - AI agent security
  - credential revocation
  - zero trust
  - heartbeat
  - hierarchical credentials
  - prompt injection
bibtex: |
  @article{deochake2026heartbeat,
    title = {Heartbeat-Bound Hierarchical Credentials: Cryptographic Revocation for AI Agent Swarms},
    author = {Deochake, Saurabh},
    journal = {arXiv preprint arXiv:2605.20704},
    year = {2026},
    doi = {10.48550/arXiv.2605.20704},
    publisher = {Cornell University},
    archivePrefix = {arXiv},
    eprint = {2605.20704},
    primaryClass = {cs.CR}
  }
---

## Abstract

Autonomous AI agents that spawn sub-agent swarms create a safety gap: existing credential revocation mechanisms, OAuth 2.0 introspection, OCSP, and W3C Status Lists, require network connectivity to a central authority, leaving "zombie agents" executing privileged operations for minutes to hours after operator shutdown. We present Heartbeat-Bound Hierarchical Credentials (HBHC), a cryptographic protocol that binds credential validity to periodic parent liveness proofs. Verifiers enforce freshness using only a cached public key and local clock; no network round-trip is required. When heartbeat generation ceases, all descendant credentials become unusable within a deterministically bounded window Wz ≤ Wmax + Δh + ε, conditional on bounded clock skew and parent keys held in secure enclaves. Evaluation at the protocol layer and with real LLM-backed agent swarms (GPT-4o-mini) demonstrates a 90× reduction in the zombie window over OAuth 2.0, 0.26 ms full authentication in Rust, 18,000+ verifications per second under concurrent HTTP load, and stable per-verification latency from 10 to 10,000 agents. Real-agent experiments show 0.71% end-to-end overhead on tool calls, zero post-revocation tool calls under prompt injection that bypasses application-layer guardrails, and cascading revocation across a 49-agent four-level hierarchy within the theoretical bound.

## Research problem

Existing revocation mechanisms (OAuth 2.0 introspection, OCSP, W3C Status Lists) need network connectivity to a central authority, so sub-agents can keep exercising privileged operations for minutes to hours after an operator shuts down their parent.

## Key contributions

- Heartbeat-Bound Hierarchical Credentials (HBHC), a protocol binding credential validity to periodic parent liveness proofs, with freshness enforced from a cached public key and local clock only.
- A deterministic bound on the zombie window: Wz ≤ Wmax + Δh + ε, conditional on bounded clock skew and parent keys in secure enclaves.
- Evaluation showing a 90× reduction in the zombie window over OAuth 2.0, 0.71% end-to-end tool-call overhead, zero post-revocation tool calls under prompt injection, and cascading revocation across a 49-agent four-level hierarchy.

## Methodology

The paper evaluates HBHC at the protocol layer and with real LLM-backed agent swarms (GPT-4o-mini), measuring authentication latency, verification throughput, and end-to-end tool-call overhead.

## Evaluation and findings

Full authentication takes 0.26 ms in Rust, with 18,000+ verifications per second under concurrent HTTP load and stable per-verification latency from 10 to 10,000 agents. Real-agent experiments show 0.71% overhead, zero post-revocation tool calls under prompt injection that bypasses guardrails, and cascading revocation across a 49-agent four-level hierarchy within the theoretical bound.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The abstract does not mention public source code or datasets.
