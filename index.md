---
layout: default
title: "Home"
permalink: /
---

{% include site-nav.html %}

<div class="page-wrapper home-page">
  {% include profile-sidebar.html %}

  <main class="main-content">
    <p class="eyebrow">HUMAN-COMPUTER INTERACTION · USABLE PRIVACY &amp; SECURITY · AI SAFETY</p>
    <h2 class="hero-title">Designing digital systems that preserve human agency.</h2>

    <p class="hero-copy">I study how people understand, experience, and respond to privacy, security, and safety risks in digital systems—and how interactive design can make system behavior more understandable, controllable, and aligned with human intentions.</p>

    <p>My work spans <strong>usable privacy and security</strong>, <strong>human-computer interaction</strong>, and <strong>human-centered AI safety</strong>. Beginning October 2026, I will conduct independently funded research with the Usable Privacy &amp; Security Research Group at UC Berkeley EECS / ICSI.</p>

    <div class="page-actions">
      <a class="button-link" href="{{ '/research/' | relative_url }}">Explore my research</a>
      <a class="text-link" href="{{ '/publications/' | relative_url }}">View all publications →</a>
    </div>

    <section class="home-section" aria-labelledby="selected-news">
      <div class="section-heading-row">
        <h2 id="selected-news">Selected News</h2>
        <a href="{{ '/about/#news' | relative_url }}">All news</a>
      </div>

      <div class="news-list">
        <div class="news-item"><time datetime="2026-08">Aug 2026</time><p>Beginning October 1, 2026, I will conduct independently funded research with the Usable Privacy &amp; Security Research Group at UC Berkeley EECS / ICSI.</p></div>
        <div class="news-item"><time datetime="2026-08">Aug 2026</time><p>My research blog is now live. <a href="https://medium.com/@hslee90" target="_blank" rel="noopener noreferrer">Read the blog</a>.</p></div>
        <div class="news-item"><time datetime="2026-04">Apr 2026</time><p><em>OurData</em>, our work on group privacy in multi-user sensing environments, was accepted to IMWUT / UbiComp 2026.</p></div>
        <div class="news-item"><time datetime="2026-01">Jan 2026</time><p>Two papers were accepted to CHI 2026.</p></div>
      </div>
    </section>

    <section class="home-section" aria-labelledby="selected-publications">
      <div class="section-heading-row">
        <h2 id="selected-publications">Selected Publications</h2>
        <a href="{{ '/publications/' | relative_url }}">All publications</a>
      </div>

      <div class="selected-publications">
        <article class="publication-card">
          <span class="venue-badge">IMWUT / UbiComp 2026</span>
          <h3>OurData: Understanding Family Privacy in Sensor-Rich Homes</h3>
          <p><strong>Hyunsoo Lee</strong>, Reza Ghaiumy Anaraky, Oded Nov, Uichin Lee</p>
          <a href="{{ '/assets/pdf/ourdata.pdf' | relative_url }}">PDF</a>
        </article>

        <article class="publication-card">
          <span class="venue-badge">CHI 2026</span>
          <h3>Mind the SIM: Awareness and Mental Models in a South Korean Case Study</h3>
          <p><strong>Hyunsoo Lee</strong>, Seyoung Jin, Hyoungshick Kim, Uichin Lee</p>
          <a href="{{ '/assets/pdf/mindthesim.pdf' | relative_url }}">PDF</a>
        </article>

        <article class="publication-card">
          <span class="venue-badge">CHI 2024</span>
          <h3>PriviAware: Exploring Data Visualization and Dynamic Privacy Control Support for Data Collection in Mobile Sensing Research</h3>
          <p><strong>Hyunsoo Lee</strong>, Yugyeong Jung, Emily Law, Seolyeong Bae, Uichin Lee</p>
          <a href="{{ '/assets/pdf/priviaware.pdf' | relative_url }}">PDF</a>
        </article>

        <article class="publication-card">
          <span class="venue-badge">CHI 2021</span>
          <h3>Sticky Goals: Understanding Goal Commitments for Behavioral Changes in the Wild</h3>
          <p><strong>Hyunsoo Lee</strong>, Auk Kim, Hwajung Hong, Uichin Lee</p>
          <a href="{{ '/assets/pdf/stickk.pdf' | relative_url }}">PDF</a>
        </article>
      </div>
    </section>
  </main>
</div>
