---
layout: default
title: About
math: false
---

# Jay Dulhani

**Data Scientist · Machine Learning, AI & Optimization** · Bengaluru, India

I build production ML and optimization systems that turn noisy, real-world data into decisions:
from real-time control of physical hardware fleets to forecasting and dynamic pricing at scale.

My background spans first-principles modeling, statistical estimation, machine learning and deep
learning, mathematical optimization, and reinforcement learning. I like taking a problem from a messy
dataset all the way to a deployed system that people rely on.

## What I work on

- **Machine learning & deep learning:** forecasting, time series, anomaly detection, production ML
- **Applied generative AI:** LLM-powered tools and agents
- **Optimization & decision-making:** dynamic pricing, mathematical programming (Gurobi), reinforcement learning
- **Physics-based modeling:** computational physics, process monitoring and control

## Experience

**Bloom Energy**, Staff Engineer, Data Science (Advanced Process Control) · 2016–2022

- Built ML and statistical systems for fleet-wide fuel-cell control, including power forecasting and
  process monitoring.
- Developed an Independent Segment Control algorithm deployed across the fleet.
- Proposed a system design change that reduced Total Product Cost by ~$150/kW.
- Started in the Modeling team; built Gurobi-based optimization and fault-detection pipelines.

## Education

I studied engineering at IIT Guwahati (B.Tech., 2013), including a practicum exchange at UNSW Sydney
in 2011 and an internship at Seoul National University, and earned an M.Sc. in Engineering at
KAIST (2016), where my research focused on computational physics. I also completed the 18-month Advanced Certificate Program in Entrepreneurship at IIM Raipur.

## Writing

I write in-depth notes on ML, deep learning and RL: derivations, intuitions, and the details papers skip.

<ul class="post-list">
{% for post in site.posts limit:5 %}
  <li><time>{{ post.date | date: "%b %-d, %Y" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

[All posts &rarr;]({{ '/blog/' | relative_url }})

## Get in touch

The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/jay-dulhani/). I'm happy to talk about
ML, AI and optimization roles and projects.
