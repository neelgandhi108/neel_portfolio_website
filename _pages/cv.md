---
layout: archive
title: "Curriculum Vitae"
description: "Curriculum Vitae of Neel Gandhi — AI/ML Software Engineer at Google, Ex-Goldman Sachs, Mercedes-Benz USA, Dartmouth College M.S. CS, technical skills, 9 publications, and 6 talks."
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<div class="cv-actions">
  <button type="button" class="item-action-link item-action-link--primary cv-print-btn" onclick="window.print()">
    <i class="fas fa-print" aria-hidden="true"></i> Print / Save as PDF
  </button>
  {% comment %}
  Uncomment below once you upload an updated PDF to files/cv.pdf:
  <a class="item-action-link" href="{{ base_path }}/files/cv.pdf" target="_blank" rel="noopener noreferrer">
    <i class="fas fa-file-pdf" aria-hidden="true"></i> Download PDF
  </a>
  {% endcomment %}
</div>

## Experience

* **Google** — *Software Engineer III – AI/ML* (Jan 2026 – Present, California, USA)
  * Post Training and Evals at Scale (Autorater) – Gemini.
* **Goldman Sachs** — *United States* (Jun 2024 – Dec 2025)
  * *Senior Quantitative AI Engineer – Associate* (Nov 2025 – Dec 2025)
  * *Quantitative AI Engineer – Analyst*, Core AI Team (AM) (Jul 2025 – Nov 2025)
  * *Software Engineer (Quantitative) – Analyst*, Controllers Engineering (Jun 2024 – Jul 2025)
* **Mercedes-Benz USA** — *Optimization and Development Engineer (AI/ML)* (Aug 2023 – Jun 2024, United States)
  * Software engineering, data science, computer vision, NLP, generative AI RPA, and parts routing (camera, LIDAR, RADAR, sensor fusion); +15% product quality, +25% quality management efficiency, -15% warranty costs, -20% quality-issue response time.
* **Dartmouth College** — *Hanover, NH* (Jan 2023 – Jun 2024)
  * *Technical Strategist (AI/ML)* (Jan 2023 – Jun 2024)
  * *Data Science Researcher (RA, Digital Humanities)* (Jan 2023 – Jun 2023)
  * *Machine Learning Researcher* (Jan 2023 – Jun 2023)
* **DHMC &amp; Clinics Nursing** — *Data Analyst (Healthcare Data Science)* (Jun 2023 – Sep 2023, Lebanon, NH)
  * Kafka/Spark/Hadoop/Kubernetes pipelines (-40% analysis time); GPU/CUDA ML discovering 20 novel genetic markers; genomic visualization app (Groovy, Java, R, Python).
* **Iolite Softwares** — *Software Engineer (Machine Learning)* (Jan 2022 – Jul 2022)
  * Commercial CRM (20,000+ leads, 10,000+ clients) and RFM/CLV machine learning analytics.
* **BISAG** — *Data Scientist Intern* (Jun 2021 – Jul 2021)
  * Sentiment analysis over 1M+ COVID-19 vaccination tweets (Streamlit, Docker, Azure).
* **IIT Gandhinagar** — *Artificial Intelligence Intern* (May 2021 – Jul 2021)
  * DNN + Bayesian optimization inverse design for RF LDMOS transistors (1,000+ compute hours saved).
* **IIIT-Naya Raipur** — *Software Development Engineer Intern* (May 2021 – Jul 2021)
  * DDQN bandwidth distribution for 5G heterogeneous wireless networks (-80% outages).
* **ICMR – CiBiod** — *Data Science Researcher and Web Developer* (Jun 2020 – Sep 2020)
  * Malady prediction platform for 1,000+ patients (Python, Flask, SQL, Kafka, Spark).

## Education

* **Dartmouth College**, Hanover, NH — *M.S. in Computer Science* (2022–2024)
  * Dartmouth Full-Ride Merit-Based Scholarship (2022–2024); Michael Student Living Scholarship (2022–2023).
* **Pandit Deendayal Energy University (PDEU)**, Gandhinagar, India — *B.Tech. in Information and Communication Technology* (2018–2022)

## Technical Skills

* **Languages**: Python, Java, C, C++, C#, SQL, Scala, Go, R, MATLAB, Embedded C
* **Machine Learning &amp; Data**: PyTorch, TensorFlow, Keras, HuggingFace, Scikit-Learn, OpenCV, NumPy, Pandas, Matplotlib, NLTK, Spark, Hadoop, Kafka, Airflow, MLflow, Databricks, Snowflake, Amazon SageMaker, CUDA, OpenCL, Tableau, PowerBI, SAS
* **Web &amp; Mobile**: React, Angular, TypeScript, JavaScript, Node.js, Express.js, Django, Flask, ASP.NET Core, Ruby on Rails, GraphQL, REST APIs, PostgreSQL, MySQL, MongoDB, Redis, SQLite, Firebase, React Native, Flutter, Android SDK, HTML, CSS, Tailwind CSS, MaterialUI, Bootstrap
* **Infrastructure &amp; Systems**: Git, GitHub, Linux, Shell Scripting, Docker, Kubernetes, AWS, Azure, Jenkins, Heroku, Jira, ROS, Gazebo, Verilog, IoT, Embedded Systems (ARM, Arduino, Raspberry Pi), Figma

## Publications

<ul>
{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}
</ul>

## Talks &amp; Presentations

<ul>
{% for post in site.talks reversed %}
  <li>
    <strong><a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a></strong> — <i>{{ post.venue }}</i> ({{ post.date | date: "%B %-d, %Y" }}){% if post.youtube_url %} · <a href="{{ post.youtube_url }}" target="_blank" rel="noopener noreferrer">YouTube</a>{% endif %}
  </li>
{% endfor %}
</ul>

## Honors, Awards &amp; Scholarships

* **Best IEEE Paper Award** — IEEE CONECCT (2021)
* **Best Springer Paper Award** — Springer FICTA
* **Dartmouth Full-Ride Merit-Based Scholarship** (2022–2024)
* **Michael Student Living Scholarship** (2022–2023)
* **University Rank 1** — Texas Instruments Analog Competition
* **All India Rank 45** — National Creativity Aptitude Test (NCAT)
* **PCMC Scholarship** (2016–2018)

## Certifications &amp; Leadership

* **Certifications**: Deep Reinforcement Learning Nanodegree (Udacity), Sensor Fusion Nanodegree (Udacity), Artificial Intelligence Nanodegree (Udacity), Deep Learning Specialization (DeepLearning.AI), AI for Medicine Specialization (DeepLearning.AI), Mathematics for Machine Learning Specialization (Imperial College London), IBM Data Science Professional Certificate (IBM), Competitive Programmer's Core Skills.
* **Leadership**: Machine Learning Team Lead, Google Developer Student Clubs (Nov 2020 – Jun 2021); Technical Member &amp; Mentor, Cretus (Aug 2019 – Jun 2020).
