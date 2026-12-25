from pathlib import Path

content = r'''<div align="center">

# ⚡ MAHENDRA BONDRE

### `Aspiring LLM Engineer` · `Generative AI` · `AI/ML`

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00E5FF&center=true&vCenter=true&width=700&lines=Building+my+future+with+AI;Learning+Python+%7C+ML+%7C+LLMs;Exploring+RAG+and+Transformer+Architectures" alt="Typing SVG" />

<br/>

<a href="https://github.com/YOUR_GITHUB_USERNAME">
  <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile"/>
</a>
<img src="https://img.shields.io/badge/Focus-Generative%20AI-7B2FF7?style=for-the-badge&logo=openai&logoColor=white" alt="Generative AI"/>
<img src="https://img.shields.io/badge/Status-Always%20Learning-00C853?style=for-the-badge" alt="Always Learning"/>

</div>

---

## 🧬 `whoami`

```python
class MahendraBondre:
    def __init__(self):
        self.role = "Computer Science Engineering Student"
        self.goal = "Become an LLM / Generative AI Engineer"
        self.current_focus = [
            "Python & DSA",
            "Machine Learning fundamentals",
            "Deep Learning & Transformers",
            "LLMs, Generative AI & RAG"
        ]
        self.mindset = "Learn • Build • Improve"

    def say_hi(self):
        return "Turning curiosity into code! 🚀"
```

- 🧠 Exploring how **Large Language Models** work and how to build applications with them.
- 🐍 Strengthening Python, OOP, and problem-solving skills.
- 🔬 Learning the foundations of Machine Learning and Deep Learning.
- 🔎 Exploring **Retrieval-Augmented Generation (RAG)** and transformer architecture.
- 🎯 Working toward an internship and a career in Generative AI.

---

## 🛠️ Tech Stack & Learning Path

### 💻 Programming & Development

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/JavaScript-Learning-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript learning"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/React-Learning-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React learning"/>
</p>

### 🧠 AI, ML & Data

<p>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Machine_Learning-Learning-8A2BE2?style=for-the-badge" alt="Machine Learning learning"/>
  <img src="https://img.shields.io/badge/Deep_Learning-Learning-6A5ACD?style=for-the-badge" alt="Deep Learning learning"/>
  <img src="https://img.shields.io/badge/NLP-Learning-00897B?style=for-the-badge" alt="NLP learning"/>
  <img src="https://img.shields.io/badge/LLMs-Exploring-412991?style=for-the-badge&logo=openai&logoColor=white" alt="LLMs exploring"/>
  <img src="https://img.shields.io/badge/RAG-Exploring-FF6F00?style=for-the-badge" alt="RAG exploring"/>
  <img src="https://img.shields.io/badge/Transformers-Exploring-F9AB00?style=for-the-badge" alt="Transformers exploring"/>
</p>

### ⚙️ Tools

<p>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

---

## 🎯 2027 Mission Board

| Mission | Status |
|:--|:--:|
| Strengthen Python & DSA | 🔄 In progress |
| Learn Machine Learning | 📚 Learning |
| Study Deep Learning & neural networks | 📚 Learning |
| Understand Transformer architecture | 📚 Learning |
| Build LLM-powered applications | 🎯 Upcoming |
| Develop practical RAG projects | 🎯 Upcoming |
| Learn FastAPI & Docker | 🎯 Upcoming |
| Apply for AI / LLM internships | 🎯 Goal |

---

## 📊 GitHub Dashboard

> Replace `YOUR_GITHUB_USERNAME` below with your GitHub username to activate these cards.

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>

<img width="90%" src="https://streak-stats.demolab.com?user=YOUR_GITHUB_USERNAME&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

</div>

---

## 🌌 The Developer Mindset

<div align="center">

### `CODE. LEARN. BUILD. REPEAT.`

*I may be at the beginning of my journey, but every line of code moves me forward.*

**Building skills today. Engineering intelligent systems tomorrow.** ⚡

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/Thanks%20for%20visiting!-00E5FF?style=for-the-badge&labelColor=111827" alt="Thanks for visiting"/>

⭐ If you find my learning journey interesting, feel free to connect!

</div>
'''

path = Path("/mnt/data/README.md")
path.write_text(content, encoding="utf-8")
print(f"Created {path} — {path.stat().st_size:,} bytes")

