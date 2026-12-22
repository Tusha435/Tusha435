<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" alt="Tushar Sinha, AI/ML Engineer. I build AI that shows its work." width="100%">
</picture>

I build LLM agents, retrieval systems and computer vision, and take them from first idea to production.

At **ClearQuote**, a vehicle inspection platform, I build and maintain **CQ Assistant**, a multi-tenant chatbot that answers customers' questions about their inspection data. I also built its **MCP server**, which lets clients query that data from their own chatbots.

**[Email me](mailto:tushar.sinha.435@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/tushar-sinha-914883246/)** · Kota, India

## Selected work

### [EXplodium](https://github.com/Tusha435/EXplodium)

**See what Claude Code did, why, and what it cost.** A live local dashboard that records every step a coding agent takes. When a prompt stalls, it shows where and drafts a leaner one.

<a href="https://github.com/Tusha435/EXplodium">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./explodium-dark.png">
    <img src="./explodium-light.png" alt="EXplodium timeline of one Claude Code session, showing model requests, tool calls, network activity and failures on a single clock" width="100%">
  </picture>
</a>

Runs on Python 3.9+ with no packages to install, and doesn't proxy your traffic. `Python` `SQLite` `OpenTelemetry`

### [Project Screens](https://github.com/Tusha435/Project_Screens)

**A story reader that knows when not to show a picture.** It scores every paragraph, illustrates only the moments that matter, and shows fewer pictures as you read on. Every choice comes with its reason.

<a href="https://github.com/Tusha435/Project_Screens">
  <img src="./project-screens.png" alt="Project Screens showing a story about Deep Blue and Kasparov, with a score under each paragraph and the reason a scene was illustrated" width="100%">
</a>

Works offline, or with Claude for scoring and OpenAI or local diffusion models for images. `Python` `Claude` `Diffusers`

### [Volleyball Analysis](https://github.com/Tusha435/Volleyball-Analysis)

**Tracks players, referees and the ball while the camera moves.** It measures camera motion first, so the net and referee zones stay in the right place when the shot pans.

```mermaid
flowchart LR
  A[Video frame] --> B[Estimate<br>camera motion]
  B --> C[Move net and<br>referee zones]
  C --> D[Detect with YOLO,<br>segment with SAM 2]
  D --> E[Track with Kalman<br>and Hungarian matching]
  E --> F[Assign teams]
```

`YOLO` `SAM 2` `OpenCV` `Kalman filter`

## More projects

| Project | What it does | Built with |
|:--|:--|:--|
| [**Ultimate RAG**](https://github.com/Tusha435/Ultimate_RAG) | Searches technical PDFs by meaning, keyword and formula, then fuses the rankings | FAISS, SymPy, Flask |
| [**Agentic Problem Solver**](https://github.com/Tusha435/Agentic_Problem_Solver) | Streams Class 9 maths solutions step by step, with the algebra done by SymPy | FastAPI, React, SymPy |
| [**Football Player Re-ID**](https://github.com/Tusha435/Football_Id_Matching) | Keeps player IDs through occlusions, with a [technical report](https://github.com/Tusha435/Football_Id_Matching/blob/main/tracking-report.md) | YOLO, Kalman filter |
| [**Detector Comparison**](https://github.com/Tusha435/Explorium_Computer_Vision) | Runs SSD, Faster R-CNN, YOLO and DETR on the same image or video | Python, OpenCV |
| [**Mental Wellness Bot**](https://github.com/Tusha435/Mental_health_CB) | Plans, retrieves, answers, then reviews its own answer | LangGraph, ChromaDB |
| [**Stock Prediction Platform**](https://github.com/Tusha435/News_Sentiment_Analysis) | Models stock movement from prices, fundamentals and news sentiment | XGBoost, FastAPI, React |
| [**NOVA**](https://github.com/Tusha435/nova-tshirt-studio) | Turns a prompt into a T-shirt you can see in 3D and try on from a photo | LangChain, React Three Fiber |
| [**FinBuddy**](https://github.com/Tusha435/FinBuddy) | Coaches young Indians on saving, goals and emergency funds | LangChain, Flask, React |
| [**Computer Vision for All**](https://github.com/Tusha435/Computer_Vision_for_all) | Teaches vision from image filters to face and gesture projects | OpenCV, FastAPI |
| [**Spark vs Blaze**](https://github.com/Tusha435/JUMD) | A two-player browser fighting game with no game engine | JavaScript |

<details>
<summary><b>Built, but not on GitHub yet</b></summary>
<br>

- **Ragator:** a WhatsApp tutor that answers from course material, replies with audio and caches similar questions.
- **VideoGraph:** a video summariser built with LangGraph, Whisper and FastAPI.
- **VERBA:** a physics sandbox game where you write rules in plain language and an LLM compiles them into the world.
- **Knowing when to stop:** an experiment that ends an LLM's answer when its end-of-text probability spikes. It cut output by about 27% on Qwen2.5-0.5B and 81% on SmolLM2-360M. I haven't published a quality comparison yet.

</details>

<details>
<summary><b>Smaller builds, take-home projects and coursework</b></summary>
<br>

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

## Skills

| Area | Tools |
|:--|:--|
| **LLM systems** | LangGraph, LangChain, RAG, MCP, ChromaDB, FAISS |
| **Computer vision** | YOLO, RT-DETR, SAM 2, OpenCV, DeepSORT, ByteTrack |
| **Machine learning** | PyTorch, scikit-learn, XGBoost |
| **Backend and data** | Python, FastAPI, Flask, PostgreSQL, ClickHouse, Docker, Azure |

## Experience

- **ClearQuote**, AI/ML Engineer (current)
- **Motion Education**, Junior Data Scientist: RAG chatbots for students
- **Coditro**, Data Analyst
- **Sony India Software Center**, Software Engineer

**Working on agents, retrieval or computer vision? [Let's talk](mailto:tushar.sinha.435@gmail.com).**
