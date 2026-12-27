---
layout: research
title: "A Multi-Cloud Framework for Zero-Trust Workload Authentication"
authors:
  - name: "Saurabh Deochake"
  - name: "Ryan Murphy"
  - name: "Jeremiah Gearheart"
date_published: "2025-10-17"
date_modified: "2025-10-17"
doi: "10.48550/arXiv.2510.16067"
publisher: "Cornell University"
publisher_url: "https://arxiv.org/abs/2510.16067"
arxiv_id: "2510.16067"
pdf_url: "https://arxiv.org/pdf/2510.16067"
pdf_rights_confirmed: true
venue: "arXiv preprint arXiv:2510.16067"
venue_type: "preprint"
pages: "NA"
bibtex_file: "/assets/bibliography/multi-cloud-zero-trust-workload-authentication.bib"
abstract: >
  Static, long-lived credentials for workload authentication create untenable security risks that violate Zero-Trust principles. This paper presents a multi-cloud framework using Workload Identity Federation (WIF) and OpenID Connect (OIDC) for secretless authentication. Our approach uses cryptographically-verified, ephemeral tokens, allowing workloads to authenticate without persistent private keys and mitigating credential theft. We validate this framework in an enterprise-scale Kubernetes environment, which significantly reduces the attack surface. The model offers a unified solution to manage workload identities across disparate clouds, enabling future implementation of robust, attribute-based access control.
keywords:
  - zero trust
  - workload identity federation
  - OpenID Connect
  - secretless authentication
  - multi-cloud
  - Kubernetes
bibtex: |
  @article{deochake2025multi,
    title = {A Multi-Cloud Framework for Zero-Trust Workload Authentication},
    author = {Deochake, Saurabh and Murphy, Ryan and Gearheart, Jeremiah},
    journal = {arXiv preprint arXiv:2510.16067},
    year = {2025},
    doi = {10.48550/arXiv.2510.16067},
    publisher = {Cornell University},
    archivePrefix = {arXiv},
    eprint = {2510.16067},
    primaryClass = {cs.CR}
  }
---

## Abstract

Static, long-lived credentials for workload authentication create untenable security risks that violate Zero-Trust principles. This paper presents a multi-cloud framework using Workload Identity Federation (WIF) and OpenID Connect (OIDC) for secretless authentication. Our approach uses cryptographically-verified, ephemeral tokens, allowing workloads to authenticate without persistent private keys and mitigating credential theft. We validate this framework in an enterprise-scale Kubernetes environment, which significantly reduces the attack surface. The model offers a unified solution to manage workload identities across disparate clouds, enabling future implementation of robust, attribute-based access control.

## Research problem

Static, long-lived credentials for workload authentication create risks that violate zero-trust principles. The paper addresses secretless authentication across multiple clouds.

## Key contributions

- A multi-cloud framework using Workload Identity Federation (WIF) and OpenID Connect (OIDC) for secretless authentication.
- Cryptographically-verified, ephemeral tokens that let workloads authenticate without persistent private keys, mitigating credential theft.
- A unified model for managing workload identities across disparate clouds, enabling future attribute-based access control.

## Methodology

The framework is validated in an enterprise-scale Kubernetes environment.

## Evaluation and findings

The abstract reports that the framework significantly reduces the attack surface in an enterprise-scale Kubernetes environment. It does not report quantitative evaluation results in the abstract.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The abstract does not mention public source code or datasets.
