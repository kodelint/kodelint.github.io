---
layout: portfolio
title: Contact
permalink: /portfolio/contact/
description: Get in touch with Satyajit Roy Choudhury regarding engineering leadership, speaking, or advisory roles.
---

<div class="p-container">
  <div class="p-section" style="border-bottom: none; padding-bottom: 2rem;">
    <h1>Let's Connect</h1>
    <p class="p-subhead">Open to discussing strategic engineering leadership, architectural advisory, and speaking opportunities.</p>
  </div>

  <div class="p-grid-2" style="gap: 2rem; margin-bottom: 4rem;">
    <div class="p-card">
      <h3 class="p-card-title" style="font-size: 1.25rem;"><i class="fas fa-briefcase" style="margin-right: 0.75rem; color: var(--color-accent);"></i> Executive Leadership</h3>
      <p style="font-size: 1rem; color: var(--color-text);">Interested in Head of Platform, Director, and VP roles focusing on Product &amp; Platform Engineering, Cloud Infrastructure, and Site Reliability Engineering at high-growth organizations.</p>
    </div>
    <div class="p-card">
      <h3 class="p-card-title" style="font-size: 1.25rem;"><i class="fas fa-microphone" style="margin-right: 0.75rem; color: var(--color-accent);"></i> Speaking & Workshops</h3>
      <p style="font-size: 1rem; color: var(--color-text);">Available for keynote sessions or technical workshops on SRE culture, cloud cost optimization, and AI/ML infrastructure.</p>
    </div>
    <div class="p-card">
      <h3 class="p-card-title" style="font-size: 1.25rem;"><i class="fas fa-chart-line" style="margin-right: 0.75rem; color: var(--color-accent);"></i> Strategic Advisory</h3>
      <p style="font-size: 1rem; color: var(--color-text);">Consulting for startups on building resilient technical foundations, FinOps governance, and scaling high-performance teams.</p>
    </div>
    <div class="p-card">
      <h3 class="p-card-title" style="font-size: 1.25rem;"><i class="fas fa-comments" style="margin-right: 0.75rem; color: var(--color-accent);"></i> Mentorship</h3>
      <p style="font-size: 1rem; color: var(--color-text);">Passionate about developing the next generation of engineering leaders and architects in the distributed systems space.</p>
    </div>
  </div>

  <div class="p-section" style="background: var(--color-bg-alt); padding: 4rem 2rem; border-radius: 12px; text-align: center;">
    <h2 style="margin-bottom: 1rem;">Get in Touch</h2>
    <p style="margin-bottom: 1.75rem; color: var(--color-text);">Preferred method of contact is via Email or LinkedIn.</p>

    <div class="contact-email-bar">
      <span class="contact-email-text">emailme@sroy.tech</span>
      <button type="button" class="contact-copy-btn" id="copy-email-btn" onclick="copyEmail()">
        <i class="far fa-copy" style="margin-right: 0.35rem;"></i> Copy
      </button>
    </div>
    
    <div class="c-socials">
      <a href="mailto:emailme@sroy.tech" title="Email">
        <div class="c-social-icon-box">
          <i class="fas fa-envelope"></i>
        </div>
        <span class="c-social-label">Email</span>
      </a>
      <a href="https://www.linkedin.com/in/satyajitroychoudhury/" target="_blank" rel="noopener noreferrer" title="LinkedIn">
        <div class="c-social-icon-box">
          <i class="fab fa-linkedin"></i>
        </div>
        <span class="c-social-label">LinkedIn</span>
      </a>
      <a href="https://github.com/kodelint" target="_blank" rel="noopener noreferrer" title="GitHub">
        <div class="c-social-icon-box">
          <i class="fab fa-github"></i>
        </div>
        <span class="c-social-label">GitHub</span>
      </a>
      <a href="https://twitter.com/__initialized__" target="_blank" rel="noopener noreferrer" title="Twitter/X">
        <div class="c-social-icon-box">
          <i class="fab fa-x-twitter"></i>
        </div>
        <span class="c-social-label">Twitter / X</span>
      </a>
    </div>
  </div>
</div>

<script>
  function copyEmail() {
    const btn = document.getElementById('copy-email-btn');
    navigator.clipboard.writeText('emailme@sroy.tech').then(() => {
      btn.innerHTML = '<i class="fas fa-check" style="margin-right: 0.35rem;"></i> Copied';
      setTimeout(() => {
        btn.innerHTML = '<i class="far fa-copy" style="margin-right: 0.35rem;"></i> Copy';
      }, 2000);
    });
  }
</script>