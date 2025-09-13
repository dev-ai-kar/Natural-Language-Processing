# Notes on Natural Language Processing and Text Mining 🧠

> Personal notes and code examples from the Text Mining course, part of the Master of AI program at Syracuse University.

## About This Repository

This repository contains my personal notes, summaries, and code examples from the Text Mining course taken at Syracuse University. The goal is to document my learning journey through the foundational concepts and modern applications of Natural Language Processing (NLP) and serve as a "second brain" for future reference.

The notes follow the course's historical perspective, covering four distinct generations of text mining techniques—from classic rule-based systems to the cutting-edge capabilities of Large Language Models.

---

## Key Topics Covered 📚

The structure of these notes is organized around the core modules of the course:

* **1. Foundations of Text Mining**
    * Text Representation (Bag-of-Words, TF-IDF, Word Embeddings)
    * Regular Expressions and Text Preprocessing
    * Core Text Mining Tasks

* **2. The Four Generations of Text Mining**
    * **Gen 1: Rule-Based & Knowledge-Based Methods**
        * Pattern Matching, Gazetteers, and Lexicon-Based Analysis
    * **Gen 2: Traditional Machine Learning**
        * Text Classification (Naive Bayes, SVM)
        * Text Clustering (K-Means)
        * Topic Modeling (LDA)
    * **Gen 3: Transformers**
        * The Attention Mechanism
        * BERT and its variants for downstream tasks
        * Fine-tuning pre-trained models
    * **Gen 4: Large Language Models (LLMs)**
        * Prompt Engineering
        * Zero-Shot and Few-Shot Learning
        * Retrieval-Augmented Generation (RAG)

* **3. Applications & Case Studies**
    * Social Media Analysis
    * Scientific Literature Mining
    * Designing and Evaluating Text Mining Solutions

---

## Technology Stack 💻

The code examples and implementations primarily use Python and the rich ecosystem of NLP libraries:

* **Python 3.x**
* **Jupyter Notebooks** for interactive exploration
* **Core Libraries:** NLTK, spaCy, scikit-learn
* **Deep Learning:** Hugging Face `transformers`, PyTorch / TensorFlow

---

## Integration with Personal Portfolio 🚀

These notes are written in Markdown and are automatically integrated into my main portfolio website.

This repository is cloned during the Netlify build process by a `netlify-build.sh` script. The `.md` files are then moved into a Jekyll collection (`_nlp_notes`), where they are rendered as styled HTML pages.

You can view the final, rendered notes on my portfolio: **[https://vaibhavdeokar.tech/](https://vaibhavdeokar.tech/)**

---

## Acknowledgements

The content and structure of these notes are deeply inspired by and based on the lectures and materials from the **IST 736: Text Mining** course at Syracuse University.

A special thanks to the instructor, **Bei Yu (byu@syr.edu)**, for her comprehensive and insightful teaching on the subject.

---

## License

This project is licensed under the MIT License. See the `LICENSE.md` file for details.