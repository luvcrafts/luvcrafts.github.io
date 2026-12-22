---
layout: single
title: "Website Timeline"
permalink: /timeline/
author_profile: false
---

<style>
  .website-timeline {
    position: relative;
    display: flow-root;
    border-left: 3px solid #00ff99;
    margin: 40px 0 40px 15px;
    padding-left: 30px;
  }

  .timeline-item {
    position: relative;
    margin-bottom: 35px;
    padding: 25px;
    border: 1px solid #444444;
    border-radius: 12px;
    transition: 0.25s ease;
  }

  .timeline-item::before {
    content: "";
    position: absolute;
    top: 30px;
    left: -40px;
    width: 15px;
    height: 15px;
    background: #00ff99;
    border-radius: 50%;
    box-shadow: 0 0 10px rgba(0,255,153,0.4);
  }

  .timeline-item:hover {
    border-color: #00ff99;
    transform: translateY(-3px);
  }

  .timeline-step {
    color: #00ff99;
    font-size: 0.85em;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .timeline-item h2 {
    color: #ffffff !important;
    margin: 10px 0;
    padding: 0;
    border: none;
    font-size: 1.4em;
  }

  .timeline-item p {
    color: #ffffff;
    margin-bottom: 0;
    opacity: 0.85;
  }

  @media (max-width: 600px) {
    .website-timeline {
      padding-left: 20px;
      margin-left: 8px;
    }

    .timeline-item {
      padding: 18px;
    }

    .timeline-item::before {
      left: -30px;
    }
  }
</style>

<p>
  This timeline documents the development of my personal
  website, from its creation to new features, projects,
  and improvements.
</p>

<div class="website-timeline">

  <div class="timeline-item">
    <span class="timeline-step">Step 1</span>
    <h2>Created My Website</h2>
    <p>
      On December 20, 2026, I started building my
      personal website to share my interests, hobbies,
      books, and projects.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 2</span>
    <h2>Set Up GitHub Pages</h2>
    <p>
      I created my GitHub repository and published
      my website using GitHub Pages.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 3</span>
    <h2>Added Minimal Mistakes</h2>
    <p>
      I customized my website using the Minimal
      Mistakes theme and selected the Neon skin.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 4</span>
    <h2>Created My Main Sections</h2>
    <p>
      I organized my website into Home, About,
      Hobbies, Books, and Projects.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 5</span>
    <h2>Customized My Homepage</h2>
    <p>
      I added a Splash layout, interactive cards,
      navigation buttons, and custom styling.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 6</span>
    <h2>Designed My Personal Logo</h2>
    <p>
      I created a green LM logo to give my website
      and GitHub profile their own visual identity.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 7</span>
    <h2>Added My Website Timeline</h2>
    <p>
      I created a dedicated Timeline page to document
      the development of my website.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Step 8</span>
    <h2>Starting the Information</h2>
    <p>
      I started adding information to my website so
      visitors could read and learn more about me,
      my interests, hobbies, and projects.
    </p>
  </div>

  <div class="timeline-item">
    <span class="timeline-step">Now</span>
    <h2>Continuing to Build</h2>
    <p>
      I am continuing to improve my website,
      explore new ideas, and create new projects.
    </p>
  </div>

</div>
