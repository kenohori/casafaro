---
layout: default
title: Resources
lang: en
description: >-
  Templates, articles, and tools to support care processes, violence
  prevention, and peacebuilding.
lang_toggle_url: /recursos/
---

<section class="section section-white">
    <div class="container">
        <div class="section-head">
            <div class="d-flex align-items-center gap-3 mb-4">
                <img src="{{ site.baseurl }}/img/barra.svg" class="img-fluid" alt="" width="28" height="28" loading="lazy">
                <span class="section-tag section-tag-barra mb-0">Resources</span>
            </div>
            <h2 class="section-title reveal">Templates and articles from our team.</h2>
            <p class="reveal">
                We share materials, tools, and reflections we produce at CasaFaro to support
                care processes, violence prevention, and peacebuilding. Download them and adapt them to your context.
            </p>
        </div>

        <div class="row g-4 mt-2">
            {% for recurso in site.data.recursos %}
            <div class="col-md-6 col-lg-4">
                <div class="card-recurso reveal">
                    <span class="recurso-tipo">{{ recurso.tipo_en | default: recurso.tipo }}</span>
                    <h3 class="recurso-titulo">{{ recurso.titulo_en | default: recurso.titulo }}</h3>
                    <p class="recurso-desc">{{ recurso.descripcion_en | default: recurso.descripcion }}</p>
                    {% if recurso.autor_en or recurso.autor %}
                    <span class="recurso-autor">{{ recurso.autor_en | default: recurso.autor }}</span>
                    {% endif %}
                    <a href="{{ recurso.url | default: '#' }}" class="btn btn-cf btn-cf-outline btn-sm recurso-link"{% if recurso.url and recurso.url contains 'http' %} target="_blank" rel="noopener"{% endif %}>
                        View resource
                    </a>
                </div>
            </div>
            {% endfor %}
        </div>

        <p class="section-note reveal">
            Have a template or article you'd like to contribute? Write to us and we'll publish it alongside the rest of the team's work.
        </p>
    </div>
</section>

<section class="cta-band">
    <div class="container text-center">
        <h2 class="cta-title">Need help adapting these resources to your organization?</h2>
        <p class="cta-text">We support teams and institutions in turning these tools into real change.</p>
        <a href="{{ site.baseurl }}/en/contact" class="btn btn-cf btn-cf-white btn-lg">Let's talk</a>
    </div>
</section>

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
</script>
