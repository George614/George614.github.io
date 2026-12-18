---
title: "Branching Latent Diffusion: denoising blocks, not tokens"
topic: diffusion
sort_date: "2026-10-07"
label: "ICLR 2027"
summary: "A continuous diffusion language model that compresses 1024 tokens into 64 block latents and decodes them with parallel autoregressive branches. It needs 88× fewer generation FLOPs than a similarly sized continuous diffusion model."
authors: "Xinsong Feng, Peng Du, Zhizhuo Yang, Daniel M. Bikel, Jiayun Wang and Haipeng Chen."
bib_key: feng2027denoising
links:
  - { label: "Paper", href: "https://openreview.net/forum?id=2iHOurDnM0" }
  - { label: "arXiv", href: "https://arxiv.org/abs/2610.09311" }
figures:
  - src: /assets/img/research/branching-latent-diffusion.png
    alt: "Diagram of Branching Latent Diffusion in three stages. A fusion encoder compresses L input tokens into K block latents, with K much smaller than L. The latents are then denoised in groups of G, each group conditioned on the groups generated before it. Finally K branch decoders, each seeing all the generated latents, turn every latent back into its own span of tokens in parallel. Two panels underneath show where the savings come from: diffusion runs over K latent states instead of L token states, and decoding takes about L/K sequential steps instead of L."
    width: 2400
    height: 1182
figure_caption: "Figure 1 from Feng et al., ICLR 2027: tokens are fused into block latents, the latents are generated in groups, and parallel branches decode them back into tokens."
results:
  - "With groups of 8 latents, BLD needs 1.1 TFLOPs to generate a sequence, against 96.4 TFLOPs for the similarly sized ELF-L, an 88× reduction."
  - "On one NVIDIA H100 GPU it generates 9.4 sequences per second, a 6.7× throughput improvement over ELF-L and 6.3× over the autoregressive baseline."
  - "One sequence takes 2.67 seconds, against 12.57 seconds for the autoregressive baseline, though ELF-L is slightly faster at 2.25 seconds."
  - "Its generative perplexity of 26.6 closely matches the autoregressive baseline’s 26.5, although a distributional gap to the strongest baselines remains."
facts:
  - { label: Method, value: "Continuous diffusion over block latents, decoded by parallel autoregressive branches" }
  - { label: Compression, value: "1024 tokens into 64 block latents, a 16× reduction" }
  - { label: My role, value: "Internship supervisor; contributed to all technical discussions on method, experimental design and analysis" }
---
Diffusion language models refine many tokens in parallel, but most keep one state per token, so every denoising step still works over a sequence as long as the output.
Branching Latent Diffusion (BLD) compresses a 1024-token sequence into 64 continuous block latents, a 16× reduction, and runs diffusion over the latents instead.
Each latent is then decoded into its own span of tokens by a local autoregressive branch, and all the branches run in parallel, so the sequential depth of decoding falls from the length of the sequence to the length of one branch.

Strongly compressed latents are hard to generate all at once: in our experiments, fully parallel diffusion over them kept local fluency but struggled with long-range coherence.
BLD therefore generates the latents in groups, and each group is conditioned on the latents generated before it.

The work was done during Xinsong Feng's internship with the Writer AI Research team.
I supervised the internship and contributed to all the technical discussions on method, experimental design and analysis.
