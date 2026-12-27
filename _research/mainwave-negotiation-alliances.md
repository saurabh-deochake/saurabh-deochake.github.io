---
layout: research
title: "MAINWAVE: Multi Agents and Issues Negotiation for Web using Alliance Virtual Engine"
authors:
  - name: "Debajyoti Mukhopadhyay"
    affiliation: "Maharashtra Institute of Technology, Pune, India"
  - name: "Saurabh Deochake"
    affiliation: "Maharashtra Institute of Technology, Pune, India"
  - name: "Shashank Kanth"
    affiliation: "Maharashtra Institute of Technology, Pune, India"
  - name: "Subhadip Chakraborty"
    affiliation: "Maharashtra Institute of Technology, Pune, India"
  - name: "Suresh Sarode"
    affiliation: "Maharashtra Institute of Technology, Pune, India"
date_published: "2012-06-26"
date_modified: "2012-06-26"
arxiv_id: "1206.5884"
pdf_url: "https://arxiv.org/pdf/1206.5884"
pdf_rights_confirmed: true
venue: "arXiv preprint arXiv:1206.5884"
venue_type: "preprint"
pages: "NA"
bibtex_file: "/assets/bibliography/mainwave-negotiation-alliances.bib"
abstract: >
  This paper showcases an improved architecture for a complete negotiation system that permits multi-party multi-issue negotiation. The concepts of multithreading and concurrency have been utilized to perform parallel execution. The negotiation history has been implemented that stores all the records of the messages exchanged for every successful and rejected negotiation process and implements the concepts of artificial intelligence in determination of proper weights for a valid negotiation mechanism. The issues are arranged in a hierarchical pattern so as to simplify the representation and priorities are assigned to each issue, which amounts to its relative importance. There is refinement of utilities by consideration of the non-functional attributes. So as to avoid overloading of the system, a maximum number of parties are allowed to participate in the entire mechanism and if more parties arrive, they're put into a waiting queue in accordance to certain criteria such as the first come first serve or the relative priorities. This helps in fault tolerance. It also supports the formation of alliances among the various parties while carrying out a negotiation.
keywords:
  - concurrent programming
  - electronic commerce
  - multi-party multi-issue negotiation
  - alliances
  - negotiation history
bibtex: |
  @article{mukhopadhyay2012negotiation,
    title = {MAINWAVE: Multi Agents and Issues Negotiation for Web using Alliance Virtual Engine},
    author = {Mukhopadhyay, Debajyoti and Deochake, Saurabh and Kanth, Shashank and Chakraborty, Subhadip and Sarode, Suresh},
    journal = {arXiv preprint arXiv:1206.5884},
    year = {2012},
    archivePrefix = {arXiv},
    eprint = {1206.5884}
  }
---

## Abstract

This paper showcases an improved architecture for a complete negotiation system that permits multi-party multi-issue negotiation. The concepts of multithreading and concurrency have been utilized to perform parallel execution. The negotiation history has been implemented that stores all the records of the messages exchanged for every successful and rejected negotiation process and implements the concepts of artificial intelligence in determination of proper weights for a valid negotiation mechanism. The issues are arranged in a hierarchical pattern so as to simplify the representation and priorities are assigned to each issue, which amounts to its relative importance. There is refinement of utilities by consideration of the non-functional attributes. So as to avoid overloading of the system, a maximum number of parties are allowed to participate in the entire mechanism and if more parties arrive, they're put into a waiting queue in accordance to certain criteria such as the first come first serve or the relative priorities. This helps in fault tolerance. It also supports the formation of alliances among the various parties while carrying out a negotiation.

## Research problem

Existing negotiation protocols had three shortcomings: they did not consider non-functional attributes, were restricted to single issues, and had no hierarchical representation of negotiation issues. The paper addresses multi-party, multi-issue negotiation over the web for B2B and B2C e-commerce, including alliance formation among parties with converging objectives.

## Key contributions

- MAINWAVE, a negotiation system with an advertisement repository, condition-checker, negotiation history, and Alliance Engine, supporting multi-party, multi-issue negotiation with concurrent, parallel execution via multi-threading.
- A negotiation history database storing all messages exchanged in successful and rejected negotiations, used for "learning by experience" to select weights for each issue.
- Alliance formation: agents set an allies parameter, the condition-checker finds potential allies, and the Alliance Engine coordinates negotiation over issue weights and cost sharing, creating a new agent to negotiate on behalf of the alliance.
- Fault tolerance through a waiting queue (first-come-first-served or priority-based) when the number of participating parties exceeds a threshold, and plug-ins for extensible mathematical and business logic.

## Methodology

The negotiation system matches advertisements by product id, checks for at least one buyer and one seller, and passes control to the agents. Each agent has a master coordinator creating a coordinator object per interacting agent, spawning a thread for each issue; rejected threads regenerate counter-offers from their utility functions. Utility is refined using non-functional attributes (actual cost, cost with margin, weight, updates, scope of protection), with per-issue weights for prioritization and a time-limit counter terminating negotiation when exceeded.

## Evaluation and findings

The paper is a model and architecture contribution; it reports no quantitative experimental evaluation. Its stated outcome is an improved negotiation model performing concurrent and parallel multi-party, multi-issue negotiation with alliance formation, modular plug-in extensibility, and fault tolerance via a waiting queue. Future work targets an autonomic negotiation system, behavioral classification of agents (conceder, linear, tough), and non-linear counter-offer progressions.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper does not list public source code or datasets.
