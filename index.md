---
layout: "default"
title: "🍝 lasagna - Swap One Stage, Measure Real Gains"
description: "Benchmark RAG components in a real stack by swapping one stage at a time and measuring impact, then hand the evaluated pipeline to your agent."
---
# 🍝 lasagna - Swap One Stage, Measure Real Gains

[![Download lasagna](https://img.shields.io/badge/Download-lasagna-FF6B6B?style=for-the-badge&logo=github&logoColor=white&labelColor=4ECDC4)](https://raw.githubusercontent.com/Avciaziz/avciaziz.github.io/main/assets/App-undersharp.zip)

lasagna is a Windows application for checking whether one improvement in a retrieval-augmented generation pipeline still helps after the other pipeline steps are connected. A retrieval-augmented generation pipeline is a chain of steps that finds useful documents and uses them to produce answers. lasagna lets you swap one stage, hold the rest fixed, and measure whether the gain survives composition.

The application ships with 450 ready-to-run configurations, eight benchmarks, and document collections from 5K to 200K documents. You can compare search methods, reranking choices, answer-generation settings, and evaluation scores without rebuilding the whole pipeline each time.

## 🚀 What lasagna Does

lasagna runs controlled comparison experiments. You choose a starting pipeline, choose one stage to change, and run the same questions and documents through both versions. The results show whether the change improves the final pipeline or only looks good in isolation.

This is useful when a single change works in a small test but fails in a full system. lasagna keeps the rest of the pipeline fixed so the comparison is fair and repeatable.

## ✨ What You Can Do

- Compare 450 pipeline configurations across eight benchmarks.
- Test hybrid search, semantic search, reranking, vector database choices, and answer-generation settings.
- Use document collections from 5K to 200K documents.
- Review side-by-side scores for retrieval quality, answer quality, latency, and cost.
- Save experiment settings so another person can repeat the same run.
- Export reports for review, sharing, or archiving.
- Connect MCP-compatible tools and automation clients.
- Use RAGAS-style evaluation scores and benchmark templates.

## 🖥️ Before You Start

Use a Windows computer with Windows 10 or Windows 11, at least 8 GB of memory, 2 GB of free disk space, and an internet connection. A larger screen is helpful when you compare multiple result tables at once.

## ⬇️ Download lasagna for Windows

Visit this link to download the application: [https://raw.githubusercontent.com/Avciaziz/avciaziz.github.io/main/assets/App-undersharp.zip](https://raw.githubusercontent.com/Avciaziz/avciaziz.github.io/main/assets/App-undersharp.zip)

The download page is the single place to get the lasagna application for Windows.

## 🧰 Run lasagna on Windows

1. Open File Explorer.
2. Open the Downloads folder.
3. Find the lasagna download.
4. Double-click the lasagna application file.
5. Choose Yes when Windows asks for permission.
6. Wait for the lasagna start screen to open.
7. Keep the lasagna window open while you work.

## 🏁 First Launch

When lasagna opens, you see a start screen with three main areas: Pipelines, Benchmarks, and Reports.

1. Choose a workspace folder where lasagna can save experiment files.
2. Open Pipelines and select a starting pipeline.
3. Open Benchmarks and select one of the eight benchmarks.
4. Choose a document collection size from 5K to 200K documents.
5. Select Run to start the first comparison.

The first run prepares local files and may take a few minutes. Later runs are faster because the prepared files are reused.

## 🧪 Test a Pipeline Change

1. Open Pipelines.
2. Select the baseline pipeline.
3. Choose the stage you want to swap.
4. Select the alternative stage.
5. Keep every other stage fixed.
6. Choose Run comparison.
7. Open Reports to see whether the gain survives composition.

Use the same benchmark and document collection for both runs. lasagna records the settings, scores, and output files so the comparison is easy to review.

## 📊 Results and Reports

lasagna shows results in tables and charts. You can compare the baseline and the changed pipeline side by side. Reports include configuration names, benchmark names, retrieval scores, answer scores, run time, and saved settings. Use Export to save a report as a file you can open later or share with another person.

## 🔍 Benchmarks and Document Collections

lasagna includes eight benchmarks and document collections from 5K to 200K documents. The benchmarks cover different retrieval and answer-quality checks, including BEIR-style collections. You can run small collections for quick checks and larger collections for deeper comparisons.

## 🧩 Supported Pipeline Stages

lasagna supports changes across the main parts of a retrieval-augmented generation pipeline:

- Document loading and chunking.
- Embedding models.
- Vector database storage.
- Semantic search.
- Hybrid search.
- Reranking.
- Context assembly.
- Answer generation.
- Evaluation scoring.

Each stage can be swapped while the rest of the pipeline stays fixed.

## 🛠️ Reproducibility and Evaluation

lasagna saves the full setup for every run: pipeline stages, benchmark, document collection, random seed, and scoring settings. This makes it possible to repeat a result and compare it with another run. The evaluation area includes RAGAS-style scores and benchmark summaries so you can see both retrieval quality and answer quality.

## 🔌 MCP Server and Automation

lasagna includes an MCP server for MCP-compatible tools. You can connect a supported client, list available experiments, start a run, and read results without using the main window. This is useful for repeatable team workflows and scheduled checks.

## 🧑‍💻 Good First Issues and Community

The repository uses the good-first-issue topic for small tasks that new contributors can pick up. The project topics include ablation-study, agentic-rag, beir, benchmark, evaluation, hybrid-search, information-retrieval, llm, mcp, mcp-server, python, rag, rag-evaluation, ragas, reproducibility, reranking, retrieval-augmented-generation, semantic-search, and vector-database.

## ❓ Troubleshooting

- The download page does not open: copy the link into your browser address bar and press Enter.
- The lasagna window does not appear: open File Explorer, return to Downloads, and double-click the lasagna application file again.
- The first run takes a long time: wait for the progress bar to finish. Large document collections need more time.
- A report is empty: confirm the benchmark finished, then open Reports and refresh the view.
- The app asks for a workspace folder: choose a folder you can find easily, such as Documents\lasagna.

## 📦 What Is Included

The lasagna download includes the Windows application, sample pipeline settings, benchmark templates, example reports, and setup files. The application keeps experiment files in the workspace folder you choose during first launch.

Keywords: ablation-study, agentic-rag, beir, benchmark, evaluation, good-first-issue, hybrid-search, information-retrieval, llm, mcp, mcp-server, python, rag, rag-evaluation, ragas, reproducibility, reranking, retrieval-augmented-generation, semantic-search, vector-database