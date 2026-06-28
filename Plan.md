#  CodeLens AI

> **Understand your algorithm, not just whether it works.**

---

# Product Requirements Document (PRD)

## Version

v1.0

## Status

Planning Phase

---

# 1. Problem Statement

Competitive programming platforms such as LeetCode effectively evaluate whether a solution is correct and provide execution statistics such as runtime and memory usage. However, they offer limited insight into **why** a solution has a particular time or space complexity and **which sections of the code contribute most to that complexity**.

Developers frequently encounter questions such as:

* Why is my solution `O(N log N)` instead of `O(N)`?
* Which operation dominates the runtime?
* Which data structures increase memory usage?
* Can my algorithm be optimized further?
* Which programming patterns were detected?
* How confident is the complexity estimation?

Although AI-assisted explanations exist, they generally function as black boxes, providing conclusions without exposing the reasoning process behind them.

This makes it difficult for developers to build a deeper understanding of algorithm design and optimization.

---

# 2. Proposed Solution

**CodeLens AI** is a Chrome extension that integrates directly into LeetCode and provides an explainable AI-powered algorithm analysis.

Instead of simply reporting the final complexity, CodeLens AI decomposes the submitted solution into individual operations, estimates computational costs, detects algorithmic patterns, and visually explains how the overall complexity is derived.

The extension introduces an interactive dockable side panel that seamlessly integrates into the LeetCode coding environment, allowing users to switch between quick summaries and deep technical analysis.

The goal is not to replace LeetCode's execution statistics, but to complement them with transparent, educational, and developer-friendly insights.

---

# 3. Objectives

The primary objectives of CodeLens AI are:

* Estimate Time Complexity
* Estimate Space Complexity
* Explain complexity reasoning
* Detect algorithmic patterns
* Highlight computationally expensive operations
* Provide confidence scores for AI analysis
* Help users understand algorithms rather than memorize solutions
* Deliver a modern, IDE-like user experience

---

# 4. Product Vision

CodeLens AI should feel less like a browser extension and more like an integrated AI development assistant.

The experience should resemble modern developer tools such as:

* GitHub Copilot
* Cursor
* VS Code
* Chrome DevTools
* Raycast

The extension should integrate naturally into the LeetCode workflow without interrupting the coding experience.

---

# 5. User Experience

## Initial State

The LeetCode interface remains unchanged except for an additional **✨ Analyze** button placed beside the existing **Run** and **Submit** buttons.

```
Run      Submit      ✨ Analyze
```

---

## Analysis Flow

When the user clicks **Analyze**:

1. Source code is extracted.
2. Analysis begins.
3. The code editor smoothly resizes.
4. A dockable side panel slides in from the right.
5. Results are displayed inside the panel.

```
Problem | Code Editor | CodeLens AI
```

The panel behaves similarly to IDE sidebars and can be resized, collapsed, and reopened.

---

# 6. Analysis Modes

To keep the interface clean and intuitive, CodeLens AI provides two levels of analysis.

---

## Simple View

Designed for quick understanding.

### Features

### Complexity Analysis

Displays:

* Time Complexity
* Space Complexity
* Detected algorithm
* Short reasoning

---

### AI Confidence

Displays:

* Confidence percentage
* Supporting evidence
* Ambiguity level

---

### Complexity Animation

Provides a visual explanation of how the final complexity is derived.

Example flow:

```
Input
   ↓
Sorting
   ↓
Traversal
   ↓
Final Complexity
```

---

## Deep Dive

Designed for users who want to understand every detail of the implementation.

### Compiler Trace

Displays:

* Runtime contribution
* Memory contribution
* Complexity contribution
* Source code explanation

---

### Complexity Timeline

Visual breakdown of algorithmic cost.

Example:

```
Sorting      91%
Traversal     9%
Return        0%
```

---

### AST Analysis

Displays:

* Abstract Syntax Tree
* Detected language constructs
* Algorithmic building blocks
* Data structures used

---

# 7. Core Features

## Complexity Analysis

Estimate:

* Time Complexity
* Space Complexity

Explain:

* Why the complexity occurs
* Which operations dominate runtime
* How multiple operations combine

---

## Compiler Trace

Estimate the computational contribution of major operations.

Displays:

* Runtime impact
* Memory impact
* Complexity
* Explanation

---

## AST Analysis

Parse submitted source code.

Detect:

* Loops
* Sorting
* Recursion
* HashMaps
* Trees
* Graphs
* Queues
* Dynamic Programming
* Greedy algorithms

---

## AI Confidence

Instead of making absolute claims, provide confidence scores supported by reasoning.

Example:

* Confidence Score
* Supporting Evidence
* Possible Ambiguities

---

## Complexity Animation

Animate computational flow rather than simply displaying the final complexity.

Example:

```
Sort
 ↓
Loop
 ↓
Overall Complexity
```

---

# 8. Interface Design

## Theme

Modern Neumorphism

Inspired by:

* Apple VisionOS
* Linear
* Cursor
* GitHub Copilot
* Raycast

---

## Characteristics

* Soft shadows
* Rounded cards
* Smooth animations
* Cyan accent colors
* Dark mode
* Minimal interface
* Plenty of whitespace

---

# 9. Technical Architecture

```
LeetCode

      │

      ▼

Chrome Extension

      │

      ▼

Code Extractor

      │

      ▼

Analysis Engine

 ├── AST Parser
 ├── Complexity Analyzer
 ├── AI Reasoning Engine

      │

      ▼

Dockable UI Panel
```

---

# 10. Technology Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Framer Motion

---

## Browser Extension

* Chrome Extension Manifest V3
* Content Scripts
* Background Service Worker

---

## Code Analysis

* Tree-sitter
* JavaParser (optional)
* Custom Complexity Analyzer

---

## AI

* OpenAI
* Groq
* Ollama

Structured JSON responses will be used to ensure deterministic output.

---

# 11. Development Roadmap

## Phase 1 — Foundation

* Chrome Extension setup
* Inject Analyze button
* Detect LeetCode editor
* Extract source code
* Build dockable side panel

---

## Phase 2 — Simple View

* Complexity Analysis
* AI Confidence
* Complexity Animation

---

## Phase 3 — Deep Dive

* Compiler Trace
* Complexity Timeline
* AST Analysis
* Line synchronization

---

## Phase 4 — Polish

* Neumorphic UI
* Smooth animations
* Resizable panel
* Persistent layout
* Performance optimization

---

# 12. Long-Term Vision

CodeLens AI aims to become an AI-powered algorithm understanding platform rather than simply another LeetCode extension.

By combining static analysis, explainable AI, compiler-inspired visualization, and interactive educational tools, CodeLens AI seeks to bridge the gap between solving coding problems and truly understanding the algorithms behind them.

The ultimate goal is to transform algorithm analysis into an intuitive, transparent, and visually engaging learning experience for developers worldwide.
