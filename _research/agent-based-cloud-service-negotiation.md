---
layout: research
title: "An Agent-based Cloud Service Negotiation in Hybrid Cloud Computing"
authors:
  - name: "Saurabh Deochake"
    affiliation: "Twitter, Inc., Boulder, CO, USA"
  - name: "Debajyoti Mukhopadhyay"
    affiliation: "WIDiCoReL Research Lab, University of Mumbai, India"
date_published: "2020-12-15"
date_modified: "2020-12-15"
doi: "10.1007/978-981-15-8289-9_55"
publisher: "Springer Singapore"
publisher_url: "https://link.springer.com/chapter/10.1007/978-981-15-8289-9_55"
venue: "ICT Systems and Sustainability: Proceedings of ICT4SD 2020, Volume 1"
venue_type: "conference"
pages: "563-572"
bibtex_file: "/assets/bibliography/agent-based-cloud-service-negotiation.bib"
pdf_url: "https://arxiv.org/pdf/2006.13109"
pdf_rights_confirmed: true
abstract: >
  With the advent of evolution of cloud computing, large organizations have been scaling the on-premise IT infrastructure to the cloud. Although this is a popular practice, it lacks comprehensive efforts to study the aspects of automated negotiation of resources among cloud customers and providers. This paper proposes a full-fledged framework for the multi-party, multi-issue negotiation system for cloud resources. It introduces a robust cloud marketplace system to buy and sell cloud resources. The Belief-Desire-Intention (BDI) model-based cloud customer and provider agents concurrently negotiate on multiple issues, pursuing a hybrid tactic of time and resource-based dynamic deadline algorithms to generate offers and counter-offers. The cloud marketplace-based system is further augmented with the assignment of behavior norm score and reputation index to the agents to establish trust among them.
keywords:
  - automated negotiation
  - intelligent systems
  - cloud computing
  - multi-agent systems
  - BDI
  - hybrid cloud
bibtex: |
  @incollection{deochake2020agent,
    title = {An Agent-based Cloud Service Negotiation in Hybrid Cloud Computing},
    author = {Deochake, Saurabh and Mukhopadhyay, Debajyoti},
    booktitle = {ICT Systems and Sustainability: Proceedings of ICT4SD 2020, Volume 1},
    pages = {563--572},
    year = {2020},
    publisher = {Springer Singapore},
    doi = {10.1007/978-981-15-8289-9_55}
  }
---

## Abstract

With the advent of evolution of cloud computing, large organizations have been scaling the on-premise IT infrastructure to the cloud. Although this is a popular practice, it lacks comprehensive efforts to study the aspects of automated negotiation of resources among cloud customers and providers. This paper proposes a full-fledged framework for the multi-party, multi-issue negotiation system for cloud resources. It introduces a robust cloud marketplace system to buy and sell cloud resources. The Belief-Desire-Intention (BDI) model-based cloud customer and provider agents concurrently negotiate on multiple issues, pursuing a hybrid tactic of time and resource-based dynamic deadline algorithms to generate offers and counter-offers. The cloud marketplace-based system is further augmented with the assignment of behavior norm score and reputation index to the agents to establish trust among them.

## Research problem

When an organization expands on-premise infrastructure into a hybrid cloud, it must negotiate cloud resources — price, memory, disk, operating-system image, and non-functional attributes such as service-level agreements — with multiple providers at once. The paper argues that most prior work negotiated only SLAs or with a pre-elected opponent, and that concurrent multi-party, multi-issue negotiation needs fine-grained control over which issues each agent values most, plus a mechanism to establish trust among agents.

## Key contributions

- A cloud marketplace framework for multi-party, multi-issue negotiation, with an Advertisement Repository, an Alliance Engine that match-makes agents on issues of mutual interest, and a Negotiation Engine that runs offer/counter-offer rounds under a time threshold.
- BDI-based cloud customer and provider agents whose beliefs, goals, and plans update each negotiation round, with per-issue weights that sum to one.
- A hybrid time- and resource-dependent deadline tactic for generating counter-offers, adapting to the opponent's concession rate (λ > 1, λ = 1, λ < 1).
- A Behavior Watchdog that assigns a Reputation Index (0 ≤ R ≤ 1) and a Behavior Norm index (B < 1 headstrong, B = 1 linear, B > 1 conceder) to establish trust among agents.

## Methodology

The paper presents a design and algorithmic model rather than an empirical evaluation. BDI agents submit issue weights, acceptable cost ranges, and a negotiation time threshold (tmin ≤ t ≤ tmax); utility is computed as U = Σ Ci Wi. Negotiation rounds proceed through acquire/counter/terminate decisions, with a Proxy Filter discarding out-of-space transactions and a Resource Monitor alerting an agent when a resource runs short, prompting more aggressive tactics. Counter-offers use a time-based function fi,a(tn) bounded by the threshold, with concessions applied near the time or resource threshold, whichever is smaller.

## Evaluation and findings

The paper is a model and architecture contribution; it reports no quantitative experimental evaluation. Its stated outcome is a marketplace-based automated negotiation system that lets an agent transact with a reputable set of agents and craft tactics with a hybrid time-resource deadline algorithm, paving the way toward automated scaling of on-premise infrastructure into the public cloud. Future work targets individual microservices negotiating autonomously and distributed learning in a multi-agent system.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper does not list public source code or datasets.
