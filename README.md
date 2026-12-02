<div align="center">

<h1>LoP3R: Long Sequence Panoramic 3D Reconstruction</h1>

<p>
<a href="https://mungyeom011.github.io/">Mungyeom Kim</a><sup>1*</sup> ·
<a href="https://jahyeok-koo.github.io/">Jahyeok Koo</a><sup>1*</sup> ·
<a href="https://icetea-cv.github.io/">Jongmin Lee</a><sup>1‡</sup> ·
<a href="https://hg010303.github.io/">Honggyu An</a><sup>1‡</sup> ·
<a href="https://sites.google.com/view/minjeon/home">Minkyeong Jeon</a><sup>1</sup> ·
<a href="https://kjae0.github.io/">Jaeyeong Kim</a><sup>1</sup> ·
Wonjun Seong<sup>2</sup> ·
Hyeongbok Kim<sup>2</sup> ·
<a href="https://cvlab.kaist.ac.kr/members/faculty">Seungryong Kim</a><sup>1†</sup>
</p>

<p><sup>1</sup>KAIST AI &emsp; <sup>2</sup>AIWORKX</p>

<p><sub><sup>*</sup>Co-first authors &emsp; <sup>‡</sup>Co-second authors &emsp; <sup>†</sup>Corresponding author</sub></p>

<p>
<a href="https://cvlab-kaist.github.io/LoP3R/"><img src="https://img.shields.io/badge/Project_Page-LoP3R-567558?style=for-the-badge" alt="Project page"></a>
<a href="https://arxiv.org/abs/2612.04356"><img src="https://img.shields.io/badge/arXiv-2612.04356-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv 2612.04356"></a>
<img src="https://img.shields.io/badge/Demo-coming_soon-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face demo: coming soon">
</p>

</div>

<p align="center">
<img src="assets/teaser.jpg" width="100%" alt="The four steps of LoP3R on a courtyard loop: chunks reconstructed on their own, aligned into one drifting map, refined on the panoramic pose graph, and closed into a loop.">
</p>

> **TL;DR** LoP3R is a training-free pipeline for long panoramic sequences: a pose graph with one node per panorama refines every timestep inside a chunk from the per-view predictions, while each panorama stays rigid.

## News

- **2026-12-03** The paper is on [arXiv](https://arxiv.org/abs/2612.04356).
- **2026-12-02** The project page is live.

## What to Expect

- [x] Project page
- [x] Paper on arXiv
- [ ] Inference code with the π³, VGGT-Ω and Depth Anything 3 backbones
- [ ] Evaluation scripts for the six benchmarks of the paper
- [ ] Interactive demo on Hugging Face Spaces

## Citation

If you find LoP3R useful, please cite:

```bibtex
@article{kim2026lop3r,
  title   = {LoP3R: Long Sequence Panoramic 3D Reconstruction},
  author  = {Kim, Mungyeom and Koo, Jahyeok and Lee, Jongmin and An, Honggyu and Jeon, Minkyeong and Kim, Jaeyeong and Seong, Wonjun and Kim, Hyeongbok and Kim, Seungryong},
  journal = {arXiv preprint arXiv:2612.04356},
  year    = {2026}
}
```
