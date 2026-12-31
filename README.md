<!-- HEADER: animated name, split into its real GPT-2 tokens. Files: header-dark.svg, header-light.svg -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg" />
  <img alt="Owais Shaikh, LLM engineer working on transformers, fine-tuning, text generation and LLM backends" src="./header-light.svg" width="100%" />
</picture>

<!-- INTRO: focus, current job, contact -->
I take language models apart to see how they work, then build with them. The numbers under my name are its real GPT-2 token IDs.

Currently a Junior AI/ML Engineer at Fidar Imex, Mumbai · [LinkedIn](https://www.linkedin.com/in/mohammed-owais-shaikh-ai/) · [Email](mailto:owais.shaikh.ml.engineer@gmail.com)

<br>
<br>

<!-- MAIN PROJECT: one LLM, stage by stage -->
### Inside a language model

**GPT-style transformer**: GPT-2's architecture written in PyTorch, then taught to follow instructions.

| | Stage | What happens |
| :--- | :--- | :--- |
| `1` | **Tokenize** | Byte-pair encoding with a 50,257-token vocabulary |
| `2` | **Attend** | 12 transformer blocks, 12 causal attention heads each, 1,024-token context |
| `3` | **Load** | OpenAI's pretrained GPT-2 124M weights, mapped into my own layers |
| `4` | **Fine-tune** | 40,000 instruction samples with loss masking and early stopping |
| `5` | **Generate** | Temperature and top-k sampling |

<br>
<br>

<!-- PROJECTS WITH LLMS: the newest first. For the next project, copy the part between START and END. -->
### Built on language models

<!-- START -->
[**Done**](https://github.com/Owais-AI-ML-Engineer/done-react-native-fastapi): a voice to-do app. You speak in any language, and an LLM turns it into a structured task.

<a href="https://github.com/Owais-AI-ML-Engineer/done-react-native-fastapi">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Owais-AI-ML-Engineer/done-react-native-fastapi/main/docs/images/hero-dark.svg" />
    <img alt="Remind me to wash my bike on Sunday at 3 becomes a task with a title, a group and a reminder" src="https://raw.githubusercontent.com/Owais-AI-ML-Engineer/done-react-native-fastapi/main/docs/images/hero-light.svg" width="100%" />
  </picture>
</a>

<br>

| | What I built | How |
| :--- | :--- | :--- |
| `LLM` | **Structured output** | Speech to a fixed JSON schema, checked again by the backend |
| `LLM` | **Safe fallback** | Several keys and models, each tried at most once |
| `API` | **Backend** | Python and FastAPI, as a modular monolith with borders guarded by a test |
| `DATA` | **Offline sync** | PostgreSQL, numbered changes, the newest change wins |
| `APP` | **Android app** | React Native and TypeScript |

<br>

[See the architecture, in pictures](https://github.com/Owais-AI-ML-Engineer/done-react-native-fastapi#architecture)
<!-- END -->

<br>
<br>

<!-- TOOLKIT: tool badges -->
### Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)

<br>

<!-- MORE: click to expand -->
<details>
<summary>Before LLMs</summary>
<br/>

Speech emotion recognition · Drowsiness detection · Face recognition attendance · Movie recommender

</details>

<br>

<details>
<summary>Background</summary>
<br/>

- BTech in Computer Science (AI & ML), M. H. Saboo Siddik College of Engineering, 2025, CGPI 8.44
- Smart India Hackathon 2023 Grand Finalist, leading a team of six ([certificate](https://drive.google.com/file/d/1aAw4brjEdgk7V-FAcAVVH7JtOih5kpQw/view))
- 2nd Runner-Up, CIIA National Competition, leading a team of four ([certificate](https://drive.google.com/file/d/1UBc7V9H57dBHvH4cNDfI0Xs84NKO-uLJ/view))

</details>

<br>

<!-- NEXT -->
**Next token:** RAG, LLM evaluation and AI agents.
