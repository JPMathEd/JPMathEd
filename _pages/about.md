---
layout: portfolio
permalink: /
title: Home
description: "Joshua Plummer teaches mathematics and statistics at Auburn University at Montgomery. His doctoral projects explore student reasoning, accessibility, and AI."
redirect_from:
  - /about/
  - /about.html
---

<div class="container">
  <section class="hero" aria-labelledby="home-title">
    <div>
      <p class="eyebrow"><span class="small-line" aria-hidden="true"></span>Mathematics · Instructional design · Technology</p>
      <h1 id="home-title">Learning,<br><em>by design.</em></h1>
      <p class="intro">I’m Joshua Plummer, a mathematics lecturer at Auburn University at Montgomery. One question runs through both my teaching and doctoral work: How much does a correct answer reveal about a student’s thinking?</p>
      <div class="button-row">
        <a class="button primary" href="{{ '/projects/' | relative_url }}">Explore projects <span aria-hidden="true">↗</span></a>
        <a class="button" href="{{ '/cv/' | relative_url }}">View CV <span aria-hidden="true">↗</span></a>
      </div>
      <p class="hero-note">Ed.D. student in Instructional Systems and Learning Sciences</p>
    </div>
    <div class="portrait-wrap">
      <div class="portrait-frame"><img src="{{ '/images/profile picc.jpg' | relative_url }}" width="1368" height="1824" alt="Joshua Plummer" fetchpriority="high"></div>
      <div class="portrait-label">Start with the learner.<span>Then build the experience.</span></div>
    </div>
  </section>
  <section class="section" id="home-projects" aria-labelledby="selected-work">
    <div class="section-head">
      <div><p class="eyebrow">Teaching &amp; instructional design</p><h2 id="selected-work">Selected projects</h2></div>
      <a class="text-link" href="{{ '/projects/' | relative_url }}">Explore projects and coursework <span aria-hidden="true">→</span></a>
    </div>
    {% include portfolio-case-studies.html %}
  </section>
  <section class="section" id="home-courses" aria-labelledby="home-courses-title">
    <div class="section-head"><h2 id="home-courses-title">Course portfolios</h2></div>
    {% include portfolio-courses.html %}
  </section>
</div>
<section class="approach-section" id="approach" aria-labelledby="approach-title" tabindex="-1">
  <div class="container approach-grid">
    <div class="approach-intro">
      <p class="eyebrow">Teaching approach</p>
      <h2 id="approach-title">Experience first.<br><em>Formalize later.</em></h2>
      <p>Students try a problem before they see a formula. Their first attempts give the class a starting point for discussing why the formula works and when to use it.</p>
      <a class="text-link" href="{{ '/personal-philosophy-of-learning/' | relative_url }}">Personal Philosophy of Learning <span aria-hidden="true">→</span></a>
    </div>
    <div>
      <div class="principle"><span class="index" aria-hidden="true">01</span><div><h3>Start with a familiar problem.</h3><p>What stands out? How would you start? Students’ answers help shape the next question.</p></div></div>
      <div class="principle"><span class="index" aria-hidden="true">02</span><div><h3>Make it easy to get started.</h3><p>Clear instructions and easy-to-find materials let students spend their time on the mathematics.</p></div></div>
      <div class="principle"><span class="index" aria-hidden="true">03</span><div><h3>Look closely at mistakes.</h3><p>Two students can give the same wrong answer for different reasons. Asking each to explain a step often reveals where their thinking diverged.</p></div></div>
    </div>
  </div>
</section>
<section class="container section about-grid" id="about" aria-labelledby="about-title">
  <div><p class="eyebrow">The educator behind the work</p><h2 id="about-title">About me</h2></div>
  <div class="about-copy">
    <p>I taught high school mathematics and science before joining AUM in 2024. I now teach introductory college mathematics and statistics, both online and in person.</p>
    <p>I’m pursuing an Ed.D. in Instructional Systems and Learning Sciences with a concentration in Instructional Technology. I’m especially interested in what students can do on their own after they’ve had help with a problem.</p>
    <p>That question shapes how I write assignments, work with colleagues, and evaluate the technology we use in our courses.</p>
    <a class="text-link" href="{{ '/cv/' | relative_url }}">More about my background <span aria-hidden="true">↗</span></a>
    <div class="credentials"><p><strong>Student-nominated teaching recognition</strong>AUM · 2024, 2025 &amp; 2026</p><p><strong>Ed.D. in progress</strong>Expected May 2028</p></div>
  </div>
</section>
