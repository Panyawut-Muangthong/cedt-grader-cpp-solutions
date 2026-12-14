# 💻 CEDT Grader Solution Reviewer

A clean, 3-pane web application built to organize and review **C++ programming problems and solutions** from the CEDT Grader curriculum—making problem statements, explanations, and code much easier to study.

---

## ✨ Key Features
- **3-Column Study Workspace:**
  1. **Problem Sidebar:** Filter **77 PDF problem statements** by topic tags and difficulty rating (1–5 stars).
  2. **Embedded PDF Viewer:** Read the official problem sheet side-by-side with your notes.
  3. **Description & C++ Solution Panel:** Switch between problem explanations (Markdown rendered via `marked.js`) and **55 C++ solutions** with syntax highlighting (`highlight.js` Atom One Dark theme).
- **Spoiler-Free Study Mode:** Includes a **Reveal / Blur toggle** on the C++ solution panel so learners can attempt problems before viewing the answer.

---

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Libraries:** Highlight.js (C++ syntax highlighting), Marked.js (Markdown rendering)
- **Content:** 77 Problem PDFs & 55 C++ Solutions (`00_Intro`, `01_Expr`, `01_Str`, `02_If`, `03_Loop`, etc.)

---

## 🚀 Run Locally
Serve the folder with any static HTTP server (e.g., VS Code Live Server or `npx serve .`) so the browser can load the local PDF and `.cpp` files.
