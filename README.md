# quiz-dsa 🧠

Interactive self-assessment test engine for **DSA** (*Desarrollo Socioafectivo* / Socio-Emotional Development from 0 to 6 years).

This repository contains an original self-assessment platform and curated question set created by the repository owner with AI-assisted content generation, validation and refinement workflows.

Part of the **DevQuiz-Hub** ecosystem.

## 📚 Core Topics Covered

* **UT1 (EIN_DSA01) — Affective Development (0–6 years):**
  * Foundational concepts: growth, maturation, development, learning, and affectivity.
  * Legislative framework in Early Childhood Education (LOE, LOCE, LOGSE, RD 1630/2006).
  * Theoretical frameworks: Piaget (equilibration, object permanence), Wallon (sensorimotor & personalism stages), Freud (psychosexual stages), and Bowlby & Ainsworth (attachment theory and *Strange Situation*).
  * Emotional milestones, self-concept, self-esteem, frequent conflicts (jealousy, tantrums), and the school adaptation period.
* **UT2 (EIN_DSA02) — Social Development (0–6 years):**
  * Socialization processes (mental, behavioral, and affective) and educational agents (family, peer group, media, incidental education).
  * Theoretical perspectives: Vygotsky (social vs. individual psychological functions), Erikson (psychosocial stages), and Bronfenbrenner's ecological systems theory (microsystem, exosystem, etc.).
  * Self-recognition, stranger anxiety, social skills programs (Inés Monjas, Marchago), and childhood socialization/anxiety disorders (school phobia, separation anxiety, elimination disorders).

## 🛠️ Data Contract & Logic

This repository implements the standardized architecture of the organization:

* `dsa_questions.json`: Holds the structured question schema (`settings`, `questions`, `meta` tags by didactic unit, and detailed explanatory content)[cite: 1].
* `quiz.js`: Core asynchronous engine handling in-place shuffling, dynamic data fetching, and client-side state management.
* `index.html`: Zero-dependency SPA frontend built with responsive modern CSS variables.

## 🚀 Live Demo

🔗 https://devquiz-hub.github.io/quiz-dsa/
