<picture><source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg"><img alt="Kiran Girishkumar, physical design, RTL to GDSII" src="banner-light.svg" width="100%"></picture>

<p>
<a href="https://kiran-kichu.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-portfolio-dark.svg"><img alt="Portfolio" src="btn-portfolio-light.svg"></picture></a>
<a href="https://linkedin.com/in/kiran-girishkumar-45157b189"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-linkedin-dark.svg"><img alt="LinkedIn" src="btn-linkedin-light.svg"></picture></a>
<a href="https://kiran-kichu.github.io/resume.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-resume-dark.svg"><img alt="Resume" src="btn-resume-light.svg"></picture></a>
<a href="mailto:kirangirishkumar543@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-email-dark.svg"><img alt="Email me" src="btn-email-light.svg"></picture></a>
</p>

RTL-to-GDSII physical design with the open-source flow (OpenROAD, OpenLane, OpenSTA) on Sky130, IHP SG13G2, Nangate45 and ASAP7. Latest: a full RISC-V chip with a digital in-memory computing block. I like finding out *why* a number comes out the way it does.

> 🔎 **Open to Werkstudent roles, internships and Master's thesis topics in physical design** · Erlangen, Germany

<picture><source media="(prefers-color-scheme: dark)" srcset="terminal-dark.svg"><img alt="Terminal replay: PicoRV32 flow closing at 238 MHz with 0 DRC" src="terminal-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg"><img alt="" src="divider-light.svg" width="100%"></picture>

## ⚡ Featured: PhyFlow, a timing and IR-drop closure agent

<picture><source media="(prefers-color-scheme: dark)" srcset="timing-dark.svg"><img alt="A register-to-register timing path: data must arrive before the clock edge" src="timing-light.svg" width="100%"></picture>

PhyFlow keeps every path like this one closed. An LLM picks the next fix, OpenSTA / OpenROAD measure it on a copy of the design, and plain Python decides whether it stays.

```text
LLM picks move ─▶ apply to copy ─▶ measure ─▶ hard limits? ─▶ real gain? ─▶ in budget? ─▶ ✅ keep
```

| PicoRV32 @ 3.8 ns | Area to close it | Sparse-PDN IR drop |
|:---:|:---:|:---:|
| **WNS −0.38 → 0 ns** | **+10 µm²** | **78.6 → 15.3 mV** |

<p>
<a href="https://sta-agent-docker.fly.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-demo-dark.svg"><img alt="Live demo" src="btn-demo-light.svg"></picture></a>
<a href="https://github.com/kiran-kichu/sta-timing-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="btn-code-dark.svg"><img alt="Code" src="btn-code-light.svg"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg"><img alt="" src="divider-light.svg" width="100%"></picture>

## 🧱 Projects

<p>
<a href="https://github.com/kiran-kichu/Parameterised-in-memory-column-ROWS-4-16-32-tested"><picture><source media="(prefers-color-scheme: dark)" srcset="card-imc-dark.svg"><img alt="RISC-V chip with in-memory computing on IHP SG13G2: 4.4x faster NN" src="card-imc-light.svg" width="49%"></picture></a>
<a href="https://github.com/kiran-kichu/picorv32-physical-design"><picture><source media="(prefers-color-scheme: dark)" srcset="card-picorv32-dark.svg"><img alt="PicoRV32 RISC-V: 238 MHz on Sky130" src="card-picorv32-light.svg" width="49%"></picture></a>
<a href="https://github.com/kiran-kichu/systolic-array-ai-accelerator"><picture><source media="(prefers-color-scheme: dark)" srcset="card-systolic-dark.svg"><img alt="8x8 systolic-array MAC: 625 MHz on Nangate45" src="card-systolic-light.svg" width="49%"></picture></a>
<a href="https://github.com/kiran-kichu/soc-pdn-sky130"><picture><source media="(prefers-color-scheme: dark)" srcset="card-soc-dark.svg"><img alt="Hierarchical SoC and power grid: 11 µV worst IR drop" src="card-soc-light.svg" width="49%"></picture></a>
<a href="https://github.com/kiran-kichu/ibex-mcmm-asap7"><picture><source media="(prefers-color-scheme: dark)" srcset="card-ibex-dark.svg"><img alt="Ibex multi-corner sign-off on ASAP7" src="card-ibex-light.svg" width="49%"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="systolic-dark.svg"><img alt="Animated 8x8 systolic array" src="systolic-light.svg" width="440"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg"><img alt="" src="divider-light.svg" width="100%"></picture>

## 🔬 One experiment, three power grids

<picture><source media="(prefers-color-scheme: dark)" srcset="pdn-dark.svg"><img alt="IR drop for three power grids: 78.6, 33.7 and 15.3 mV" src="pdn-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg"><img alt="" src="divider-light.svg" width="100%"></picture>

## 📝 Things I learned the hard way

<details>
<summary><b>Reported fmax is a guess</b></summary>
<br>
The critical path moves as the clock tightens. On PicoRV32 it shrank 29.5% once the constraint forced faster adders and upsizing. Sweep and see what closes.
</details>

<details>
<summary><b>Decap doesn't help static IR drop</b></summary>
<br>
A capacitor is invisible to DC analysis. The apparent gain came from removed filler cells; only wider or denser straps moved the worst case.
</details>

<details>
<summary><b>Put limits between the steps, not on them</b></summary>
<br>
A 6.0 µm² per-move cap sat just under Sky130's 6.26 µm² upsize step and silently blocked good fixes. 7.0 µm² fixed it.
</details>

<picture><source media="(prefers-color-scheme: dark)" srcset="divider-dark.svg"><img alt="" src="divider-light.svg" width="100%"></picture>

## 🛠️ Tools

`OpenROAD` · `ORFS` · `OpenLane` · `OpenSTA` · `Yosys` · `Magic` · `KLayout` · `IHP SG13G2` · `Verilog` · `C` · `Tcl` · `Python` · `Docker`

<sub>Currently: writing up the in-memory computing chip for SMACD 2027 · studying in-/near-memory computing (FAU seminar) · learning German (A1)</sub>
