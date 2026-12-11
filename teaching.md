---
layout: default
title: "Teaching & Mentoring"
permalink: /teaching/
---

{% include site-nav.html %}

<div class="page-wrapper inner-page teaching-page">

  <main class="main-content">

    <header class="teaching-header">

      <h1 class="teaching-title">
        Teaching &amp; Mentoring
      </h1>

      <p class="teaching-lead">
        I teach computing as both a technical and human practice.
      </p>

      <p class="teaching-introduction">
        My courses help students connect system design with how people
        understand, experience, and respond to technology, with particular
        attention to privacy, security, and responsible AI.
      </p>

      <p class="teaching-introduction">
        In both the classroom and research mentoring, I combine foundational
        concepts, empirical methods, and hands-on inquiry. I want students to
        develop the confidence to ask rigorous questions, articulate the
        assumptions embedded in technologies, and take intellectual ownership
        of their work.
      </p>

    </header>


    <section class="teaching-section">

      <div class="teaching-section-heading">
        <p>TEACHING EXPERIENCE</p>
        <h2>Courses taught</h2>
      </div>


      <div class="teaching-course-list">

        <article class="teaching-course">

          <div class="teaching-course-meta">
            <span>KAIST School of Computing</span>
            <span>Spring 2026</span>
          </div>

          <h3>
            CS374: Introduction to Human-Computer Interaction
          </h3>

          <p class="teaching-role">
            Instructor
          </p>

          <p class="teaching-course-description">
            An undergraduate introduction to human-computer interaction
            covering user-centered research, interaction design,
            prototyping, usability evaluation, accessibility, and the
            social implications of computing. The course combined
            conceptual foundations with discussions, workshops, and
            team-based design projects.
          </p>

        </article>


        <article class="teaching-course">

          <div class="teaching-course-meta">
            <span>KAIST School of Computing</span>
            <span>Fall 2025</span>
          </div>

          <h3>
            CS492: Human-Centered Security &amp; Privacy
          </h3>

          <p class="teaching-role">
            Instructor
          </p>

          <p class="teaching-course-description">
            An advanced course examining how people understand and
            respond to privacy and security risks. Topics included
            mental models, authentication, permissions, privacy
            communication, mobile and ubiquitous sensing, usable
            security failures, and emerging challenges in AI systems.
          </p>

        </article>

      </div>

    </section>


    <section class="teaching-section mentoring-section">

  <div class="teaching-section-heading">
    <p>MENTORING EXPERIENCE</p>
    <h2>Student research supervision</h2>
  </div>

  <div class="mentoring-copy">

    <p>
      I have mentored undergraduate and graduate researchers on projects
      involving home IoT, family informatics, and human-centered privacy
      and security.
    </p>

    <p>
      These projects resulted in publications at PACM IMWUT / UbiComp
      2025 and ACM CHI 2026.
    </p>

  </div>

</section>


    <aside class="faculty-opportunity">

      <p class="faculty-opportunity-label">
        FACULTY OPPORTUNITIES
      </p>

      <p>
        I am currently seeking faculty opportunities beginning in 2027
        where I can continue developing courses and mentoring students
        in usable privacy and security, human-centered AI, and
        responsible technology design.
      </p>

    </aside>

  </main>

</div>


