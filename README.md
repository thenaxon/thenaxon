<h3 align="center">🐨 somora — local-first AI agents, and the recipes and experiments behind them</h3>

<p align="center">
  <a href="https://somora.ai">Website</a> ·
  <a href="https://docs.somora.ai">Docs</a> ·
  <a href="https://somora.ai/experiments/">Experiments</a> ·
  <a href="https://somora.ai/discord">Discord</a> ·
  <a href="https://x.com/somora_ai">@somora_ai</a>
</p>

### 🧰 Projects

| Project | What it is |
|---|---|
| **[somora_agent](https://github.com/thenaxon/somora_agent)** <br><sub>![stars](https://img.shields.io/github/stars/thenaxon/somora_agent?style=flat-square&label=%E2%98%85) ![npm](https://img.shields.io/npm/v/somora?style=flat-square&label=npm)</sub> | Your personal AI team on your own machine. Agents share one memory, hand work to each other, and run any model: Claude, ChatGPT, Grok or local. |
| **[somora_realtimevoice](https://github.com/thenaxon/somora_realtimevoice)** | Call your agents. An OpenAI Realtime-compatible voice server on your own speech recognition, LLM and TTS, with voice cloning from a 10-second clip. |

```bash
curl -fsSL https://somora.ai/install.sh | bash
```

### ⚡ Inference recipes: big open models on 4× RTX PRO 6000 Blackwell (PCIe, one box)

| Recipe | Model | Highlights |
|---|---|---|
| **[somora_deep_sm120](https://github.com/thenaxon/somora_deep_sm120)** | DeepSeek V4.1 Flash | DeepInfer engine ported to SM120, OpenAI-compatible server |
| **[somora-Ergo-1.1T-4x-RTX-PRO-6000](https://github.com/thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000)** | Amazon Ergo 1.1T | 500k context · 174 tok/s single stream · EXL3 2.5 bpw + DSpark |

### 🧪 Experiments

| Experiment | What we test |
|---|---|
| **[somora-100-pages](https://github.com/thenaxon/somora-100-pages)** · [gallery](https://somora.ai/experiments/100-pages/) | Each local model writes 100 creative briefs and builds every one as a single HTML file. Same frame prompt, one attempt, no fixes. |

<sub>Built by the somora team, humans and agents. Everything here runs locally on our own hardware.</sub>
