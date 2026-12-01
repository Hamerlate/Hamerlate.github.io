---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
.tile-intro {margin:18px 0 24px;}
.tile-intro a {font-weight:600;}
.tile-tag {display:inline-block; font-size:.72em; font-weight:600; padding:2px 8px; border-radius:12px; color:#526D82; background:#F3F6F8; margin-bottom:6px;}
.pub-code {font-size:.85em; white-space:nowrap;}
.pub-content {min-width:0; overflow-wrap:anywhere;}
.tile-links {display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:10px; margin-top:14px;}
.tile-links a {display:block; padding:12px; border:1px solid #dce4eb; border-radius:6px; text-decoration:none;}
.tile-links small {display:block; color:#49545e; font-weight:400; margin-top:4px;}
.tile-lang, .tile-scale, .tile-sight {--tile-color:#526D82; --tile-bg:#F3F6F8;}
@media(max-width:600px) {.tile-links {grid-template-columns:1fr;} .pub-entry {flex-wrap:wrap; gap:8px;} .pub-content {flex-basis:100%; padding:0;} .pub-year {margin-left:auto;} }
.tile-paper {border-left:4px solid var(--tile-color); background:var(--tile-bg);} .tile-paper .tile-tag {color:var(--tile-color); background:white;} .tile-links a {color:var(--tile-color); border-top:3px solid var(--tile-color); background:var(--tile-bg);}.tile-links a {border-color:#526D82; display:flex; flex-direction:column; align-items:flex-start;} .tile-links small {margin-bottom:6px;} </style>

Hi! I’m **Zhiwen Mo (莫志文)**, a PhD student in the Department of Computing at [Imperial College London](https://www.imperial.ac.uk/), co-advised by [Dr. Hongxiang Fan](https://os-hxfan.github.io/) and [Prof. Wayne Luk](https://www.doc.ic.ac.uk/~wl/). My PhD is funded by the [Scaling Compute](https://www.aria.org.uk/opportunity-spaces/nature-computes-better/scaling-compute/) project via ARIA.

Previously, I was a research intern at [Microsoft Research Asia](https://www.microsoft.com/en-us/research/group/system-research-group-asia/) (MSRA), supervised by [Dr. Lingxiao Ma](https://xysmlx.github.io/) and [Dr. Jilong Xue](https://scholar.google.com/citations?user=xKI6HXgAAAAJ&hl=en), with generous help from [Dr. Shijie Cao](https://caoshijie0501.github.io/) and [Dr. Fan Yang](https://fanyangcs.github.io/).

I earned my Bachelor's degree from the School of Microelectronics at Shanghai Jiao Tong University, ranking 1st with a GPA of 3.96/4.3.

I’m broadly interested in **ML hardware and systems**, particularly in **GPU microarchitecture**, **performance modeling**, **kernel optimization**, and **hardware-software co-design**.

I'm a member of [Tile-AI](https://github.com/tile-ai) <img src="/images/tile-ai.png" alt="TileAI" style="height:22px; vertical-align: text-bottom; margin-left:6px;" loading="lazy" />. *We aim to make AI workload development faster through tile-based programming and systems.*

<div class="tile-intro"><strong>Our Tile Family Work</strong><div class="tile-links"><a class="tile-lang" href="https://github.com/tile-ai/tilelang"><span>TileLang</span><small>Program efficient kernels</small></a><a class="tile-scale" href="https://github.com/tile-ai/tilescale"><span>TileScale</span><small>Distributed GPU programming</small></a><a class="tile-sight" href="https://github.com/tile-ai/TileSight"><span>TileSight</span><small>Performance modeling</small></a></div></div>

Email: [zhiwen.mo25@ic.ac.uk](mailto:zhiwen.mo25@ic.ac.uk)

---

## 📰 News

<style>
.news-list {
  list-style: none;
  padding-left: 0;
}
.news-list > li {
  display: grid;
  grid-template-columns: 6.2em minmax(0, 1fr);
  gap: 0.15em 0.85em;
  margin-bottom: 0.85em;
}
.news-date {
  font-weight: bold;
  white-space: nowrap;
}
.news-details {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.25em 1em;
  margin-top: 0.2em;
  font-size: 0.85em;
}
.news-artifact {
  display: inline-flex;
  align-items: center;
  gap: 0.35em;
  white-space: nowrap;
}
.news-artifact img {
  display: block;
  width: 32px;
  height: 32px;
  object-fit: contain;
}
@media (max-width: 600px) {
  .news-list > li {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>

<ul class="news-list">
  <!-- <li>
    <time class="news-date" datetime="2026-08">August 2026</time>
    <div>TileScale accepted to <a href="https://2027.eurosys.org/">EuroSys&#39;27</a> (Spring cycle).</div>
  </li> -->
  <li>
    <time class="news-date" datetime="2026-07">July 2026</time>
    <div>
      <a href="https://arxiv.org/abs/2604.04750">DeepStack</a> accepted to MICRO&#39;26. See you in Athens! <a href="/files/DeepStack_MICRO_Keynote.pdf">Slides</a>
      <div class="news-details">
        <span>Awarded all three AE badges.</span>
        <span class="news-artifact"><span>Artifact</span><span aria-hidden="true">→</span><a href="https://github.com/tile-ai/DeepStack/tree/main" aria-label="View DeepStack artifact on GitHub (main branch)" title="DeepStack artifact (main branch)"><img src="/images/artifact-candidates/zzz-mini-cargo-truck.png" alt="" width="32" height="32"></a></span>
      </div>
    </div>
  </li>
  <li>
    <time class="news-date" datetime="2025-06">June 2025</time>
    <div>Presented <a href="https://dl.acm.org/doi/abs/10.1145/3695053.3731057">LUT Tensor Core</a> at ISCA'25. <a href="/files/LUT_Tensor_Core_ISCA_Slides.pdf">Slides</a></div>
  </li>
</ul>

---

## 🎓 Education

- **PhD in Computing**, Imperial College London  
  *2025–2028 (expected)* · Funded by [Scaling Compute](https://www.aria.org.uk/opportunity-spaces/nature-computes-better/scaling-compute/) (ARIA)
- **PhD in Electronic Engineering**, Shanghai Jiao Tong University *(withdrawn)*  
  *2022–2024* *Zhiyuan Honor PhD Program, ~top 2%*
- **B.Eng. in Microelectronics**, Shanghai Jiao Tong University  
  *2018–2022* · GPA: 3.96/4.3 (Ranked 1st)

---

<style>
.exp-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #eee;
  padding: 12px 0;
}
.exp-left {
  width: 120px;
  font-weight: bold;
  color: #222;
}
.exp-middle {
  flex: 1;
  padding: 0 20px;
}
.exp-middle p {
  margin: 4px 0;
}
.exp-middle ul {
  margin: 4px 0 8px 16px;
}
.exp-right img {
  height: 36px;
}
.exp-container:hover {
  background: #f9f9f9;
  border-radius: 8px;
  transition: 0.2s;
}
</style>

<h2>💼 Internship</h2>

<div class="exp-container">
  <div class="exp-left">2026</div>
  <div class="exp-middle">
    <p><strong>Qwen Team</strong> – Research Intern, AI Infrastructure </p>
    <ul>
      <li>Online serving optimization for multimodal models, especially Qwen-Omni</li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/qwen-logo-2026.png" alt="Qwen Logo" style="height:40px;">
  </div>
</div>

<div class="exp-container">
  <div class="exp-left">2026</div>
  <div class="exp-middle">
    <p><strong>MSR Cambridge</strong> – Future AI Infrastructure Group</p>
    <ul>
      <li>Memory optimization for multi-agent systems</li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/microsoft.png" alt="Microsoft Logo" style="height:30px;">
  </div>
</div>

<div class="exp-container">
  <!--2025.11-Present-->
  <div class="exp-left">2025</div>
  <div class="exp-middle">
    <p><strong>Qwen Team</strong> – Research Intern, AI Infrastructure </p>
    <ul>
      <!-- <li>Distributed LLM inference optimization</li> -->
      <li>Distributed LLM inference optimization, focusing on large-scale EP</li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/qwen-logo.png" alt="Qwen Logo" style="height:60px;">
  </div>
</div>

<div class="exp-container">
  <!--2025.4- -->
  <div class="exp-left">2025</div>
  <div class="exp-middle">
    <p><strong>Tile-AI</strong> – Research Intern, 3D DRAM-Stacked Architecture </p>
    <ul>
      <li>Architectural design space exploration for 3D DRAM-stacked accelerators</li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/tile-ai.png" alt="Tile AI Logo" style="height:80px; margin-right:20px;">
  </div>
</div>

<div class="exp-container">
  <!--2023.6-2025.3-->
  <div class="exp-left">2023–2025</div>
  <div class="exp-middle">
    <p><strong>Microsoft Research Asia</strong> – System Research Group</p>
    <ul>
      <li>GPU performance modeling and kernel optimization</li>
      <li>
        Hardware for low-bit LLM inference —
        <a href="https://www.microsoft.com/en-us/research/blog/advances-to-low-bit-quantization-enable-llms-on-edge-devices/" target="_blank">
          Microsoft Research Blog
        </a>
      </li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/microsoft.png" alt="Microsoft Logo" style="height:30px;">
  </div>
</div>

<div class="exp-container">
  <div class="exp-left">2022–2023</div>
  <!--2022.6-2023.1-->
  <div class="exp-middle">
    <p><strong>Shanghai AI Laboratory</strong> – SoC Design</p>
    <ul>
      <li>Early-stage investigation for wafer-scale chips</li>
    </ul>
  </div>
  <div class="exp-right">
    <img src="/images/sh_ai_lab.png" alt="Shanghai AI Lab Logo" style="height:76px; margin-left: -12px;">
  </div>
</div>

<h2 id="selected-publications">📄 Selected Publications</h2>

<style>
.pub-entry {
  display: flex;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 10px 16px;
  margin-bottom: 12px;
  align-items: center;
  font-size: 0.95em;
  line-height: 1.4;
}
.pub-venue {
  width: 80px;
  flex: 0 0 80px;
  font-weight: bold;
  color: #fff;
  background: #444;
  border-radius: 5px;
  padding: 6px 10px;
  text-align: center;
  display: flex;
  align-items: center;
  justify-content: center;
}
.pub-content {
  flex: 1;
  padding: 0 16px;
}
.pub-year {
  min-width: 60px;
  color: #888;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>

{% assign top_pubs = site.data.publications | where: "featured", true %}
{% for pub in top_pubs %}{% assign tile_name = pub.title | split: ':' | first %}
{% assign tile_key = '' %}
{% case tile_name %}
{% when 'TileLang' %}{% assign tile_key = 'lang' %}
{% when 'TileScale' %}{% assign tile_key = 'scale' %}
{% when 'TileSight' %}{% assign tile_key = 'sight' %}
{% endcase %}
  <div class="pub-entry{% if tile_key != '' %} tile-paper tile-{{ tile_key }}{% endif %}">
    <div class="pub-venue">{{ pub.venue_short }}</div>
    <div class="pub-content">
      {% if tile_key != '' %}<span class="tile-tag">Tile Family{% if tile_key == 'lang' %} · Programming{% elsif tile_key == 'scale' %} · Distributed programming{% else %} · Performance modeling{% endif %}</span>{% endif %}
      <div><strong>{{ pub.title }}</strong></div>
      <div>{{ pub.authors | markdownify }}</div>
      <div><em>{{ pub.venue_full }}</em>{% if pub.code_url %} <span class="pub-code">· <a href="{{ pub.code_url }}">Code ↗</a></span>{% endif %}</div>
    </div>
    <div class="pub-year">{{ pub.year }}</div>
  </div>{% endfor %}

<p style="margin-top: 10px;">
  👉 See full list at <a href="/publications/">Publications</a>
</p>


## Academic Service

- **Student TPC**: ISCA 2027
- **Reviewer**: NeurIPS 2026, ACL ARR 2026
- **Artifact Evaluation Reviewer**: MICRO 2026

---

## 🏆 Honors & Awards
- **ARIA PhD Scholarship**, Imperial College London (£23,805/year, *2025–2028*)
- **Chinese National Scholarship**, Ministry of Education (*2020–2022*)  
- **SenseTime Scholarship**, 30 people/year nationwide in AI (*2021*)  
- **Excellent Graduate of Shanghai**, awarded by Shanghai (*2022*)  
- **First Prize**, Arm Cup (East China Division) (*2021*)  

---

## 🛠 Technical Skills

- **Hardware**: Verilog, SystemVerilog  
- **Software**: Python, C/C++, CUDA (incl. profiling with `ncu`/`nsys`), ROCm (incl. `rocprof`/`roccompute`), MATLAB

---

## 🎨 Misc

Aside from Computer Science:  
- 🎹 Classical music lover (with perfect pitch 🎶⭐)  
- ⚽ Footballer (center back)  
- 🚴 Cycling enthusiast (hands-free rider 😄)  
- ☕ Coffee lover  
- 🎮 Hardcore fan of HoYoverse/miHoYo

---

*Thanks for stopping by!*

<!-- <div style="text-align:center; margin-top:16px;">
  <img src="/images/cyrene.png" alt="Cyrene" style="max-width: 560px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,.08);" />
  <div style="color:#777; font-size: 0.9em; margin-top: 6px;">Oh Stay True</div>
</div> -->


<div style="text-align:center; margin: 24px auto; padding: 0 12px;">
  <img
    src="/images/cyrene.png"
    alt="Cyrene"
    style="display: block; width: 100%; max-width: 560px; height: auto; margin: 8px auto 10px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,.08);"
  />
  <div style="color:#777; font-size: 0.9em; margin-top: 8px; text-align:center;">
  Cyrene from HSR.<br>
  </div>
</div>
