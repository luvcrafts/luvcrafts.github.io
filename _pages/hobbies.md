---
layout: single
title: "Hobbies"
permalink: /hobbies/
author_profile: false
---

<style>
  .hobby-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
    margin: 25px 0;
  }

  .hobby-heading {
    color: #ffffff !important;
    text-align: center;
    text-transform: uppercase;
    font-size: 1.4em;
    font-weight: bold;
    border: none !important;
    margin: 25px 0;
    padding: 0;
  }

  .hobby-card {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 35px 20px;
    margin-bottom: 20px;
    background: rgba(0, 255, 153, 0.04);
    border: 1px solid #00ff99;
    border-radius: 12px;
    color: #00ff99 !important;
    text-decoration: none !important;
    text-align: center;
    font-size: 1.1em;
    font-weight: bold;
    transition: all 0.3s ease;
  }

  .hobby-card:hover {
    background: rgba(0, 255, 153, 0.12);
    box-shadow: 0 0 20px rgba(0, 255, 153, 0.5);
    transform: translateY(-5px);
    color: #00ff99 !important;
  }

  @media (max-width: 600px) {
    .hobby-grid {
      gap: 12px;
    }

    .hobby-card {
      padding: 25px 10px;
      font-size: 0.9em;
    }

    .hobby-heading {
      font-size: 1.1em;
    }
  }
</style>

<div class="hobby-grid">
  <div>
    <h2 class="hobby-heading">SPORTS</h2>
    <a class="hobby-card" href="/hobbies/cricket/">Cricket</a>
    <a class="hobby-card" href="/hobbies/soccer/">Soccer</a>
    <a class="hobby-card" href="/hobbies/swimming/">Swimming</a>
  </div>
  <div>
    <h2 class="hobby-heading">SCREENS</h2>
    <a class="hobby-card" href="/hobbies/video-games/">Video Games</a>
    <a class="hobby-card" href="/hobbies/coding/">Coding</a>
    <a class="hobby-card" href="/hobbies/typing/">typing.com</a>
  </div>
</div>

<h2 class="hobby-heading">INDOOR ACTIVITIES</h2>

<div class="hobby-grid">
  <div>
    <a class="hobby-card" href="/hobbies/arts-and-crafts/">Arts &amp; Crafts</a>
    <a class="hobby-card" href="/hobbies/board-games/">Board Games</a>
  </div>
  <div>
    <a class="hobby-card" href="/hobbies/reading/">Reading</a>
    <a class="hobby-card" href="/hobbies/puzzles/">Puzzles</a>
  </div>
</div>
