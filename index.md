---
layout: default
title: Adam Bennett
---

## 👋 About Me

I am a **Senior RA** at the **Hong Kong Genome Institute**.

My work bridges biology and data science. I am currently working on projects related to genomic medicine.

[View my Publications](https://orcid.org/0000-0001-8307-327X) • [Connect on Threads](https://www.threads.com/@a.n.bennett) • [Follow on X](https://x.com/AdamNBennett)

---

## 🛠 Projects & Software

<div class="project-grid">
  <article class="project-card">
    <h3><a href="https://github.com/anb94/Canary">Canary</a></h3>
    <p class="project-label">Published in BMC Bioinformatics</p>
    <p>A singularity-based tool for the semi-automated conversion of MaCH files to PLINK files for GWAS analysis.</p>
    <p class="project-links">
      <a href="https://github.com/anb94/Canary">Code</a>
      <a href="https://doi.org/10.1186/s12859-022-04822-8">Paper</a>
    </p>
  </article>
  <article class="project-card">
    <h3><a href="https://github.com/anb94/minimal-rna-seq-tutorial">Minimal RNA-Seq Tutorial</a></h3>
    <p class="project-label">Educational Resource</p>
    <p>A streamlined workflow designed for new students. It covers gene-level exploratory analysis and differential expression on lab servers.</p>
    <p class="project-links">
      <a href="https://github.com/anb94/minimal-rna-seq-tutorial">Code</a>
    </p>
  </article>
</div>

## Blog

<ul>
{% for post in site.posts %}
  <li>
    <a href="{{ post.url }}">{{ post.date | date: "%-d %B %Y" }} — {{ post.title }}</a>
  </li>
{% endfor %}
</ul>
