# CodeLens AI

> **Understand your algorithm, not just whether it works.**

CodeLens AI is an AI-powered Chrome extension that integrates directly into **LeetCode** to provide explainable algorithm analysis, helping developers understand *why* their solutions have a particular time and space complexity.

Unlike traditional execution statistics, CodeLens AI focuses on transparency, education, and developer experience by combining static code analysis, AST parsing, explainable AI, and interactive visualizations inside a modern dockable interface.

---

# Features

## Simple View

* Time Complexity Analysis
* Space Complexity Analysis
* AI Confidence Score
* Interactive Complexity Animation

## Deep Dive

* Compiler Trace
* Complexity Timeline
* AST (Abstract Syntax Tree) Analysis
* Line-by-line Code Insights

---

# Goals

* Explain algorithm complexity instead of only reporting it.
* Highlight which operations dominate runtime and memory usage.
* Build intuition through interactive visualizations.
* Provide an IDE-like developer experience inside LeetCode.

---

# User Experience

CodeLens AI integrates seamlessly into the LeetCode editor.

* Adds an **Analyze** button beside **Run** and **Submit**
* Opens as a dockable, resizable side panel
* Supports **Simple View** for quick insights
* Supports **Deep Dive** for advanced analysis
* Built with a modern neumorphic interface

---

# Technology Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Framer Motion

## Browser Extension

* Chrome Extension Manifest V3

## Analysis Engine

* Tree-sitter
* Custom Complexity Analyzer
* AST Parser

## AI

* OpenAI / Groq / Ollama (Pluggable)

---

# Project Structure

```text
CodeLens-AI/
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   └── UI_UX.md
│
├── extension/
├── analyzer/
├── prompts/
├── assets/
└── README.md
```

---

# Development Roadmap

* [x] Product Planning
* [ ] Chrome Extension Setup
* [ ] Analyze Button Injection
* [ ] Dockable Side Panel
* [ ] Complexity Analysis Engine
* [ ] AI Confidence System
* [ ] Complexity Animation
* [ ] Compiler Trace
* [ ] AST Analysis
* [ ] Complexity Timeline
* [ ] UI Polish and Animations

---

# Vision

CodeLens AI aims to become more than just a LeetCode extension.

The vision is to build an AI-powered algorithm understanding platform that helps developers learn, reason about, and optimize algorithms through explainable analysis and interactive visualizations.

---

# License

This project is licensed under the MIT License.
