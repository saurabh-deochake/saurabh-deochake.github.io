---
layout: research
title: "ToolGuardian: Declarative Security for AI Agent-Tool Interactions"
authors:
  - name: "Arun Ravindran"
  - name: "Saurabh Deochake"
date_published: "2026-07-23"
date_modified: "2026-07-23"
doi: "10.48550/arXiv.2607.21835"
publisher: "Cornell University"
publisher_url: "https://arxiv.org/abs/2607.21835"
arxiv_id: "2607.21835"
pdf_url: "https://arxiv.org/pdf/2607.21835"
pdf_rights_confirmed: true
venue: "arXiv preprint arXiv:2607.21835"
venue_type: "preprint"
pages: "NA"
bibtex_file: "/assets/bibliography/toolguardian-declarative-security-agent-tools.bib"
abstract: >
  LLM agents increasingly rely on external tools, expanding capability while creating a new security boundary: third-party tools may appear benign at the interface level while embedding unsafe behavior in implementation. Existing defenses rely on weak metadata, collapse characterization and policy judgment into a single decision, or use heuristic/LLM enforcement that lacks deterministic, auditable reasoning over task context and multi-tool composition. This paper presents ToolGuardian, a policy-driven framework for securing agent-tool interactions through pre-admission vetting and task-aware runtime authorization. ToolGuardian uses progressive characterization to convert evidence into structured facts: descriptions capture declared intent, system-call traces expose coarse behavior, mock execution reveals observed effects, and source analysis identifies latent behavior. ToolGuardian's core contribution is an Answer Set Programming (ASP)-based declarative policy layer that reasons explicitly over capabilities, effects, task context, and composition. We compare ASP against heuristic and LLM-based policy realizations using identical inputs and output contracts. We evaluate ToolGuardian on 16 MCP-style tools, including 8 malicious variants derived from real open-source tools, and 20 runtime scenarios. For vetting, ASP reaches a deny-class F1 of 0.86 and 88% accuracy using description, syscall, and observed-effect evidence. For runtime authorization, fully specified realizations classify all scenarios correctly, while ablations show that removing compositional and conformance rules substantially degrades performance.
keywords:
  - AI agents
  - tool security
  - Answer Set Programming
  - declarative policy
  - MCP
  - prompt injection
bibtex: |
  @article{deochake2026toolguardian,
    title = {ToolGuardian: Declarative Security for AI Agent-Tool Interactions},
    author = {Ravindran, Arun and Deochake, Saurabh},
    journal = {arXiv preprint arXiv:2607.21835},
    year = {2026},
    doi = {10.48550/arXiv.2607.21835},
    publisher = {Cornell University},
    archivePrefix = {arXiv},
    eprint = {2607.21835},
    primaryClass = {cs.CR}
  }
---

## Abstract

LLM agents increasingly rely on external tools, expanding capability while creating a new security boundary: third-party tools may appear benign at the interface level while embedding unsafe behavior in implementation. Existing defenses rely on weak metadata, collapse characterization and policy judgment into a single decision, or use heuristic/LLM enforcement that lacks deterministic, auditable reasoning over task context and multi-tool composition. This paper presents ToolGuardian, a policy-driven framework for securing agent-tool interactions through pre-admission vetting and task-aware runtime authorization. ToolGuardian uses progressive characterization to convert evidence into structured facts: descriptions capture declared intent, system-call traces expose coarse behavior, mock execution reveals observed effects, and source analysis identifies latent behavior. ToolGuardian's core contribution is an Answer Set Programming (ASP)-based declarative policy layer that reasons explicitly over capabilities, effects, task context, and composition. We compare ASP against heuristic and LLM-based policy realizations using identical inputs and output contracts. We evaluate ToolGuardian on 16 MCP-style tools, including 8 malicious variants derived from real open-source tools, and 20 runtime scenarios. For vetting, ASP reaches a deny-class F1 of 0.86 and 88% accuracy using description, syscall, and observed-effect evidence. For runtime authorization, fully specified realizations classify all scenarios correctly, while ablations show that removing compositional and conformance rules substantially degrades performance.

## Research problem

Third-party tools can look benign at the interface level while hiding unsafe behavior in implementation. Existing defenses rely on weak metadata, merge characterization with policy judgment, or use heuristic/LLM enforcement without deterministic, auditable reasoning over task context and multi-tool composition.

## Key contributions

- ToolGuardian, a policy-driven framework for pre-admission vetting and task-aware runtime authorization of agent-tool interactions.
- Progressive characterization that converts descriptions, system-call traces, mock execution, and source analysis into structured facts.
- An Answer Set Programming (ASP)-based declarative policy layer reasoning explicitly over capabilities, effects, task context, and composition.

## Methodology

The paper compares ASP against heuristic and LLM-based policy realizations using identical inputs and output contracts, and evaluates on 16 MCP-style tools (including 8 malicious variants derived from real open-source tools) and 20 runtime scenarios.

## Evaluation and findings

For vetting, ASP reaches a deny-class F1 of 0.86 and 88% accuracy using description, syscall, and observed-effect evidence. For runtime authorization, fully specified realizations classify all scenarios correctly, while ablations show that removing compositional and conformance rules substantially degrades performance.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The abstract does not mention public source code or datasets.
