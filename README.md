<div align="center">

<img src="assets/profile-banner.svg" alt="Harshith Devaraja — Data Science, Statistics and Decision Science" width="100%"/>

# Harshith Devaraja

### Data Science · Statistical Modelling · Decision Science

**I turn data into evidence, and evidence into better decisions.**

<p>
  <a href="https://harshithpatali.github.io/harshith-portfolio/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/harshith-devaraja-087ba0228">LinkedIn</a> ·
  <a href="mailto:harshikollur302@gmail.com">Email</a> ·
  <a href="https://github.com/Harshithpatali">GitHub</a>
</p>

<img src="https://komarev.com/ghpvc/?username=Harshithpatali&label=Profile%20views&color=16a36a&style=flat" alt="Profile views"/>

</div>

---

## About

I'm an M.Sc. Applied Mathematics & Computing graduate focused on **data science, statistical inference, experimentation and customer analytics**. I use Python and SQL to investigate business questions, build analytical workflows, evaluate models against meaningful baselines, and communicate what the evidence does—and does not—support.

My work spans causal inference, customer intelligence, retail forecasting, graph analytics and AI evaluation. I value sound validation, reproducibility and transparent reporting over impressive-looking metrics without context.

## Proof of work

Selected projects with links to their code, documentation and live applications.

<table>
<tr>
<td width="50%" valign="top">

### 01 · Retail Demand & Inventory Optimization

<a href="https://github.com/Harshithpatali/retail-demand-inventory-optimization"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>
<a href="https://retail-demand-inventory-optimization-v1.streamlit.app/"><img src="https://img.shields.io/badge/Explore-Live%20Dashboard-16a36a?style=flat-square&logo=streamlit&logoColor=white" alt="Live dashboard"/></a>

**Forecasting connected to inventory decisions.**

- Full-population analysis across **30,490 item-store series**.
- 28-day global LightGBM forecast and time-aware feature engineering.
- Forecast uncertainty diagnostics and replenishment simulation.
- Full-population test WAPE: **72.50%**, compared with **86.27%** for the seasonal-naive baseline.

<sub>Separate 200-series benchmark and inventory experiments use a different evaluation population. Simulated savings are not realised retailer outcomes.</sub>

**Stack:** Python · LightGBM · XGBoost · FastAPI · Streamlit · Supabase · Cloudflare R2

</td>
<td width="50%" valign="top">

### 02 · Causal Uplift Modelling

<a href="https://github.com/Harshithpatali/causal-uplift-marketing-optimization"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>

**Which customers respond because of a treatment?**

- Analysis of the **64,000-customer Hillstrom randomized email experiment**.
- Average treatment effects and heterogeneous treatment-effect ranking.
- T-Learner and class-transformation approaches.
- Held-out Qini, AUUC and uplift-at-depth evaluation.

**Reported best AUUC:** 0.002054  
**Reported best Qini:** 0.004129

<sub>These are evaluation-sample ranking metrics. Current evidence does not establish that model targeting beats emailing everyone or proves campaign profitability.</sub>

**Stack:** Python · Pandas · LightGBM · Causal Inference · Statistical Evaluation

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Brazilian E-Commerce Intelligence

<a href="https://github.com/Harshithpatali/brazilian-ecommerce-data-science"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>
<a href="https://olist-ecommerce-ds.streamlit.app/"><img src="https://img.shields.io/badge/Explore-Live%20Dashboard-16a36a?style=flat-square&logo=streamlit&logoColor=white" alt="Live dashboard"/></a>

**SQL-first marketplace and customer analytics.**

- Relational data modelling and analytical SQL.
- RFM segmentation, cohorts, retention and customer value.
- Kaplan–Meier time-to-second-purchase analysis.
- Churn modelling with temporal evaluation and baseline comparisons.

<sub>The documented current churn model did not beat the lifetime-frequency baseline on the untouched holdout. The project reports this result transparently.</sub>

**Stack:** Python · PostgreSQL · SQL · PySpark · Hadoop · scikit-learn · MLflow

</td>
<td width="50%" valign="top">

### 04 · Customer Intelligence & Graph Analytics

<a href="https://github.com/Harshithpatali/Graph-anomaly-supervised-neural-prediction"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>
<a href="https://graph-anomaly-supervised-neural-prediction-v1.streamlit.app/"><img src="https://img.shields.io/badge/Explore-Live%20Dashboard-16a36a?style=flat-square&logo=streamlit&logoColor=white" alt="Live dashboard"/></a>

**Investigating behaviour, segments and entity relationships.**

- Customer behavioural profiles and unsupervised segmentation.
- Isolation Forest and Local Outlier Factor anomaly ranking.
- User–device–IP network exploration and community structure.
- Customer 360 investigation with supporting behavioural evidence.

<sub>Risk scores are cohort-relative heuristics, not calibrated fraud probabilities. Anomaly rankings are investigation aids, not proof of wrongdoing.</sub>

**Stack:** Python · scikit-learn · NetworkX · Pandas · Plotly · Streamlit

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 05 · LLM Reliability & Evaluation Platform

<a href="https://github.com/Harshithpatali/llm-evaluation-platform"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>
<a href="https://llm-evaluation-platform-q.streamlit.app/"><img src="https://img.shields.io/badge/Explore-Live%20Dashboard-16a36a?style=flat-square&logo=streamlit&logoColor=white" alt="Live dashboard"/></a>
<a href="https://llm-evaluation-platform-1.onrender.com/docs"><img src="https://img.shields.io/badge/API-Docs-009688?style=flat-square&logo=fastapi&logoColor=white" alt="API documentation"/></a>

