<div align="center">

<img src="./static/image/MiroFish_logo_compressed.jpeg" alt="MiroFish Logo" width="75%"/>

<a href="https://trendshift.io/repositories/16144" target="_blank"><img src="https://trendshift.io/api/badge/repositories/16144" alt="666ghj%2FMiroFish | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

A simple and universal swarm intelligence engine for predicting anything
</br>
<em>Build a parallel world, simulate collective behavior, and test futures before they happen.</em>

<a href="https://www.shanda.com/" target="_blank"><img src="./static/image/shanda_logo.png" alt="666ghj%2FMiroFish | Shanda" height="40"/></a>

[![GitHub Stars](https://img.shields.io/github/stars/666ghj/MiroFish?style=flat-square&color=DAA520)](https://github.com/666ghj/MiroFish/stargazers)
[![GitHub Watchers](https://img.shields.io/github/watchers/666ghj/MiroFish?style=flat-square)](https://github.com/666ghj/MiroFish/watchers)
[![GitHub Forks](https://img.shields.io/github/forks/666ghj/MiroFish?style=flat-square)](https://github.com/666ghj/MiroFish/network)
[![Docker](https://img.shields.io/badge/Docker-Build-2496ED?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com/)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/666ghj/MiroFish)

[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/channels/1469200078932545606/1469201282077163739)
[![X](https://img.shields.io/badge/X-Follow-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/mirofish_ai)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/mirofish_ai/)

[English](./README.md)

</div>

## Overview

**MiroFish** is a multi-agent prediction engine that turns real-world seed material into a high-fidelity parallel digital world. Upload a report, article, policy draft, story, or other source material, describe the future scenario you want to test, and MiroFish builds a graph-grounded simulation world populated by agents with memory, behavior, and social dynamics.

Inside that world, thousands of agents can react, interact, amplify information, and evolve collectively. You can observe the result from a control-plane view, inspect the graph as it changes, generate a report, and continue talking to the simulated world after the run.

> You provide: source material plus a natural-language prediction or simulation goal  
> MiroFish returns: a detailed forecast report and an interactive simulated world you can explore further

### Vision

MiroFish aims to make collective-intelligence simulation practical for both serious decision support and creative exploration.

- For macro use cases, it acts as a rehearsal lab for policy, crisis response, strategy, and communications.
- For individual users, it acts as a playful sandbox for alternate futures, fictional worlds, and thought experiments.

From high-stakes forecasting to imaginative simulation, MiroFish helps turn every "what if" into something observable.

## Live Demo

Try the online demo here: [mirofish-live-demo](https://666ghj.github.io/mirofish-demo/)

## Screenshots

<div align="center">
<table>
<tr>
<td><img src="./static/image/Screenshot/screenshot-1.png" alt="Screenshot 1" width="100%"/></td>
<td><img src="./static/image/Screenshot/screenshot-2.png" alt="Screenshot 2" width="100%"/></td>
</tr>
<tr>
<td><img src="./static/image/Screenshot/screenshot-3.png" alt="Screenshot 3" width="100%"/></td>
<td><img src="./static/image/Screenshot/screenshot-4.png" alt="Screenshot 4" width="100%"/></td>
</tr>
<tr>
<td><img src="./static/image/Screenshot/screenshot-5.png" alt="Screenshot 5" width="100%"/></td>
<td><img src="./static/image/Screenshot/screenshot-6.png" alt="Screenshot 6" width="100%"/></td>
</tr>
</table>
</div>

## Demo Videos

### 1. Wuhan University public-opinion simulation and MiroFish walkthrough

<div align="center">
<a href="https://www.bilibili.com/video/BV1VYBsBHEMY/" target="_blank"><img src="./static/image/wuhan-university-demo-cover.png" alt="MiroFish Demo Video" width="75%"/></a>

Click the image to watch a full walkthrough built from a Wuhan University public-opinion report.
</div>

### 2. Dream of the Red Chamber lost-ending simulation

<div align="center">
<a href="https://www.bilibili.com/video/BV1cPk3BBExq" target="_blank"><img src="./static/image/dream-of-the-red-chamber-demo-cover.jpg" alt="MiroFish Demo Video" width="75%"/></a>

Click the image to watch MiroFish simulate and extrapolate a lost ending from the first 80 chapters of *Dream of the Red Chamber*.
</div>

More examples for finance, policy, and current-events forecasting are planned.

## Workflow

1. **Graph Build**: extract real-world signals, inject memory, and build a GraphRAG knowledge graph
2. **Environment Setup**: generate personas, relationships, and simulation configuration
3. **Run Simulation**: execute the dual-platform simulation with dynamic memory updates
4. **Report Generation**: let Report Agent investigate and write a structured forecast report
5. **Interaction**: continue chatting with Report Agent or with individuals inside the simulated world

## Quick Start

### Option 1: Source setup

#### Prerequisites

| Tool | Version | Description | Check |
|------|---------|-------------|-------|
| **Node.js** | 18+ | Frontend runtime with npm | `node -v` |
| **Python** | >=3.11, <=3.12 | Backend runtime | `python --version` |
| **uv** | Latest | Python package manager | `uv --version` |

#### 1. Configure environment variables

```bash
cp .env.example .env
```

Then edit `.env` and fill in the required API keys.

Required variables:

```env
# LLM API configuration
# Any OpenAI-compatible provider should work.
# qwen-plus is a good default starting point.
LLM_API_KEY=your_api_key
LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
LLM_MODEL_NAME=qwen-plus

# Zep Cloud configuration
ZEP_API_KEY=your_zep_api_key
```

#### 2. Install dependencies

```bash
# Install root, frontend, and backend dependencies
npm run setup:all
```

Or install in steps:

```bash
# Install root and frontend dependencies
npm run setup

# Install backend dependencies and create the virtual environment
npm run setup:backend
```

#### 3. Start the app

```bash
# Start both frontend and backend from the repo root
npm run dev
```

Service URLs:

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:5001`

Run services individually:

```bash
npm run backend
npm run frontend
```

### Option 2: Docker

```bash
cp .env.example .env
docker compose up -d
```

By default Docker reads `.env` from the repo root and exposes ports `3000` and `5001`.

## Community

The MiroFish team is hiring for full-time and internship roles. If you are interested in multi-agent systems and LLM applications, send your resume to `mirofish@shanda.com`.

## Acknowledgments

MiroFish is strategically supported and incubated by Shanda Group.

The simulation engine is powered by **[OASIS](https://github.com/camel-ai/oasis)**. Thanks to the CAMEL-AI team for their open-source work.

## Project Stats

<a href="https://www.star-history.com/#666ghj/MiroFish&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=666ghj/MiroFish&type=date&legend=top-left" />
 </picture>
</a>
