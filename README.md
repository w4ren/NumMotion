# NumMotion: Precise Numerical Control for 3D Human Motion Generation

**Wenhao Ren**<sup>1</sup>, **Nicholas King**<sup>1</sup>, **Vibhu Singh**<sup>1</sup>, **Andrew McCulloch**<sup>2</sup>, **Rose Yu**<sup>1</sup>  
<sup>1</sup>Department of Computer Science and Engineering, University of California San Diego  
<sup>2</sup>Department of Bioengineering, University of California San Diego

**[[Paper PDF (Direct)]](https://raw.githubusercontent.com/w4ren/NumMotion/main/NumMotion_Paper.pdf)** · **[[Paper PDF (GitHub Viewer)]](./NumMotion_Paper.pdf)** · **[[WTHPA Stanford Symposium Abstract & Poster]](https://humanperformancealliance.org/symposium2026/posters-d1h/#D1H-P42)**

*Presented at the Wu Tsai Human Performance Alliance (WTHPA) Research Symposium at Stanford (Nov. 2026); under review at the Learning for Dynamics and Control Conference (L4DC 2027).*

---

## Abstract

Existing generative 3D human motion models can generate realistic movements but struggle to meet numerical targets. This limits their use for controlled biomechanical comparisons in sports research, which require varying specific movement characteristics. We propose **NumMotion**, a lightweight adaptation framework for precise numerical control of movement characteristics in text-conditioned 3D human motion generation. NumMotion conditions a frozen generator on explicit numerical inputs through a compact adapter. We use direct numeric losses to match requested values and Jacobian regularization to encourage proportional changes in one controlled property while limiting unintended changes in the other. NumMotion is implemented on three 3D human motion generators: **MDM**, **MoMask**, and **T2M-GPT**. In addition, we introduce a kinematic benchmark based on **NimblePhysics** covering seven movement categories, with two numerical controls per category, to evaluate target success and motion quality of NumMotion. We demonstrate that our framework meets the requested numerical target in **94%** of trials for MDM + NumMotion versus **9%** for baseline MDM, **59%** for T2M-GPT + NumMotion versus **7%** for baseline T2M-GPT, and **88%** for MoMask + NumMotion versus **11%** for baseline MoMask.

## Target Control Accuracy Across Generator Architectures

| Backbone Architecture | Generator Family | Baseline Target Success | **+ NumMotion (Ours)** |
| :--- | :--- | :---: | :---: |
| **MDM** | Diffusion | 9% | **94%** |
| **MoMask** | Masked-Token | 11% | **88%** |
| **T2M-GPT** | Autoregressive | 7% | **59%** |

## Code & Benchmark Release

Training, NimblePhysics evaluation benchmark scripts, and adapter checkpoints are being prepared for public release.
