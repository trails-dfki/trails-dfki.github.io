---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "One paper by TRAILS authors accepted to ICLR 2026"
subtitle: ""
summary: ""
authors: []
tags: []
categories: []
date: 2026-01-25T09:24:01+02:00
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


One paper from researchers in the TRAILS project has been accepted to the [Fourteenth International Conference on Learning Representations (ICLR 2026)](https://iclr.cc/Conferences/2026).

Sign language translation models sometimes produce fluent sentences that the video does not support. "Grounding or Guessing? Visual Signals for Detecting Hallucinations in Sign Language Translation" by Hamidullah et al. measures, token by token, how much a model actually relies on the video, by masking or altering the visual input and observing how the model's internals and predictions change. This reliability score predicts hallucination rates on PHOENIX-2014T and CSL-Daily across gloss-based and gloss-free models, tells grounded tokens from guessed ones without reference translations, and improves hallucination risk estimation when combined with text-based signals such as confidence or perplexity. It also helps explain why gloss-free models hallucinate more.

{{< cite page="/publication/hamidullah-etal-2026-grounding" view="4" >}}
