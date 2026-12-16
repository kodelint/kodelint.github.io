---
layout: portfolio
title: Resume
description: Professional Resume of Satyajit Roy Choudhury.
---

<style>
  @import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital,wght@0,400;0,500;0,600;1,400&family=Newsreader:opsz,wght@6..72,400;6..72,500;6..72,600&display=swap');

  /* Same fonts, colors and proportions as Resume.pdf. --u is 1pt in print and scaled up on screen. */
  .resume-container {
    --u: 1.3pt;
    max-width: calc(612 * var(--u));
    margin: 2rem auto;
    padding: calc(34 * var(--u)) calc(37 * var(--u));
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    box-shadow: 0 8px 30px rgba(16, 52, 76, 0.08);
    box-sizing: border-box;
    font-family: "IBM Plex Sans", sans-serif;
    font-size: calc(9.375 * var(--u));
    line-height: 1.4;
    color: #14171b;
    text-align: left;
    -webkit-font-smoothing: antialiased;
  }
  .resume-container a { color: #2f6485; text-decoration: none; }
  .resume-container header { border-bottom: calc(1.2 * var(--u)) solid #10344c; padding-bottom: calc(4 * var(--u)); }
  .resume-container h1 { font-family: "Newsreader", serif; font-weight: 500; font-size: calc(25.5 * var(--u)); line-height: 1.15; letter-spacing: -0.01em; color: #10344c; margin: 0; text-transform: none; }
  .resume-container .tagline { font-weight: 500; font-size: calc(10.5 * var(--u)); line-height: 1.3; color: #2f6485; margin-top: calc(1.2 * var(--u)); }
  .resume-container .contact { font-size: calc(9 * var(--u)); color: #3b424a; margin-top: calc(3.5 * var(--u)); }
  .resume-container .contact .sep { padding: 0 calc(3.5 * var(--u)); }
  .resume-container h2 { font-family: "IBM Plex Sans", sans-serif; font-weight: 600; font-size: calc(8.25 * var(--u)); line-height: 1.28; letter-spacing: 0.16em; color: #10344c; margin: calc(8.6 * var(--u)) 0 calc(5.2 * var(--u)) 0; padding: 0 0 calc(2.3 * var(--u)) 0; border: none; border-bottom: calc(0.6 * var(--u)) solid #b9c6d0; background: none; text-align: left; text-transform: none; }
  .resume-container p { margin: 0; font-size: inherit; line-height: inherit; }
  .resume-container .lead { font-size: calc(9.6 * var(--u)); line-height: 1.45; }
  .resume-container .lead + .lead { margin-top: calc(3.5 * var(--u)); }
  .resume-container .strength { margin-bottom: calc(2.9 * var(--u)); }
  .resume-container b, .resume-container strong { font-weight: 600; color: #10344c; }
  .resume-container .job { margin-top: calc(6.9 * var(--u)); }
  .resume-container .job:first-of-type { margin-top: 0; }
  .resume-container .job-title { font-family: "Newsreader", serif; font-size: calc(12 * var(--u)); line-height: 1.3; }
  .resume-container .job-title .role { font-weight: 600; color: #000000; }
  .resume-container .job-title .org { font-weight: 400; color: #2f6485; }
  .resume-container .date { font-size: calc(8.25 * var(--u)); font-weight: 600; color: #59626b; letter-spacing: 0.08em; text-transform: uppercase; margin-top: calc(1.2 * var(--u)); }
  .resume-container .summary { font-style: italic; color: #474f57; margin-top: calc(2.3 * var(--u)); }
  .resume-container ul { list-style: none; margin: calc(3.5 * var(--u)) 0 0 0; padding: 0 0 0 calc(12 * var(--u)); }
  .resume-container li { position: relative; margin: 0 0 calc(2.3 * var(--u)) 0; padding: 0; font-size: inherit; line-height: inherit; }
  .resume-container li::before { content: "•"; position: absolute; left: calc(-9.2 * var(--u)); color: #14171b; }
  .resume-container .row { margin-bottom: calc(3.5 * var(--u)); }

  .resume-actions {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1rem;
    flex-wrap: wrap;
    padding: 1.5rem 0 0.5rem;
  }

  @media (max-width: 640px) {
    .resume-container { --u: 1.05pt; padding: calc(20 * var(--u)) 16px; margin: 1rem auto; }
    .resume-container .contact { line-height: 1.6; }
  }

  @media print {
    body { margin: 0; padding: 0; background: #ffffff; }
    .resume-container { --u: 1pt; margin: 0; padding: 0; max-width: 100%; box-shadow: none; border: none; border-radius: 0; line-height: 1.28; }
    .p-nav, .p-footer, .p-btn, .resume-actions, .p-mobile-sticky-cta { display: none !important; }
  }
</style>

<div class="p-container">
  <div class="resume-actions">
    <a href="{{ "/Resume.pdf" | relative_url }}" class="p-btn p-btn-primary" download>
      <i class="fas fa-download" style="margin-right: 0.5rem;"></i> Download PDF Resume
    </a>
    <button type="button" class="p-btn p-btn-outline" onclick="window.print()">
      <i class="fas fa-print" style="margin-right: 0.5rem;"></i> Print
    </button>
  </div>

  <div class="resume-container">
    <header>
      <h1>SATYAJIT ROY CHOUDHURY</h1>
      <div class="tagline">Product and Platform Engineering Leader | AI &amp; Cloud Infrastructure, Kubernetes at Scale, SRE</div>
      <div class="contact">San Mateo, CA<span class="sep">|</span><a href="tel:+15618663499">(561) 866-3499</a><span class="sep">|</span><a href="mailto:emailme@sroy.tech">emailme@sroy.tech</a><span class="sep">|</span><a href="https://www.linkedin.com/in/satyajitroychoudhury/">LinkedIn</a><span class="sep">|</span><a href="https://sroy.tech/portfolio/">Portfolio</a><span class="sep">|</span><a href="https://sroy.tech/">Personal</a></div>
    </header>

    <h2>SUMMARY</h2>
    <p class="lead">At F5, I led <b>55+ engineers</b> in global platform engineering and SRE, with three directors and a senior manager reporting to me, and owned the budget and headcount. At Adobe, I designed GPU clusters for a hybrid platform serving <b>roughly 30 billion API requests a day</b>. Today I own Mandolin's healthcare AI platform end to end, where I cut monthly infrastructure spend 77% and led the infrastructure work for SOC 2 Type II.</p>
    <p class="lead">Across 20+ years, I've led teams and built platforms across AI, search, SaaS and distributed cloud.</p>

    <h2>CORE STRENGTHS</h2>
    <p class="strength"><b>Engineering leadership:</b> Organizational design, hiring, headcount and budget planning, managing managers, build versus buy, global SRE, FinOps, executive and board stakeholder management</p>
    <p class="strength"><b>Cloud &amp; platform:</b> Kubernetes (GKE, EKS, AKS), AWS, Azure, GCP, Argo CD, Flux CD, Terraform, Pulumi, Crossplane, Cilium/eBPF, Temporal, microservices and API platforms, CI/CD and release engineering</p>
    <p class="strength"><b>Reliability &amp; operations:</b> SLO/SLI design, incident command, follow-the-sun on-call, blameless postmortems, chaos engineering, OpenTelemetry, Prometheus, Grafana, Jaeger, ELK</p>
    <p class="strength"><b>Security &amp; compliance:</b> HIPAA, GDPR, SOC 2, FedRAMP High, PCI DSS, OPA/Kyverno policy-as-code, zero trust and mutual TLS, runtime eBPF monitoring, PHI redaction, secrets management</p>
    <p class="strength"><b>AI/ML infrastructure:</b> NVIDIA V100, A100, T4, MIG and GPU-aware scheduling, RDMA, InfiniBand, RoCE, Kubeflow, Volcano, MLflow, QLoRA fine-tuning, LangGraph agentic workflows, LiteLLM multi-model routing, Vertex AI, TensorFlow detection models, inference optimization</p>
    <p class="strength"><b>Data &amp; storage:</b> Elasticsearch, high-ingestion pipelines, multi-tenant search architecture, object storage lifecycle and tiering</p>

    <h2>EXPERIENCE</h2>
    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Head of Platform Engineering</span><span class="org">, Mandolin, San Francisco, CA</span></div>
        <div class="date">March 2026 - Present</div>
        <p class="summary">Founding platform hire at a Series A healthcare AI company. Own platform architecture, security, reliability, and cloud spend across the company's production environments.</p>
      </div>
      <ul>
        <li><b>Cloud platform:</b> Rebuilt the healthcare AI platform on multi-cluster GKE across four Google Cloud projects. Cut monthly infrastructure spend <b>77%, from $250K to $57K</b>, as the platform grew, with $2.3M in projected annual savings at the current run rate.</li>
        <li><b>Security &amp; compliance:</b> Implemented infrastructure controls for HIPAA-regulated workloads and led the infrastructure and security work for Mandolin's <b>SOC 2 Type II</b> examination, which the company passed. Built a model gateway that redacts protected health information (PHI) inside the cluster before sending requests to Vertex AI.</li>
        <li><b>AI incident response:</b> Cut mean time to recovery (MTTR) <b>40%</b> with automated incident triage. Built agents that investigate alerts and propose fixes around the clock. A credential broker enforces permissions, and production changes require human approval.</li>
        <li><b>Developer productivity:</b> Rolled out AI-assisted development across the engineering organization. Built ticket-to-pull-request workflows and automated review of <b>every infrastructure pull request</b> across four repositories.</li>
        <li><b>Delivery speed:</b> Replaced four deployment systems with a shared GitOps platform. Build times fell from 45 to 23 minutes, and new tenants could go live in <b>30 minutes</b> instead of two to three days.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Director of Engineering and SRE</span><span class="org">, Arkose Labs, San Mateo, CA</span></div>
        <div class="date">August 2024 - June 2025</div>
        <p class="summary">Led platform engineering and site reliability for a fraud detection SaaS platform.</p>
      </div>
      <ul>
        <li><b>Team leadership:</b> Grew platform engineering and SRE from four to <b>16 engineers</b> across two teams, managed two engineering managers, and owned hiring.</li>
        <li><b>Platform scale:</b> Rebuilt the fraud detection platform on Amazon EKS. Supported <b>sevenfold transaction growth</b> in ten months while reducing cloud spend 22%.</li>
        <li><b>Detection &amp; response:</b> Cut priority-one incident resolution time <b>58%</b> by improving observability and security alerts. Reduced false positives 65% with TensorFlow detection models while sustaining a 99.8% mitigation rate.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Sr. Director, Product Engineering &amp; Head of SRE</span><span class="org">, F5, San Jose, CA</span></div>
        <div class="date">October 2022 - April 2024</div>
        <p class="summary">Led platform engineering and global SRE for F5 Distributed Cloud, a multi-cloud networking and security platform.</p>
      </div>
      <ul>
        <li><b>Organization:</b> Owned the operating budget and headcount for platform engineering and global SRE across 21+ points of presence. Led <b>55+ engineers</b> through three directors and one senior manager.</li>
        <li><b>Reliability:</b> Reorganized on-call coverage across regions and unified tracing and anomaly detection. Cut MTTR <b>73%</b> and sustained 99.92%+ availability as attack traffic grew 400%.</li>
        <li><b>Cost &amp; delivery:</b> Reduced annual total cost of ownership <b>30%</b> and increased feature delivery 40% through build-versus-buy decisions for F5 Distributed Cloud.</li>
        <li><b>Compliance:</b> Partnered with the CISO to automate audit evidence collection and embed security checks into delivery pipelines for <b>FedRAMP High</b>, PCI DSS, and SOC 2 requirements, helping F5 serve customers in regulated telecom and financial services markets.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Architect / Technical Leader</span><span class="org">, Adobe, San Jose, CA</span></div>
        <div class="date">August 2018 - October 2022</div>
        <p class="summary">Set infrastructure architecture for Adobe Core Search and the Sensei machine learning platform.</p>
      </div>
      <ul>
        <li><b>Search infrastructure:</b> Led 12 senior platform engineers supporting Adobe Core Search and Sensei. The hybrid GPU/CPU platform served roughly <b>30 billion API requests daily</b> at 99.98%+ availability.</li>
        <li><b>GPU infrastructure:</b> Designed NVIDIA V100 and A100 clusters with RDMA networking and GPU-aware scheduling. Increased cluster utilization <b>38%</b> and consolidated Kubernetes workloads into 15 multi-tenant clusters.</li>
        <li><b>Search economics:</b> Moved 18 Elasticsearch clusters to a self-managed hybrid platform. Cut licensing costs <b>30%</b> while supporting 10B+ documents, 6,000 writes per second, and P95 latency below 5 ms.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Technical Leader</span><span class="org">, Macys.com, San Francisco, CA</span></div>
        <div class="date">November 2016 - August 2018</div>
        <p class="summary">Led platform modernization and release engineering for Macy's and Bloomingdale's.</p>
      </div>
      <ul>
        <li><b>Release engineering:</b> Led 15 engineers building a shared delivery platform for Macy's and Bloomingdale's. Cut deployments from two to three days to under an hour and supported <b>100+ tested deployments per week</b>.</li>
      </ul>
    </div>

    <h2>EARLIER EXPERIENCE</h2>
    <p class="row"><b>2009 - 2016:</b> Workday, Chegg, RocketFuel, Adobe, Saba Software, Campus Management Corp.</p>
    <p class="row"><b>2004 - 2009 (India):</b> Autonomy Interwoven, SDG Corporation, HCL Technologies, vCustomer</p>

    <h2>EDUCATION</h2>
    <p class="row"><b>B.S., Computer Science,</b> Mahatma Gandhi Kashi Vidyapith, Varanasi, India, 2002</p>
    <p class="row"><b>Leading Effective Decision-Making,</b> Yale School of Management, 2021</p>
  </div>
</div>
