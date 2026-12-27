---
layout: research
title: "Identity and Access Management Framework for Multi-tenant Resources in Hybrid Cloud Computing"
authors:
  - name: "Saurabh Deochake"
    affiliation: "Twitter, USA"
  - name: "Vrushali Channapattan"
    affiliation: "Twitter, USA"
date_published: "2022-08-23"
date_modified: "2022-08-23"
doi: "10.1145/3538969.3544896"
publisher: "ACM"
publisher_url: "https://dl.acm.org/doi/10.1145/3538969.3544896"
venue: "Proceedings of the 17th International Conference on Availability, Reliability and Security"
venue_type: "conference"
pages: "1-8"
bibtex_file: "/assets/bibliography/identity-access-management.bib"
abstract: >
  While more organizations have been trying to move their infrastructure to the cloud in recent years, there have been significant challenges in the identity management in the hybrid cloud. This paper showcases a novel identity and access management framework for shared resources in a multi-tenant hybrid cloud environment that implements \"mirror\" identities of on-premise identities in the cloud. Following the best security practices, the framework ensures that only rightful users can use their mirror identities in the cloud. Furthermore, the paper also proposes a technique in scaling the framework to accommodate large-scale enterprises that provides a comprehensive and scalable solution for enterprises to implement identity and access control in their hybrid cloud infrastructure. Although the paper focuses on implementing the framework in Google Cloud Platform, it can be easily applied to any major public cloud platform.
keywords:
  - cloud computing
  - identity and access management
  - security
  - access control
  - hybrid cloud computing
  - big data
bibtex: |
  @inproceedings{deochake2022identity,
    title = {Identity and Access Management Framework for Multi-tenant Resources in Hybrid Cloud Computing},
    author = {Deochake, Saurabh and Channapattan, Vrushali},
    booktitle = {Proceedings of the 17th International Conference on Availability, Reliability and Security},
    pages = {1--8},
    year = {2022},
    month = aug,
    doi = {10.1145/3538969.3544896},
    publisher = {ACM}
  }
---

## Abstract

While more organizations have been trying to move their infrastructure to the cloud in recent years, there have been significant challenges in the identity management in the hybrid cloud. This paper showcases a novel identity and access management framework for shared resources in a multi-tenant hybrid cloud environment that implements “mirror” identities of on-premise identities in the cloud. Following the best security practices, the framework ensures that only rightful users can use their mirror identities in the cloud. Furthermore, the paper also proposes a technique in scaling the framework to accommodate large-scale enterprises that provides a comprehensive and scalable solution for enterprises to implement identity and access control in their hybrid cloud infrastructure. Although the paper focuses on implementing the framework in Google Cloud Platform, it can be easily applied to any major public cloud platform.

## Research problem

The paper addresses identity and access management for multi-tenant data processing in a hybrid cloud. Twitter's on-premise data-processing infrastructure used LDAP and UNIX identities, while Google Cloud Platform (GCP) uses its own identity types. A shared administrator identity would simplify job execution, but it would also weaken attribution and least-privilege access: several jobs would appear under one account, and that account could access data beyond what a particular job required. The proposed framework therefore follows the AAA pattern—authentication, authorization, and auditing—and assigns each user an individual mirror identity in GCP.

## Key contributions

- The paper defines a mirror service account as a 1:1 mapping from an on-premise LDAP or UNIX identity to a GCP service account.
- It uses the `mirror-account-users` LDAP group as the source of truth for provisioning mirror identities through the Account Creator service.
- It restricts access to mirror-identity secret keys, stores key files in a Vault, and rotates keys while keeping the previous key valid during the changeover.
- It replaces a shared administrator identity with individual mirror identities for data-processing jobs and uses reader groups for read-only access to other users' data.
- It proposes partitioning mirror service accounts across multiple GCP projects under the same folder to address per-project service-account limits.

## Methodology

The paper presents a design and implementation case study based on Twitter's Partly Cloudy project. It compares on-premise LDAP/UNIX identity management with GCP identity management, describes the mirror-identity framework and its Account Creator, Onboarder, and Vault components, and illustrates the design with a multi-tenant data-processing use case. The use case involves Hadoop clusters and the migration of more than 300 PB of data from on-premise HDFS storage to Google Cloud Storage. The paper does not report a controlled experiment or quantitative performance evaluation.

## Use case and findings

The reported evidence is an implementation use case rather than a controlled experiment. In the example, the headless user `posts-analyze` joins the mirror group and receives `posts-analyze-mirror@service-accounts-project.iam.gserviceaccount.com` together with a corresponding GCS bucket. Data-processing jobs run as the user's mirror identity, and their actions are logged. The paper also identifies a scaling boundary: a single central project can reach GCP's per-project service-account limit. Partitioning mirror accounts by organizational function, such as development or IT, is presented as future work.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper does not list public source code or datasets.
