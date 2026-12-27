---
layout: research
title: "Cost Trade-offs of Reasoning and Non-Reasoning Large Language Models in Text-to-SQL"
authors:
  - name: "Saurabh Deochake"
  - name: "Debajyoti Mukhopadhyay"
date_published: "2026-05-01"
date_modified: "2026-05-01"
doi: "10.1109/icdew71238.2026.00036"
publisher: "IEEE"
publisher_url: "https://doi.org/10.1109/icdew71238.2026.00036"
arxiv_id: "2512.22364"
pdf_url: "https://arxiv.org/pdf/2512.22364"
pdf_rights_confirmed: true
venue: "2026 IEEE 42nd International Conference on Data Engineering Workshops (ICDEW)"
venue_type: "conference"
pages: "134-141"
bibtex_file: "/assets/bibliography/cost-trade-offs-text-to-sql.bib"
abstract: >
  While Text-to-SQL systems achieve high accuracy, existing efficiency metrics like the Valid Efficiency Score prioritize execution time, a metric we show is fundamentally decoupled from consumption-based cloud billing. This paper evaluates cloud query execution cost trade-offs between reasoning and non-reasoning Large Language Models by performing 180 Text-to-SQL query executions across six LLMs on Google BigQuery using the 230 GB StackOverflow dataset. Our analysis reveals that reasoning models process 44.5% fewer bytes than non-reasoning counterparts while maintaining equivalent correctness at 96.7% to 100%, and that execution time correlates weakly with query cost at r = 0.16, indicating that speed optimization does not imply cost efficiency. Non-reasoning models also exhibit extreme cost variance of up to 3.4×, producing outliers exceeding 36 GB per query, over 20× the best model's 1.8 GB average, due to missing partition filters and inefficient joins. We identify these prevalent inefficiency patterns and provide deployment guidelines to mitigate financial risks in cost-sensitive enterprise environments.
keywords:
  - Text-to-SQL
  - large language models
  - reasoning models
  - Google BigQuery
  - cloud cost
  - query optimization
bibtex: |
  @inproceedings{deochake2026texttosql,
    title = {Cost Trade-offs of Reasoning and Non-Reasoning Large Language Models in Text-to-SQL},
    author = {Deochake, Saurabh and Mukhopadhyay, Debajyoti},
    booktitle = {2026 IEEE 42nd International Conference on Data Engineering Workshops (ICDEW)},
    pages = {134--141},
    year = {2026},
    month = may,
    doi = {10.1109/icdew71238.2026.00036},
    publisher = {IEEE}
  }
---

## Abstract

While Text-to-SQL systems achieve high accuracy, existing efficiency metrics like the Valid Efficiency Score prioritize execution time, a metric we show is fundamentally decoupled from consumption-based cloud billing. This paper evaluates cloud query execution cost trade-offs between reasoning and non-reasoning Large Language Models by performing 180 Text-to-SQL query executions across six LLMs on Google BigQuery using the 230 GB StackOverflow dataset. Our analysis reveals that reasoning models process 44.5% fewer bytes than non-reasoning counterparts while maintaining equivalent correctness at 96.7% to 100%, and that execution time correlates weakly with query cost at r = 0.16, indicating that speed optimization does not imply cost efficiency. Non-reasoning models also exhibit extreme cost variance of up to 3.4×, producing outliers exceeding 36 GB per query, over 20× the best model's 1.8 GB average, due to missing partition filters and inefficient joins. We identify these prevalent inefficiency patterns and provide deployment guidelines to mitigate financial risks in cost-sensitive enterprise environments.

## Research problem

Text-to-SQL efficiency metrics prioritize execution time, but execution time is decoupled from consumption-based cloud billing. The paper asks whether reasoning models trade off correctness against query cost.

## Key contributions

- An empirical study of 180 Text-to-SQL query executions across six LLMs on Google BigQuery using the 230 GB StackOverflow dataset.
- Evidence that reasoning models process 44.5% fewer bytes than non-reasoning counterparts while maintaining equivalent correctness (96.7% to 100%).
- Identification of inefficiency patterns (missing partition filters, inefficient joins) and deployment guidelines for cost-sensitive enterprise environments.

## Methodology

The study performs 180 Text-to-SQL query executions across six LLMs on Google BigQuery against the 230 GB StackOverflow dataset, measuring bytes processed, correctness, execution time, and query cost.

## Evaluation and findings

Execution time correlates weakly with query cost (r = 0.16, R² = 0.026), so speed optimization does not imply cost efficiency. Reasoning models processed 44.5% fewer bytes on average than standard models (2,140 MB vs. 3,857 MB; p = 0.003, Cohen's d = 0.52), with the gap widening on complex queries (5,580 MB vs. 2,600 MB). The most efficient model, Opus 4.5 Thinking, averaged 1,789 MB per query versus 6,037 MB for the least efficient, GPT-5.1. Standard models show up to 3.4× cost variance, with outliers exceeding 36 GB per query versus a best-model average of 1.8 GB. The most common inefficiency was missing partition filters (up to 50% of applicable queries), followed by SELECT * and unintended cross joins. The paper notes limitations: a single platform (BigQuery) and one dataset (StackOverflow), a 30-query benchmark, single execution per model-query pair, and zero-shot prompting only.

## BibTeX

{% highlight bibtex %}
{{ page.bibtex }}
{% endhighlight %}

[Download the BibTeX file]({{ page.bibtex_file | relative_url }})

## Source code and datasets

The paper releases experimental data — the 30 benchmark questions, generated SQL queries, execution metrics, and the prompt template — at [Zenodo (DOI 10.5281/zenodo.18070764)](https://doi.org/10.5281/zenodo.18070764). The paper was also published as an IEEE conference paper: 2026 IEEE 42nd International Conference on Data Engineering Workshops (ICDEW), pp. 134–141, DOI [10.1109/icdew71238.2026.00036](https://doi.org/10.1109/icdew71238.2026.00036).
