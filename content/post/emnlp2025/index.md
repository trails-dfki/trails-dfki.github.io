---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Eight papers by TRAILS authors accepted to EMNLP 2025 and co-located events"
subtitle: ""
summary: ""
authors: []
tags: []
categories: []
date: 2025-09-30T09:24:01+02:00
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


Eight papers from researchers in the TRAILS project have been accepted to the [2025 Conference on Empirical Methods in Natural Language Processing (EMNLP 2025)](https://2025.emnlp.org/) and co-located events: five in the Main conference and Findings, one at the Workshop on Multilingual Representation Learning, where it received the best paper award, one at the [Tenth Conference on Machine Translation (WMT 2025)](https://www2.statmt.org/wmt25/) and one at the 3rd Workshop on Mathematical Natural Language Processing (MathNLP 2025). EMNLP will take place November 4–9 in Suzhou, China.

Low-resource and multilingual settings run through most of the papers. "A Rigorous Evaluation of LLM Data Generation Strategies for Low-Resource Languages" by Anikina et al. systematically compares prompt-based strategies for generating synthetic training data, such as demonstrations, label-based summaries and self-revision, across 11 typologically diverse languages, three NLP tasks and four open-source LLMs, measuring how models trained on generated data compare to models trained on gold data. "AFRIDOC-MT: Document-level MT Corpus for African Languages" by Alabi et al. provides human translations of 334 health and 271 IT news documents from English into Amharic, Hausa, Swahili, Yorùbá and Zulu; NLLB-200 and GPT-4o do best, while models fine-tuned on sentences struggle with whole documents. "Large Language Models for Multilingual Previously Fact-Checked Claim Detection" by Vykopal et al. presents the first comprehensive evaluation of LLMs for finding claims that have already been fact-checked in other languages: seven LLMs across 20 languages work well for high-resource languages but struggle with low-resource ones.

"Multilingual Datasets for Custom Input Extraction and Explanation Requests Parsing in Conversational XAI Systems" by Wang et al. introduces two multilingual datasets for conversational explainable AI systems, one for intent recognition and one for extracting custom user inputs. Political bias is the topic of "PolBiX: Detecting LLMs' Political Bias in Fact-Checking through X-phemisms" by Jakob et al., which swaps words in German claims for euphemisms or dysphemisms and finds that judgmental words influence LLMs' truthfulness assessments more than political leaning does.

Two papers look inside the models. The award-winning "TenseLoC: Tense Localization and Control in a Multilingual LLM" by Tumurchuluun et al. shows how LLaMA-3.1 8B represents, transfers and controls grammatical tense across eight typologically diverse languages, locating cross-lingually transferable tense information in attention outputs around layer 16. "Disentangling Mathematical Reasoning in LLMs: A Methodological Investigation of Internal Mechanisms" by Baeumel et al. (MathNLP) uses early decoding to show that models recognize an arithmetic task early but compute the result only in the final layers, with a clear division of labour between attention and MLP modules in models that are good at arithmetic.

At WMT, "SONAR-SLT: Multilingual Sign Language Translation via Language-Agnostic Sentence Embedding Supervision" by Hamidullah et al. supervises sign language translation with language-agnostic SONAR sentence embeddings instead of text in one spoken language, so a single model translates sign language videos directly into many languages; together with a coupled multilingual and video augmentation, it gives consistent BLEURT gains, especially in low-resource settings.

{{< cite page="/publication/vykopal-etal-2025-large" view="4" >}}
{{< cite page="/publication/wang-etal-2025-multilingual" view="4" >}}
{{< cite page="/publication/anikina-etal-2025-rigorous" view="4" >}}
{{< cite page="/publication/jakob-2025-polbix" view="4" >}}
{{< cite page="/publication/tumurchuluun-etal-2025-tenseloc" view="4" >}}
{{< cite page="/publication/hamidullah-etal-2025-sonar" view="4" >}}
{{< cite page="/publication/alabi-etal-2025-afridoc" view="4" >}}
{{< cite page="/publication/baeumel-etal-2025-disentangling" view="4" >}}
