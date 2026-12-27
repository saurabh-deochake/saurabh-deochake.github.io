---
layout: research
title: "Bigbird: Exabyte-Scale Big Data Storage and Analytics Framework in Hybrid Cloud"
authors:
  - name: "Saurabh Deochake"
  - name: "Gary Steelman"
  - name: "Vrushali Channapattan"
date_published: "2023-01-01"
date_modified: "2023-01-01"
doi: "10.2139/ssrn.4330540"
publisher: "Elsevier BV"
publisher_url: "https://www.ssrn.com/abstract=4330540"
venue: "SSRN Electronic Journal"
venue_type: "journal"
pages: "NA"
bibtex_file: "/assets/bibliography/bigbird-exabyte-scale-big-data-storage-analytics.bib"
abstract: >
  Implementing big data storage at scale is a complex and arduous task that requires an advanced infrastructure. With the rise of public cloud computing, various big data management services can be readily leveraged. As a critical part of Twitter's "Project Partly Cloudy", the cold storage data and analytics systems are being moved to the public cloud. This paper showcases our approach in designing a scalable big data storage and analytics management framework using BigQuery in Google Cloud Platform while ensuring security, privacy, and data protection. The paper also discusses the limitations on the public cloud resources and how they can be effectively overcome when designing a big data storage and analytics solution at scale. Although the paper discusses the framework implementation in Google Cloud Platform, it can easily be applied to all major cloud providers.
keywords:
  - big data
  - hybrid cloud
  - Google BigQuery
  - storage
  - analytics
  - Twitter
bibtex: |
  @article{deochake4330540bigbird,
    title = {Bigbird: Exabyte-Scale Big Data Storage and Analytics Framework in Hybrid Cloud},
    author = {Deochake, Saurabh and Steelman, Gary and Channapattan, Vrushali},
    journal = {SSRN Electronic Journal},
    publisher = {Elsevier BV},
    year = {2023},
    doi = {10.2139/ssrn.4330540}
  }
---

## Abstract

Implementing big data storage at scale is a complex and arduous task that requires an advanced infrastructure. With the rise of public cloud computing, various big data management services can be readily leveraged. As a critical part of Twitter's "Project Partly Cloudy", the cold storage data and analytics systems are being moved to the public cloud. This paper showcases our approach in designing a scalable big data storage and analytics management framework using BigQuery in Google Cloud Platform while ensuring security, privacy, and data protection. The paper also discusses the limitations on the public cloud resources and how they can be effectively overcome when designing a big data storage and analytics solution at scale. Although the paper discusses the framework implementation in Google Cloud Platform, it can easily be applied to all major cloud providers.

*The SSRN record lists no abstract; the abstract above is from the arXiv version (2203.11472), whose title is "BigBird: Big Data Storage and Analytics at Scale in Hybrid Cloud".*

## Research problem

Big data storage at scale requires advanced infrastructure, and moving cold storage and analytics systems from on-premise to the public cloud (Twitter's Project Partly Cloudy) raises questions about scalability, security, privacy, data protection, and public-cloud resource limitations.

## Key contributions

- A scalable big data storage and analytics management framework using BigQuery in Google Cloud Platform, with security, privacy, and data protection.
- Discussion of public-cloud resource limitations and how they can be overcome when designing a big data storage and analytics solution at scale.

## Methodology

The paper presents a design for a scalable big data storage and analytics management framework implemented in Google Cloud Platform using BigQuery, as part of Twitter's Project Partly Cloudy.

## Evaluation and findings

The abstract reports that the framework is implemented in Google Cloud Platform but can be applied to all major cloud providers. It does not state quantitative evaluation results in the abstract.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The abstract does not mention public source code or datasets.
