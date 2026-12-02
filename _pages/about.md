---
layout: about
title: Home
permalink: /
#subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Moto. Etc.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info:

news: false # includes a list of news items
selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

_styles: |
  .post article a {
    text-decoration: none;
    border-bottom: 1px dashed var(--global-theme-color);
  }

  .post article a ins {
    text-decoration: none;
  }

  .post article a:hover {
    border-bottom-style: solid;
  }

  .navbar-brand {
    font-weight: bold;
  }
---

I am a PhD student in mathematics at the University of Hamburg, supervised by [<ins>Christoph Schweigert</ins>](https://www.math.uni-hamburg.de/home/schweigert/) and part of the [<ins>Collaborative Research Center 1624</ins>](https://www.sfb1624.uni-hamburg.de).

My mathematical research interests are in algebra, quantum topology and in applications of higher category theory to representation theory.

<div class="text-muted" style="border-right: 1px solid var(--global-divider-color); padding-right: 2rem;">
    Address:<br>
    Room:<br>
    Email:
  </div>

  <div class="text-muted">
    <div style="margin-bottom: 1.25rem;">
      Universität Hamburg<br>
      Fachbereich Mathematik<br>
      Bundesstraße 55<br>
      20146 Hamburg
    </div>
    <div style="margin-bottom: 1.25rem;">Geomatikum 334</div>
    <div>max (at) demirdilek (dot) uni-hamburg.de</div>
  </div>
</div>

<br>

<h5><span class="font-weight-bold">Preprints</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  {% bibliography -q @*[publication_type=preprint] %}
</div>

<h5><span class="font-weight-bold">Publications</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  {% bibliography -q @*[publication_type=publication] %}
</div>

<h5><span class="font-weight-bold">Theses</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  <div class="row">
    <div class="col-sm-10">
      My <a href="https://drive.google.com/file/d/13EyI9eTgfvTnlHWxnKYQZ2IcJ5FZeQFS/view?usp=sharing"><ins>bachelor's thesis</ins></a> characterizes linearly distributive categories with invertible distributors as shift monoidal categories up to Frobenius linearly distributive equivalence.
    </div>
  <hr>
  </div>
  <div class="row">
    <div class="col-sm-10">
      My <a href="https://drive.google.com/file/d/1gj5UtUiXkceE_ALid8IYQCv4w3LK3G4J/view?usp=sharing"><ins>master's thesis</ins></a> uses surface diagrams to study Frobenius algebras in linearly distributive categories, Hopf monads, Hopf algebroids, Hopf adjunctions, and Frobenius-Schur indicators for pivotal Grothendieck-Verdier categories.
    </div>
  </div>
</div>

<h5><span class="font-weight-bold">Miscellaneous notes</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  <div class="row">
    <div class="col-sm-10"> <a href="/assets/pdf/Bases_in_standard_categories.pdf"><ins>Bases in standard categories.</ins></a> Notes for a reading seminar talk on highest weight categories and tilting theory at the University of Hamburg.
</div>
  <hr>
  </div>
  <div class="row">
    <div class="col-sm-10">      
<a href="/assets/pdf/The_Jacobson_density_theorem.pdf"><ins>What is dense about Jacobson's density theorem?</ins></a> A short note explaining the name density theorem, using some elementary topology.
    </div>
  </div>
</div>
