---
title: 'Seeing, Signing, and Saying: A Vision-Language Model-Assisted Pipeline for Sign Language Data Acquisition and Curation from Social Media'
authors:
- Shakib Yazdani
- Yasser Hamidullah
- Cristina España-Bonet
- Josef van Genabith
date: '2025-09-01'
publishDate: '2026-12-03T11:05:26Z'
publication_types:
- paper-conference
publication: Proceedings of the 15th International Conference on Recent Advances in Natural Language Processing - Natural Language Processing in the Generative AI Era
publication_short: RANLP 2025
abstract: Most existing sign language translation (SLT) datasets are limited in scale, lack multilingual coverage, and are costly to curate due to their reliance on expert annotation and controlled recording setup. Recently, Vision Language Models (VLMs) have demonstrated strong capabilities as evaluators and real-time assistants. Despite these advancements, their potential remains untapped in the context of sign language dataset acquisition. To bridge this gap, we introduce the first automated annotation and filtering framework that utilizes VLMs to reduce reliance on manual effort while preserving data quality. Our method is applied to TikTok videos across eight sign languages and to the already curated YouTube-SL-25 dataset in German Sign Language for the purpose of additional evaluation. Our VLM-based pipeline includes a face visibility detection, a sign activity recognition, a text extraction from video content, and a judgment step to validate alignment between video and text, implementing generic filtering, annotation and validation steps. Using the resulting corpus, TikTok-SL-8, we assess the performance of two off-the-shelf SLT models on our filtered dataset for German and American Sign Languages, with the goal of establishing baselines and evaluating the robustness of recent models on automatically extracted, slightly noisy data. Our work enables scalable, weakly supervised pretraining for SLT and facilitates data acquisition from social media.
summary: ''
tags: []
featured: false
doi: ''
url_pdf: https://aclanthology.org/2025.ranlp-1.159.pdf
url_code: ''
url_dataset: ''
url_slides: ''
url_poster: ''
url_video: ''
links:
- name: ACL Anthology
  url: https://aclanthology.org/2025.ranlp-1.159/
projects:
- TRAILS
image:
  caption: ''
  focal_point: ''
  preview_only: false
pubsync:
  status: published
  venue: ranlp-2025
  sources:
  - acl
  - scholar
  added: '2026-12-03'
  tldr: The paper uses vision-language models to automatically filter and annotate sign language videos from social media, checking face visibility, signing activity, on-screen text and video-text alignment. Applied to TikTok, the pipeline yields TikTok-SL-8, a weakly supervised corpus covering eight sign languages, with baselines for German and American Sign Language translation.
  tldr_source: manual
---
