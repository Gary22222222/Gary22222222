<p align="center">
  <img src="assets/header.svg" width="100%" alt="Jianghui Sun — AI systems, agent memory, and multimodal learning. MCS at UIUC and Research Assistant at UIUC SSAIL.">
</p>

<p align="center">
  <a href="https://gary22222222.github.io/cs409-mp0/"><img src="assets/website.svg" height="40" alt="Personal website"></a>
  &nbsp;
  <a href="mailto:jianghuisun69@gmail.com"><img src="assets/email.svg" height="40" alt="Get in touch"></a>
  &nbsp;
  <a href="assets/Jianghui_Sun_CV.pdf"><img src="assets/resume.svg" height="40" alt="View résumé"></a>
</p>

<p align="center">
  <b>Seeking Summer 2027 AI/ML, MLE, or SWE internships</b><br>
  MCS student at the University of Illinois Urbana-Champaign and Research Assistant at UIUC SSAIL.<br>
  I work on LLM serving, agent memory and evaluation, and accessible multimodal AI.
</p>

## 🔵 Research & engineering experience

<table>
<tr>
<td width="50%" valign="top">

### Benchmarking disaggregated LLM serving on NVIDIA GH200

**UIUC SSAIL · Research Assistant** · Aug 2026–Present  
**Benchmarking project completed** · [dynosim-pd](https://github.com/Gary22222222/dynosim-pd)

Benchmarked prefill/decode-disaggregated LLM serving on NVIDIA GH200 GPUs. Paired **1,600 SGLang requests** with DynoSim predictions across eight configurations to compare latency and throughput.

Profiled GPU execution with **Nsight Systems** and instrumented NIXL transfers with **NVTX**. Verified KV transfer sizes across **4,249 attention records** and evaluated transfer-time predictions in **720 held-out trials**.

`SGLang` `DynoSim` `GPU profiling`

</td>
<td width="50%" valign="top">

### DARKMEM — The Memory Streetlight Effect

**UIUC · CS546 team research project** · Aug–Dec 2026  
**Completed** · [CS546 project repository (private)](https://github.com/Gary22222222/cs546-orgmem)

Studied when LLM agents should edit memory and how rewards affect those decisions. With Qwen3-8B LoRA, damage-aware rewards reduced memory damage on no-edit decisions from **30.4% to 0.5%**, while answer accuracy went from **88.0% to 88.4%**.

Built a benchmark that flags invalid or missing values, lost provenance, and scope-resolution failures across **11,163 training**, **2,549 development**, and **2,509 held-out decisions**. Compared clipped policy gradients, GRPO, full-information regression, frozen Qwen3 features, and Qwen3-8B LoRA under controlled reward budgets.

Identified reward blind spots across base memory, PlugMem, and MAGMA. Evaluated STALE, MemoryAgentBench, and AgentStream.

`Agent memory` `Reinforcement learning` `Evaluation`

</td>
</tr>
</table>

### Vision-language understanding

**Research Assistant · Xi’an Jiaotong-Liverpool University** · Nov 2025–Jan 2026

- Built a fine-grained emoji-understanding pipeline integrating DINOv2 visual representations with Qwen-VL language generation to capture subtle expression cues.
- Designed a feature-alignment adapter connecting DINOv2 embeddings to Qwen-VL vision inputs, enabling expression-conditioned descriptions without retraining the full language model.

### EmoSound — Emotion-aware multimodal agents

**Research Assistant · Xi’an Jiaotong-Liverpool University** · Sep–Nov 2025  
**First author** · [Published paper on Springer](https://link.springer.com/chapter/10.1007/978-981-92-3586-5_24) · [CLIP fine-tuning code](https://github.com/Gary22222222/Fine-tuning-part-of-EmoSound)

- Adapted frozen CLIP ViT-B/32 with eight learnable soft prompts and cross-attention to recognize 18 emotions across 1,613 images, achieving **82.44% Top-1 accuracy** and **82.31% macro F1**.
- Built a VLM/LLM-agent workflow with top-5 semantic retrieval from 287 audio clips and evaluated it in a 10-participant study.

### Air quality forecasting

**ML Algorithm Engineering Intern · RocKontrol Technology Group** · Jun–Aug 2024

- Built **PyTorch forecasting models on 40k+ records** of air quality, emissions, and meteorological data.
- Compared **RNN, LSTM, GRU, and Transformer** architectures using **24-hour sliding-window histories**.
- Predicted **PM2.5, O3, and AQI** over **6-, 12-, and 24-hour horizons**.

> **~12% lower RMSE** with LSTM versus the baseline RNN, with stable performance across forecast horizons.

## 🟠 Selected projects

| Project | What I built | Focus |
| :--- | :--- | :--- |
| **[Cardinal — LLM-Powered Email and Document Agent](https://github.com/Gary22222222/cardinal-agent-deploy)**<br>Nov–Dec 2026 | Built a Python agent with schema-validated tool calls, rolling summaries, bounded execution, and a 32K-token context budget. Implemented multi-hop BM25 retrieval, query refinement, evidence deduplication, and source checks for cited email IDs and quotes. Dockerized a web app with Microsoft Graph OAuth 2.0/PKCE, concurrent digests, and live browser traces. | `Python`<br>`BM25 / RAG`<br>`Docker` |
| **[Recoverable Tool-Calling Agent & Evaluation Framework](https://github.com/Gary22222222/cs329z-hw2)**<br>Dec 2026 | Built a Dockerized evaluation with nine black-box test groups and deterministic faults covering crashes, response loss, and concurrency. A DeepSeek-powered mini-SWE-agent earned full verifier reward in **5/5 scored attempts** (one setup timeout excluded). The reference implementation uses durable execution IDs, SQLite transaction locking, bounded retries, and result caching. | `Python`<br>`DeepSeek / Harbor`<br>`SQLite / Docker` |
| **Cross-modal Audio Generation**<br>Jun–Sep 2025 | Engineered a training-free CLIP/Qwen/FAISS emoji-to-audio retrieval pipeline using Top-5 image matching; organized 1,691 emoji images spanning 18 emotion categories.<br>Curated a 420-clip audio library (279 collected, 141 AI-generated) and integrated AudioLDM2 music with AudioMiniMax speech synthesis into a working accessibility demo. | `Multimodal RAG`<br>`Accessibility` |
| **[Daily Reading Tracker](https://github.com/Gary22222222/Reading-Tracker)**<br>Mar–Jun 2025 | The core reading-log module across the front end and back end of a deployed full-stack Java application, with technical documentation. | `Java`<br>`Full-stack` |

[Explore my portfolio →](https://gary22222222.github.io/cs409-mp0/#projects)

## 🟢 Technical skills

| Area | Tools and methods |
| :--- | :--- |
| Programming | Python, C++, Java, SQL, JavaScript, TypeScript |
| ML and LLMs | PyTorch, Hugging Face Transformers, reinforcement learning, policy gradients, LoRA, Qwen3, CLIP, embeddings, model evaluation |
| Agent systems | Agent memory, RAG, BM25, FAISS, tool calling, context engineering |
| ML systems and engineering | SGLang, vLLM, Nsight Systems, NVTX, GPU profiling, Docker, SQLite, REST APIs |

## 🟣 Publication

**[EmoSound: A Multimodal AI Agent Framework for Emotion-Aware Audio Accompaniment of Emoticons](https://link.springer.com/chapter/10.1007/978-981-92-3586-5_24)**

**Sun, J.**, Shi, H., Yin, Z., Mo, W., Ding, H., Hu, Y., Yang, X., & Yan, Y.

First author · Presented at BICS 2025 · Published October 2026 in *Advances in Brain-Inspired Cognitive Systems*, Springer LNCS 16568 · [DOI](https://doi.org/10.1007/978-981-92-3586-5_24)

## 🎓 Education

| | Degree | Timeline |
| :--- | :--- | :--- |
| **University of Illinois Urbana-Champaign** | Master of Computer Science | Aug 2026–May 2028 (expected) |
| **Xi’an Jiaotong-Liverpool University** | B.Sc. in Information and Computing Science<br>**GPA 3.8 / 4.0** | Sep 2022–Jul 2026 |

---

<p align="center">
  <b>Let’s connect.</b><br>
  LLM systems · Agent memory · Multimodal AI<br><br>
  <a href="mailto:jianghuisun69@gmail.com">jianghuisun69@gmail.com</a> &nbsp; / &nbsp;
  <a href="https://gary22222222.github.io/cs409-mp0/">Personal website</a>
</p>
