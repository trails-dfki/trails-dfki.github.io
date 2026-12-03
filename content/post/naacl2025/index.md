---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Four papers by TRAILS authors accepted to NAACL 2025 and associated workshops, and one to COLING 2025"
subtitle: ""
summary: ""
authors: []
tags: []
categories: []
date: 2025-02-03T09:24:01+02:00
lastmod: 2026-12-03
featured: false
draft: false

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []
---

Four papers from researchers in the TRAILS project have been accepted to the [2025 Annual Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics (NAACL 2025)](https://2025.naacl.org/) and associated workshops: two in the Main Track and Findings, one at the 10th Workshop on Representation Learning for NLP (RepL4NLP) and one at the [Eighth Workshop on Technologies for Machine Translation of Low-Resource Languages (LoResMT 2025)](https://sites.google.com/view/loresmt). NAACL will take place April 29–May 4 in Albuquerque, New Mexico.

All four papers deal with transferring knowledge to settings with little data. "Soft Language Prompts for Language Transfer" by Vykopal et al. combines language- and task-specific adapters and soft prompts across 16 languages and introduces soft language prompts, which outperform traditional methods for cross-lingual transfer, especially in low-resource settings. For languages where large models are too costly, "GrEmLIn: A Repository of Green Baseline Embeddings for 87 Low-Resource Languages Injected with Multilingual Graph Knowledge" by Gurgurov et al. provides static word embeddings for 87 mid- and low-resource languages, enhanced with multilingual graph knowledge, which perform on par with LLMs in some settings.

At RepL4NLP, "Reverse Probing: Evaluating Knowledge Transfer via Finetuned Task Embeddings for Coreference Resolution" by Anikina et al. turns classical probing around: instead of probing representations from one complex task on many simple tasks, it tests how useful embeddings from several simpler tasks, such as paraphrase detection, named entity recognition and relation extraction, are for coreference resolution. At LoResMT, "Low-Resource Transliteration for Roman-Urdu and Urdu Using Transformer-Based Models" by Butt et al. fine-tunes the multilingual m2m100 translation model with additional masked language model pretraining and reaches Char-BLEU scores of 96.37 for Urdu→Roman-Urdu and 97.44 for the reverse direction, beating RNN baselines and GPT-4o Mini.

{{< cite page="/publication/vykopal-etal-2025-soft" view="4" >}}
{{< cite page="/publication/gurgurov-etal-2025-gremlin" view="4" >}}
{{< cite page="/publication/anikina-etal-2025-reverse" view="4" >}}
{{< cite page="/publication/butt-etal-2025-low" view="4" >}}

One paper was accepted at the 31st International Conference on Computational Linguistics 2025 (COLING 2025). In the paper, we present CROSS-REFINE, a generator-critic framework that enhances natural language explanations by refining initial outputs using feedback from a second LLM, outperforming SELF-REFINE and working effectively even with less powerful models.

{{< cite page="/publication/wang-etal-2025-cross" view="4" >}}
