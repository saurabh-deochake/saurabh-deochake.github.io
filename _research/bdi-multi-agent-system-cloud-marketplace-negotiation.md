---
layout: research
title: "Belief-Desire-Intention (BDI) Multi-agent System for Cloud Marketplace Negotiation"
authors:
  - name: "Saurabh Deochake"
    affiliation: "Twitter, Inc., San Francisco, CA, USA"
date_published: "2022-12-13"
date_modified: "2022-12-13"
doi: "10.1007/978-3-031-20859-1_15"
publisher: "Springer Cham"
publisher_url: "https://link.springer.com/chapter/10.1007/978-3-031-20859-1_15"
venue: "International Symposium on Distributed Computing and Artificial Intelligence"
venue_type: "conference"
pages: "144-153"
bibtex_file: "/assets/bibliography/bdi-multi-agent-system-cloud-marketplace-negotiation.bib"
pdf_url: "https://arxiv.org/pdf/2206.08468"
pdf_rights_confirmed: true
abstract: >
  With the evolution of cloud computing, there has been a rise of large enterprises extending their infrastructure and workloads into the public cloud. This paper proposes a full-fledged framework for a Belief-Desire-Intention (BDI) multi-agent-based cloud marketplace system for cloud resources. Each party in the cloud marketplace system supports a BDI agent for autonomous decision making and negotiation to facilitate automated buying and selling of resources. Additionally, multiple BDI agents from an enterprise competing for the same cloud resource can consult with each other via Master Negotiation Clearing House to minimize the overall cost function for the enterprise while negotiating for a cloud resource. The cloud marketplace system is further augmented with assignments of behavior norm and reputation index to the agents to facilitate trust among them.
keywords:
  - intelligent systems
  - multi-agent systems
  - cloud computing
  - automated negotiation
  - BDI agents
bibtex: |
  @inproceedings{deochake2022belief,
    title = {Belief-Desire-Intention (BDI) Multi-agent System for Cloud Marketplace Negotiation},
    author = {Deochake, Saurabh},
    booktitle = {International Symposium on Distributed Computing and Artificial Intelligence},
    pages = {144--153},
    year = {2022},
    doi = {10.1007/978-3-031-20859-1_15},
    publisher = {Springer Cham}
  }
---

## Abstract

With the evolution of cloud computing, there has been a rise of large enterprises extending their infrastructure and workloads into the public cloud. This paper proposes a full-fledged framework for a Belief-Desire-Intention (BDI) multi-agent-based cloud marketplace system for cloud resources. Each party in the cloud marketplace system supports a BDI agent for autonomous decision making and negotiation to facilitate automated buying and selling of resources. Additionally, multiple BDI agents from an enterprise competing for the same cloud resource can consult with each other via Master Negotiation Clearing House to minimize the overall cost function for the enterprise while negotiating for a cloud resource. The cloud marketplace system is further augmented with assignments of behavior norm and reputation index to the agents to facilitate trust among them.

## Research problem

Enterprises extending infrastructure into the public cloud need a cross-platform cloud marketplace, but bidding requires substantial human intervention: sending requests for quotes, finding the best price, predicting capital expenditure, and negotiating with sellers. The paper's earlier work assigned one agent per enterprise, which did not allow individual infrastructure services to scale vertically. This paper assigns a BDI agent to every infrastructure service, creating a multi-agent system in which agents from the same enterprise can compete with each other for the same resource, inflating the enterprise's overall cost.

## Key contributions

- A BDI multi-agent cloud marketplace architecture: Advertisement Repository, Alliance Engine, Negotiation Engine, and Behavior Watchdog, with each party supported by a BDI agent for autonomous decision-making and negotiation.
- Two new components for multi-agent coordination: Alliance Sentry, which detects self-competing alliances from the same enterprise, and the Master Negotiation Clearing House, a mailbox pool for distributed message passing among competing agents.
- A cooperation-threshold model combining cost delta, time threshold, and resource urgency (λi = Σ ci × µi × ti) to decide whether an agent behaves as headstrong, linear, or conceder, and a hybrid time-and-resource-dependent deadline tactic for generating offers and counter-offers.
- Behavior norm and reputation indices (0 ≤ R ≤ 1) assigned by the Behavior Watchdog to establish trust among agents.

## Methodology

The paper presents a design and algorithmic model. BDI agents maintain Beliefset, goals, and a Plan Library, updated each negotiation round, and assign per-issue weights summing to one. Alliance Sentry tracks requests for quotes and registers self-competing alliances; competing agents then share every negotiation transaction message through a mailbox with a shared ID, treating each message as new belief. A cooperation threshold value (0 ≤ λi ≤ 1) combines cost delta, time, and resource urgency from a Resource Monitor, and a hybrid deadline tactic adapts concessions to the opponent's behavior.

## Evaluation and findings

The paper is an architecture and model contribution; it reports no quantitative experimental evaluation. Its stated outcome is a BDI multi-agent system that lets each infrastructure service buy or sell cloud resources autonomously while coordination and cooperation among self-competing agents minimize the enterprise's overall cost function. Future work targets the third multi-agent aspect — negotiation among self-competing agents themselves — and a Law-Governed Interaction protocol for multi-agent communication.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper does not list public source code or datasets.
