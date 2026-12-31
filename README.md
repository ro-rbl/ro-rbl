<img src="https://raw.githubusercontent.com/ro-rbl/ro-rbl/main/cos-wave.svg" width="100%" alt="cosine wave">

### Local AI & Apple Silicon Systems Lab

Building zero-dependency tools, raw Apple Silicon GPU kernels, and reproducible experiments to push small local models past their limits on a 24 GB M4 MacBook Air + Colab T4.

👉 **[Read the full overview, empirical findings & SVG charts in `local-ai-lab`](https://github.com/ro-rbl/local-ai-lab)**

| Layer | Projects |
| :--- | :--- |
| **Bare Silicon & Compression** | **[m4-metal-lab](https://github.com/ro-rbl/m4-metal-lab)** *(raw Metal `Q4_0` 3.9× vs `fp16`)* · **[bit-cliff](https://github.com/ro-rbl/bit-cliff)** *(5-sweep compression & 28-layer fragility)* · **[token-boost](https://github.com/ro-rbl/token-boost)** *(zero-attention multi-token heads, 1.52× exact on M4)* |
| **Test-Time Compute & Training** | **[sleep-scale](https://github.com/ro-rbl/sleep-scale)** *(local Ollama scaling harness)* · **[bug-coach](https://github.com/ro-rbl/bug-coach)** *(1.5B critic QLoRA & reasoning-floor ablation)* · **[think-trim](https://github.com/ro-rbl/think-trim)** *(52.6% `<think>` waste analyzer)* |
| **Deterministic Verification** | **[cite-or-die](https://github.com/ro-rbl/cite-or-die)** *(offline PDF verbatim quote verifier)* · **[diff-cite](https://github.com/ro-rbl/diff-cite)** *(local PR diff verifier)* · **[mcp-diet](https://github.com/ro-rbl/mcp-diet)** *(MCP token-tax auditor)* |
| **Local Agent Ops** | **[shed](https://github.com/ro-rbl/shed)** *(local GPU/RAM & Colab scheduler)* · **[agent-friction](https://github.com/ro-rbl/agent-friction)** · **[agentignore](https://github.com/ro-rbl/agentignore)** |
