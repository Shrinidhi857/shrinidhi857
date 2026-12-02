<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=32&duration=2800&pause=2000&color=A9FEF7&center=true&vCenter=true&width=940&lines=Hi+%F0%9F%91%8B%2C+I'm+Shrinidhi;Software+Engineer+%7C+AI+%26+ML+Builder;SIH+2025+Finalist;Turning+Ideas+Into+Code" alt="Typing SVG" />
</div>

<div align="center">
  
  [![Portfolio](https://img.shields.io/badge/Portfolio-A9FEF7?style=for-the-badge&logo=vercel&logoColor=black)](https://shrinidhi-pink.vercel.app/)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shrinidhi-achar-292717294/)
  [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shrinidhiachar857@gmail.com)
  [![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/)

</div>

---

## 👨‍💻 About Me

🌟 I'm an **Information Science & Engineering** undergrad at **RV College of Engineering, Bengaluru**, passionate about building AI-powered products end-to-end — from ML pipelines to production infrastructure.

- 🎓 B.E. in Information Science and Engineering, RVCE  — Class of 2027
- 🏆 **Smart India Hackathon 2025 Finalist** for *Sanjaya*, a real-time sign language interpretation system
- 🔭 Currently building **AI education tools**, **RAG-based research assistants**, and **computer vision systems**
- 🌱 Exploring **Mobile Development**, **Applied Machine Learning**, and **Agentic AI**
- 📫 Reach me at **shrinidhiachar857@gmail.com**
- ⚡ Fun fact: I enjoy turning ideas into reality through code!

---

## 🚀 Featured Projects

### 🎬 [Theoria AI](https://github.com/) — AI-Powered Educational Video Platform
`FastAPI` `React` `TypeScript` `Gemini` `Manim` `PostgreSQL` `FFmpeg` `AWS (EC2, RDS, S3)` `Nginx`
- Built an **8-stage pipeline** that turns a math/CS prompt into a narrated **Manim** video: lesson plan, scene decomposition, **Gemini** code generation, render, then **gTTS** narration aligned to scenes with **FFmpeg**.
- Had Gemini emit a **JSON animation DSL** instead of raw Manim code; a validation layer rejects malformed scenes before compilation, catching render failures early.
- Deployed on **EC2** behind **Nginx (HTTPS)** with **PostgreSQL on RDS**, assets in **S3**, and **JWT/OAuth** authentication.

### 📚 [ResearchMate AI](https://github.com/) — RAG-Powered Research Assistant
`FastAPI` `LangChain` `Gemini` `PostgreSQL + pgvector` `Docker` `GitHub Actions` `AWS EKS`
- Built a **FastAPI** backend (REST, WebSocket, SSE) for research-PDF upload, project-scoped **RAG** Q&A and streamed summaries; **PostgreSQL + pgvector** hold both relational data and embeddings.
- Implemented **RAPTOR-style hierarchical retrieval** (UMAP + GMM clustering, summary tree in pgvector) with a fast mode (2 levels, 3,500-char chunks) and a deep mode (3 levels, 2,000-char chunks).
- Built a **Gemini LaTeX agent** that edits a paper, compiles with `pdflatex` and feeds errors back, bounded by 20 steps, 20 compile retries and a 180 s timeout, with truncated context and observation windows.
- Shipped via **GitHub Actions** (ruff, **108 pytest tests**) to **AWS EKS**: OIDC to ECR, IRSA for S3, HPA at 1–2 replicas.

### ✏️ Real-Time Chalk Stroke Extraction System
`Python` `OpenCV` `YOLOv8` `NumPy`
- Recovered chalkboard writing from lecture video: HSV masking, Canny edges and Hough-line validation isolate strokes, and **YOLOv8** segmentation masks the instructor to suppress occlusion artifacts.
- Designed **Temporal Confidence Voting**, committing a stroke only after consistent detection across frames: **97.41% precision** at **>25 FPS**.

### 🤟 Sanjaya — Real-Time Sign Language Interpreter · *SIH 2025 Finalist*
`Raspberry Pi 5` `Python` `MediaPipe` `Transformers` `Flutter` `Bluetooth`
- Built an end-to-end sign language interpretation system combining computer vision, transformer-based gesture recognition, and text-to-speech.
- Engineered a low-latency, on-device inference pipeline using **MediaPipe** landmark extraction and transformer models for dynamic gesture classification.
- Trained on a self-collected dataset of **30+ gestures**, reaching **97% accuracy**.
- Implemented **Bluetooth** communication between a Raspberry Pi 5 and a Flutter app for real-time wireless speech synthesis and portable assistive communication.

---

## 🛠️ Tech Stack

<table>
<tr><td valign="top" width="120"><b>Languages</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/python/3776AB" title="Python"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/typescript/3178C6" title="TypeScript"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/javascript/F7DF1E" title="JavaScript"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/cplusplus/00599C" title="C++"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/dart/0175C2" title="Dart"/>

</td></tr>
<tr><td valign="top"><b>Web Dev</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/react/61DAFB" title="React"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/nodedotjs/339933" title="Node.js"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/flask/FFFFFF" title="Flask"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/fastapi/009688" title="FastAPI"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/postgresql/4169E1" title="PostgreSQL"/>

</td></tr>
<tr><td valign="top"><b>Cloud & DevOps</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/amazonaws/FF9900" title="AWS"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/docker/2496ED" title="Docker"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/nginx/009639" title="Nginx"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/git/F05032" title="Git"/>

</td></tr>
<tr><td valign="top"><b>LLM / AI Stack</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/langchain/1C3C3C" title="LangChain"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/googlegemini/8E75B2" title="Gemini"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/chromadb/FF6F00" title="ChromaDB"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/ollama/FFFFFF" title="Ollama"/>

</td></tr>
<tr><td valign="top"><b>Mobile Dev</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/flutter/02569B" title="Flutter"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/firebase/FFCA28" title="Firebase"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/androidstudio/3DDC84" title="Android Studio"/>

</td></tr>
<tr><td valign="top"><b>ML & Data</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/opencv/5C3EE8" title="OpenCV"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/pandas/150458" title="Pandas"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/scikitlearn/F7931E" title="Scikit-learn"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/numpy/013243" title="NumPy"/>

</td></tr>
<tr><td valign="top"><b>Tools</b></td><td>

<img width="42" height="42" src="https://cdn.simpleicons.org/visualstudiocode/007ACC" title="VS Code"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/jupyter/F37626" title="Jupyter"/>&nbsp;&nbsp;
<img width="42" height="42" src="https://cdn.simpleicons.org/powerbi/F2C811" title="Power BI"/>

</td></tr>
</table>



<div align="center">

### 📊 GitHub Stats

<img src="https://github-readme-stats.vercel.app/api?username=shrinidhi857&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Stats" height="165"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=shrinidhi857&theme=tokyonight&hide_border=true" alt="GitHub Streak" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shrinidhi857&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" height="165"/>

### 👀 Profile Views

![Profile Views](https://komarev.com/ghpvc/?username=shrinidhi857&color=blueviolet&style=for-the-badge)

</div>
