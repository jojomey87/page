---
title: "End-to-end learning of screen pattern and network parameters for one-shot deflectometric surface inspection"
date: 2026-11-01
author_list: "Johannes Meyer, Christian Kludt, Jan Burke, Lukas Dippon et al."
venue: "CI/CS: Computational Imaging, Compressed Sensing, and Sensors"
publication_type: "Conference paper"
doi_url: "https://doi.org/10.1117/12.3119035"
draft: false
---

[→ Full text / DOI](https://doi.org/10.1117/12.3119035)

## Abstract

We present an end-to-end learning framework for one-shot deflectometric surface inspection that jointly optimizes the displayed screen pattern and the parameters of the inspection network. Conventional deflectometry relies on heuristic sinusoidal patterns, which are designed independently of the inspected part and are particularly restrictive when inspection has to be performed from a single exposure. Our approach models the complete deflectometric setup in the differentiable renderer Mitsuba 3 and connects it to a convolutional network that predicts a defect heatmap, so that the gradient of a detection loss can be propagated all the way back to the radiance emitted by the screen. Material defects are simulated as small spheres embedded just below the specimen surface at randomized positions, which provides exact ground truth without manual annotation. As a proof of concept we study a specular aluminium plate with parabolic depressions, a specimen that acts as an optical element itself and therefore defeats the assumptions behind conventional fringe patterns. The optimized patterns bear no resemblance to sinusoidal fringes, and they measurably improve single-shot defect detection in the regime that matters: for defects of 2.2 px diameter the average precision rises from 0.939 to 0.969, and for 1.6 px defects from 0.840 to 0.915, in both cases against the best fixed pattern and over five independent training runs.
