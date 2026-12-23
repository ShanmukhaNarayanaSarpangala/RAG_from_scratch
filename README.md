<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:b91c1c,50:8c1515,100:450a0a&height=120&section=header&text=RAG%20from%20Scratch&fontSize=42&fontColor=ffffff&fontAlignY=50" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=8C1515&center=true&vCenter=true&width=520&lines=Document+Q%26A+Assistant+%7C+Semantic+Retrieval" alt="Typing SVG" />
</p>

<p align="center">
  <b>Python & Gradio • BAAI/bge-small-en-v1.5 • Cosine Similarity • Optional OpenAI GPT</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/EMBEDDINGS-BGE--SMALL--EN--V1.5-8c1515?style=for-the-badge&labelColor=555555" alt="Embeddings" />
  <img src="https://img.shields.io/badge/RETRIEVAL-COSINE%20SIMILARITY-111111?style=for-the-badge&labelColor=555555" alt="Retrieval" />
  <img src="https://img.shields.io/badge/UI-GRADIO-8c1515?style=for-the-badge&labelColor=555555" alt="Gradio" />
  <img src="https://img.shields.io/badge/PYTHON-3.x-111111?style=for-the-badge&labelColor=555555" alt="Python" />
</p>

<br/>

<p>
  <img src="https://img.shields.io/badge/OVERVIEW-8c1515?style=for-the-badge" alt="Overview" />
</p>

**RAG from Scratch** is a lightweight, end-to-end **Retrieval-Augmented Generation (RAG)** web application built with **Python** and **Gradio**. Users can upload multiple **PDF** or **TXT** documents and ask natural-language questions to retrieve the most semantically relevant passages using **`BAAI/bge-small-en-v1.5`** embeddings and cosine similarity.

When configured with an optional **OpenAI API key**, the pipeline passes top retrieved chunks to **GPT-3.5-turbo** for concise answer synthesis. Every query is processed independently with **no query or document history stored**.

<br/>

<p>
  <img src="https://img.shields.io/badge/HOW%20IT%20WORKS-8c1515?style=for-the-badge" alt="How It Works" />
</p>

| Stage | Component | Description |
| :--- | :--- | :--- |
| **1. Ingestion** | PyMuPDF (`fitz`) | Extracts raw text from uploaded PDF and TXT files |
| **2. Chunking** | Text Splitter | Splits documents into smaller semantic chunks stored in JSON |
| **3. Embedding** | `BAAI/bge-small-en-v1.5` | Encodes chunks and queries into dense vector representations |
| **4. Retrieval** | NumPy Cosine Similarity | Ranks and retrieves top relevant text snippets |
| **5. Generation** | OpenAI GPT-3.5-turbo *(optional)* | Synthesizes direct answers from the retrieved context |

<br/>

<p>
  <img src="https://img.shields.io/badge/KEY%20FEATURES-8c1515?style=for-the-badge" alt="Key Features" />
</p>

* **Multi-File Upload:** Upload and query multiple PDF or TXT documents simultaneously.
* **Custom Vector Storage:** Lightweight JSON store for chunks and embeddings—no external vector DB needed.
* **Dual Output Modes:** Returns retrieved passages standalone, or concise LLM answers with an OpenAI API key.
* **Privacy-Focused:** Processes each query statelessly without storing conversation or document history.

<br/>

<p>
  <img src="https://img.shields.io/badge/INSTALLATION%20%26%20USAGE-8c1515?style=for-the-badge" alt="Installation and Usage" />
</p>

```bash
git clone [https://github.com/ShanmukhaNarayanaSarpangala/RAG_from_scratch.git](https://github.com/ShanmukhaNarayanaSarpangala/RAG_from_scratch.git)
cd RAG_from_scratch
pip install -r requirements.txt
```

Set your OpenAI API key *(optional, required only for LLM-generated answers)*:

```python
import os
os.environ["OPENAI_API_KEY"] = "your_openai_api_key_here"
```

Run the application:

```bash
python app.py
```

<br/>

<p>
  <img src="https://img.shields.io/badge/EXAMPLE%20Q%26A-8c1515?style=for-the-badge" alt="Example Q&A" />
</p>

| Question | Answer |
| :--- | :--- |
| *What is the resume owner’s name?* | **SHANMUKHA NARAYANA S** |
| *Where did they win first place?* | **Winner (1st Place) – Hackathon at IIT Mandi** |

<br/>

<p>
  <img src="https://img.shields.io/badge/FOLDER%20STRUCTURE-8c1515?style=for-the-badge" alt="Folder Structure" />
</p>

```text
RAG_from_scratch/
├── documents/          # Uploaded PDF / TXT files
├── database/           # JSON data store for chunks & embeddings
├── app.py              # Main Gradio + processing script
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

<br/>

<p>
  <img src="https://img.shields.io/badge/TECH%20STACK-8c1515?style=for-the-badge" alt="Tech Stack" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python%203.x-111111?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Gradio-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PyMuPDF%20(fitz)-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Transformers-111111?style=for-the-badge&logo=huggingface&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-111111?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OpenAI%20GPT--3.5--turbo-111111?style=for-the-badge&logo=openai&logoColor=white" />
</p>

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/AUTHOR-Shanmukha%20Narayana%20Sarpangala-111111?style=for-the-badge&labelColor=555555" />
  <a href="https://orcid.org/0009-0008-8446-8618">
    <img src="https://img.shields.io/badge/ORCID-0009--0008--8446--8618-8c1515?style=for-the-badge&labelColor=555555" />
  </a>
  <a href="https://www.linkedin.com/in/shanmukha-narayana">
    <img src="https://img.shields.io/badge/LINKEDIN-CONNECT-8c1515?style=for-the-badge&labelColor=555555" />
  </a>
</p>
