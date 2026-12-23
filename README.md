<h1 align="center">
  <img align="left" src="assets/rwr.gif" width="14%" alt="">
  <img align="right" src="assets/spacer.svg" width="14%" alt="">
  RwR: Reconstructing High&#8209;Resolution Features without Reconstruction Loss
</h1>

<p align="center">
  <a href="https://2minkyulee.github.io/">MinKyu Lee</a><sup>1</sup>,
  <a href="https://plan-code.notion.site/Eunseo-Koh-971cf8aa8a42465c844567db9ef57269">Eunseo Koh</a><sup>1</sup>,
  <a href="https://kangrnin.github.io/">Kangmin Seo</a><sup>1</sup>,
  <a href="https://orcid.org/0000-0001-6843-5949">Hyun-Cheol Kim</a><sup>2</sup>,
  <a href="https://orcid.org/0000-0002-0742-5429">Hyon-Gon Choo</a><sup>2</sup>,
  <a href="https://sites.google.com/site/jaepilheo/">Jae-Pil Heo</a><sup>1</sup><br>
  <sup>1</sup> Sungkyunkwan University<br>
  <sup>2</sup> Electronics and Telecommunications Research Institute
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.36271"><img src="https://img.shields.io/badge/arXiv-2612.36271-b31b1b.svg?logo=arxiv&amp;logoColor=white" alt="arXiv:2612.36271"></a>
  <a href="https://2minkyulee.github.io/RwR-ProjectPage/"><img src="https://img.shields.io/badge/Project_Page-2563eb.svg" alt="Project Page"></a>
  <a href="https://opensource.org/license/mit"><img src="https://img.shields.io/badge/License-MIT-238636.svg" alt="MIT License"></a>
</p>

**RwR** learns upsampling kernels directly from similarities between high- and low-resolution features. A single checkpoint works across vision foundation models.

![Upsampled features and aggregation kernels for RwR, PixelUp, NAF, and AnyUp](assets/teaser.jpg)

## TODO

- [ ] We plan to release the training and inference code in **January 2027**, once the code release approval process is complete.

## Benchmark rankings

**RwR** leads on all eight accuracy metrics and is the fastest of the four universal upsamplers at **19.24 FPS**.

| Method | VOC | ADE20K | NYUv2 | RADSeg | COD10K | DIS5K | VOC @4 | NYUv2 @4 | FPS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| AnyUp<br><sub>[GitHub](https://github.com/wimmerth/anyup) · [arXiv](https://arxiv.org/abs/2510.12764)</sub> | 3rd | 4th | 🥈 | 4th | 4th | 4th | 4th | 3rd | 4th |
| NAF<br><sub>[GitHub](https://github.com/valeoai/NAF) · [arXiv](https://arxiv.org/abs/2511.18452)</sub> | 4th | 3rd | 3rd | 3rd | 3rd | 3rd | 3rd | 🥈 | 3rd |
| PixelUp<br><sub>[GitHub](https://github.com/deepankkumar/PixelUp) · [arXiv](https://arxiv.org/abs/2608.02792)</sub> | 🥈 | 🥈 | 4th | 🥈 | 🥈 | 🥈 | 🥈 | 4th | 🥈 |
| **RwR**<br><sub>[Project Page](https://2minkyulee.github.io/RwR-ProjectPage/)</sub> | 🥇 | 🥇 | 🥇 | 🥇 | 🥇 | 🥇 | 🥇 | 🥇 | 🥇 |

<sub>🥇 First · 🥈 Second · @4 measures accuracy within 4 px of object boundaries. FPS is for the upsampler alone on an RTX 3090.</sub>

## Citation

If you use RwR in your research, please cite [our paper](https://arxiv.org/abs/2612.36271).

```bibtex
@misc{lee2026rwrreconstructinghighresolutionfeatures,
  title         = {{RwR}: Reconstructing High-Resolution Features without Reconstruction Loss},
  author        = {MinKyu Lee and Eunseo Koh and Kangmin Seo and Hyun-Cheol Kim and Hyon-Gon Choo and Jae-Pil Heo},
  year          = {2026},
  eprint        = {2612.36271},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.36271}
}
```

## Acknowledgments

We thank the authors of AnyUp, NAF, and PixelUp for their excellent work on universal feature upsampling and for sharing their code. We adapted the RGB guidance branch and Spiral RoPE from PixelUp and the training loop from NAF.

## License

We plan to release the original RwR code under the [MIT License](https://opensource.org/license/mit). Third-party code and model weights remain subject to their respective licenses.
