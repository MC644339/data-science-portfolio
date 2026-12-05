---
layout: null
title: Chen Yu | Data Science Portfolio
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Chen Yu | Data Science Portfolio</title>
  <link rel="stylesheet" href="./assets/style.css">
</head>
<body>
<main>
  <header class="intro">
    <p class="course">University of Macau · CISC7204</p>
    <h1>Chen Yu</h1>
    <p class="subtitle">Data Science Portfolio</p>
    <p>I work with Python and Jupyter to connect exploratory analysis, data visualization, and clear reporting. In the semester project, I brought the team's report and presentation together around a shared set of results.</p>
  </header>
  <section aria-labelledby="project-title">
    <p class="course">Completed coursework · Class C, Team 01</p>
    <h2 id="project-title">Early Signals, Different Campuses</h2>
    <p>How early can we predict adverse academic outcomes using information available at the time, and how well does that evidence transfer between a Portuguese campus and a UK distance-learning cohort?</p>
    <div class="results">
      <figure>
        <img src="./assets/outcome-mix.jpg" alt="Outcome composition in the Portuguese university and secondary school datasets.">
        <figcaption>The university cohort included 794 students still enrolled at the end of observation. The team tracked them separately and excluded them from the binary dropout analysis.</figcaption>
      </figure>
      <figure>
        <img src="./assets/first-semester-credits.jpg" alt="First-semester units approved by student outcome, with lower values in the dropout group.">
        <figcaption>The median number of first-semester units approved was two in the dropout group and five among students still enrolled. The grouping describes a pattern in this cohort.</figcaption>
      </figure>
    </div>
    <h3>Findings and limitations</h3>
    <p>In the UK cohort, the team's gradient boosting model reached ROC-AUC 0.672 at entry, 0.843 at day 30, and 0.911 at day 90. The Portuguese dataset records academic progress on a different schedule, so its semester-based measurements cannot be treated as equivalent to the UK day-based measurements.</p>
    <h3>My contribution</h3>
    <p>I integrated the report, aligned its figures with the presentation, and explained how the outcome mix and first-semester credit patterns informed the team's interpretation.</p>
    <p class="status"><a href="https://github.com/MC644339/data-science-project">Read the project and reproduce the descriptive analysis</a></p>
  </section>
  <section aria-labelledby="coursework-title">
    <h2 id="coursework-title">Selected coursework</h2>
    <ul>
      <li><a href="https://github.com/MC644339/cisc7204-assignment-01">Assignment 01: King County house prices</a></li>
      <li><a href="https://github.com/MC644339/cisc7204-assignment-02">Assignment 02: Historical automobile sales</a></li>
    </ul>
  </section>
</main>
</body>
</html>
