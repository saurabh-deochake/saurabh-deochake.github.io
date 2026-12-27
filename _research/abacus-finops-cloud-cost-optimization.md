---
layout: research
title: "ABACUS: A FinOps Service for Cloud Cost Optimization"
authors:
  - name: "Saurabh Deochake"
date_published: "2024-12-22"
date_modified: "2024-12-22"
doi: "10.48550/arXiv.2501.14753"
publisher: "Cornell University"
publisher_url: "https://arxiv.org/abs/2501.14753"
arxiv_id: "2501.14753"
pdf_url: "https://arxiv.org/pdf/2501.14753"
pdf_rights_confirmed: true
venue: "arXiv preprint arXiv:2501.14753"
venue_type: "preprint"
pages: "NA"
bibtex_file: "/assets/bibliography/abacus-finops-cloud-cost-optimization.bib"
abstract: >
  In recent years, as more enterprises have moved their infrastructure to the cloud, significant challenges have emerged in achieving holistic cloud spend visibility and cost optimization. FinOps practices provide a way for enterprises to achieve these business goals by optimizing cloud costs and bringing accountability to cloud spend. This paper presents ABACUS — Automated Budget Analysis and Cloud Usage Surveillance, a FinOps solution for optimizing cloud costs by setting budgets, enforcing those budgets through blocking new deployments, and alerting appropriate teams if spending breaches a budget threshold. ABACUS also leverages best practices like Infrastructure-as-Code to alert engineering teams of the expected cost of deployment before resources are deployed in the cloud. Finally, future research directions are proposed to advance the state of the art in this important field.
keywords:
  - FinOps
  - cloud cost optimization
  - budgets
  - Infrastructure-as-Code
  - cloud spend
bibtex: |
  @article{deochake2024abacus,
    title = {ABACUS: A FinOps Service for Cloud Cost Optimization},
    author = {Deochake, Saurabh},
    journal = {arXiv preprint arXiv:2501.14753},
    year = {2024},
    doi = {10.48550/arXiv.2501.14753},
    publisher = {Cornell University},
    archivePrefix = {arXiv},
    eprint = {2501.14753},
    primaryClass = {cs.CR}
  }
---

## Abstract

In recent years, as more enterprises have moved their infrastructure to the cloud, significant challenges have emerged in achieving holistic cloud spend visibility and cost optimization. FinOps practices provide a way for enterprises to achieve these business goals by optimizing cloud costs and bringing accountability to cloud spend. This paper presents ABACUS — Automated Budget Analysis and Cloud Usage Surveillance, a FinOps solution for optimizing cloud costs by setting budgets, enforcing those budgets through blocking new deployments, and alerting appropriate teams if spending breaches a budget threshold. ABACUS also leverages best practices like Infrastructure-as-Code to alert engineering teams of the expected cost of deployment before resources are deployed in the cloud. Finally, future research directions are proposed to advance the state of the art in this important field.

## Research problem

Enterprises moving to the cloud struggle to see holistic cloud spend and to optimize cost. The paper addresses budget setting, enforcement, and pre-deployment cost visibility.

## Key contributions

- ABACUS, a FinOps solution for cloud cost optimization that sets budgets, enforces them by blocking new deployments, and alerts teams when spending breaches a budget threshold.
- Use of Infrastructure-as-Code practices to alert engineering teams of expected deployment cost before resources are deployed.

## Methodology

The paper presents ABACUS as a FinOps service: budgets are set, enforced through deployment blocking, and monitored with alerts; Infrastructure-as-Code is used to surface expected cost before deployment.

## Evaluation and findings

The abstract presents ABACUS as a way to bring accountability to cloud spend through budget enforcement and pre-deployment cost alerts, and proposes future research directions. It does not report quantitative evaluation results in the abstract.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The abstract does not mention public source code or datasets.
