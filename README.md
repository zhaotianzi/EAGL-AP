# EAGL-AP

Official implementation of **"EAGL-AP: Environment-Aware Graph Learning for WiFi Access Point Localization"**.

## Overview

EAGL-AP is an environment-aware heterogeneous graph learning framework for **city-scale outdoor WiFi access point (AP) localization**. Given WiFi scans passively collected by ordinary smartphones together with urban built-environment information, EAGL-AP predicts the geographic coordinates of WiFi APs together with a predictive uncertainty score.

The framework jointly exploits:

- **Built-environment features** — 72-directional ray casting from each observation point, encoding building obstruction distance, geometry, and functional semantics.
- **Two-stage directed graph attention** — propagating AP and environmental evidence over the observation–AP scan topology.
- **Anchor-relative evidential regression** — predicting a residual offset against an RSSI-weighted centroid anchor, with a Normal-Inverse-Gamma head that outputs both the location and its uncertainty.

## Release Plan

🚧 The model implementation and evaluation scripts are being organized and **will be released upon publication of the paper**. Please ⭐ watch this repository to get notified when the code becomes available.

## Citation

Citation details (BibTeX) will be provided here upon publication.

## Contact

For questions or discussions, please open an [issue](https://github.com/zhaotianzi/EAGL-AP/issues).
