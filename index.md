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

### [Canary](https://github.com/anb94/Canary)
**[Published in BMC Bioinformatics](https://doi.org/10.1186/s12859-022-04822-8).** A singularity-based tool for the semi-automated conversion of MaCH files to PLINK files for GWAS analysis.

### [Minimal RNA-Seq Tutorial](https://github.com/anb94/minimal-rna-seq-tutorial)
**Educational Resource.** A streamlined workflow designed for new students. It covers gene-level exploratory analysis and differential expression on lab servers.

---
## Blog

<ul>
{% for post in site.posts %}
  <li>
    <a href="{{ post.url }}">{{ post.date | date: "%-d %B %Y" }} — {{ post.title }}</a>
  </li>
{% endfor %}
</ul>
