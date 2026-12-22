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

## Computer vision

| Project | What it does and how |
|:--|:--|
| [**Volleyball Analysis**](https://github.com/Tusha435/Volleyball-Analysis) | Tracks players, referees and the ball in match video, and sorts players into teams. The camera moves, so it estimates a homography between frames to keep the net and referee zones in place. Kalman filters and Hungarian matching hold the IDs. |
| [**Football Player Re-ID**](https://github.com/Tusha435/Football_Id_Matching) | Keeps each footballer's ID through occlusions by combining motion prediction, jersey colour and a limit on how far a player can move between frames. The [technical report](https://github.com/Tusha435/Football_Id_Matching/blob/main/tracking-report.md) covers what worked and what didn't. |
| [**Detector Comparison**](https://github.com/Tusha435/Explorium_Computer_Vision) | Puts SSD, Faster R-CNN, YOLOv8, YOLOv11 and DETR behind one interface, so you can run them on the same image or video and compare. |
| [**Computer Vision for All**](https://github.com/Tusha435/Computer_Vision_for_all) | A learning toolkit that runs from filters and Fourier transforms to feature matching, classical ML, and document, face and gesture projects. |

## Agents and RAG

| Project | What it does and how |
|:--|:--|
| [**Agentic Problem Solver**](https://github.com/Tusha435/Agentic_Problem_Solver) | Streams Class 9 maths solutions step by step, like a teacher at a whiteboard. Classifier, planner, solver and teacher stages, with SymPy doing the algebra. Works without an API key. |
| [**Ultimate RAG**](https://github.com/Tusha435/Ultimate_RAG) | Searches technical PDFs, including their formulas, tables and diagrams. Meaning, keyword and formula searches run separately, then rank fusion merges the results. |
| [**Mental Wellness Bot**](https://github.com/Tusha435/Mental_health_CB) | A LangGraph agent that plans, retrieves, answers, then reviews its own answer. You can add your own documents and web pages to its knowledge base. |

## Products and experiments

| Project | What it does and how |
|:--|:--|
| [**Project Screens**](https://github.com/Tusha435/Project_Screens) | A story reader that illustrates only the moments that matter, starting with Deep Blue vs Kasparov. It scores every paragraph, shows fewer pictures as you read on, and explains each choice in a "Why?" view. |
| [**Stock Prediction Platform**](https://github.com/Tusha435/News_Sentiment_Analysis) | Combines price history, company fundamentals and news sentiment to model stock movement. Uses XGBoost and random forests, validated in time order, with a FastAPI and React dashboard. |
| [**NOVA**](https://github.com/Tusha435/nova-tshirt-studio) | Turns a text prompt into a T-shirt design you can see in 3D and try on from a photo. Two LangChain tools behind an agent, with a React Three Fiber storefront. |
| [**FinBuddy**](https://github.com/Tusha435/FinBuddy) | A money coach for young Indians, with goal planning, an emergency fund calculator, savings forecasts and an AI chat. |
| [**Spark vs Blaze**](https://github.com/Tusha435/JUMD) | A two-player stick-figure fighting game in the browser. About 1,500 lines of plain JavaScript, with no game engine. |

## Built, but not on GitHub yet

- **Ragator:** a WhatsApp tutor that answers from course material, replies with audio and caches similar questions.
- **VideoGraph:** a video summariser built with LangGraph, Whisper and FastAPI.
- **VERBA:** a physics sandbox game where you write rules in plain language and an LLM compiles them into the world.
- **Knowing when to stop:** an experiment that ends an LLM's answer when its end-of-text probability spikes. It cut output by about 27% on Qwen2.5-0.5B and 81% on SmolLM2-360M. I haven't published a quality comparison yet.

## Everything else

<details>
<summary><b>Smaller builds, take-home projects, data analysis and coursework</b></summary>

**Smaller builds**

- [**Student AI Companion**](https://github.com/Tusha435/Student_AI_Companion): a support chatbot concept for school students, with mood tracking and crisis detection.
- [**Data Science Interview Prep**](https://github.com/Tusha435/DataScience_Interview_Prep): a Next.js app for collecting interview questions, sharing solutions and bookmarking them.
- [**Esthetic Image Cropper**](https://github.com/Tusha435/Esthetic_Image_Cropper): crop any shape out of a photo, then add effects such as oil painting, neon or comic.
- [**DSA Patterns Guide**](https://github.com/Tusha435/Claude_Data_Structure_and_Algorithm_Guide): common algorithm patterns with Python implementations.
- [**Portfolio**](https://github.com/Tusha435/Portfolio): a Next.js portfolio site with case-study pages.
- [**The Blooming Portfolio**](https://github.com/Tusha435/Portfolio_No_1): an animated portfolio you navigate through a flower menu.

**Take-home projects**

- [**Wellness Q&A Agent**](https://github.com/Tusha435/ASSIGNMENT_NOV_1): a four-step LangGraph RAG agent with its own evaluation script.
- [**News Classifier**](https://github.com/Tusha435/Ten_Times_Online_Assignment): collects news articles, sorts them by topic with spaCy and stores them in PostgreSQL.
- [**Chat with a Page or PDF**](https://github.com/Tusha435/Hygwell_Assignment): a FastAPI service that answers questions from a web page or PDF, plus a web traffic analysis.
- [**Colon Cancer Classification**](https://github.com/Tusha435/Biodesign-Innovation-Solution-Assignment): classification models on colon cancer data, explained with SHAP.
- [**Retail Sales Analysis**](https://github.com/Tusha435/RocketPay_Assignment): customer value, purchase frequency and sales trends.
- [**Recipe Data Analysis**](https://github.com/Tusha435/Rapidious_Assignment): cleaning and exploring a large recipe dataset.

**Data analysis**

- [**Google Advanced Data Analytics**](https://github.com/Tusha435/Google_Advance_Data_Analytics): course projects, including the Salifort Motors capstone and TikTok video classification.
- [**Power BI Dashboards**](https://github.com/Tusha435/PowerBi-Dashboards): dashboards on staff attrition, consumer complaints, Zomato and more.
- [**CodeForge Internship**](https://github.com/Tusha435/TDS-AVENUE-CODEFORGE): fraud detection, plus Titanic, Iris and Indian film analysis.
- [**GRIP Internship**](https://github.com/Tusha435/Grip_DataScience_BusinessAnalyst_Internship): exploratory analysis of the Iris dataset.

**Foundations**

- [**Machine Learning Projects**](https://github.com/Tusha435/Machine_learning_projects): regression, KNN, SVM, K-means and TensorFlow exercises.
- [**NLP Basics**](https://github.com/Tusha435/NLP_Basics): stemming, lemmatisation, named entities and rule-based sentiment.
- [**Python Assignments**](https://github.com/Tusha435/Assignments): a month of Python, NumPy and regex practice, with solutions.
- [**First Python Exercises**](https://github.com/Tusha435/My_Assignments): where it started.

</details>

## What I work with

**LLM systems:** LangGraph, LangChain, RAG, MCP, ChromaDB, FAISS<br>
**Machine learning:** scikit-learn, XGBoost, PyTorch<br>
**Computer vision:** YOLO, RT-DETR, SAM 2, OpenCV, DeepSORT, ByteTrack<br>
**Backend and data:** Python, FastAPI, Flask, PostgreSQL, ClickHouse, Docker, Azure

## Before this

Before ClearQuote I was a Junior Data Scientist at Motion Education, where I built RAG chatbots for more than 10,000 students. I've also worked as a data analyst at Coditro and a software engineer at Sony India Software Center.

If you're working on agents, tracking or making AI easier to inspect, [email me](mailto:tushar.sinha.435@gmail.com).
