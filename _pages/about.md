---
permalink: /
title: ""
layout: lvmin-home
author_profile: false
classes: wide lvmin-home
redirect_from:
  - /about/
  - /about.html
---

<section class="home-figure-carousel" aria-label="Homepage figures" data-figure-carousel>
  <button class="home-figure-carousel__button home-figure-carousel__button--prev" type="button" aria-label="Previous figure" data-figure-prev>
    <span aria-hidden="true">&#8249;</span>
  </button>

  <figure class="home-figure">
    <div class="home-figure-cylinder" data-figure-cylinder>
      <div class="home-figure-slide is-active" data-figure-slide>
        <img src="{{ '/images/profile.jpg' | relative_url }}" alt="Yudi Xie at an orienteering competition with teammates">
      </div>
      <div class="home-figure-slide" data-figure-slide>
        <img src="{{ '/images/profile2.jpg' | relative_url }}" alt="Yudi Xie holding a compass">
      </div>
    </div>

    <figcaption data-figure-caption>
      <strong>Figure 1.</strong> Orienteering with my lovely team family. I am second from the right.
    </figcaption>
  </figure>

  <button class="home-figure-carousel__button home-figure-carousel__button--next" type="button" aria-label="Next figure" data-figure-next>
    <span aria-hidden="true">&#8250;</span>
  </button>

  <div class="home-figure-captions" hidden>
    <span data-figure-caption-text><strong>Figure 1.</strong> Orienteering with my lovely team family. I am second from the right.</span>
    <span data-figure-caption-text><strong>Figure 2.</strong> Thanks to my school for taking this photo. I am holding a compass.</span>
  </div>
</section>

Hi, I am **Yudi Xie** (谢宇迪), a third-year undergraduate student in Software Engineering (Honor Class) at Wuhan University. I am currently a student at the Multimedia Analysis and Reasoning Lab (MARS Lab), advised by Prof. [Mang Ye](https://marswhu.github.io/). I plan to continue my research with Prof. [Anyi Rao](https://anyirao.com/) at [MMLab@HKUST](https://mmlab-hkust.github.io/).

My research interests focus on Computer Vision, Multi-Modal Learning, Videogen and World model.

Beyond research, I enjoy orienteering, filming vlogs, marathon running, photography, geocaching, fingerstyle guitar, table tennis, singing, and more.

xieyudiwhu AT 163.com / [GitHub](https://github.com/Dige945) / [Blog]({{ '/blog/' | relative_url }}) / [Music]({{ '/music/' | relative_url }}) / [Travel]({{ '/travel/' | relative_url }})

---

{% assign news_items = site.data.news | sort: "date" | reverse %}
{% for item in news_items limit: 5 %}
<div class="home-news-item">
  <span class="home-news-date">{{ item.date_label }}</span>
  <span>{{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</span>
</div>
{% endfor %}

---

<button class="home-show-all" type="button" data-show-all-publications aria-pressed="false">
  <span class="home-show-all__box" aria-hidden="true"></span>
  <span>Show all works</span>
</button>

{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign pinned_pubs = pubs | where_exp: "post", "post.home_pinned == true" %}
{% assign other_pubs = pubs | where_exp: "post", "post.home_pinned != true" %}
{% assign pubs = pinned_pubs | concat: other_pubs %}
{% for post in pubs %}
  {% include home-publication.html post=post index=forloop.index %}
{% endfor %}

---

Academic Services:

- Student Committee Member, [AI Film Frontiers (CVEU), SIGGRAPH Asia 2026](https://cveu.github.io/)
- Reviewer, *IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)*

---

<details class="home-misc-disclosure">
  <summary>Miscs</summary>

<div class="home-misc">
  <div class="home-misc__group">
    <strong>Computer Competitions.</strong>
    <ul>
      <li>First Prize, China University Computer Design Competition, South Central Region</li>
      <li>Second Prize, National College Student Software Innovation Competition, South China Region</li>
      <li>First Prize, "Huazhong Cup" University Mathematical Modeling Challenge</li>
      <li>First Prize, The Chinese Mathematics Competitions for College Students</li>
    </ul>
  </div>

  <div class="home-misc__group">
    <strong>Honors.</strong>
    <ul>
      <li>2023-2024 National Scholarship</li>
      <li>2024-2025 National Scholarship</li>
      <li>2025-2026 National Scholarship</li>
      <li>Sensetime Scholarship (1/30 nationwide)</li>
      <li>First-Class Scholarship of Wuhan University</li>
      <li>Lei Jun Computer Innovation and Development Fund</li>
      <li>Wuhan University "Advanced Individual in Sports"</li>
      <li>Wuhan University "Activist in Social Activities"</li>
    </ul>
  </div>

  <div class="home-misc__group">
    <strong>Orienteering.</strong>
    <ul>
      <li>1st Place, 2024 Hubei Provincial University Orienteering Championship, Men's Group Team-Race</li>
      <li>4th Place, 2024 Hubei Provincial University Orienteering Championship, Men's Group Relay Race</li>
      <li>2nd Place, 2023 Hubei Provincial Orienteering Championship, Middle Distance Race</li>
      <li>2nd Place, 2024 Hubei Provincial Orienteering and Radio Direction Finding Championship, Orienteering Elite Group Team</li>
      <li>6th Place, 2025 Hubei Provincial Orienteering and Radio Direction Finding Championship, 144MHz Radio Direction Finding</li>
      <li>1st Place, Wuhan University Campus Orienteering Challenge, Professional Group</li>
    </ul>
  </div>

  <div class="home-misc__group">
    <strong>Sports Performances.</strong>
    <ul>
      <li>1 km PB: 3:03</li>
      <li>5 km PB: 19:47</li>
      <li>Half Marathon PB: 1:30:39</li>
    </ul>
  </div>
</div>
</details>
