---
title: "Efficient primal-dual pattern generation for arbitrary light transport probing"
date: 2026-11-01
author_list: "Lukas Dippon, Johannes Meyer"
venue: "CI/CS: Computational Imaging, Compressed Sensing, and Sensors"
publication_type: "Conference paper"
doi_url: "https://doi.org/10.1117/12.3119085"
draft: false
---

[→ Full text / DOI](https://doi.org/10.1117/12.3119085)

## Abstract

Defect inspection of transparent objects is hindered by reflections, caustics, and scattering that can obscure relevant features under conventional illumination. Light transport matrices provide a general representation of these effects but are too large to acquire explicitly at practical camera and projector resolutions. We present a primal-dual light transport probing framework that uses calibration-derived camera-projector correspondences to compensate for field-of-view and sampling mismatches in a coaxial imaging geometry. The method extends off-axis probing from vectorized matrix offsets to spatially meaningful two-dimensional kernels and obtains the associated illumination and sensor codes through gradient-descent optimization. To improve scalability, the weighted optimization objective is subdivided into matrix blocks, allowing irrelevant blocks to be skipped and reducing memory requirements. Experiments on transparent-object scenes show that direct–indirect separation provides robust defect contrast, whereas arbitrary kernels selectively suppress caustics or emphasize scattering effects at increased noise. For convergent configurations, blockwise optimization reaches comparable loss values in approximately one tenth of the time required by the unmodified implementation. These results establish calibration-aware, arbitrary-kernel light transport probing as a flexible complement to conventional direct–indirect separation.
