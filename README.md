# Bycha Buxton

I build full-stack AI systems that I can actually run, break, and fix myself — from the silicon up.

Most people talk about AI. I run a home lab that trains, serves, and orchestrates models across a fleet of real hardware. I don't demo on laptops. I demo on a DGX Spark.

---

## The Home AI Lab

Production-grade AI infrastructure, in my house, running 24/7.

| Node | Role | Hardware | Workload |
|------|------|----------|----------|
| **Sparky** (DGX Spark) | Training + Inference | GB10 Grace-Blackwell, 128GB unified | GRPO/RL fine-tuning, vLLM serving, custom CUDA kernels |
| **5090 Workstation** | Heavy Inference | RTX 5090, 32GB VRAM | Multimodal models, high-throughput serving |
| **Mac Studio** (M4 Max) | Control Plane | 36GB unified | Fleet orchestration, Hermes agents, tmux control |
| **Carleton** | Agent Runtime | x86_64, 64GB | g-brain MCP bridge, long-running agent processes |
| **Richie** (Reachy Mini) | Embodied AI | CM4, physical robot | Voice-driven research assistant, Ollama bridge |

### What runs on it

- **GRPO/RL training** on the DGX Spark with TRL/PEFT — actual fine-tuning, not just LoRA on APIs
- **vLLM serving** with custom images (FP8, SM12.1 support)
- **Hermes agent fleet** — persistent agents with memory, cron, delegation, and tool use
- **Ollama bridge** for the robot, turning a Reachy Mini into a voice-activated research assistant
- **MCP bridges** connecting local models to production workflows

### Why this matters

I don't write about AI from theory. Every claim I make is backed by something running on my hardware right now. When I say "I trained a model," I mean I compiled the kernels, debugged the OOMs, and watched the loss curves on my own GPU.

---

## Current Public Projects

| Project | What it does | Stack |
|---------|-------------|-------|
| **[yardsignal-prototype](https://github.com/bbuxton0823/yardsignal-prototype)** | Outdoor inventory intelligence ops — rights-cleared observations → reviewed records → approved signals → customer exports | Next.js 16, React 19, Vite, Cloudflare Workers, Drizzle, Tailwind |
| **[portfolio](https://github.com/bbuxton0823/portfolio)** | Civic + Housing AI portfolio — GPU particle hero, case studies, horizontal work gallery | Vite, React, WebGL |

*More in private — active work on robotics data pipelines, agent orchestration, and civic tech. Ask if you're hiring.*

---

## How I Work

- **Batch execution.** I'd rather ship 10 things rough than 1 thing perfect. Iterate in public.
- **Real hardware.** No "it works on my laptop" — everything runs on the fleet, monitored, logged, tested.
- **Agents as colleagues.** My Hermes agents have memory, schedules, and delegation. They're not chatbots; they're coworkers.
- **Documentation as I go.** If it's not written down, it doesn't exist. Every pipeline has a runbook.

---

## The Platform Thesis

Resumes are dead. Companies don't read them. They check your platform:

- **What you talk about** — I write about running AI infrastructure, not using AI tools
- **What you're passionate about** — Home labs, physical AI, agent orchestration, real training
- **How you educate others** — Every project has docs, runbooks, and public architecture
- **Who follows you** — Building this now. Watch this space.

This GitHub is the platform. The repos are the proof. The posts are coming.

---

## Connect

- **X (Twitter)**: [@aimagery4info](https://x.com/aimagery4info) — company account, transitioning to personal
- **Portfolio**: [work.aimagery.com](https://work.aimagery.com) (private → public soon)
- **Demo**: [yardsignal-prototype-dev.buxtonbycha.workers.dev](https://yardsignal-prototype-dev.buxtonbycha.workers.dev)

---

*"I don't want to hear about your prompt engineering. Show me your loss curves."*
