---
layout: research
title: "Cloud Resource Management"
authors:
  - name: "Saurabh Ravindra Deochake"
    affiliation: "Twitter, Inc."
date_published: "2024-01-18"
date_modified: "2024-01-18"
publisher: "USPTO"
publisher_url: "https://patents.google.com/patent/US20240020605A1/en"
venue: "US Patent Application Publication US20240020605A1"
venue_type: "patent"
pages: "NA"
bibtex_file: "/assets/bibliography/cloud-resource-management-patent.bib"
abstract: >
  Methods, systems, and apparatus, including computer programs encoded on computer storage media, for managing cloud resources. One of the methods includes determining a computer resource to acquire from a cloud system for a first service, and first data comprising (i) a first time period within which to acquire the computer resource and (ii) a first urgency of the computer resource for the first service; posting, to a message queue, the first data; accessing, from the message queue, second data of a second agent comprising (i) a second time period within which to acquire the computer resource for a second service, and (ii) a second urgency of the computer resource for the second service; determining whether to withdraw a first request for the computer resource; responsive to determining not to withdraw the first request, determining an updated request; and upon acceptance of the updated request, acquiring the computer resource.
keywords:
  - cloud resource management
  - multi-agent systems
  - self-competition
  - message queue
  - patent
bibtex: |
  @patent{deochake2024cloud,
    title = {Cloud Resource Management},
    author = {Deochake, Saurabh Ravindra},
    assignee = {Twitter, Inc.},
    number = {US20240020605A1},
    application = {17/863,116},
    filed = {2022-07-12},
    published = {2024-01-18},
    publisher = {USPTO}
  }
---

## Abstract

Methods, systems, and apparatus, including computer programs encoded on computer storage media, for managing cloud resources. One of the methods includes determining a computer resource to acquire from a cloud system for a first service, and first data comprising (i) a first time period within which to acquire the computer resource and (ii) a first urgency of the computer resource for the first service; posting, to a message queue, the first data; accessing, from the message queue, second data of a second agent comprising (i) a second time period within which to acquire the computer resource for a second service, and (ii) a second urgency of the computer resource for the second service; determining whether to withdraw a first request for the computer resource; responsive to determining not to withdraw the first request, determining an updated request; and upon acceptance of the updated request, acquiring the computer resource.

## Research problem

An enterprise can have multiple computer-implemented agents, each assigned an infrastructure service, autonomously acquiring cloud resources. When multiple agents from the same entity request the same computer resource from the same cloud resource system, they self-compete, raising the overall cost for the entity.

## Key contributions

- A message-queue mechanism: each agent posts its own data — a time period within which to acquire the resource and an urgency value for its service — and accesses other participating agents' data from the queue.
- A decision rule using both agents' data to determine whether to withdraw a request or to determine an updated request, minimizing the overall cost for the entity.
- Posting of updated requests and updated resource-acquiring status data back to the message queue, so other participating agents can stop submitting requests, saving computational resources.
- Claimed advantages include minimizing or avoiding self-competition, reducing overall cost, and enabling faster acquisition of computer resources.

## Methodology

The patent describes methods, systems, and apparatus (including computer programs on computer storage media) with an Alliance Engine, Alliance Sentry, Alliance Registrar, and a message queue shared among participating agents. Each agent determines a resource, posts its time-period and urgency data, reads other agents' data, decides whether to withdraw or update its request, and acquires the resource upon acceptance of the updated request.

## Evaluation and findings

This is a patent application publication (filed July 12, 2022; published January 18, 2024; application 17/863,116), not a journal or conference paper, and it reports no quantitative experimental evaluation. Its stated advantages are qualitative: minimized self-competition, reduced overall cost, and faster acquisition of computer resources.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The patent does not list public source code or datasets.
