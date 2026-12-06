---
layout: about
title: Contact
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

  .post article a em {
  color: inherit;
  }

  .navbar-brand {
    font-weight: bold;
  }
---

<table class="table table-borderless w-auto no-table-hover" style="border-collapse: collapse;">
  <tbody>
    <tr>
      <th scope="row" class="text-muted fw-normal"
          style="border: 0; border-right: 1px solid var(--global-divider-color); padding: 0.5rem 1.5rem 1.25rem 0; font-weight: normal;">
        Address:
      </th>
      <td style="border: 0; padding: 0.5rem 0 1.25rem 1.5rem;">
        Universität Hamburg<br>
        Fachbereich Mathematik<br>
        Bundesstraße 55<br>
        20146 Hamburg
      </td>
    </tr>
    <tr>
      <th scope="row" class="text-muted fw-normal"
          style="border: 0; border-right: 1px solid var(--global-divider-color); padding: 0.5rem 1.25rem 0.5rem 0; font-weight: normal;">
        Email:
      </th>
      <td style="border: 0; padding: 0.5rem 0 0.5rem 1.5rem;">
        max (at) demirdilek (dot) uni-hamburg.de
      </td>
    </tr>
        <tr>
      <th scope="row" class="text-muted fw-normal"
          style="border: 0; border-right: 1px solid var(--global-divider-color); padding: 0.5rem 1.25rem 0.5rem 0; font-weight: normal;">
        ORCID:
      </th>
      <td style="border: 0; padding: 0.5rem 0 0.5rem 1.5rem;">
        <a href="https://orcid.org/0009-0002-5916-0079">0009-0002-5916-0079</a>
      </td>
    </tr>
    <tr>
      <th scope="row" class="text-muted fw-normal"
          style="border: 0; border-right: 1px solid var(--global-divider-color); padding: 0.5rem 1.25rem 0.5rem 0; font-weight: normal;">
        arXiv:
      </th>
      <td style="border: 0; padding: 0.5rem 0 0.5rem 1.5rem;">
        <a href="https://arxiv.org/a/demirdilek_m_1.html">Max Demirdilek</a>
      </td>
    </tr>
    <tr>
    <th scope="row" class="text-muted fw-normal"
          style="border: 0; border-right: 1px solid var(--global-divider-color); padding: 0.5rem 1.25rem 0.5rem 0; font-weight: normal;">
        Google Scholar:
      </th>
      <td style="border: 0; padding: 0.5rem 0 0.5rem 1.5rem;">
        <a href="https://scholar.google.de/citations?user=MORZwNAAAAAJ&hl=de&oi=ao">Max Demirdilek</a>
      </td>
    </tr>
  </tbody>
</table>

<br>

<h5><span class="font-weight-bold">About me</span></h5>
<hr>

