# Mohamad Sabbagh

**AI Research & Engineering**

World Models · Generative Video · Computer Vision · Machine Learning Systems

I develop and evaluate visual learning systems, from action-conditioned video generation to numerical reconstruction and multimodal perception. As a Computer Science undergraduate, I connect model design with efficient computation and source-backed experimental evaluation.

**[Website](https://ezedeem223.github.io/)** · **[Research portfolio](https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio)** · **[LinkedIn](https://www.linkedin.com/in/mohamed-sabbagh-b3a709309)** · **[Research evidence][wm-report]**

**Explore:** [World Models](#user-content-object-aware-autoregressive-video-world-models) · [ECG](#user-content-ecg-image-to-signal-reconstruction) · [Satellite](#user-content--satellite-agricultural-land-classification) · [Aircraft](#user-content--aircraft-damage-classification--reporting) · [Waste](#user-content--waste-classification-with-vgg16) · [Rainfall](#user-content--australian-rainfall-prediction)

<picture>
  <source media="(max-width: 900px)" srcset="assets/research-identity-compact.svg">
  <img src="assets/research-identity.svg" width="846" alt="Represent, predict, verify: an original research identity, not experimental data.">
</picture>

## [Object-Aware Autoregressive Video World Models][wm]

> **Research question:** How does preserving fine visual structure affect recursive, action-conditioned prediction?

**[Brief (PDF)][wm-brief] · [Report (PDF)][wm-report] · [Implementation][wm-impl] · [Results][wm-results]**

I directed this controlled Pong study, operated accelerator runs and reviewed the evidence. The project connects object-aware [CNN–FSQ–CNN representations][wm-representation] with an action-conditioned, [frame-parallel, block-causal Transformer][wm-generative]. Generated IDs become future context; decoded RGB is output only.

- **Learn through generation.** [Functional recurrent KV graphs and hard-forward surrogate gradients][wm-distributed] preserve generated-history learning and frozen-decoder input gradients; globally normalized two-rank FP32 updates retain exact optimizer/sampler/rank-RNG continuation.
- **Recover the dependencies.** [Exact finite source-dependency graph recovery][wm-algorithms] combines necessary KD-tree filtering, full predicates, earliest witnesses and independent integer-interval verification.
- **Test the prediction.** [Complete-block caching and generated-only context re-prime][wm-efficiency] bound context; [counterfactual controls with hierarchical reductions][wm-evaluation] distinguish response sensitivity from accurate prediction. Inference is measured separately from training. Source-family coverage remained underqualified.

Recorded findings: **60.24% lower ball reconstruction MAE** — R3→R4, exposed TRAIN, encoder/FSQ frozen; reconstruction, not forecasting. **16,384 retained global dynamics updates** — one C3→C4 lineage, two T4 GPUs. C4 improved selected action-response signals but **failed joint qualification and was not adopted**; independent held-out generalization remains unestablished.

<a href="https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/figures/overview.svg"><img src="https://raw.githubusercontent.com/ezedeem223/object-aware-video-world-models/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/figures/overview.svg" width="280" alt="Original world-model schematic: observed RGB is encoded to discrete IDs; generated IDs feed subsequent predictions; decoded RGB is output only."></a>

[Original schematic / full size][wm-figure] · [Contributions & provenance][wm-provenance] · [Evidence access][wm-access]

## [ECG Image-to-Signal Reconstruction][ecg]

**Vision → numerical reconstruction → signals.** Calibrated **12-lead reconstruction** combines YOLO detection, EfficientNet-B3/scSE U-Net primary segmentation and explicit ResNet50 failover/optional assistance policies. [Sobel-projection grid calibration][ecg-grid] and smoothness-penalized Viterbi dynamic programming recover physical amplitude/time.

[Signal processing][ecg-signal] integrates Savitzky–Golay smoothing, Butterworth/filtfilt filtering, Fourier resampling and Einthoven residual correction. Strict waveform validation and deterministic CSV export sit behind config-driven runtime/research interfaces. Synthetic benchmarking, QC, failure analysis and asset-aware compatibility support the workbench; clinical validation remains unestablished.

**[Runtime][ecg-code] · [Brief][ecg-brief] · [Synthetic evidence][ecg-evidence]**

<picture>
  <source media="(max-width: 900px)" srcset="assets/ecg-methods-compact.svg">
  <img src="assets/ecg-methods.svg" width="680" alt="ECG methods map: vision, physical and numerical reconstruction, signal conditioning and validated export; primary/fallback routes are conditional, not compulsory serial segmenters. Not clinical output.">
</picture>

[Explanatory methods map](assets/ecg-methods.svg) from the [released runtime architecture][ecg-figure-source]; the [runtime][ecg-code] defines conditional fallback and assistance.

## Selected research systems

### [<img src="assets/satellite-mark.svg" width="24" alt=""> Satellite Agricultural Land Classification][sat]

**Convolution → tokens → attention.** Four CNN/CNN–ViT routes across TensorFlow/Keras and PyTorch classify agricultural/non-agricultural land. Hybrids bridge convolutional features into QKV multi-head self-attention; the Keras route adds [learned positional representations][sat-position] for Transformer global context. Historical comparisons retain checkpoint provenance; causal attention benefit and cross-dataset generalization remain unestablished.

[Hybrid implementation][sat-code] · [Brief][sat-brief] · [Recorded comparison][sat-comparison]

### [<img src="assets/aircraft-mark.svg" width="24" alt=""> Aircraft Damage Classification & Reporting][air]

**Classifier + captioner → report.** VGG16 crack/dent classification and pretrained BLIP captioning feed configurable TensorFlow/PyTorch inference and inspection-support reporting interfaces. Human review is required; BLIP is not domain-fine-tuned, the classifier checkpoint is absent and aviation certification is not claimed.

[Reporting API][air-code] · [Brief][air-brief] · [Report protocol][air-evidence]

### [<img src="assets/waste-mark.svg" width="24" alt=""> Waste Classification with VGG16][waste]

**Delivered model.** Frozen versus selectively fine-tuned VGG16 classifies organic/recyclable images: **79%→83% historical test accuracy**, same 100 images, 50/class. The bundled [.keras checkpoint][waste-checkpoint] and [predict.py][waste-code] provide the model artifact and prediction contract; this is neither fresh inference nor industrial deployment.

[Brief][waste-brief] · [Checkpoint & inference card][waste-card]

### [<img src="assets/rainfall-mark.svg" width="24" alt=""> Australian Rainfall Prediction][rain]

**Statistical data contracts.** Next-day RainTomorrow classification uses Logistic Regression, Random Forest and XGBoost, structured preprocessing, feature engineering, configured model selection and packaged training/inference. Data/feature contracts and the leakage/split-risk audit define a temporal-validation protocol; temporal validation has not been demonstrated.

[Training code][rain-code] · [Brief][rain-brief] · [Leakage/split audit][rain-audit]

## Connected capabilities

**Generative Modeling & Representations**<br>
[Generative AI/world models][wm-generative] through causal prediction · [Representation learning][sat-code] through CNN/token attention.

**Vision, Signals & Multimodal Systems**<br>
[Computer vision/signal reconstruction][ecg-grid] through physical calibration and numerical tracing · [Multimodal AI][air-code] through structured reporting.

**Algorithms, Distributed Learning & Inference**<br>
[Algorithm/data engineering][rain-code] through feature contracts · [Distributed/numerical engineering][wm-distributed] through global denominators and exact continuation.

**Experimental Evaluation & Research Software**<br>
[Inference/research software engineering][waste-code] through delivered predictors · [Experimental science/evaluation][wm-evaluation] through counterfactual controls and source-aware reductions.

Python-first repositories span `PyTorch`, `TensorFlow/Keras`, `scikit-learn` and `XGBoost`, computer vision and transfer learning, with metric provenance, reproducibility checks and explicit limitations.

## Research directions & evidence

My interests include robust temporal representations, controllable generation, efficient inference and reliable evaluation. The [research statement][statement] separates future directions from completed work. [Reviewer reading guide][guide] · [One-page dossier][one-page] · [Claim register][register] · [World-model claim map][wm-claims].

Established methods retain their attribution. Access records distinguish public source from restricted weights, data and historical runtime requirements. These research projects do not establish state-of-the-art status, clinical validation, certified inspection, industrial deployment or an operational forecasting service.

[wm]: https://github.com/ezedeem223/object-aware-video-world-models
[wm-brief]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/RESEARCH_BRIEF_EN.pdf
[wm-report]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/RESEARCH_REPORT_EN.pdf
[wm-impl]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md
[wm-results]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/results/README.md
[wm-provenance]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/CONTRIBUTIONS_AND_PROVENANCE.md
[wm-access]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/EVIDENCE_ACCESS.md
[wm-claims]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/CLAIMS_EVIDENCE_MATRIX.md
[wm-figure]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/figures/overview.svg
[wm-figure-raw]: https://raw.githubusercontent.com/ezedeem223/object-aware-video-world-models/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/figures/overview.svg
[wm-algorithms]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#exact-data-and-algorithm-engineering
[wm-representation]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#object-aware-discrete-representation-learning
[wm-generative]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#frame-parallel-autoregressive-generative-modeling
[wm-distributed]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#differentiable-and-distributed-learning-systems
[wm-efficiency]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#computational-efficiency-and-inference-engineering
[wm-evaluation]: https://github.com/ezedeem223/object-aware-video-world-models/blob/45187e1c00d843d7e3ec508639b56b212bf185c0/docs/IMPLEMENTATION.md#counterfactual-evaluation-and-experimental-science
[statement]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/docs/RESEARCH_STATEMENT.md
[guide]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/docs/PROFESSOR_READING_PATH.md
[register]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/docs/EVIDENCE_REGISTER.csv
[one-page]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/docs/ONE_PAGE_RESEARCH_DOSSIER.md
[ecg]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline
[ecg-brief]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/project_briefs/ECG_BRIEF.md
[sat]: https://github.com/ezedeem223/satellite-land-classification-cnn-vit
[sat-brief]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/project_briefs/SATELLITE_BRIEF.md
[air]: https://github.com/ezedeem223/aircraft_damage_vgg16_blip
[air-brief]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/project_briefs/AIRCRAFT_BRIEF.md
[waste]: https://github.com/ezedeem223/waste-classification-transfer-learning
[waste-brief]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/project_briefs/WASTE_BRIEF.md
[rain]: https://github.com/ezedeem223/rainfall-prediction-classifier
[rain-brief]: https://github.com/ezedeem223/mohamad-sabbagh-ai-research-portfolio/blob/8107f80af5b86c6bb88040ece0f92a95bc52586e/project_briefs/RAINFALL_BRIEF.md
[ecg-code]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline/blob/63763a50141d935704c677608eb9190f2372fdca/src/ecg_digitizer/runtime/pipeline.py
[ecg-evidence]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline/blob/63763a50141d935704c677608eb9190f2372fdca/docs/research_pack/SYNTHETIC_BENCHMARK_PROTOCOL.md
[sat-code]: https://github.com/ezedeem223/satellite-land-classification-cnn-vit/blob/7c563a8a39429b02f298004df47f6d270a13d6cf/src/satellite_land_classification/pytorch_vit.py
[sat-comparison]: https://github.com/ezedeem223/satellite-land-classification-cnn-vit/blob/7c563a8a39429b02f298004df47f6d270a13d6cf/results/model_comparison.csv
[air-code]: https://github.com/ezedeem223/aircraft_damage_vgg16_blip/blob/6b327e767c0d3022f90fd5b8cf8cb7658c4aacd5/src/aircraft_damage/report_generator.py
[air-evidence]: https://github.com/ezedeem223/aircraft_damage_vgg16_blip/blob/6b327e767c0d3022f90fd5b8cf8cb7658c4aacd5/docs/research_pack/INSPECTION_REPORT_PROTOCOL.md
[waste-code]: https://github.com/ezedeem223/waste-classification-transfer-learning/blob/322a36ef33558a32a9bfc3203efe402c15383d33/predict.py
[waste-checkpoint]: https://github.com/ezedeem223/waste-classification-transfer-learning/blob/322a36ef33558a32a9bfc3203efe402c15383d33/models/vgg16_waste_classifier.keras
[waste-card]: https://github.com/ezedeem223/waste-classification-transfer-learning/blob/322a36ef33558a32a9bfc3203efe402c15383d33/docs/research_pack/CHECKPOINT_AND_INFERENCE_CARD.md
[rain-code]: https://github.com/ezedeem223/rainfall-prediction-classifier/blob/12edc03ce8b3c664af731abc087b718014222eae/src/rainfall_prediction/train.py
[rain-audit]: https://github.com/ezedeem223/rainfall-prediction-classifier/blob/12edc03ce8b3c664af731abc087b718014222eae/docs/research_pack/LEAKAGE_AND_SPLIT_RISK_AUDIT.md
[ecg-grid]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline/blob/63763a50141d935704c677608eb9190f2372fdca/src/ecg_digitizer/calibration/grid.py
[ecg-signal]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline/blob/63763a50141d935704c677608eb9190f2372fdca/src/ecg_digitizer/postprocessing/signal.py
[ecg-figure-source]: https://github.com/ezedeem223/medical-ecg-image-to-signal-reconstruction-pipeline/blob/63763a50141d935704c677608eb9190f2372fdca/docs/assets/runtime-pipeline-diagram.svg
[sat-position]: https://github.com/ezedeem223/satellite-land-classification-cnn-vit/blob/7c563a8a39429b02f298004df47f6d270a13d6cf/src/satellite_land_classification/keras_vit.py
