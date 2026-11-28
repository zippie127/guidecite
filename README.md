# 🩺 guidecite - Clinical Answers With Verified Citations

[![Download guidecite](https://img.shields.io/badge/Download-guidecite-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zippie127/guidecite)

guidecite is a question-and-answer application for clinical guidelines. You ask a medical question in plain language, and guidecite searches authoritative guidance from the World Health Organization (WHO), the Centers for Disease Control and Prevention (CDC), and the National Institute for Health and Care Excellence (NICE). Every answer it gives you comes with citations you can open and check yourself.

Behind the scenes, guidecite uses a technique called retrieval-augmented generation, or RAG. In simple terms, the app first finds the most relevant passages from the official guideline documents, then asks a language model to write a clear answer using only those passages. Because the answer is built from real source material and shows exactly which passage supports each sentence, you can verify the answer instead of trusting it blindly.

This guide walks you through downloading and running guidecite on Windows, step by step, with no programming experience assumed.

## ✨ What guidecite Does For You

- Answers clinical questions using official WHO, CDC, and NICE guidance rather than general internet content.
- Shows a citation for every claim, so you can trace an answer back to its source document and page.
- Handles messy, real-world phrasing. You can ask "what's the first-line treatment for uncomplicated pneumonia in adults" instead of matching exact search keywords.
- Runs locally on your own computer, so your questions and documents stay with you.
- Includes a simple web page interface. You open it in your browser like any other website.
- Ships with a built-in evaluation report so you can see how accurate the system is before you rely on it.

## 🚀 Getting Started

The most important step is getting the application onto your computer. Use the button below to reach the official download page.

[![Download guidecite now](https://img.shields.io/badge/Get_guidecite-f97316?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zippie127/guidecite)

Visit this link to download the application.

That page is the single, official source for guidecite. Bookmark it. Anything claiming to be guidecite from a different address should be treated as untrustworthy.

## 🖥️ What You Need Before You Begin

guidecite is designed to run on a typical modern Windows computer. Before you start, confirm you have the following in place. These are the everyday things that make the app work smoothly.

- A Windows 10 or Windows 11 computer with at least 8 GB of memory. 16 GB is more comfortable if you plan to keep other programs open.
- Roughly 10 GB of free disk space for the application and the guideline document collection.
- A stable internet connection for the first launch, while the app downloads the guideline documents and the language model.
- A modern browser such as Microsoft Edge, Google Chrome, or Mozilla Firefox.
- Permission to install software on the computer. If the machine is managed by an employer or hospital IT department, you may need an administrator to approve the installation.

If your computer is older or has limited memory, guidecite will still run, but answers may take noticeably longer to appear.

## 📥 Download and Setup

Follow these steps in order. Do not skip ahead.

1. Open the download page by clicking the green button above, or by typing the address into your browser: https://github.com/zippie127/guidecite
2. On that page, look for the download section or the releases area. The page will present the file or package you need for Windows.
3. Save the download to a location you can find again, such as your Downloads folder or a new folder on your Desktop named guidecite.
4. If what you received is a compressed package, right-click it and choose Extract All, then confirm the destination folder. Wait for the extraction to finish before continuing.
5. Open the extracted folder. Look for the file that starts the application. Double-click it to launch guidecite.
6. Windows may show a security prompt the first time you run a newly downloaded program. Choose the option that allows the app to run, provided you downloaded it from the official link above.
7. A small black console window may appear alongside the app. This is normal. It is the engine that powers the search and the language model. Leave it open while you use guidecite.
8. Wait for the startup message to say the application is ready. On the very first launch this can take several minutes, because guidecite prepares its document index and language model.
9. Open your web browser and go to the local address shown in that window, which is typically http://localhost:8000. The guidecite interface will load.

You only need to do the long first-launch wait once. Subsequent launches are much faster because the preparation work is already done.

## 🧭 Asking Your First Question

Once the interface is open, you will see a question box and a results area.

1. Type a clinical question in everyday language. For example: "What are the recommended antibiotics for community-acquired pneumonia in adults?"
2. Press the ask button and wait a few seconds while guidecite searches the guideline library.
3. Read the answer. Below or beside each statement you will see citation markers such as a numbered reference or a document name.
4. Click any citation to see the exact passage, the guideline title, and the section it came from.
5. If the answer is not what you expected, rephrase the question with more specific wording, such as the age group, the setting, or the condition stage.

guidecite is deliberately cautious. When the guideline library does not contain a solid answer, it will tell you so rather than inventing one. That behaviour is intentional and is one of the reasons the citations can be trusted.

## 🔍 How the Answer Engine Works

You do not need to understand this to use the app, but it helps to know why answers are reliable.

When you submit a question, guidecite performs a hybrid search. It combines two different search strategies: one that matches meaning and one that matches exact wording and medical terminology. Combining both catches cases that either method alone would miss, such as a question phrased casually that matches a guideline written in formal clinical language.

The candidates from that search are then reranked, meaning the passages are sorted a second time by how directly they answer your specific question. Only the strongest passages are passed to the language model. The model is instructed to write its answer using those passages and to attach a citation to each claim it makes. Because the model never sees the open internet, it cannot pull in unsourced claims.

## 📊 Built-In Accuracy Evaluation

guidecite includes a rigorous evaluation suite so that accuracy is measured rather than assumed. Two families of tests are used:

- RAGAS metrics, which score how faithful each answer is to the retrieved passages, how relevant the retrieved passages are to the question, and how well the answer addresses what was asked.
- MedQA, a standard set of medical examination questions, used to check whether the system reaches correct conclusions on well-established clinical knowledge.

Results are reported in the repository so you can review them before deciding how much weight to place on any given answer. If you change the settings or add your own guideline documents, you can rerun the evaluation to see how your changes affect quality.

## 🛠️ Troubleshooting Common Issues

The browser page will not load. Confirm the console window from step 7 is still open. If it closed, launch the application again and wait for the ready message.

The first answer takes a very long time. This is expected on the initial run while documents are indexed. Subsequent questions should return in seconds.

Answers appear but citations are empty. The guideline library may still be downloading. Wait for the console to confirm the download is complete, then ask again.

The app reports that it cannot find relevant guidance. Try shorter, more specific questions, and check that the relevant guideline collection is present in your library.

Windows blocks the program from running. Verify you downloaded from the official link at the top of this page, then allow the application through your security software.

The computer becomes slow while answering. Close other large programs. guidecite uses a locally running language model, which competes for memory with everything else on the machine.

## ❓ Frequently Asked Questions

Does guidecite replace clinical judgement? No. It is a research and reference aid that surfaces official guidance with citations. Decisions about patient care remain with a qualified clinician.

Does it need an internet connection? The first launch needs one to fetch documents and the model. After that, day-to-day use works without a connection.

Where do my questions go? They stay on your computer. guidecite runs its language model locally, so questions are not sent to an outside service.

Can I add my own guidelines? Yes. The document library can be extended with additional guideline material in supported formats, and the evaluation suite can then be rerun to confirm quality.

Which sources are included? Guidance from WHO, CDC, and NICE is included by default, covering a broad range of infectious disease, public health, and clinical management topics.

## 🤝 Getting Help and Contributing

If you get stuck, open the download page and look through the issues area, where common questions and fixes are collected. Reporting a problem with a short description of what you did and what happened helps enormously.

If you would like to improve guidecite, contributions of guideline documents, evaluation cases, and bug reports are all welcome. Improvements to retrieval quality and citation accuracy are especially valuable.

Keywords: fastapi, information-retrieval, langchain, llm, medical-nlp, ollama, qdrant, rag, ragas, retrieval-augmented-generation