---
title: "DT-Ops: Freshness-Guaranteed Operational Digital Twins for Real-Time Open RAN Control"
date: 2026-12-08
tags: ["Digital Twin", "O-RAN", "xApp", "Real-Time Control"]
author: ["Z. Zhang", "M. Han", "K. Srinivasan", "Y. Liu"]
venue: "IEEE International Conference on Computer Communications"
venueShort: "INFOCOM 2027 (AR: 16.7%)"
tldr: "A real-time operational digital twin for O-RAN scheduling control that keeps a streaming replica of the live network with provably bounded staleness and screens each candidate xApp before deployment, implemented over the air on the POWDER testbed."
pdf: "https://arxiv.org/pdf/2612.23383"
arxiv: "https://arxiv.org/abs/2612.23383"
papertype: "Conference"
bibtex: |
  @inproceedings{zhang2027dtops,
    title={DT-Ops: Freshness-Guaranteed Operational Digital Twins for Real-Time Open RAN Control},
    author={Zhang, Zifan and Han, Mingzhe and Srinivasan, Kannan and Liu, Yuchen},
    booktitle={IEEE International Conference on Computer Communications (INFOCOM)},
    year={2027}
  }
---

##### Download

+ [Paper](https://arxiv.org/pdf/2612.23383)
+ [arXiv](https://arxiv.org/abs/2612.23383)

---

##### Abstract

O-RAN moves closed-loop control into xApps that operate on near-real-time timescales, where a flawed policy can degrade live key performance indicators (KPIs) within milliseconds. Operators still approve these xApps through offline validation and staged rollout spanning days to weeks, and the physical network keeps drifting while they wait. A digital twin (DT) is the natural place to test a candidate policy, yet prior DTs pursue fidelity and go stale within one coherence interval. Our insight is that an operational DT must be both accurate and fresh, requiring provably bounded staleness rather than merely higher fidelity. We present DT-Ops, a real-time operational DT for O-RAN scheduling control that maintains a streaming replica of the live network, continuously reconciled with the physical RAN, and screens each candidate xApp before deployment. We prove a worst-case bound on the DT's metrics-layer skew, so every rollout starts from bounded staleness. On that fresh DT, a drift calibrator preserves the replica's accuracy and a fidelity selector holds the loop inside the compute budget on commodity hardware. We implement DT-Ops over the air on POWDER testbed atop OpenAirInterface 5G New Radio, and experiments confirm its freshness, fidelity, affordability, and safety.
