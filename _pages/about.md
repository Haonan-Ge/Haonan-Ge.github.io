---
layout: about
title: About
permalink: /

profile:
  align: right
  image: johnny.jpg
  image_circular: false # crops the image to make it circular

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # contact links are written into the bio instead

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 20 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---
<section class="home-bio">
  <p>
    I am a CS Ph.D. student at the <a href="https://www.ucsb.edu/">University of California, Santa Barbara</a><img class="inst-logo" src="/assets/img/ucsb.png" alt="">, advised by
    <a href="https://yaoqin1.github.io/#about">Prof. Yao Qin</a> and <a href="https://dong-zhen.com/">Prof. Zhen Dong</a>. I am also collaborating with
    <a href="https://www.nvidia.com/">NVIDIA</a><img class="inst-logo" src="/assets/img/nvidia.svg" alt="">, supervised by <a href="https://hanlab.mit.edu/songhan">Prof. Song Han</a> and
    <a href="https://research.nvidia.com/person/han-cai">Dr. Han Cai</a>. I received my bachelor's degree in Electrical and Computer
    Engineering from <a href="https://www.seu.edu.cn/english/">Southeast University</a><img class="inst-logo" src="/assets/img/seu.png" alt="">.
  </p>
  <p>
    Before joining UCSB, I was a Research Intern with <a href="https://www.ucmerced.edu/">UC Merced</a><img class="inst-logo" src="/assets/img/ucm.png" alt=""> and
    <a href="https://www.uq.edu.au/">The University of Queensland</a><img class="inst-logo" src="/assets/img/uq.png" alt="">, advised by
    <a href="https://vanoracai.github.io/">Prof. Yujun Cai</a> (UQ) and <a href="https://wangywust.github.io/">Prof. Yiwei Wang</a>
    (UC Merced), and I continue to collaborate with them as well as
    <a href="https://web.cs.ucla.edu/~kwchang/">Prof. Kai-Wei Chang</a> (UCLA)<img class="inst-logo" src="/assets/img/ucla.png" alt=""> and
    <a href="https://faculty.ucmerced.edu/mhyang/">Prof. Ming-Hsuan Yang</a> (UC Merced)<img class="inst-logo" src="/assets/img/ucm.png" alt="">.
  </p>
  <p class="home-links">
    <a href="mailto:haonange@ucsb.edu"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email</a><span class="sep">/</span><a href="/assets/pdf/CV.pdf"><i class="ai ai-cv" aria-hidden="true"></i>CV</a><span class="sep">/</span><a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}"><i class="ai ai-google-scholar" aria-hidden="true"></i>Google Scholar</a><span class="sep">/</span><a href="https://github.com/{{ site.data.socials.github_username }}"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a><span class="sep">/</span><a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
  </p>
  <p class="home-email">haonange@ucsb.edu · gehaonan82@gmail.com</p>
</section>

<p class="home-note">
  I am currently seeking research internship opportunities for <strong>Summer 2027</strong>. I am also always open to research
  collaborations, and students who would like to intern with me are very welcome. Feel free to reach out by email anytime!
</p>

<h2 class="section-heading" id="research">Research Interests</h2>
<div class="interests">
  <div>
    <p class="interest-meta"><span>Interest <b>01</b></span><span>Stream → Memory</span></p>
    <figure class="interest-viz">{% include interest_viz.liquid kind="memory" %}</figure>
    <h3>Video Understanding and Memory for Multimodal LLMs</h3>
    <p>
      I build multimodal LLMs that perceive, remember, and reason over long and streaming video: deciding what to keep in memory,
      which frames to look at, and how to ground answers in visual evidence rather than language priors.
    </p>
    <p class="interest-tags"><span>Video Understanding</span><span>Multimodal Reasoning</span><span>Memory</span></p>
  </div>
  <div>
    <p class="interest-meta"><span>Interest <b>02</b></span><span>Imagine → Act</span></p>
    <figure class="interest-viz">{% include interest_viz.liquid kind="act" %}</figure>
    <h3>Embodied Agents and World Models</h3>
    <p>
      I work on Physical AI: embodied agents that plan and act efficiently in the real world, continually improve themselves
      from their own experience, and use world models to imagine the consequences of their actions before acting.
    </p>
    <p class="interest-tags"><span>Embodied Agents</span><span>Self-Improvement</span><span>World Models</span></p>
  </div>
</div>
