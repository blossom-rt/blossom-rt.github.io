---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a junior undergraduate majoring in **Data Science and Big Data Technology** at the
[College of Mathematics, Physics and Artificial Intelligence](https://www.cupk.edu.cn/szxy/),
[China University of Petroleum-Beijing at Karamay](https://www.cupk.edu.cn/), based in Karamay, Xinjiang, China.

I strive to understand problems from first principles, pursuing curiosity-driven research beyond merely publishing papers.
My work brings together **machine learning, mathematics and causal/statistical reasoning, optimization-based control,
and full-stack software systems** — turning questions into transparent, reproducible pipelines —
alongside an ongoing interest in deep reflection and philosophical inquiry.

Research & Interests
======

* **Machine learning & pattern recognition** — representation analysis, kernel methods, ensemble learning, and error structure attribution
* **Mathematics, causal inference & statistical reasoning** — hypothesis testing, leakage-free validation, and first-principles modeling
* **Large-scale text mining & NLP** — data governance, sparse and dense representations, and interpretable modeling (SHAP)
* **Optimization modeling & control** — linear programming, convex optimization (HiGHS), and quantile-based Model Predictive Control (MPC) for energy systems
* **Full-stack software system development** — Spring Boot, Vue 3, Three.js, Flask, .NET, and end-to-end reproducible workflows
* **Epistemology & philosophical inquiry** — foundational thinking and long-term intellectual exploration

Current Focus
======

* Consolidating theoretical foundations in mathematics, statistics, and machine learning
* Building and refining end-to-end full-stack systems and reproducible research pipelines
* Reflecting on long-term academic and intellectual directions

Education
======

* **B.Eng. in Data Science and Big Data Technology**
  * [College of Mathematics, Physics and Artificial Intelligence](https://www.cupk.edu.cn/szxy/), China University of Petroleum-Beijing at Karamay
  * Sept. 2024 – Present

Selected Projects
======

{% assign sorted_portfolio = site.portfolio | sort: "order" %}
<div class="project-list project-list--featured" markdown="0">
{% for post in sorted_portfolio %}
{% if post.order and post.order <= 5 %}
{% include project-card.html post=post variant="featured" %}
{% endif %}
{% endfor %}
</div>

<p class="featured-projects-more">
  See the <a href="{{ '/portfolio/' | relative_url }}">Projects</a> page for all {{ site.portfolio.size }} research, engineering, and coursework repositories.
</p>

Honors & Awards
======

* **[National Scholarship](http://www.moe.gov.cn/srcsite/A05/s7505/202512/t20251225_1424488.html)**, Ministry of Education of China *(2024–2025)*
* **First-Class University Scholarship**, China University of Petroleum-Beijing at Karamay *(2025–2026)*

Skills
======

* **Programming Languages** — Python, C/C++, Java, SQL (MySQL, SQL Server), JavaScript
* **Machine Learning & Data Science** — PyTorch, scikit-learn, NumPy, pandas, Matplotlib, Seaborn, SHAP, Streamlit, HiGHS
* **Development Frameworks** — Spring Boot 3, MyBatis-Plus, Vue 3, Vite, Element Plus, Three.js, Flask, .NET
* **Tools & Environment** — Git, Docker, Linux (Ubuntu), Conda, LaTeX, VS Code, Zed
* **Methods** — Linear Programming & Convex Optimization, Model Predictive Control (MPC), Causal Inference & Statistical Reasoning, Error Attribution, Reproducible Workflows

Activities
======

* **Vice President**, CUPK Aerospace & Astronomy Association *(Sept. 2026 – Present)*

Contact
======

The best way to reach me is by email: [tuzi@st.cupk.edu.cn](mailto:tuzi@st.cupk.edu.cn).
You can also find my code on [GitHub](https://github.com/blossom-rt).
Feel free to reach out for academic discussion or potential collaboration.
