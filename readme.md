# Calc 2 Trig & Core Drill

A fast, single-page drilling web app for Calculus 2 students to build instant recall on **Core Calculus 1 derivatives and integrals**, **Pythagorean & power-reducing trig identities**, **trig integral strategies**, and **trigonometric substitution templates**.

> *You cannot integrate backwards if you hesitate going forwards.*

<img width="901" height="657" alt="image" src="https://github.com/user-attachments/assets/1eef2823-8aaf-4721-8aca-9b4187a3e0c2" />

Link to live app: https://realityexpander.github.io/MAT-140-Calc-1-integrate-Derive-Trig-Drill/

Link to Quiz App conversation: https://gemini.google.com/app/1d016ecf58d30b61

Link to original conversation about Calc 2: https://share.google/aimode/6apVkbvmP0sXc8eIp


## Features

- **Single-File Architecture:** Pure HTML, Tailwind CSS (CDN), vanilla JavaScript, and [KaTeX](https://katex.org/) for crisp LaTeX math rendering—no build step or dependencies required.
- **42 Curated Questions** split across three focused modes (or a mixed drill):
  - **Calc 1 Deriv & Int (16 questions):** Instant recall of the 7 core functions ($\sin(x)$, $\cos(x)$, $\tan(x)$, $\sec(x)$, $e^x$, $\ln(x)$, $\arctan(x)$) including common sign traps.
  - **Trig Identities & Powers (13 questions):** The two essential Pythagorean identities ($\sin^2(x)+\cos^2(x)=1$ and $1+\tan^2(x)=\sec^2(x)$), power-reducing formulas, and peel-off strategies for $\sin/\cos$ and $\tan/\sec$ integrals.
  - **Trig Substitution (13 questions):** Recognizing $\sqrt{a^2-x^2}$, $\sqrt{a^2+x^2}$, and $\sqrt{x^2-a^2}$, choosing the substitution, computing $dx$, and simplifying the radical for concrete values of $a$.
- **Live Session Stats:** Tracks your current streak, accuracy percentage, and total answered with a one-click reset.
- **Instant Feedback & Explanations:** Every answer reveals a concise rule check and explains why the correct choice works.
- **Quick Reference Cheat Sheet:** Toggleable modal containing the 7 core functions table, Pythagorean & power-reducing identities, and Trig Sub templates.
- **Keyboard Shortcuts:** Designed for rapid-fire drilling without touching the mouse.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `1` – `4` | Select an answer |
| `Enter` / `Space` | Load the next question |
| `Esc` | Close the Cheat Sheet modal |

## Getting Started

1. Clone or download this repository:
   ```bash
   git clone https://github.com/realityexpander/MAT-140-Calc-1-integrate-Derive-Trig-Drill.git
   ```
2. Open `calc2_trig_drill.html` directly in any modern web browser.

*(An internet connection is recommended on first load so Tailwind CSS, Inter, and KaTeX can load from their CDNs.)*

## Reference Overview

| Radical Form | Substitution | Differential ($dx$) | Simplified Radical |
| --- | --- | --- | --- |
| $\sqrt{a^2 - x^2}$ | $x = a\sin(\theta)$ | $a\cos(\theta)\,d\theta$ | $a\cos(\theta)$ |
| $\sqrt{a^2 + x^2}$ | $x = a\tan(\theta)$ | $a\sec^2(\theta)\,d\theta$ | $a\sec(\theta)$ |
| $\sqrt{x^2 - a^2}$ | $x = a\sec(\theta)$ | $a\sec(\theta)\tan(\theta)\,d\theta$ | $a\tan(\theta)$ |

## Author

©2026 Chris Athanas — [GitHub Repository](https://github.com/realityexpander/MAT-140-Calc-1-integrate-Derive-Trig-Drill)
