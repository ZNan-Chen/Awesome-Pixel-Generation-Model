# Awesome-Pixel-Generation-Model
🌟This repository is still being updated, please stay tuned.

👉If you find mistakes or overlooked papers, please open issues or pull requests.

## Content:
- [Image Generation](#image-generation)
  - [Class to Image & Text to Image](#class-text-image)
  - [Image Editing](#image-editing)
- [Video Generation](#video-generation)
  - [Text to Video](#text-to-video)
- [3D Generation](#3d-generation)
- [Unified Multimodal Understanding and Generation](#unified-multimodal-understanding-and-generation)
- [Others](#others)

--------------------------------------------------------------------------------------

## Image Generation

### Class to Image & Text to Image <a id="class-text-image"></a>
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| Iris-3B: Going Beyond the Latent with Pixel-Space Diffusion Training, Conversion and Fine-Tuning | arXiv 2026 | [Paper](https://arxiv.org/abs/2610.09450)\|[Code](https://github.com/speridlabs/iris-3b)|
| Just Align $\bm{x}$: Aligning Predictions, Not Representations | arXiv 2026 | [Paper](https://arxiv.org/abs/2610.00600)\|Code|
| Adversarial Training for Pixel Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.38170)\|Code|
| DMA^2: Pixel-space Distribution Matching with Adversarial and Anchor Losses | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.38156)\|Code|
| Persistence Forcing: Exploiting Feature Specialization in Pixel-Space Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.36014)\|[Code](https://github.com/ChongWang1024/PerF)|
| Residual-Stream Burden Shapes Representation Learning in Diffusion Transformers | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.33895)\|Code|
| RepFlow: Reciprocal Supervision Improves Generation and Representation in Flow Models | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.33217)\|Code|
| L2P: Unlocking Latent Potential for Pixel Generation | NeurIPS Spotlight 2026 | [Paper](https://arxiv.org/abs/2605.12013)\|[Code](https://github.com/TencentYoutuResearch/T2I-L2P) |
| PixelDiT2: Representation-Grounded Pixel Diffusion Transformers | NeurIPS 2026 | [Paper](https://arxiv.org/abs/2609.24919)\|Code|
| Balancing Frequencies and Pixels in Flow Matching | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.02748)\|Code|
| Elastic Token Compression for Pixel-Space Diffusion Transformers | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.29281)\|Code|
| Advanced Pixel Diffusion Model with Guided Sparse Global Refinement | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.00798)\|[Code](https://github.com/CVL-UESTC/PixSGR) |
| Pixel-Space Diffusion via Observation Operators | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.21885)\|Code|
| An Empirical Study of Training Pixel-Space Text-to-Image Diffusion Models | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.16887)\|Code|
| PixelControl: Fine-Grained Condition Fidelity in Text-to-Image Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.15705)\|[Code](https://github.com/linxin0/PixelControl)|
| Energy-Guided Flow Matching | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.05811)\|[Code](https://github.com/ysng123/EG-FM) |
| A Frozen Pixel-Space Diffusion Model Can Guide Itself with Its Own Samples | arXiv 2026 | [Paper](https://arxiv.org/abs/2607.29122)\|[Code](https://github.com/zfu006/SSG) |
| DuSPiT: Dual-Branch Sub-Patch Pixel Diffusion Transformer | arXiv 2026 | [Paper](https://arxiv.org/abs/2607.18510)\|[Code](https://github.com/yunpeng1998/DuSPiT) |
| End-to-End Training for Unified Tokenization and Latent Denoising | arXiv 2026 | [Paper](https://arxiv.org/abs/2603.22283)\|[Code](https://github.com/ShivamDuggal4/UNITE-tokenization-generation) |
| DuSPiT: Dual-Branch Sub-Patch Pixel Diffusion Transformer | arXiv 2026 | [Paper](https://arxiv.org/abs/2607.18510)\|[Code](https://github.com/yunpeng1998/DuSPiT) |
| Registers Matter for Pixel-Space Diffusion Transformers| arXiv 2026 | [Paper](https://arxiv.org/abs/2605.16147)\|Code |
| PiD: Fast and High-Resolution Latent Decoding with Pixel Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2605.23902)\|[Code](https://github.com/nv-tlabs/PiD) |
| MiniT2I: A Minimalist Baseline for Text-to-Image Generation | Blog 2026 | [Blog](https://peppaking8.github.io/#/post/minit2i)\|[Code](https://github.com/PeppaKing8/minit2i-jax) |
| Show the Signal, Hide the Noise: Spectral Forcing for Pixel-Space Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2606.15236)\|[Code](https://github.com/WeichenFan/Spectral_Forcing) |
| Asymmetric Flow Models | arxiv 2026 | [Paper](https://arxiv.org/abs/2605.12964)\|[Code](https://github.com/Lakonik/LakonLab/blob/main/docs/AsymFlow.md) |
| Parallel Rollout Approximation for Pixel-Space Autoregressive Image Generation | arXiv 2026 | [Paper](https://arxiv.org/abs/2606.27978)\|[Code](https://github.com/MangataX/PRA) |
| HyperDiT: Hyper-Connected Transformers for High-Fidelity Pixel-Space Diffusion | arXiv 2026 | [Paper](https://arxiv.org/abs/2605.15741)\|Code |
| FrequencyBooster: Full-Frequency Modeling for High-Fidelity Pixel Diffusion | arXiv 2026 | [Paper](https://arxiv.org/pdf/2605.17759)\|Code |
| RaPD: Resolution-Agnostic Pixel Diffusion via Semantics-Enriched Implicit Representations | arXiv 2026 | [Paper](https://arxiv.org/abs/2605.15908)\|Code |
| One-step Latent-free Image Generation with Pixel Mean Flows | ICML 2026 | [Paper](https://github.com/Lyy-iiis/pMF)\|[Code](https://github.com/Lyy-iiis/pMF) |
| Hi-DiT: Hybrid Latent-Pixel Diffusion Transformer for Image Generation | ECCV 2026 | [Paper](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7486.pdf)\|[Code](https://github.com/HiDream-ai/Hi-DiT) |
| MIMFlow: Integrating Masked Image Modeling with Normalizing Flows for End-to-End Image Generation | ECCV 2026 | [Paper](https://arxiv.org/abs/2606.26016)\|[Code](https://github.com/MCG-NJU/MIMFlow) |
| PixelU: A U-Shaped Transformer for Efficient End-to-End Pixel Diffusion | ECCV 2026 | [Paper](https://arxiv.org/pdf/2606.27760)\|[Code](https://github.com/gzp6688/PixelU) |
| PixelREPA: Representation Alignment for Just Image Transformers is not Easier than You Think | ECCV 2026 | [Paper](https://arxiv.org/pdf/2603.14366)\|[Code](https://github.com/kaist-cvml/PixelREPA) |
| V-Co: A Closer Look at Visual Representation Alignment via Co-Denoising | ECCV 2026 | [Paper](https://arxiv.org/pdf/2603.16792)\|[Code](https://github.com/HL-hanlin/V-Co) |
| PixelGen: Improving Pixel Diffusion with Perceptual Supervision | arXiv 2026 | [Paper](https://arxiv.org/abs/2602.02493)\|[Code](https://github.com/Zehong-Ma/PixelGen) |
| Latent Forcing: Reordering the Diffusion Trajectory for Pixel-Space Image Generation | ICML 2026 | [Paper](https://arxiv.org/abs/2602.11401)\|[Code](https://github.com/AlanBaade/LatentForcing) |
| DiP: Taming Diffusion Models in Pixel Space | CVPR 2026 | [Paper](https://arxiv.org/abs/2511.18822)\|[Code](https://github.com/NJU-PCALab/DiP) |
| DeCo: Frequency-Decoupled Pixel Diffusion for End-to-End Image Generation | CVPR 2026 | [Paper](https://arxiv.org/abs/2511.19365)\|[Code](https://github.com/Zehong-Ma/DeCo) |
| Back to Basics: Let Denoising Generative Models Denoise | CVPR 2026 | [Paper](https://arxiv.org/abs/2511.13720)\|[Code](https://github.com/LTH14/JiT) |
| PixelDiT: Pixel Diffusion Transformers for Image Generation | CVPR 2026 | [Paper](https://arxiv.org/abs/2511.20645)\|[Code](https://github.com/NVlabs/PixelDiT) |
| THERE IS NO VAE: END-TO-END PIXEL-SPACE GEN ERATIVE MODELING VIA SELF-SUPERVISED PRE TRAINING | ICLR 2026 | [Paper](https://arxiv.org/abs/2510.12586)\|[Code](https://github.com/AMAP-ML/EPG) |
| PixNerd: Pixel Neural Field Diffusion | ICLR 2026 | [Paper](https://arxiv.org/abs/2507.23268)\|[Code](https://github.com/MCG-NJU/PixNerd) |
| PixelFlow: Pixel-Space Generative Models with Flow | arXiv 2025 | [Paper](https://arxiv.org/abs/2504.07963)\|[Code](https://github.com/shoufachen/pixelflow) |
| Boosting Generative Image Modeling via Joint Image-Feature Synthesis | NeurIPS 2025 | [Paper](https://arxiv.org/abs/2504.16064)\|[Code](https://github.com/zelaki/ReDi) |
| Scalable High-Resolution Pixel-Space Image Synthesis with Hourglass Diffusion Transformers | arXiv 2024 | [Paper](https://arxiv.org/abs/2401.11605)\|[Code](https://github.com/crowsonkb/k-diffusion) |
| Matryoshka Diffusion Models | ICLR 2024 | [Paper](https://arxiv.org/pdf/2310.15111)\|[Code](https://github.com/apple/ml-mdm) |

### Image to Image
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| EagleDepth: Efficient Fine-Grained Depth Estimation via Pixel Diffusion Decoder | arXiv 2026 | [Paper](https://arxiv.org/abs/2610.04554)\|[Code](https://github.com/SJTU-ViSYS-team/EagleDepth) |
| Efficient and High-Quality Depth Estimation via Pixel-Space Diffusion with Linear Attention | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.30129)\|[Code](https://github.com/VISION-SJTU/Lapis) |
| PixRestore: Unified Image Restoration via Pixel Diffusion Transformer | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.16793)\|[Code](https://github.com/csslc/PixRestore) |
| PXDepth: Pixel-Space Modeling for Structure Preserving Monocular Depth Estimation | arXiv 2026 | [Paper](https://arxiv.org/abs/2608.16984)\|[Code](https://github.com/yuanzhy29/PXDepth) |

### Image Editing
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| *Add new paper here* | *Venue* | [Paper]()\|[Code]() |

--------------------------------------------------------------------------------------

## Video Generation

### Text to Video
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| *Add new paper here* | *Venue* | [Paper]()\|[Code]() |

--------------------------------------------------------------------------------------

## 3D Generation
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space | arxiv 2026 | [Paper](https://arxiv.org/abs/2607.05373)\|[Code](https://github.com/SensenGao/PixWorld) |
| PointDiT: Pixel-Space Diffusion for Monocular Geometry Estimation | ICML 2026 | [Paper](https://arxiv.org/abs/2607.02515)\|Code |
| PixGS: Pixel-Space Diffusion for Direct 3D Gaussian Splat Generation | ECCV 2026 | [Paper](https://arxiv.org/abs/2607.01803)\|Code|

--------------------------------------------------------------------------------------

## Unified Multimodal Understanding and Generation
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| PixelUMM: Encoder-Free Unified Image and Video Understanding and Generation | arXiv 2026 | [Paper](https://arxiv.org/abs/2609.38597)\|Code|
| Representation Forcing for Bottleneck-Free Unified Multimodal Models | arxiv2026 | [Paper](https://arxiv.org/abs/2605.31604)\|Code |
| SenseNova-U1: Unifying Multimodal Understanding and Generation with NEO-unify Architecture | arxiv2026 | [Paper](https://arxiv.org/abs/2605.12500)\|[Code](https://github.com/OpenSenseNova/SenseNova-U1) |
| Tuna-2: Pixel Embeddings Beat Vision Encoders for Multimodal Understanding and Generation | arxiv2026 | [Paper](https://arxiv.org/abs/2604.24763)\|[Code](https://github.com/facebookresearch/tuna-2) |
| HiDream-O1-Image: A Natively Unified Image Generative Foundation Model with Pixel-level Unified Transformer | arxiv2026 | [Paper](https://arxiv.org/abs/2605.11061)\|[Code](https://github.com/HiDream-ai/HiDream-O1-Image) |

--------------------------------------------------------------------------------------

## Others
| **Title** | **Venue** |  **Links** |
|:--------|:--------:|:--------:|
| WavTTS: Towards High-Quality Zero-Shot TTS via Direct Raw Waveform Modeling | arxiv2026 | [Paper](https://arxiv.org/abs/2606.03455)\|[Code](https://github.com/cwx-worst-one/WavTTS) |
| WavFlow: Audio Generation in Waveform Space | arxiv2026 | [Paper](https://arxiv.org/abs/2605.18749)\|[Code](https://github.com/facebookresearch/WavFlow) |
