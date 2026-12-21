<div align="center">

<img src="assets/profile-banner.svg" alt="Kiriti Ray Choudhury — Senior Data Scientist & GenAI Systems Architect" width="100%" />

<br/>

<img src="IMG_0066.jpeg" width="140" style="border-radius: 50%;" alt="Kiriti Ray Choudhury" />

<p>
  <a href="https://linkedin.com/in/kiriti-ray-choudhury"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://huggingface.co/Kiriti-Ray"><img src="https://img.shields.io/badge/Hugging%20Face-Kiriti--Ray-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face"></a>
  <a href="mailto:raychoudhurykiriti@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-10B981?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/github/followers/Kiriti96-Ray?style=for-the-badge&color=6366f1&label=Followers" alt="GitHub Followers">
</p>

<p>
  <a href="#-featured-open-source-research"><b>Research</b></a> ·
  <a href="#-production-engineering-milestones"><b>Production Impact</b></a> ·
  <a href="#-technical-ecosystem"><b>Stack</b></a> ·
  <a href="#-achievements--education"><b>Achievements</b></a>
</p>

</div>

---

## About Me

I bridge statistical engineering, systems architecture, and frontier Generative AI research — building reliable **multi-agent runtimes**, **low-bit LLM inference kernels**, **constrained-decoding engines**, and **multimodal document & speech pipelines** with reproducible benchmarks and open weights.

---

## Featured Open-Source Research

### Agentic AI, Inference & Systems

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[`epistemic-kernel`](https://github.com/Kiriti96-Ray/epistemic-kernel)** | Agentic AI Runtime & Safety | Zero-dependency, sharded provenance-semiring (`PosBool[X]`) & lattice-IFC truth-maintenance kernel — `0.0%` injection/laundering ASR, `90%` surgical replan savings, CRC32 + SHA-256 WAL |
| **[`stateqat`](https://github.com/Kiriti96-Ray/stateqat)** | Linear-Attention Quantization | Quantization-aware gate adaptation for low-bit recurrent states in hybrid LLMs (`Gated DeltaNet`, `MXFP4`, `INT2–INT4`, `Triton`) |
| **[`json-spec-decode`](https://github.com/Kiriti96-Ray/json-spec-decode)** | Constrained Speculative Decoding | Schema-aware speculative decoding with deterministic grammar jump-forwarding for structured JSON generation |

### Vision-Language & Document Intelligence

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[`schema-doc-vlm`](https://github.com/Kiriti96-Ray/schema-doc-vlm)** | Document Extraction | Schema-guided LoRA on `PaddleOCR-VL-1.8` with constrained decoding & CORD v2 field-binding experiments |
| **[`arrow-of-time-vlm`](https://github.com/Kiriti96-Ray/arrow-of-time-vlm)** | Temporal VLM Analysis | Frame-order reversal sensitivity in 4-bit quantized `Qwen2.5-VL-3B-Instruct` across synthetic video ablations |
| **[`binding-clip`](https://github.com/Kiriti96-Ray/binding-clip)** | Compositional Vision-Language | Compact image-text models comparing factorized vs. joint caption ranking on `CLEVR-CoGenT` |
| **[`luma-restore`](https://github.com/Kiriti96-Ray/luma-restore)** | Adaptive Vision Inference | Compact low-light image restoration and adaptive multi-pass inference benchmark |

### Speech, Retrieval & Specialized SLMs

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[`hinglish-speech-llm`](https://github.com/Kiriti96-Ray/hinglish-speech-llm)** | Code-Switched ASR | *SwitchHyper*: sub-utterance acoustic routing & chunk-routed speech adapters for Hinglish transcription on Apple Silicon |
| **[`contra`](https://github.com/Kiriti96-Ray/contra)** | Contextual Retrieval | *ConTra* contextual document indexing, semantic search, and TechQA evaluation |
| **[`nemotron-helpdesk-triage`](https://github.com/Kiriti96-Ray/nemotron-helpdesk-triage)** | Enterprise Routing SLM | `Nemotron-Mini-4B` LoRA adapters for IT ticket routing & human-review escalation with reproducible synthetic evals |
| **[`card-intent-qwen`](https://github.com/Kiriti96-Ray/card-intent-qwen)** | Edge Intent Classification | `Qwen2.5-0.5B` LoRA fine-tune for eight Banking77 card-support intents, trained on Apple Silicon |

---

## Production Engineering Milestones

- **Agentic Systems & STP Engines:** Architected an AI-driven Straight-Through Processing (STP) engine automating unstructured financial amortization notes using **Bedrock Sonnet 3.5**, **LangGraph**, and **AutoGen** for real-time code generation.
- **Market Risk Predictive Modeling:** Built a multi-label **XGBoost + Classifier Chain** model predicting activist investor activity across 1,200+ corporations ahead of SEC filings (**5× lift**).
- **High-Fidelity Document Intelligence:** Engineered hierarchical + semantic hybrid chunking pipelines for credit agreements (**0.82 RAGAS score**) alongside OCR-based **HyDE** extractors using **Gemini Flash**.
- **Mathematical Optimization & Digital Twins:** Designed production digital twins using **Google OR-Tools** and **Gurobi (MIP)** under non-linear constraints (**20% CapEx reduction**).
- **Deep RL & Industrial IoT:** Applied **PPO** for real-time energy asset mix decisions (**15% clean-energy gain**) and **XGBoost + LSTM** ensembles on high-frequency sensor data (**30% downtime reduction**).
- **Computer Vision:** Deployed custom **Faster R-CNN** industrial drone defect detection (**0.95 mAP**) and **Siamese LSTM** semantic duplicate search.

---

## Technical Ecosystem

| Domain | Tools & Frameworks |
| :--- | :--- |
| **Agentic AI & LLMs** | `epistemic-kernel`, LangGraph, AutoGen, RAG / GraphRAG, Constrained & Speculative Decoding, Transformers (MoE), GPT / Claude / Gemini / Llama / Qwen |
| **Training & Kernels** | PyTorch, Triton, LoRA / PEFT, Quantization (MXFP4, INT2–INT4), Apple Silicon MPS (`bfloat16`), TensorFlow |
| **Classical ML & CV** | XGBoost, LightGBM, CatBoost, Faster R-CNN, ResNet / EfficientNet, LSTM, BERT / RoBERTa, OR-Tools, Gurobi |
| **Retrieval & MLOps** | FAISS, Pinecone, OpenSearch, LangSmith, MLflow, W&B, Docker, GitHub Actions, Azure DevOps, FastAPI |
| **Cloud Platforms** | AWS (Bedrock, SageMaker, Lambda), Azure (OpenAI Service, AI Search), GCP (Vertex AI), Databricks |

---

## Achievements & Education

- **Enterprise Rising Star Award (Q4 2025):** Recognized for high-impact multi-agent orchestration and document extraction architectures.
- **Double Employee of the Month:** Honored twice for shipping complex production AI systems ahead of schedule.
- **B.Tech, Electrical Engineering** — National Institute of Technology (NIT), Silchar.
