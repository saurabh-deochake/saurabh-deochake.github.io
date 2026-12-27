---
layout: research
title: "Smooth sailing: The resource hierarchy for adopting Google Cloud BigQuery across Twitter"
authors:
  - name: "Gary Steelman"
    affiliation: "Twitter, Inc."
  - name: "Saurabh Deochake"
    affiliation: "Twitter, Inc."
date_published: "2022-06-10"
date_modified: "2022-06-10"
publisher: "Google Cloud"
publisher_url: "https://cloud.google.com/blog/products/data-analytics/the-resource-hierarchy-for-adopting-google-cloud-bigquery-across-twitter"
venue: "Google Cloud Blog"
venue_type: "blog"
pages: "NA"
bibtex_file: "/assets/bibliography/smooth-sailing-bigquery-resource-hierarchy.bib"
abstract: >
  As part of an on-premises data warehousing migration to BigQuery, Twitter and Google Cloud teams created a Google Cloud resource hierarchy architecture that provides one-to-one mapping of the Hadoop Distributed File System (HDFS) to BigQuery. Designed for scalability and security, this architecture mirrors the HDFS/Google Cloud Storage (GCS) data layout structure and access controls and enables scalable compute adoption.
keywords:
  - BigQuery
  - Google Cloud
  - resource hierarchy
  - data warehousing
  - migration
  - identity and access management
bibtex: |
  @misc{steelman2022smooth,
    title = {Smooth sailing: The resource hierarchy for adopting Google Cloud BigQuery across Twitter},
    author = {Steelman, Gary and Deochake, Saurabh},
    journal = {Google Cloud Blog},
    year = {2022},
    howpublished = {https://cloud.google.com/blog/products/data-analytics/the-resource-hierarchy-for-adopting-google-cloud-bigquery-across-twitter}
  }
---

## Abstract

As part of an on-premises data warehousing migration to BigQuery, Twitter and Google Cloud teams created a Google Cloud resource hierarchy architecture that provides one-to-one mapping of the Hadoop Distributed File System (HDFS) to BigQuery. Designed for scalability and security, this architecture mirrors the HDFS/Google Cloud Storage (GCS) data layout structure and access controls and enables scalable compute adoption.

## Research problem

Twitter's on-premises data warehousing infrastructure, built on tools requiring a programming background with performance issues at scale, had siloed data and inconsistent access methods. In 2019 Twitter began migrating to a cloud-first, scalable data warehouse — BigQuery became generally available at Twitter in April 2021 — with two critical requirements: one-to-one mapping of the on-premises resource hierarchy to BigQuery, and a BigQuery setup mirroring Twitter's identity and access management (IAM) structure.

## Key contributions

- A two-type project hierarchy for BigQuery: storage projects that store only data, and compute projects where data-processing jobs run, with one-to-one dataset mapping by naming convention (user datasets split into human and non-human/service-account types; log datasets collocated with discovery views in a consolidated logs project).
- Self-service compute-project creation through an internal UI, which automatically creates a corresponding on-premises LDAP group and a Google group with mutual updates, binding the owning group and provisioning the project under Twitter's security controls.
- IAM for compute projects following the AAA principles of authentication, authorization, and auditing, with a system publishing service-account keys regularly.
- Use of Cloud Bigtable for real-time event processing (billions of events), reporting cost savings, higher aggregation accuracy, and stable low latency.

## Methodology

This is a case study of the migration, not a controlled experiment. Storage projects are provisioned automatically with Terraform, and dataset lifecycles (creation, modification, deletion) are managed ongoing. Compute projects are created self-service through an internal UI; the backend creates LDAP and Google groups, binds the owning group, and provisions the project via a Google Cloud admin service. The post reports that Twitter employees run millions of queries a month on almost an exabyte of data across tens of thousands of BigQuery tables.

## Use case and findings

The migration made BigQuery available to thousands of internal monthly active users and unlocked faster big data processing and machine learning experimentation. Google Cloud increased the GCP projects limit in a VPC-Service Control perimeter and improved UI usability and performance for accessing more than 1,000 datasets in one project. The authors note future work to make Bigtable datasets resilient to region failures.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The blog post does not list public source code or datasets.
