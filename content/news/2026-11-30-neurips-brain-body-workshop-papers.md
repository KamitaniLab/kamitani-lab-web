---
title: "Two papers on brain decoding available on OpenReview for the NeurIPS 2026 Workshop on Foundation Models for the Brain and Body"
date: 2026-11-30
source: "OpenReview"
news_type: paper
---
Two new papers from our lab are now available on OpenReview for the NeurIPS 2026 Workshop on Foundation Models for the Brain and Body.

As interest grows in scaling brain decoding and building foundation models for neural data, both studies step back to examine what linear mathematics alone determines in cross-subject alignment and out-of-distribution generalization.

**1. [An Exact Linear Solver for Content-Loss Neural Code Conversion](https://openreview.net/forum?id=aw0nlunVAb)**

Hideki Izumi, Haibao Wang, and Yukiyasu Kamitani

Content-loss neural code conversion aligns brain activity across individuals so that fixed decoders can transfer between subjects, but previous implementations relied on finite-budget iterative optimization in high-dimensional DNN feature spaces. We show that under fixed linear decoders, the full squared content loss contracts exactly into target-response coordinates, yielding a unique closed-form spectral solution for the L2-regularized linear converter—independent of optimization routes or stopping rules. Evaluated across all 20 source–target directions in five-subject natural-image fMRI data, the exact solver reaches the true regularized minimum while matching iterative fits in image reconstruction and pairwise identification.

**2. [Training-Target Spectra Induce Graded Shrinkage in Brain Decoder Predictions](https://openreview.net/forum?id=SJWNWgPcgI)**

Kenya Otsuka, Yoshihiro Nagano, and Yukiyasu Kamitani

How the composition of training stimuli constrains generalization in brain decoding has previously been framed as binary output dimension collapse onto the subspace of training targets. Introducing the directional prediction scale ratio, we show across synthetic ridge-regression experiments and decoded real fMRI features that shrinkage is graded rather than binary: directions with smaller training-target eigenvalues shrink more strongly, even when inputs carry no information about the targets. Under clustered targets, predictions remain near the span of cluster centers—highlighting that training stimuli should be sampled to cover the feature variations one wants to predict.

We welcome any thoughts or feedback on OpenReview or at the workshop.
