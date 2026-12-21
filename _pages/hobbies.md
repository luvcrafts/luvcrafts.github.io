---
layout: single
title: "Hobbies"
permalink: /hobbies/
author_profile: false
---

<style>
.hobbies-container {
  margin: 25px 0;
}

.page__title {
  color: #00ff99 !important;
  text-align: center;
  font-size: 2.5em;
}

.hobby-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 25px;
}

.hobby-heading {
  color: #00ff99 !important;
  text-align: center;
  border: none !important;
  font-size: 1.5em;
  margin: 20px 0;
  padding: 0;
}

.hobby-card {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100px;
  padding: 20px 10px;
  margin-bottom: 20px;
  border: 2px solid #00ff99;
  border-radius: 22px;
  background: transparent;
  color: #00ff99 !important;
  text-decoration: none !important;
  text-align: center;
  font-size: 1.2em;
  font-weight: bold;
  transition: all 0.3s ease;
}

.hobby-card:hover,
.hobby-card:focus-visible {
  background: rgba(0, 255, 153, 0.08);
  box-shadow: 0 0 20px rgba(0, 255, 153, 0.5);
  transform: translateY(-5px);
  color: #00ff99 !important;
}

@media (max-width: 600px) {
  .hobby-grid {
    gap: 12px;
  }

  .hobby-card {
    min-height: 80px;
    font-size: 0.95em;
    padding: 15px 8px;
  }

  .hobby-heading {
    font-size: 1.2em;
  }
}
</style>

<div class="hobbies-container">
  <div class="hobby-grid">
    <div>
      <h2 class="hobby-heading">Sports</h2>
      <a class="hobby-card" href="/hobbies/cricket/">Cricket</a>
      <a class="hobby-card" href="/hobbies/soccer/">Soccer</a>
      <a class="hobby-card" href="/hobbies/swimming/">Swimming</a>
    </div>
    <div>
      <h2 class="hobby-heading">Screens</h2>
      <a class="hobby-card" href="/hobbies/video-games/">Video Games</a>
      <a class="hobby-card" href="/hobbies/coding/">Coding</a>
      <a class="hobby-card" href="/hobbies/typing/">typing.com</a>
    </div>
  </div>
  <h2 class="hobby-heading">Indoor Activities</h2>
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
</div>
