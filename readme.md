<div align="center">

<!-- 动态打字机效果 -->
<img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+SC&weight=500&size=28&duration=4000&pause=1500&color=58A6FF&center=true&vCenter=true&repeat=true&width=620&height=60&lines=Hey+%F0%9F%91%8B%2C+I'm+Chenyu;CS+Student+from+Zhejiang+University" alt="Chenyu He · Computer Science at Zhejiang University" />

<!-- 社交链接 -->
<br/>
<a href="https://hechenyu.xin/"><img src="https://img.shields.io/badge/Website-HECHENYU.XIN-58A6FF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Personal website" /></a>
&nbsp;
<a href="mailto:hechenyu@zju.edu.cn"><img src="https://img.shields.io/badge/Email-hechenyu%40zju.edu.cn-58A6FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Chenyu He" /></a>
&nbsp;
<a href="https://github.com/ChenyuHeee"><img src="https://img.shields.io/github/followers/ChenyuHeee?style=for-the-badge&logo=github&color=58A6FF" alt="GitHub followers" /></a>

</div>

### About

I'm a computer science undergraduate in the Turing Class at **Zhejiang University** (Class of 2029).

I work on **LLM serving and post-training**. I'm especially interested in how to manage model weights and KV caches for long-context inference.

[Blog](https://hechenyu.xin/blog/) · [Google Scholar](https://scholar.google.com/citations?user=QArnJQgAAAAJ)

### Open source

<table width="100%">
<tr><td>

**[OnePass](https://github.com/ChenyuHeee/OnePass)** — streaming Qwen2.5-0.5B inference on the Nexys A7-100T

The board has 128 MiB of DDR2, but the model's dense matrices occupy 264.98 MiB even at 4 bits per weight. OnePass runs on a single 75 MHz RV32IMA core and streams the weights from microSD one layer at a time, reading each tile only once during prefill.

In a single on-board comparison with 64 input tokens and 2 output tokens, OnePass read **85.67% fewer bytes** from storage and reduced **end-to-end latency by 44.34%** relative to the original memory-mapped engine.

[Interactive report](https://hechenyu.xin/onepass/en/) · [中文版](https://hechenyu.xin/onepass/) · [PDF](https://hechenyu.xin/onepass/en/onepass.pdf)

</td></tr>
<tr><td>

**[FlashML-org/FreeToken](https://github.com/FlashML-org/FreeToken)** — serving engine for frontier MoE models on desktop hardware

Contributed to the **block-FP8 CPU MoE expert GEMV** path: found and fixed a silent-correctness bug in the quantization scale-bank stride handling, added an AVX-512F kernel tier for CPUs without the BF16 extension, and built a float64 parity harness for the fp8 decode.

Merged in [#662](https://github.com/FlashML-org/FreeToken/pull/662) &nbsp;·&nbsp; [`95ac86f`](https://github.com/FlashML-org/FreeToken/commit/95ac86f21567bc244c7a9d91972838fbf049b4ed)

</td></tr>
</table>

### Papers

- **ICLR 2027** (accepted) · [Humanize MLE Agents: Multi-Agent Session Alternation Beyond Single-Agent Limits](https://openreview.net/forum?id=7cXKYYPmCt)
- **ACM TURC 2026** · [R/W Cache: Read/Write-Aware KV-Cache Tiering for LLM Serving with CXL Memory](https://doi.org/10.1145/3833142.3833181)
- **Preprint** · [Token Economics for LLM Agents: A Dual-View Study from Computing and Economics](https://arxiv.org/abs/2605.09104)

### Selected awards

- **Grand Prize (特等奖)** · Undergraduate Scientific Research Division, 2nd National “AI + Energy” Science and Technology Innovation Competition for University Students (ENGIPOWER Cup), 2026
- **ByteDance Excellent Poster Award** · Turing Student Forum, ACM TURC 2026, for *R/W Cache*

<div align="center">

<!-- 技术栈图标动画 -->
<!--<img src="https://skillicons.dev/icons?i=swift,python,c,html,css,js,git,github,vscode&theme=dark" />-->

<!-- GitHub Streak 动画 -->
<!--<img src="https://streak-stats.demolab.com?user=ChenyuHeee&theme=transparent&hide_border=true&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF&sideLabels=58A6FF&dates=888888" />-->

<!-- GitHub Activity Graph -->
<!--<img src="https://github-readme-activity-graph.vercel.app/graph?username=ChenyuHeee&theme=react-dark&hide_border=true&area=true&bg_color=00000000&color=58A6FF&line=58A6FF&point=FFFFFF" width="95%"/>-->

<!-- 吃豆人贡献图 -->
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ChenyuHeee/ChenyuHeee/output/pacman-contribution-graph.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ChenyuHeee/ChenyuHeee/output/pacman-contribution-graph-dark.svg">
  <img alt="Pacman Contribution Graph" src="https://raw.githubusercontent.com/ChenyuHeee/ChenyuHeee/output/pacman-contribution-graph.svg">
</picture>

<!-- Profile Views -->
<!--<img src="https://komarev.com/ghpvc/?username=ChenyuHeee&color=58A6FF&style=flat-square&label=VISITORS" />-->

</div>
