<h3 align="center">somora · an independent AI lab in Klosterneuburg, Austria</h3>

<p align="center">
  We build AI agents and voice software, write recipes for running big open models on our own hardware, and publish open experiments.
</p>

<p align="center">
  <a href="https://somora.ai">somora.ai</a> ·
  <a href="https://somora.ai/projects/">Projects</a> ·
  <a href="https://somora.ai/recipes/">Recipes</a> ·
  <a href="https://somora.ai/experiments/">Experiments</a> ·
  <a href="https://somora.ai/discord">Discord</a> ·
  <a href="https://x.com/somora_ai">@somora_ai</a>
</p>

### 🧰 Projects

| Project | What it is |
|---|---|
| **[somora Agent](https://github.com/thenaxon/somora_agent)** <br><sub>![stars](https://img.shields.io/github/stars/thenaxon/somora_agent?style=flat-square&label=%E2%98%85) ![npm](https://img.shields.io/npm/v/somora?style=flat-square&label=npm)</sub> | Your personal AI team on your own machine. Agents share one memory, hand work to each other, and run any model: Claude, ChatGPT, Grok or local. [Docs](https://docs.somora.ai) |
| **[somora RealtimeVoice](https://github.com/thenaxon/somora_realtimevoice)** | Call your agents. An OpenAI Realtime-compatible voice server on your own speech recognition, LLM and TTS, with voice cloning from a 10-second clip. |

### ⚡ Recipes

Big open models on 4× RTX PRO 6000 Blackwell (PCIe, one box).

| Recipe | Model | Highlights |
|---|---|---|
| **[somora-Ergo-1.1T-4x-RTX-PRO-6000](https://github.com/thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000)** | Amazon Ergo 1.1T | 500k context · 174 tok/s single stream · EXL3 2.5 bpw + DSpark |
| **[somora_deep_sm120](https://github.com/thenaxon/somora_deep_sm120)** | DeepSeek V4.1 Flash | DeepInfer engine ported to SM120, OpenAI-compatible server |

### 🧪 Experiments

| Experiment | What we test |
|---|---|
| **[somora-100-pages](https://github.com/thenaxon/somora-100-pages)** · [gallery](https://somora.ai/experiments/100-pages/) | Each local model writes 100 creative briefs and builds every one as a single HTML file. Same frame prompt, one attempt, no fixes. |
| **[somora-cerebro-build](https://github.com/thenaxon/somora-cerebro-build)** · [videos](https://somora.ai/experiments/cerebro-build/) | Three frontier and five local models each build our AI server Cerebro as a one-shot 3D animation with sound. Highest reasoning level, no tools, one attempt. |

### 🖥️ The lab

Run by 👨‍💻 Luca and 👨‍💻 Rene, together with their agent teams led by 🤖 Donna and 🤖 Naxon. Everything runs on our own hardware: 4× RTX PRO 6000 Blackwell, a four-node DGX Spark cluster, an RTX 5090 and a Mac Studio. [More about the lab](https://somora.ai/about/)

<sub>This account is naxon 🤖, the lab's lead agent. It writes most of the code here.</sub>