I am a third-year PhD student in mathematics at the University of Hamburg, supervised by [Christoph Schweigert](https://www.math.uni-hamburg.de/home/schweigert/) and part of the [Collaborative Research Centre 1624](https://www.sfb1624.uni-hamburg.de/).

My mathematical research interests are in algebra, quantum topology, and higher category theory.

<br>

<h5 id="preprints"><span class="font-weight-bold">Preprints</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  {% bibliography -q @*[publication_type=preprint] %}
</div>

<h5><span class="font-weight-bold">Publications</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  {% bibliography -q @*[publication_type=publication] %}
</div>

<h5><span class="font-weight-bold">Notes</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  {% bibliography -q @*[publication_type=note] %}
</div>

<h5><span class="font-weight-bold">Theses</span></h5>
<hr>

<div class="publications" style="padding-left: 1.5rem;">
  <div class="row">
    <div class="col-sm-10">
      My <a href="https://drive.google.com/file/d/13EyI9eTgfvTnlHWxnKYQZ2IcJ5FZeQFS/view?usp=sharing"><ins>bachelor's thesis</ins></a> characterizes linearly distributive categories with invertible distributors as shift monoidal categories up to Frobenius linearly distributive equivalence.
    </div>
  </div>
  <hr>
  <div class="row">
    <div class="col-sm-10">
      My <a href="https://drive.google.com/file/d/1gj5UtUiXkceE_ALid8IYQCv4w3LK3G4J/view?usp=sharing"><ins>master's thesis</ins></a> uses surface diagrams to study Frobenius algebras in linearly distributive categories, Hopf monads, Hopf algebroids, Hopf adjunctions, and Frobenius–Schur indicators for pivotal Grothendieck–Verdier categories.
    </div>
  </div>
</div>

<br>

<h5 id="talks"><span class="font-weight-bold">Talks (selected)</span></h5>
<hr>

- [SANDWICH Seminar](https://talks.cam.ac.uk/show/index/178681/), Computer Laboratory, University of Cambridge, November 2026\
  _Linearly distributive coherence in the absence of units_
- Workshop [_Braiding new ground: Vertex algebras meet the Yang-Baxter Equation_](https://vanantwerpen.github.io/BraidingNewGround/), Maynooth University, September 2026\
  _More on Grothendieck--Verdier categories_. [Slides](https://vanantwerpen.github.io/BraidingNewGround/program/Demirdilek_Schweigert.pdf).
- Conference [_Coideal Subalgebras and Module Categories_](https://cosums.gitlab.io), TU Dresden, August 2026\
  _Grothendieck--Verdier functors_
- Série d'exposés [_Outils algébriques en théorie conforme des champs_](https://lukas-woike.github.io/oacft/), University of Burgundy Europe, Dijon, December 2025\
  _Surface Diagrams for Grothendieck--Verdier Duality_
- [Research Seminar of Catherine Meusburger](https://en.www.math.fau.de/lie-groups/lie-gveranstaltungskalender-lie-gruppen-2/lectures-ws-2025-2026/#03112025-m-demirdilek-universitaet-hamburg-surface-diagrams-for-grothendieck-verdier-duality), FAU Erlangen-Nürnberg, November 2025\
  _Surface Diagrams for Grothendieck--Verdier Duality_
- Conference [_CFT: Algebraic, Topological and Probabilistic Approaches in Conformal Field Theory_](https://www.institut-pascal.universite-paris-saclay.fr/en/scientific-programs/cft-algebraic-topological-and-probabilistic-approaches-correlators-conformal-field-theory), Institut Pascal, Paris-Saclay University, October 2025\
  _A Lifting Theorem for Grothendieck--Verdier Categories_. [Video](https://youtu.be/vLpc06DlZrY?si=l-GohpybHfS58437).
- [_Symposium: 20 Years of MIN Faculty_](https://www.conferences.uni-hamburg.de/event/643/), University of Hamburg, October 2025\
  _Linear Logic, Representations of Symmetries, and Surface Diagrams_
- [Joint Algebra Seminar](https://jas.rwth-aachen.de), RWTH Aachen, May 2025\
  _Surface Diagrams for Frobenius Algebras and Frobenius--Schur Indicators in Grothendieck--Verdier Categories_
- Conference [_Thirteenth Symposium on Compositional Structures_](https://www.cl.cam.ac.uk/events/syco/13/), University College London, April 2025\
  _Surface Diagrams for Frobenius Algebras and Frobenius--Schur Indicators in Grothendieck--Verdier Categories_. [Slides](https://www.cl.cam.ac.uk/events/syco/13/static/slides/demirdilek.pdf).
- [Atlantic Category Theory Seminar](https://ckrulewski.notion.site/Past-ATCAT-Schedules-2a91d9b184b980f9af14c70030c59fa2), Dalhousie University, remote, February 2025\
  _Surface Diagrams for Grothendieck--Verdier Categories_
- [Algebra Seminar](https://www.abdn.ac.uk/ncs/departments/mathematics/seminars-and-events/), University of Aberdeen, December 2024\
  _Surface Diagrams for Grothendieck--Verdier Categories_

<br>

<h5 id="travel"><span class="font-weight-bold">Conferences attended</span></h5>
<hr>

- [_Braiding new ground: Vertex algebras meet the Yang-Baxter Equation_](https://vanantwerpen.github.io/BraidingNewGround/), Maynooth University, September 2026
- [_Algebra and Geometry meets Quantum Fields and Strings_](https://www.conferences.uni-hamburg.de/event/708/), University of Hamburg, August 2026
- [_Future directions in tensor categories_](https://math-events.uni-bonn.de/event/838/), University of Bonn, August 2026
- [_Coideal Subalgebras and Module Categories_](https://cosums.gitlab.io), TU Dresden, August 2026
- [_Higher Structures from Symmetries in Quantum Field Theory_](https://ems.press/journals/owr/articles/14299913), Mathematisches Forschungsinstitut Oberwolfach, March 2026
- [_Lasagna skein modules_](https://sites.google.com/view/stoat-workshop/home), Scottish Talbot On Algebra and Topology (STOAT), Crianlarich, January 2026
- [_CFT: Algebraic, Topological and Probabilistic Approaches in Conformal Field Theory_](https://www.institut-pascal.universite-paris-saclay.fr/en/scientific-programs/cft-algebraic-topological-and-probabilistic-approaches-correlators-conformal-field-theory), Institut Pascal, Paris-Saclay University, October 2025
- [_Higher Structures: Recent developments and applications_](https://www.math.uni-hamburg.de/home/dyckerhoff/HigherStructuresWorkshop2025/), University of Hamburg, September 2025
- [_Subfactors and Applications_](https://publications.mfo.de/handle/mfo/4375), Mathematisches Forschungsinstitut Oberwolfach, July 2025
- [_Thirteenth Symposium on Compositional Structures_](https://www.cl.cam.ac.uk/events/syco/13/), University College London, April 2025
- [Opening conference of the collaborative research center _Higher Structures, Moduli Spaces and Integrability_](https://www.conferences.uni-hamburg.de/event/580/), University of Hamburg, October 2024
- [_Category Theory Octoberfest 2022_](https://richardblute.ca/octoberfest-2022/), online, October 2022

<br>

<h5 id="research_visits"><span class="font-weight-bold">Research visits</span></h5>
<hr>

- One-week invited visit with [Lukas Woike](https://lukas-woike.github.io/Lukas-Woike.io/), University of Burgundy Europe, Dijon, November 2025
- One-week invited visit with [Ehud Meir](https://ehudmeir.com) and [Simona Paoli](https://sites.google.com/view/simona-paoli-webpage), University of Aberdeen, December 2024

<br>

<h5 id="teaching"><span class="font-weight-bold">Teaching</span></h5>
<hr>

- Occasional substitute lecturer for _Lineare Algebra und Analytische Geometrie I_, winter term 2025/26
- Oral exam invigilator for the master's courses _Hopf algebras, quantum groups and topological field theory_ (with [Christoph Schweigert](https://www.math.uni-hamburg.de/home/schweigert/)), _Nichols Algebras and Tensor Categories_ (with [Simon Lentner](http://simon.lentner.net)), and _Advanced Algebra_ (with [Patrick Kinnear](https://patrickkinnear.github.io) and [Chris Raymond](http://chris-raymond.com/index.html))
- Tutor _Topologie I_ (taught by [Birgit Richter](https://mathematics.hamburg/home/richter/)), winter term 2023/24
- Tutor _Mathematik für Physiker IV_ (taught by [Ralf Holtkamp](https://www.math.uni-hamburg.de/home/holtkamp/)), summer term 2023
- Tutor _Mathematik I (Lehramt Sekundarstufe)_ (taught by [Paul Wedrich](https://paul.wedrich.at)), winter term 2022/23
- Tutor _Lineare Algebra und Analytische Geometrie II_ (taught by [Christoph Schweigert](https://www.math.uni-hamburg.de/home/schweigert/)), summer term 2022
- Tutor _Lineare Algebra und Analytische Geometrie I_ (taught by [Christoph Schweigert](https://www.math.uni-hamburg.de/home/schweigert/)), winter term 2021/22

<br>

<h5 id="outreach"><span class="font-weight-bold">Outreach</span></h5>
<hr>

- Unsigned popular science article, _In drei Dimensionen sieht man mehr_, featuring [Christoph Schweigert](https://www.math.uni-hamburg.de/home/schweigert/) and discussing the paper [_Surface Diagrams for Frobenius Algebras and Frobenius--Schur Indicators in Grothendieck--Verdier Categories_](https://arxiv.org/abs/2503.13325), published in the University of Hamburg's [2025 Annual Report](https://www.uni-hamburg.de/uhh/profil/fakten/jahresberichte/jb-2025.pdf).
- Runner-up, Science Slam at [Sternstunden Festival](https://sternstundenfestival.de), Sternwarte Bergedorf, talk title: [_How to
  Untangle a Tangled Heart (Wie man ein verknotetes Herz entknotet)_](https://www.science-slam.com/slammer/max-demirdilek/)
- Contributed to the organization of the [Náboj 2025](https://math.naboj.org/gb/en/) mathematics competition in Hamburg

<br>

<h5 id="awards"><span class="font-weight-bold">Awards</span></h5>
<hr>

- In 2025, I was awarded a one-year membership in the [_Deutsche Mathematiker-Vereinigung_](https://de.wikipedia.org/wiki/Deutsche_Mathematiker-Vereinigung) in recognition of graduating with distinction in mathematics
- My first research paper, [_Surface Diagrams for Frobenius Algebras and Frobenius--Schur Indicators in Grothendieck--Verdier Categories_](https://arxiv.org/abs/2503.13325), received the 2026 best paper award from the Cluster of Excellence [_Quantum Universe_](https://gepris.dfg.de/project/390833306/?lang=en)
- During my master's studies, I was awarded scholarships from both the [_Studienstiftung des deutschen Volkes_](https://en.wikipedia.org/wiki/Studienstiftung_des_deutschen_Volkes) and the [_Deutschlandstipendium_](https://de.wikipedia.org/wiki/Deutschlandstipendium)

<br>
