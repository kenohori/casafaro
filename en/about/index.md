---
layout: default
title: About us
lang: en
description: >-
  An interdisciplinary team integrating research, social innovation, and
  field work with trauma sensitivity and methodological rigor.
lang_toggle_url: /about/
---

<div class="row align-items-center g-5 py-5" id="nosotros">
    <div class="col-lg-5">
        <div class="d-flex align-items-center gap-3 mb-4">
            <img src="../../img/barra.svg" class="img-fluid" alt="" width="28" height="28" loading="lazy">
            <span class="section-tag section-tag-barra mb-0">Who are we?</span>
        </div>
        <h2 class="section-title reveal">We turn knowledge into action.</h2>
    </div>
    <div class="col-lg-7">
        <p class="lead reveal">We bring together research, social innovation, and field work with <strong>trauma sensitivity</strong> and <strong>methodological rigor</strong> to support complex, high-vulnerability contexts.</p>
        <p class="reveal">The team has a solid track record with institutions and organizations such as the <strong>UN</strong>, the <strong>OAS</strong>, and the <strong>CISS</strong>, training at <strong>Harvard</strong>, <strong>UCL</strong>, and <strong>Erasmus Rotterdam</strong>, and teaching experience at leading universities in Mexico.</p>
    </div>
</div>

<div class="row equipo">
    <div class="col-lg-4">
        <img class="img-fluid rounded-circle" src="../../img/Foto FPO.jpeg" alt="Photo of Fabiola" />
        <h2 class="fw-normal rojocf">Fabiola</h2>
        <p>Director of policy and social justice</p>
    </div>
    <!-- /.col-lg-4 -->
    <div class="col-lg-4">
        <img class="img-fluid rounded-circle" src="../../img/Foto FEG2.jpeg" alt="Photo of Fernando" />
        <h2 class="fw-normal rojocf">Fernando</h2>
        <p>Director of well-being and mental health</p>
    </div>
    <!-- /.col-lg-4 -->
    <div class="col-lg-4">
        <img class="img-fluid rounded-circle" src="../../img/meli.jpg" alt="Photo of Melissa" />
        <h2 class="fw-normal rojocf">Melissa</h2>
        <p>Director of technology and society</p>
    </div>
    <!-- /.col-lg-4 -->
</div>

<script>
    gsap.registerPlugin(ScrollTrigger);
    gsap.utils.toArray('.reveal').forEach(function(el) {
        gsap.fromTo(el, { y: 48, opacity: 0 }, {
            y: 0,
            opacity: 1,
            duration: 0.9,
            ease: 'power3.out',
            scrollTrigger: {
                trigger: el,
                start: 'top 86%',
                toggleActions: 'play none none reverse'
            }
        });
    });
    gsap.utils.toArray('.equipo .col-lg-4').forEach(function(col, i) {
        gsap.from(col, {
            opacity: 0,
            y: 60,
            scale: 0.9,
            duration: 0.9,
            ease: 'back.out(1.6)',
            delay: i * 0.15,
            scrollTrigger: {
                trigger: col,
                start: 'top 85%'
            }
        });
    });
</script>