**Monitoring quality and reliability in LLM applications.**

- Asynchronous evaluation using FastAPI and Celery.
- Evaluation telemetry and historical reliability monitoring.
- Drift analysis with KS tests and Wasserstein distance.
- Dashboard for latency, evaluation scores and distribution changes.

**Stack:** Python · FastAPI · Celery · Redis · SciPy · Streamlit

</td>
<td width="50%" valign="top">

### 06 · Enterprise ML Platform

<a href="https://github.com/Harshithpatali/enterprise-ml-platform"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github" alt="Source code"/></a>
<a href="https://enterprise-ml-platform.onrender.com"><img src="https://img.shields.io/badge/API-Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="API"/></a>

**From distributed data processing to model serving.**

- Hadoop HDFS and PySpark data processing.
- Temporal customer features and leakage-aware target construction.
- XGBoost model serving and SHAP explanations.
- FastAPI service and Streamlit dashboard.

**Stack:** Python · Hadoop · PySpark · XGBoost · SHAP · FastAPI · Docker

</td>
</tr>
</table>

## Evidence snapshot

The figures below are linked to the project reports that define their dataset, evaluation split and limitations.

| Project | Evidence | Context |
|---|---:|---|
| Retail forecasting | 30,490 series | Full M5 item-store population |
| Retail forecasting | 72.50% WAPE | Test result; seasonal-naive baseline 86.27% |
| Causal uplift | 64,000 customers | Hillstrom randomized experiment |
| Causal uplift | 0.002054 AUUC | Best reported held-out comparison |
| Customer graph analytics | 50,000 transaction cap | Bounded graph construction in current workflow |

## How I work

<div align="center">

```text
FRAME THE QUESTION
       ↓
UNDERSTAND AND VALIDATE THE DATA
       ↓
EXPLORE AND ESTABLISH BASELINES
       ↓
MODEL WITH A SUITABLE VALIDATION DESIGN
       ↓
INTERPRET UNCERTAINTY AND LIMITATIONS
       ↓
DELIVER, DOCUMENT AND MONITOR
```

</div>

I aim to make every project inspectable: clear problem framing, reproducible steps, meaningful baselines, documented metrics, and honest limitations.

## Technical toolkit

<div align="center">

**Languages & data**

<img src="https://skillicons.dev/icons?i=python,r,matlab,mysql,postgres&perline=8" alt="Python, R, MATLAB, MySQL and PostgreSQL"/>

**Machine learning & scientific computing**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&perline=8" alt="PyTorch, TensorFlow, scikit-learn and OpenCV"/>

**APIs, apps & visualization**

<img src="https://skillicons.dev/icons?i=fastapi,flask,streamlit,html,css&perline=8" alt="FastAPI, Flask, Streamlit, HTML and CSS"/>

**Engineering & cloud**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,git,github,githubactions,gcp,firebase&perline=8" alt="Docker, Kubernetes, Git, GitHub Actions, GCP and Firebase"/>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly"/>
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" alt="Tableau"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/>
  <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Transformers"/>
</p>

## GitHub activity

<div align="center">

<a href="https://github.com/Harshithpatali">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Harshithpatali&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub profile statistics"/>
</a>
<a href="https://github.com/Harshithpatali">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Harshithpatali&layout=compact&hide_border=true&theme=transparent" alt="Most used languages"/>
</a>

<a href="https://streak-stats.demolab.com?user=Harshithpatali&theme=transparent&hide_border=true">
  <img src="https://streak-stats.demolab.com?user=Harshithpatali&theme=transparent&hide_border=true" alt="GitHub contribution streak"/>
</a>

<a href="https://github.com/ryo-ma/github-profile-trophy">
  <img src="https://github-profile-trophy.vercel.app/?username=Harshithpatali&theme=flat&no-frame=true&margin-w=8&row=1" alt="GitHub profile trophies"/>
</a>

</div>

<sub>These cards are generated by third-party services and may be temporarily unavailable or rate-limited. They are not manually reported performance claims.</sub>

## Beyond the featured projects

- [Bayesian Sequential Experimentation](https://github.com/Harshithpatali/bayesian-sequential-experimentation)
- [Wavelet experiments](https://github.com/Harshithpatali/Wavelets)
- [ECG signal analysis](https://github.com/Harshithpatali/Haar_ECG)
- [Deepfake noise and wavelet ML](https://github.com/Harshithpatali/deepfake-noise-wavelet-ml)
- [Causal experimentation platform](https://github.com/Harshithpatali/causal_experimentation_platform)

## Experience & education

**LLM Analyst — Innodata**  
Evaluated AI/LLM responses, applying structured quality assessment and review criteria.

**M.Sc. Applied Mathematics & Computing**  
Manipal Academy of Higher Education

**Selected certifications**
- IBM Machine Learning
- IBM Data Science Professional Certificate
- IBM Generative AI Engineering
- Machine Learning — University of Michigan
- Deep Learning Specialization

## Let's connect

I'm interested in **Data Scientist, Decision Science, Experimentation Analyst, Customer Analytics and Applied ML** opportunities.

<p align="center">
  <a href="https://www.linkedin.com/in/harshith-devaraja-087ba0228"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://harshithpatali.github.io/harshith-portfolio/"><img src="https://img.shields.io/badge/Portfolio-Explore-263238?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:harshikollur302@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<div align="center">

*Build carefully · Evaluate honestly · Make the result useful*

</div>
