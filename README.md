# 🧠 An Empirical Evaluation of RAG for Accessibility-Aware Android Code Generation

## 📚 Context
Large Language Models (LLMs) accelerate code generation, but ensuring non-functional requirements such as accessibility remains a challenge. General-purpose models often ignore best practices and may lead to digital exclusion.  Moreover, Android dominates the mobile ecosystem (capturing over 73% of global market share), making this problem especially relevant for user interfaces.  A promising alternative is Retrieval-Augmented Generation (RAG): by anchoring generation in an external curated knowledge base, it can improve reliability. However, its application for generating accessible declarative UI code remains underexplored.

---

## 🎯 Goal
This study investigates whether custom cloud models and local open-weight models can apply a lightweight RAG strategy — through the inclusion of external accessibility-oriented code examples — to generate Jetpack Compose UI code (Material Design 3) with fewer accessibility errors.

---
## 🧪 Methodology

The evaluation was structured into two distinct empirical studies:  
   -Study 1 (Cloud-Based Models): Compares GPT-4o and Gemini 2.5 Pro across two languages (Portuguese and English), with and without RAG, totaling 240 screens.  
   -Study 2 (Local Models): Evaluates local open-weight models (Llama 3.1 8B and Ministral 3 14B) using a RAG-enabled English configuration, totaling 60 screens.

--- 
### Workflow Steps:

1. **Screen Selection:** 10 Android screen types were chosen based on popular Play Store apps: *Login, Registration, Product, Profile, Music Player, Sidebar Menu, Video Player, Feed, Bank,* and *Notifications*.


2. **Prompt Design & Execution:** Prompts executed in **zero-shot** mode. Each screen type was generated **three times per setup** to account for LLM non-determinism.


3. **App Generation & Testing:** All code outputs were integrated into **Android Studio** projects, compiled into APKs, and tested using **Google Accessibility Scanner** on a physical **Galaxy A03** device (dark mode). Image-contrast warnings were ignored to avoid false positives.

--- 
## 📁 Repository Structure

```bash
Archives-RAG/
├── Apks/
│   ├── GeminiNoRag.apk 
│   ├── GPTRag.apK   
│   ├── ...
├── Files/          
│   ├── EN Gemini/      
│   ├──  ├── Accessible Dialog.txt      
│   ├──  ├── Accessible LazyColumn.txt
│   ├──  ├── ...
│   ├── EN GPT/    
│   ├── ...
├── Chats/
│   ├── Gemini/
│   ├──  ├── Rag EN/
│   ├──  ├──  ├── Bank EN1.mhtml
│   ├──  ├──  ├── Bank EN2.mhtml
│   ├──  ├──  ├── ...
│   ├──  ├── Rag PT/
│   ├──  ├── No Rag EN/
│   ├──  ├── No Rag PT/
│   ├── GPT/
│   ├──  ├── No Rag EN/
│   ├──  ├── ...
└── README.md         
```

- **`Apks/`**  
  - Contains all the **APK builds** generated from the Jetpack Compose screens evaluated in the study.  
  - Each APK corresponds to a different **screen type** (e.g., Login, Product, Bank) or **combination of screens** used during the accessibility tests.  
  - These APKs were installed and analyzed using the **Google Accessibility Scanner** on a **Galaxy A03** device.  
  - The results obtained from these tests were used to quantify accessibility issues and validate the evaluation metrics.


- **`Files/`**  
  - Contains the **external knowledge base files** used for the **RAG (Retrieval-Augmented Generation)** strategy.  
  - Each `.txt` file represents a curated document with **Android accessibility best practices**, **WCAG 2.2 guidelines**, and **Jetpack Compose accessibility patterns**.  
  - These files were supplied to custom models as **domain-specific context** during generation.  
  - The collection was originally composed of **13 text files**, later reorganized into **10 merged and bilingual files (Portuguese and English)** to comply with model input limitations.  
  - This dataset forms the **core of the RAG knowledge base** used in the experiments.


- **`Chats/`**  
  - Contains all the **conversations with LLMs** used in this research, saved in `.mhtml` an `.md`.  
  - These files record the **prompt interactions** and **model responses** for every screen generation task.  
  - The folder is organized by:
    - **Model**: GPT-4o, Gemini 2.5 Pro, Llama or Ministral  
    - **Language**: Portuguese or English  
    - **Strategy**: With RAG or Without RAG  
    - **Screen Type**: e.g., Login, Profile, Music Player, etc.  
  - This structure allows full traceability of how each code sample was produced, ensuring **replicability** and **transparency** in the evaluation process.



- **`README.md`**  
  - Current documentation file providing context, methodology, and usage instructions for reproducing the study.

