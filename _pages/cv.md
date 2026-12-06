---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

Education
======
* PhD student, [Kläui Lab](https://klaeui-lab.physics.uni-mainz.de/), Institute of Physics, [Johannes Gutenberg University Mainz](https://www.uni-mainz.de/), Germany

  Affiliated with the [Max Planck Graduate Center mit der Johannes Gutenberg-Universität Mainz (MPGC)](https://www.mpgc-mainz.de/)

* Master of Science in Materials Science and Technology, Tokyo University of Science, Tokyo, Japan, 2023-2025

* Bachelor of Science in Materials Science and Technology, Tokyo University of Science, Tokyo, Japan, 2019-2023


Research experience
======
* Master Thesis, 2023-2025

  Topological Data Analysis for Configurational Properties in Skyrmion Lattice Systems: Persistent Homology

* Research stay, Professor Mathias Kläui’s Research Group at the JGU Institute of Physics, 03/2024–11/2024

  Topological Data Analysis for Skyrmion lattice

* Randeft Inc., 2022-2024

  Python-based projects that supported data analysis tasks

* Bachelor Thesis, 2022-2023

  Analysis of Magnetization Reversal Process of Non-Oriented Electrical Steel by Extended Landau Free Energy Model


Publications
======
My publication list is maintained on [ResearchGate]({{ site.author.researchgate }}).


Awards & Honors
======
Poster Presentation Award:
- 49th Annual Conference of the Magnetics Society of Japan, Sep 17, 2025 (Poster: “Design of an Order Parameter for Skyrmion Lattice Systems Using Persistent Homology”).

Scholarship:
- Honjo International Scholarship Foundation, 2025-2028
- The Asahi Glass Foundation, 2024-2025
- Japan Student Services Organization, 2019-2025
- Institutional Scholarships offered by Tokyo University of Science, 2024
- JGC-S (Nikki-Saneyoshi) Scholarship Foundation, 2022-2023
- TCS Scholarship Foundation, 2022-2023


Talks
======
{% assign talks = site.talks | sort: "sort_date" | reverse %}

International:
  <ul>{% for talk in talks %}
    {% if talk.presentation_scope == "international" %}
      <li>
        <strong><a href="{{ talk.url | relative_url }}">{{ talk.title }}</a></strong><br>
        {% if talk.date_label %}{{ talk.date_label }}{% else %}{{ talk.date | date: "%B %d, %Y" }}{% endif %} — {{ talk.type }} at {{ talk.venue }}, {{ talk.location }}
      </li>
    {% endif %}
  {% endfor %}</ul>

Domestic:
  <ul>{% for talk in talks %}
    {% if talk.presentation_scope == "domestic" %}
      <li>
        <strong><a href="{{ talk.url | relative_url }}">{{ talk.title }}</a></strong><br>
        {% if talk.date_label %}{{ talk.date_label }}{% else %}{{ talk.date | date: "%B %d, %Y" }}{% endif %} — {{ talk.type }} at {{ talk.venue }}, {{ talk.location }}
      </li>
    {% endif %}
  {% endfor %}</ul>


Skills
======
- Scientific programming: Object-oriented programming and numerical algorithm implementation in Python and C++.
- Statistical-physics modeling: Monte Carlo simulation and phase-transition analysis.
- Analysis: Machine learning, topological data analysis, numerical fitting, and uncertainty estimation.
- Research computing and software development: Linux, shell scripting, SSH, Git, Docker, IDE-based debugging, AI-assisted development with Cursor and Codex, and reproducible workflows.
- Research mentoring: Mentored eight junior students in research and software development.


Teaching
======
{% assign teaching = site.teaching | sort: "date" | reverse %}
  <ul>{% for course in teaching %}
    <li>
      <strong><a href="{{ course.url | relative_url }}">{{ course.title }}</a></strong><br>
      {{ course.type }}, <em>{{ course.venue }}</em>, {{ course.date | date: "%Y" }}
    </li>
  {% endfor %}</ul>


Service and leadership
======
**Reconstruction Activities in Response to the Great East Japan Earthquake, Dec. 2012**

I engaged in the volunteer activities of a football club that hosted elementary school students from regions impacted by the Great East Japan Earthquake. I contributed to the reconstruction efforts by coordinating football matches and arranging homestay accommodations for the students.
