<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" alt="Tushar Sinha. I build AI that shows its work." width="100%">
</picture>

I'm an AI/ML Engineer at **ClearQuote**, a vehicle inspection platform. I build **CQ Assistant**, the multi-tenant chatbot its customers use to ask questions of their inspection data. I also built the company's **MCP server**, so clients in the US, EU and Australia can query that data from their own chatbots.

Outside work I build computer vision systems and tools that make AI easier to inspect.

[LinkedIn](https://www.linkedin.com/in/tushar-sinha-914883246/) · [tushar.sinha.435@gmail.com](mailto:tushar.sinha.435@gmail.com) · Kota, India

## EXplodium: see why Claude Code did that

<a href="https://github.com/Tusha435/EXplodium">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./explodium-dark.png">
    <img src="./explodium-light.png" alt="EXplodium dashboard: a timeline of one Claude Code session, with lanes for you, the model, tools, network and problems" width="100%">
  </picture>
</a>

A coding agent makes dozens of decisions you never see. [**EXplodium**](https://github.com/Tusha435/EXplodium) records each one on a live local dashboard: what Claude Code did, the reasoning behind it, how long it took and what it cost. When a prompt stalls, it shows where and drafts a leaner one.

It needs Python 3.9+ and nothing else. No packages, no proxying your traffic.

```bash
git clone https://github.com/Tusha435/EXplodium
python3 EXplodium/install.py /path/to/your/project
```

## More things I've built

| Project | What it does | The interesting part |
|:--|:--|:--|
| [**Volleyball Analysis**](https://github.com/Tusha435/Volleyball-Analysis) | Tracks players, referees and the ball in match video, and sorts players into teams | The camera moves, so it estimates a homography between frames to keep the net and referee zones in place. Kalman filters and Hungarian matching hold the IDs |
| [**Project Screens**](https://github.com/Tusha435/Project_Screens) | A story reader that illustrates only the moments that matter, starting with Deep Blue vs Kasparov | It scores every paragraph, then shows fewer pictures as you read on. A "Why?" view explains each choice |
| [**Agentic Problem Solver**](https://github.com/Tusha435/Agentic_Problem_Solver) | Streams Class 9 maths solutions step by step, like a teacher at a whiteboard | Classifier, planner, solver and teacher stages, with SymPy doing the algebra. Works without an API key |
| [**Ultimate RAG**](https://github.com/Tusha435/Ultimate_RAG) | Searches technical PDFs, including their formulas, tables and diagrams | Meaning, keyword and formula searches run separately, then rank fusion merges the results |
| [**NOVA**](https://github.com/Tusha435/nova-tshirt-studio) | Turns a text prompt into a T-shirt design you can see in 3D and try on from a photo | Two LangChain tools behind an agent, with a React Three Fiber storefront |
| [**Spark vs Blaze**](https://github.com/Tusha435/JUMD) | A two-player stick-figure fighting game in the browser | About 1,500 lines of plain JavaScript, with no game engine |

## What I work with

**LLM systems:** LangGraph, LangChain, RAG, MCP, ChromaDB, FAISS<br>
**Computer vision:** PyTorch, YOLO, RT-DETR, SAM 2, OpenCV, DeepSORT, ByteTrack<br>
**Backend and data:** Python, FastAPI, Flask, PostgreSQL, ClickHouse, Docker, Azure

## Before this

Before ClearQuote I was a Junior Data Scientist at Motion Education, where I built RAG chatbots for more than 10,000 students. I've also worked as a data analyst at Coditro and a software engineer at Sony India Software Center.

If you're working on agents, tracking or making AI easier to inspect, [email me](mailto:tushar.sinha.435@gmail.com).
