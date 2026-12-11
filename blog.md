---
layout: default
title: "Blog"
permalink: /blog/
---

{% include site-nav.html %}

<div class="page-wrapper inner-page blog-page">

  <main class="main-content">

    <header class="blog-header">

      <h1 class="blog-title">Blog</h1>

      <p class="blog-introduction">
        I write here to organize thoughts on research, technology,
        books, and everyday life.
      </p>

      <a
        class="medium-profile-link"
        href="https://medium.com/@hslee90"
        target="_blank"
        rel="noopener">
        All posts on Medium ↗
      </a>

    </header>


    <section class="blog-list" aria-label="Blog posts">


      <article class="blog-entry">

        <time datetime="2026-12-10">
          Dec 10, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/the-kindness-factor-67a020118e0f"
            target="_blank"
            rel="noopener">
            The Kindness Factor 
          </a>
        </h2>

      </article>


      <article class="blog-entry">

        <time datetime="2026-11-13">
          Nov 13, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/what-does-it-mean-for-ai-to-be-good-for-humans-879c4e953f74"
            target="_blank"
            rel="noopener">
            What Does It Mean for AI to Be Good for Humans? 
          </a>
        </h2>

      </article>


      <article class="blog-entry">

        <time datetime="2026-10-27">
          Oct 27, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/on-reading-books-d8af4c43a4d6"
            target="_blank"
            rel="noopener">
            On Reading Books 
          </a>
        </h2>

      </article>


      <article class="blog-entry">

        <time datetime="2026-10-10">
          Oct 10, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/ourdata-when-personal-data-becomes-about-us-9808107927e6"
            target="_blank"
            rel="noopener">
            OurData: When Personal Data Becomes About “Us” 
          </a>
        </h2>

      </article>


      <article class="blog-entry">

        <time datetime="2026-09-24">
          Sep 24, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/one-dumb-question-about-things-that-used-to-be-science-fiction-e66576c749bb"
            target="_blank"
            rel="noopener">
            One Dumb Question About Things That Used To Be Science Fiction 
          </a>
        </h2>

      </article>


      <article class="blog-entry">

        <time datetime="2026-08-30">
          Aug 30, 2026
        </time>

        <h2>
          <a
            href="https://medium.com/@hslee90/how-i-became-a-usable-security-privacy-researcher-more-or-less-3adb63381b13"
            target="_blank"
            rel="noopener">
            How I Became a Usable Security &amp; Privacy Researcher,
            More or Less 
          </a>
        </h2>

      </article>


    </section>

  </main>

</div>


<style>

  .blog-page.page-wrapper {
    display: block;
    width: min(920px, calc(100% - 40px));
    max-width: 920px;
    margin: 0 auto;
    padding-top: 48px;
    padding-bottom: 100px;
  }

  .blog-page .main-content {
    width: 100%;
    max-width: none;
    margin: 0;
  }


  /* Header */

  .blog-header {
    max-width: 720px;
    margin-bottom: 60px;
  }

  .blog-title {
    margin: 0 0 24px;
    font-family: "Newsreader", Georgia, serif;
    font-size: clamp(2.5rem, 5vw, 3.6rem);
    font-weight: 500;
    line-height: 1;
    letter-spacing: -0.035em;
  }

  .blog-introduction {
    max-width: 680px;
    margin: 0 0 14px;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.96rem;
    font-weight: 400;
    line-height: 1.7;
    color: #535a5e;
  }

  .medium-profile-link {
    display: inline-block;
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.78rem;
    font-weight: 600;
    color: #245a52;
    text-decoration: none;
  }

  .medium-profile-link:hover {
    text-decoration: underline;
    text-underline-offset: 4px;
  }


  /* Blog posts */

  .blog-list {
    border-top: 1px solid #dcdedc;
  }

  .blog-entry {
    display: grid;
    grid-template-columns: 145px minmax(0, 1fr);
    gap: clamp(25px, 5vw, 60px);
    align-items: baseline;
    padding: 29px 0;
    border-bottom: 1px solid #dcdedc;
  }

  .blog-entry time {
    font-family: "Libre Franklin", Arial, sans-serif;
    font-size: 0.75rem;
    font-weight: 500;
    line-height: 1.4;
    color: #747b7e;
  }

  .blog-entry h2 {
  margin: 0;
  font-family: "Newsreader", Georgia, serif;
  font-size: clamp(1.15rem, 2vw, 1.5rem);
  font-weight: 500;
  line-height: 1.3;
  letter-spacing: -0.012em;
}

  .blog-entry h2 a {
    color: #20252b;
    text-decoration: none;
  }

  .blog-entry h2 a:hover {
    color: #245a52;
  }


  /* Mobile */

  @media (max-width: 620px) {

    .blog-page.page-wrapper {
      width: min(100% - 28px, 920px);
      padding-top: 32px;
      padding-bottom: 70px;
    }

    .blog-header {
      margin-bottom: 46px;
    }

    .blog-title {
      font-size: 2.5rem;
    }

    .blog-entry {
      grid-template-columns: 1fr;
      gap: 9px;
      padding: 25px 0;
    }

  }

</style>