<style>

  .teaching-page.page-wrapper {
    display: block;
    width: min(920px, calc(100% - 40px));
    max-width: 920px;
    margin: 0 auto;
    padding-top: 48px;
    padding-bottom: 100px;
  }

  .teaching-page .main-content {
    width: 100%;
    max-width: none;
    margin: 0;
  }


  /* Page introduction */

  .teaching-header {
    max-width: 790px;
    margin-bottom: 72px;
  }

  .teaching-title {
    margin: 0 0 28px;
    font-family: "Newsreader", Georgia, serif;
    font-size: clamp(2.5rem, 5vw, 3.6rem);
    font-weight: 500;
    line-height: 1;
    letter-spacing: -0.035em;
  }

  .teaching-lead {
    max-width: 720px;
    margin: 0 0 16px;
    font-family: "Newsreader", Georgia, serif;
    font-size: clamp(1.55rem, 3vw, 2.15rem);
    font-weight: 400;
    line-height: 1.3;
    letter-spacing: -0.018em;
  }

  .teaching-introduction {
    max-width: 750px;
    margin: 0 0 13px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.97rem;
    font-weight: 400;
    line-height: 1.75;
    color: #4f565a;
  }


  /* Section headings */

  .teaching-section {
    margin-top: 0;
    padding-top: 42px;
    border-top: 1px solid #dcdedc;
  }

  .teaching-section + .teaching-section {
    margin-top: 76px;
  }

  .teaching-section-heading {
    margin-bottom: 28px;
  }

  .teaching-section-heading > p {
    margin: 0 0 9px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.65rem;
    font-weight: 700;
    line-height: 1.2;
    letter-spacing: 0.12em;
    color: #245a52;
  }

  .teaching-section-heading h2 {
    margin: 0;
    font-family: "Newsreader", Georgia, serif;
    font-size: clamp(1.8rem, 3vw, 2.35rem);
    font-weight: 500;
    line-height: 1.12;
    letter-spacing: -0.025em;
  }


  /* Courses */

  .teaching-course-list {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 18px;
  }

  .teaching-course {
    min-width: 0;
    padding: 27px;
    border: 1px solid #dcdedc;
    border-radius: 7px;
    background: #ffffff;
  }

  .teaching-course-meta {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 6px 16px;
    margin-bottom: 25px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.72rem;
    font-weight: 500;
    line-height: 1.4;
    color: #71787b;
  }

  .teaching-course h3 {
    margin: 0 0 11px;
    font-family: "Newsreader", Georgia, serif;
    font-size: 1.55rem;
    font-weight: 500;
    line-height: 1.18;
    letter-spacing: -0.02em;
    color: #20252b;
  }

  .teaching-role {
    margin: 0 0 21px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.68rem;
    font-weight: 700;
    line-height: 1.3;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #245a52;
  }

  .teaching-course-description {
    margin: 0;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.88rem;
    font-weight: 400;
    line-height: 1.67;
    color: #555d61;
  }


  /* Mentoring */

  .mentoring-section {
    display: grid;
    grid-template-columns: minmax(180px, 0.65fr) minmax(0, 1.35fr);
    gap: clamp(36px, 7vw, 80px);
    align-items: start;
  }

  .mentoring-section .teaching-section-heading {
    margin-bottom: 0;
  }

  .mentoring-copy {
    max-width: 610px;
  }

  .mentoring-copy p {
    margin: 0 0 15px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.93rem;
    font-weight: 400;
    line-height: 1.75;
    color: #50575b;
  }


  /* Faculty availability */

  .faculty-opportunity {
    display: grid;
    grid-template-columns: 165px minmax(0, 1fr);
    gap: 25px;
    margin-top: 76px;
    padding: 28px 0 0;
    border-top: 1px solid #dcdedc;
  }

  .faculty-opportunity-label {
    margin: 2px 0 0;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.63rem;
    font-weight: 700;
    line-height: 1.4;
    letter-spacing: 0.11em;
    color: #245a52;
  }

  .faculty-opportunity > p:last-child {
    max-width: 620px;
    margin: 0;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.88rem;
    font-weight: 400;
    line-height: 1.7;
    color: #62696d;
  }


  /* Mobile */

  @media (max-width: 720px) {

    .teaching-page.page-wrapper {
      width: min(100% - 28px, 920px);
      padding-top: 32px;
      padding-bottom: 70px;
    }

    .teaching-header {
      margin-bottom: 54px;
    }

    .teaching-title {
      font-size: 2.4rem;
      line-height: 1.04;
    }

    .teaching-lead {
      font-size: 1.55rem;
    }

    .teaching-course-list {
      grid-template-columns: 1fr;
    }

    .mentoring-section {
      grid-template-columns: 1fr;
      gap: 22px;
    }

    .faculty-opportunity {
      grid-template-columns: 1fr;
      gap: 10px;
    }

  }

</style>