---
layout: default
permalink: /cv/
title: "CV"
description: "Curriculum Vitae of Zhengrong Jia — AI researcher with expertise in deep learning, clinical AI, and full-stack engineering."
---

<div class="container">
  <div class="page-header">
    <h1>Curriculum Vitae</h1>
    <div class="page-header-actions">
      <a href="/assets/papers/CV_ZhengRong_JIA.pdf" target="_blank" class="btn btn-primary">
        <i class="fas fa-external-link-alt"></i> View PDF
      </a>
      <a href="/assets/papers/CV_ZhengRong_JIA.pdf" download="CV_ZhengRong_JIA.pdf" class="btn btn-outline">
        <i class="fas fa-download"></i> Download
      </a>
    </div>
  </div>

  <div class="page-sections">

    <section class="content-section">
      <p class="section-label">Education</p>
      <div class="cv-entries">
        <div class="cv-entry edu-entry">
          <a class="edu-logo-link" href="https://www.apu.edu.my/" target="_blank" rel="noopener noreferrer" aria-hidden="true" tabindex="-1">
            <img class="edu-logo" src="/assets/images/apu-logo.png" alt="" width="56" height="56" loading="lazy">
          </a>
          <div class="edu-content">
            <p class="edu-school"><a href="https://www.apu.edu.my/" target="_blank" rel="noopener noreferrer">Asia Pacific University of Technology &amp; Innovation</a></p>
            <p class="edu-degree"><a href="https://www.apu.edu.my/course/msc-in-artificial-intelligence" target="_blank" rel="noopener noreferrer">M.Sc. in Artificial Intelligence</a></p>
          </div>
          <div class="edu-side">
            <p class="edu-years">Aug 2026 – Aug 2027 (expected)</p>
            <p class="edu-place">Kuala Lumpur, Malaysia</p>
          </div>
        </div>
        <div class="cv-entry edu-entry">
          <a class="edu-logo-link" href="https://www.must.edu.mo/en" target="_blank" rel="noopener noreferrer" aria-hidden="true" tabindex="-1">
            <img class="edu-logo" src="/assets/images/must-logo.png" alt="" width="56" height="56" loading="lazy">
          </a>
          <div class="edu-content">
            <p class="edu-school"><a href="https://www.must.edu.mo/en" target="_blank" rel="noopener noreferrer">Macau University of Science and Technology</a></p>
            <p class="edu-dept">School of Innovation Engineering</p>
            <p class="edu-degree">B.Sc. in Software Engineering</p>
          </div>
          <div class="edu-side">
            <p class="edu-years">2021 – Aug 2025</p>
            <p class="edu-place">Macau, China</p>
          </div>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Awards &amp; Honors</p>
      <div class="cv-entries">
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Best Industrial Paper Award</span>
            <span class="cv-entry-date">May 2026</span>
          </div>
          <p class="cv-entry-org"><a href="https://ccai.net" target="_blank" rel="noopener noreferrer">2026 6th International Conference on Computer Communication and Artificial Intelligence (CCAI)</a>, Nanjing, China</p>
        </div>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Best Presentation Award</span>
            <span class="cv-entry-date">May 2026</span>
          </div>
          <p class="cv-entry-org"><a href="https://ccai.net" target="_blank" rel="noopener noreferrer">2026 6th International Conference on Computer Communication and Artificial Intelligence (CCAI)</a>, Nanjing, China</p>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Research Experience</p>
      <div class="cv-entries">
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Lead Researcher &mdash; Medical AI &amp; Predictive Modeling</span>
            <span class="cv-entry-date">Aug 2025 – Present</span>
          </div>
          <p class="cv-entry-org"><a href="https://aae.com.hk/" target="_blank" rel="noopener noreferrer">Asia AI Education and Future Technology Association (AAE)</a> &mdash; with Dr. Kwong-Cheong Wong</p>
          <p class="cv-entry-meta">Deep Learning on Tabular EHR Data · Stroke Mortality Prediction</p>
          <div class="cv-entry-body">
            <ul>
              <li>Designed and implemented a <strong>Dual-Tower Transformer (DT-Transformer, CCAI 2026)</strong> for in-hospital stroke mortality prediction on the multicenter eICU database, encoding categorical features with learnable embeddings and numerical clinical variables with a multi-head self-attention encoder.</li>
              <li>Achieved a mean <strong>AUPRC of 0.6171</strong> (&plusmn; 0.0058 across five seeds)&mdash;a <strong>14.4% relative gain</strong> over the strongest neural baseline (NN 0.5394) and <strong>3.4&times; lower cross-seed standard deviation</strong> than a standard Transformer (0.5279), while XGBoost retained the overall lead (0.6467).</li>
              <li>Extended the model into <strong>DualTower-FT (PRICAI 2026)</strong> by replacing mean pooling with an FT-Transformer [CLS] token, raising AUPRC to <strong>0.6247 &plusmn; 0.0015</strong> across five seeds (4&times; lower cross-seed standard deviation than the prior dual-tower model, highest among compared neural baselines) and evaluating cross-database transfer on MIMIC-IV.</li>
              <li>Integrated an <strong>Adaptive Runtime Safeguard</strong> directly into the forward pass to clamp categorical indices, bound numerical extremes, and neutralize NaN/&plusmn;&infin; inputs, achieving zero inference failures across four stress-test perturbation conditions.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Professional Experience</p>
      <div class="cv-entries">
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Young Ambassador and Researcher</span>
            <span class="cv-entry-date">Aug 2025 – Present</span>
          </div>
          <p class="cv-entry-org"><a href="https://aae.com.hk/" target="_blank" rel="noopener noreferrer">Asia AI Education and Future Technology Association (AAE)</a> &mdash; Remote / Hong Kong, China</p>
          <div class="cv-entry-body">
            <ul>
              <li>Represented the association at CCAI 2026 in Nanjing, delivering an oral presentation that received the Best Industrial Paper Award and the Best Presentation Award.</li>
              <li>Represented the association at PRICAI 2026 in Guangzhou, presenting the poster for the follow-up DualTower-FT study.</li>
            </ul>
          </div>
        </div>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Machine Learning Engineering Intern</span>
            <span class="cv-entry-date">Jul – Aug 2024</span>
          </div>
          <p class="cv-entry-org">China Southern Power Grid &mdash; Guangzhou, China</p>
          <p class="cv-entry-meta">Python · Pandas · NumPy · Matplotlib · Linux</p>
          <div class="cv-entry-body">
            <ul>
              <li>Processed <strong>60 GB</strong> of multi-province power-equipment inspection data to analyze fault frequencies and optimize inspection-robot algorithms.</li>
              <li>Contributed to switchgear opening-and-closing control functions for power inspection robots to improve operational reliability in the field.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Academic Service</p>
      <div class="cv-entries">
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Reviewer and Program Committee Member</span>
            <span class="cv-entry-date">2026</span>
          </div>
          <p class="cv-entry-org">Pacific Rim International Conference on Artificial Intelligence (PRICAI 2026)</p>
          <div class="cv-entry-body">
            <ul>
              <li>Reviewed four submissions for PRICAI 2026 and was subsequently invited to join its Program Committee.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Professional Memberships</p>
      <div class="cv-entries">
        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Graduate Student Member</span>
            <span class="cv-entry-date">Nov 2026 – Present</span>
          </div>
          <p class="cv-entry-org"><a href="https://www.ieee.org/" target="_blank" rel="noopener noreferrer">IEEE</a> &mdash; Kuala Lumpur Subsection; IEEE Young Professionals</p>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Engineering Projects</p>
      <div class="cv-entries">

        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">DT-Transformer &mdash; Clinical AI Training Pipeline</span>
            <span class="cv-entry-date">2025 – Present</span>
          </div>
          <p class="cv-entry-meta">Python · PyTorch · Scikit-learn · Pandas · Linux</p>
          <div class="cv-entry-body">
            <ul>
              <li>Engineered an end-to-end machine learning pipeline from raw eICU CSV ingestion (200,859 ICU stays) to model serialization, with reproducible preprocessing via custom PyTorch DataLoader classes.</li>
              <li>Structured a modular codebase separating data, model, training, and evaluation layers for maintainability.</li>
              <li>Built a multi-seed evaluation harness (five seeds on a fixed 70/10/20 split) with automated logging of AUROC, AUPRC, and F1 across all baselines.</li>
              <li>Open-sourced at <a href="https://github.com/ZR-JIA/Dual-Tower-Transformer-eICU-Stroke" target="_blank" rel="noopener noreferrer">Dual-Tower-Transformer-eICU-Stroke</a> and <a href="https://github.com/ZR-JIA/Data-Preprocessing-for-eICU" target="_blank" rel="noopener noreferrer">Data-Preprocessing-for-eICU</a>.</li>
            </ul>
          </div>
        </div>

        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">DualTower-FT &mdash; Runtime-Safe Training Pipeline</span>
            <span class="cv-entry-date">2026</span>
          </div>
          <div class="cv-entry-body">
            <p>Open-source implementation for the PRICAI 2026 paper, providing the DualTower-FT model with its forward-pass runtime safeguard, stress-test harness, two-stage MIMIC-IV transfer pipeline, and five-seed benchmark results at <a href="https://github.com/ZR-JIA/Dual-Tower-Transformer-eICU-Stroke-FT" target="_blank" rel="noopener noreferrer">Dual-Tower-Transformer-eICU-Stroke-FT</a>.</p>
          </div>
        </div>

        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Power Load Forecasting &mdash; Final Year Project</span>
            <span class="cv-entry-date">Sep 2024 – May 2025</span>
          </div>
          <div class="cv-entry-body">
            <p>Developed a multi-timescale LSTM model for daily, weekly, and quarterly power-load forecasting paired with an interactive decision-support interface, achieving a 1.42% daily MAPE and outperforming an ARIMA baseline by 82% on quarterly forecasts.</p>
          </div>
        </div>

        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">AI-Integrated Web Platform &mdash; Course Project</span>
            <span class="cv-entry-date">2024 – 2025</span>
          </div>
          <div class="cv-entry-body">
            <p>Built a full-stack web platform combining a Vue.js front end, a Spring Boot REST back end, and a Python microservice serving a trained scikit-learn classifier, with JWT role-based access control and Docker Compose deployment.</p>
          </div>
        </div>

        <div class="cv-entry">
          <div class="cv-entry-header">
            <span class="cv-entry-title">Personal Academic Website &mdash; <a href="https://zr-jia.github.io/" style="font-weight:500;font-size:13px;">zr-jia.github.io</a></span>
            <span class="cv-entry-date">2025 – Present</span>
          </div>
          <p class="cv-entry-meta">Jekyll · Liquid · CSS Custom Properties · JavaScript · GitHub Pages</p>
          <div class="cv-entry-body">
            <ul>
              <li>Designed and built a responsive static academic site from scratch without third-party UI frameworks.</li>
              <li>Implemented a component-based architecture using Jekyll includes, Liquid templates, and CSS custom properties (design tokens).</li>
              <li>Configured automated CI/CD deployment via GitHub Pages alongside SEO metadata, JSON-LD structured data, sitemap generation, and robots.txt.</li>
            </ul>
          </div>
        </div>

      </div>
    </section>


    <section class="content-section">
      <p class="section-label">Research Interests</p>
      <ul class="research-list">
        <li class="research-item">
          <p class="research-name">EHR-based Clinical Prediction</p>
          <p class="research-desc">Deep learning on electronic health records for ICU risk stratification and mortality prediction, building on stroke mortality studies using the multicenter eICU database (CCAI 2026; PRICAI 2026).</p>
        </li>
        <li class="research-item">
          <p class="research-name">Trustworthy Clinical AI</p>
          <p class="research-desc">Inference-time safeguards against malformed or out-of-range inputs, along with calibration and interpretability methods clinicians can audit.</p>
        </li>
        <li class="research-item">
          <p class="research-name">Reproducible Pipelines</p>
          <p class="research-desc">Multicenter clinical databases, leakage-free cohort construction, and open-source implementations.</p>
        </li>
      </ul>
    </section>

    <section class="content-section">
      <p class="section-label">Skills</p>
      <div class="skills-table">
        <div class="skill-row">
          <span class="skill-category">Languages &amp; Frameworks</span>
          <span class="skill-items">Python, SQL; PyTorch, scikit-learn, XGBoost, Optuna, pandas, NumPy</span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Clinical Databases</span>
          <span class="skill-items">eICU-CRD v2.0, MIMIC-IV v3.1</span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Tools</span>
          <span class="skill-items">Git, Linux, Docker, LaTeX</span>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Languages</p>
      <div class="skills-table">
        <div class="skill-row">
          <span class="skill-category">Mandarin</span>
          <span class="skill-items">Native</span>
        </div>
        <div class="skill-row">
          <span class="skill-category">English</span>
          <span class="skill-items">Professional working proficiency</span>
        </div>
      </div>
    </section>

    <section class="content-section">
      <p class="section-label">Contact</p>
      <div class="skills-table">
        <div class="skill-row">
          <span class="skill-category">Email</span>
          <span class="skill-items"><a href="#" data-mail="zhengrong[dot]jia[dot]academic[at]gmail[dot]com">zhengrong[dot]jia[dot]academic[at]gmail[dot]com</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Email (APU)</span>
          <span class="skill-items"><a href="#" data-mail="TP195417[at]mail[dot]apu[dot]edu[dot]my">TP195417[at]mail[dot]apu[dot]edu[dot]my</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Google Scholar</span>
          <span class="skill-items"><a href="https://scholar.google.com/citations?user=juPceOgAAAAJ&hl=en" target="_blank" rel="noopener noreferrer">Zhengrong Jia</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">ORCID</span>
          <span class="skill-items"><a href="https://orcid.org/0009-0007-8829-6713" target="_blank" rel="noopener noreferrer">0009-0007-8829-6713</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">IEEE Xplore</span>
          <span class="skill-items"><a href="https://ieeexplore.ieee.org/author/737514430667351" target="_blank" rel="noopener noreferrer">Zhengrong Jia</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Scopus</span>
          <span class="skill-items"><a href="https://www.scopus.com/authid/detail.uri?authorId=60820100100" target="_blank" rel="noopener noreferrer">60820100100</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">Web of Science</span>
          <span class="skill-items"><a href="https://www.webofscience.com/wos/author/record/RFS-2719-2026" target="_blank" rel="noopener noreferrer">RFS-2719-2026</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">ResearchGate</span>
          <span class="skill-items"><a href="https://www.researchgate.net/profile/Zhengrong-Jia-2" target="_blank" rel="noopener noreferrer">Zhengrong Jia</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">GitHub</span>
          <span class="skill-items"><a href="https://github.com/ZR-JIA" target="_blank" rel="noopener noreferrer">ZR-JIA</a></span>
        </div>
        <div class="skill-row">
          <span class="skill-category">LinkedIn</span>
          <span class="skill-items"><a href="https://www.linkedin.com/in/zhengrong-jia-866456374" target="_blank" rel="noopener noreferrer">Zhengrong Jia</a></span>
        </div>
      </div>
    </section>

  </div>
</div>
