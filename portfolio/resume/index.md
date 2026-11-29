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

  @media (max-width: 640px) {
    .resume-container { --u: 1.15pt; padding: calc(20 * var(--u)) 16px; margin: 1rem auto; }
  }

  @media print {
    body { margin: 0; padding: 0; }
    .resume-container { --u: 1pt; margin: 0; padding: 0; max-width: 100%; box-shadow: none; border: none; line-height: 1.28; }
    .p-nav, .p-footer, .p-btn, .p-section:first-child { display: none !important; }
  }
</style>

<div class="p-container">
  <div class="p-section" style="text-align: center; border-bottom: none; padding: 1rem 0;">
    <a href="{{ "/Resume.pdf" | relative_url }}" class="p-btn p-btn-primary" download>
      <i class="fas fa-download" style="margin-right: 0.5rem;"></i> Download PDF Resume
    </a>
  </div>

  <div class="resume-container">
    <header>
      <h1>SATYAJIT ROY CHOUDHURY</h1>
      <div class="tagline">AI &amp; Cloud Infrastructure Executive | GPU Platforms, Kubernetes at Scale, SRE</div>
      <div class="contact">San Mateo, CA 94404<span class="sep">|</span><a href="tel:+15618663499">(561) 866-3499</a><span class="sep">|</span><a href="mailto:emailme@sroy.tech">emailme@sroy.tech</a><span class="sep">|</span><a href="https://www.linkedin.com/in/satyajitroychoudhury/">LinkedIn</a><span class="sep">|</span><a href="https://sroy.tech/portfolio/">Portfolio</a><span class="sep">|</span><a href="https://sroy.tech/">Personal</a></div>
    </header>

    <h2>SUMMARY</h2>
    <p class="lead">I build the infrastructure that AI and search products run on. Over 20 years I have designed GPU clusters sitting behind roughly 30 billion requests a day, cleaned up Kubernetes estates spread across three clouds, and owned global SRE with full P&amp;L for security-critical SaaS. Right now I am hands-on again: a multi-cluster GKE build, GitOps, model training pipelines, and agentic workflows inside a HIPAA environment. I have led a 55-person engineering organization and built a 20-person team from the ground up, and I stay close enough to the architecture to make the hard calls myself.</p>

    <h2>CORE STRENGTHS</h2>
    <p class="strength"><b>AI/ML Infrastructure:</b> NVIDIA V100, A100, T4 · MIG and GPU-aware scheduling · RDMA, InfiniBand, RoCE · Kubeflow, Volcano, MLflow · QLoRA fine-tuning · LangGraph agentic workflows · Vertex AI · LiteLLM multi-model routing · TensorFlow detection models · inference optimization</p>
    <p class="strength"><b>Cloud &amp; Platform:</b> GCP, AWS, Azure · GKE, EKS, AKS · ArgoCD, Flux CD · Pulumi, Terraform, Crossplane · Cilium/eBPF · Temporal · microservices and API platforms · CI/CD and release engineering</p>
    <p class="strength"><b>Reliability &amp; Operations:</b> SLO/SLI design · incident command · OpenTelemetry, Prometheus, Grafana, Jaeger, ELK · chaos engineering · blameless postmortems · follow-the-sun on-call</p>
    <p class="strength"><b>Security &amp; Compliance:</b> HIPAA, GDPR, FedRAMP High, SOC 2, PCI-DSS · OPA/Kyverno policy-as-code · zero trust and mutual TLS · runtime eBPF monitoring · PHI redaction · secrets management</p>
    <p class="strength"><b>Data &amp; Storage:</b> Elasticsearch at 10B+ documents · high-ingestion pipelines · multi-tenant search architecture · object storage lifecycle and tiering · sub-5ms P95 latency</p>
    <p class="strength"><b>Leadership:</b> organizational design and headcount planning · manager of managers · P&amp;L and budget ownership · build vs buy · FinOps · executive and board stakeholder management</p>

    <h2>EXPERIENCE</h2>
    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Head of Engineering and Infrastructure</span><span class="org">, Mandolin, San Francisco, CA</span></div>
        <div class="date">March 2026 - Present</div>
        <p class="summary">Founding infrastructure hire at a HIPAA-regulated healthcare company. I own the entire platform: PHI and EHR data systems, containerized services, OCR pipelines, model training, evals, and agentic workflows.</p>
      </div>
      <ul>
        <li><b>Platform rebuild:</b> Running Coral, a rebuild of the whole platform off managed Cloud Run and hosted ArgoCD onto self-hosted multi-cluster GKE across four GCP projects, with a MongoDB Atlas to Cloud SQL PostgreSQL migration going in parallel. No downtime, roughly 280 tracked work items.</li>
        <li><b>ML platform:</b> Building the ML side on the same infrastructure: training pipelines, QLoRA fine-tuning of Qwen2.5-Coder on our own codebase, eval harnesses, and LangGraph workflows that take a ticket and open a pull request.</li>
        <li><b>LLM gateway:</b> Designed the company gateway, LiteLLM on GKE with Vertex AI behind it, using Presidio for PHI redaction and OpenTelemetry for tracing, so every model call gets routed, logged, and checked against our PHI rules in one place.</li>
        <li><b>AI-driven operations:</b> Built an autonomous operations layer that triages, investigates, and fixes platform alerts <b>around the clock</b> and reviews <b>every infrastructure pull request</b>. The AI only reads; a broker holds every credential, and production changes wait for human approval. Designed local PHI redaction with a self-hosted small language model, so patient data is cleaned before it reaches a frontier model.</li>
        <li><b>Cost:</b> Took monthly infrastructure spend from <b>$250K down to $57K</b> while the footprint kept growing, using Kubecost and BigQuery for FinOps reporting.</li>
        <li><b>Reliability and security:</b> Took <b>MTTR down 40%</b> by automating incident triage. Tightened the platform with OPA/Kyverno policy gates, continuous scanning through Wiz and Snyk, Cilium/eBPF networking, and GCP IAP in front of internal cluster UIs.</li>
        <li><b>Team:</b> Built the engineering and infrastructure team from nothing to <b>20 engineers,</b> and stood up an internal developer portal that cut onboarding and knowledge lookup time by more than half.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Director of Engineering and SRE</span><span class="org">, Arkose Labs, San Mateo, CA</span></div>
        <div class="date">Aug 2024 - June 2025</div>
        <p class="summary">Fraud detection SaaS. Owned platform engineering and SRE across reliability, cost, and security posture. Role eliminated in a company restructuring.</p>
      </div>
      <ul>
        <li><b>Platform re-architecture:</b> Rebuilt the platform on EKS microservices with an eBPF service mesh. It took <b>7x transaction growth in 10 months</b> and held 99.9% SLA under constant attack traffic.</li>
        <li><b>ML detection:</b> Built TensorFlow-based detection for credential stuffing and bot activity that cut <b>false positives 65%</b> while holding a 99.8% mitigation rate, which showed up directly in renewals.</li>
        <li><b>Incident response:</b> Cut <b>P1 resolution time 58%</b> by fixing observability and SOC signal quality. I ran high-severity incident command myself until the on-call team had the tools and process to take it over.</li>
        <li><b>Cost and edge:</b> Brought cloud spend down <b>22%</b> without capping capacity. Moved from Cloudflare to CloudFront with Lambda@Edge and took 35% off edge latency.</li>
        <li><b>Team:</b> Grew the group from <b>4 to 16 engineers</b> across two teams, managed 2 engineering managers, and owned the hiring plan.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Sr. Director, Product Engineering &amp; Head of SRE</span><span class="org">, F5 Inc, San Jose, CA</span></div>
        <div class="date">Oct 2022 - April 2024</div>
        <p class="summary">Full P&amp;L for Platform Engineering and Global SRE across F5 Distributed Cloud: 21+ PoPs, multi-cloud, security-critical.</p>
      </div>
      <ul>
        <li><b>Organization:</b> Led an engineering organization of <b>55+ engineers</b> as a manager of managers, with 3 Directors and 1 Senior Manager reporting to me, and owned the hiring plan, headcount and operating budget.</li>
        <li><b>Scale and cost:</b> The platform took <b>400% growth in attack traffic</b> and 200%+ customer growth without infrastructure spend growing to match. Annual TCO came down <b>30%</b> and feature delivery went up 40%, mostly from being strict about what we built versus what we bought.</li>
        <li><b>Reliability:</b> Cut <b>MTTR 73%</b> and held <b>99.92%+ availability</b> after rebuilding observability on ELK, Jaeger, and ML-based anomaly detection, with blameless retrospectives behind it.</li>
        <li><b>Compliance:</b> Worked with the CISO to get <b>FedRAMP High, PCI-DSS, and SOC 2</b> done through policy-as-code, zero-trust architecture, mutual TLS, and runtime eBPF monitoring. That opened up regulated telecom and financial services customers.</li>
        <li><b>Multi-tenancy:</b> Led the architecture for secure multi-tenant and private-island deployments to meet data residency rules for global telecom and financial services clients.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Architect / Technical Leader</span><span class="org">, Adobe Inc, San Jose, CA</span></div>
        <div class="date">Aug 2018 - Oct 2022</div>
        <p class="summary">Technical lead for the hyperscale infrastructure behind Adobe Core Search and the Sensei ML platform.</p>
      </div>
      <ul>
        <li><b>Hyperscale infrastructure:</b> Built and ran hybrid GPU/CPU infrastructure across AWS, Azure, and on-prem serving roughly <b>30 billion API requests a day at 99.98%+ availability</b>.</li>
        <li><b>GPU and HPC:</b> Designed the <b>NVIDIA V100 and A100 HPC clusters</b>: RDMA InfiniBand, MIG partitioning, and GPU-aware scheduling through Kubeflow and Volcano. Cluster utilization went up <b>38%</b>.</li>
        <li><b>Search architecture:</b> Moved managed AWS Elasticsearch to a self-managed hybrid setup, <b>18 clusters and 10B+ documents at 6,000 writes/sec</b>, holding sub-5ms P95 and taking 30% off licensing.</li>
        <li><b>Kubernetes consolidation:</b> Pulled scattered Kubernetes environments into <b>15 multi-tenant Cilium/eBPF clusters</b> and got rid of 90% of the cluster sprawl. Adobe engineering picked up the reference architecture more widely afterward.</li>
        <li><b>Storage economics:</b> Cut cloud storage cost <b>65%</b> through lifecycle and tiering policies across search and ML pipelines, without giving up sub-5ms P95 latency.</li>
        <li><b>Team:</b> Led 12 senior platform engineers and set the architecture direction for search and ML infrastructure used across Adobe's product portfolio.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-head">
        <div class="job-title"><span class="role">Tech Leader</span><span class="org">, Macys.com, San Francisco, CA</span></div>
        <div class="date">Nov 2016 - Aug 2018</div>
      </div>
      <ul>
        <li><b>CI/CD platform:</b> Built the company-wide CI/CD platform on Jenkins, Spinnaker, and Kubernetes. Deployments went from <b>2-3 days to under an hour,</b> and we got to 100+ tested deploys a week.</li>
        <li><b>Safe releases:</b> Put blue-green and canary deployments in place so revenue-critical e-commerce workloads could ship during peak retail without downtime.</li>
        <li><b>Hybrid cloud:</b> Built hybrid cloud across GKE, AWS ECS/EKS, and on-prem VMware Tanzu with early Flux CD GitOps, which cut provisioning errors during peak traffic.</li>
        <li><b>Team:</b> Led 15 engineers across platform modernization and delivery tooling for Macy's and Bloomingdale's.</li>
      </ul>
    </div>

    <h2>EARLIER EXPERIENCE</h2>
    <p class="row"><b>2009 - 2016:</b> Workday, Chegg, RocketFuel, Adobe, Saba Software, Campus Management Corp</p>
    <p class="row"><b>2004 - 2009 (India):</b> Autonomy Interwoven, SDG Corporation, HCL Technologies, vCustomer</p>

    <h2>EDUCATION</h2>
    <p class="row"><b>B.S., Computer Science,</b> Mahatma Gandhi Kashi Vidyapith, Varanasi, India, 2002</p>
    <p class="row"><b>Leading Effective Decision-Making,</b> Yale School of Management, 2021</p>
  </div>
</div>
