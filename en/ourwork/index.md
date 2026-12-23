---
layout: default
title: What we do
lang: en
description: >-
  We support public, private, and civil society organizations in preventing
  psychosocial risks, strengthening well-being, and building cultures of care.
lang_toggle_url: /ourwork/
---

<section id="empresas" class="section section-white">
    <div class="container">
        <div class="section-head">
            <div class="d-flex align-items-center gap-3 mb-4">
                <img src="../../img/barra.svg" class="img-fluid" alt="" width="28" height="28" loading="lazy">
                <span class="section-tag section-tag-barra mb-0">For companies and private organizations</span>
            </div>
            <h2 class="section-title reveal">Regulatory compliance is the starting point… not the destination.</h2>
            <p class="reveal">
                Beyond regulations on psychosocial risks, workplace violence, and equity, we ask ourselves:
                <strong>how are the people who sustain your organization really doing?</strong>
            </p>
        </div>
        <div class="row g-4 mt-2">
            <div class="col-md-6 col-lg-3">
                <div class="card-service reveal">
                    <span class="card-service-num">01</span>
                    <h3>Participatory diagnosis</h3>
                    <p>We assess psychosocial risks, organizational climate, and conflict dynamics with validated instruments and a qualitative approach. We give you back results that are easy to understand and useful for real decision-making.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-3">
                <div class="card-service reveal">
                    <span class="card-service-num">02</span>
                    <h3>Tailored training</h3>
                    <p>Workshops for your staff and leadership: burnout prevention, conflict management, assertive communication, healthy organizational environments, prevention of workplace violence and harassment, gender and masculinities.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-3">
                <div class="card-service reveal">
                    <span class="card-service-num">03</span>
                    <h3>Policies and protocols</h3>
                    <p>We design or update your internal documents: manuals, prevention policies, action guides. We manage regulatory compliance with purpose.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-3">
                <div class="card-service reveal">
                    <span class="card-service-num">04</span>
                    <h3>Sustained intervention</h3>
                    <p>Ongoing support to transform organizational culture from within, with participatory methodologies and follow-up on real indicators of improvement.</p>
                </div>
            </div>
        </div>
        <div class="photo-showcase reveal mt-4" style="background-image: url('../../img/taller-empresas.jpg');">
            <div class="photo-showcase-cover"></div>
            <p class="photo-showcase-text">
                We support organizations of every size, from micro, small, and medium-sized businesses to
                large corporations. We adapt each intervention to their context, needs, and capacities, always
                keeping the same commitment to impact and results.
            </p>
        </div>
    </div>
</section>

<section id="sociedad-civil" class="section section-tint">
    <div class="container">
        <div class="section-head">
            <div class="d-flex align-items-center gap-3 mb-4">
                <img src="../../img/barra.svg" class="img-fluid" alt="" width="28" height="28" loading="lazy">
                <span class="section-tag section-tag-barra mb-0">For civil society and public institutions</span>
            </div>
            <h2 class="section-title reveal">Because those who care for others also need care.</h2>
            <p class="reveal">
                Civil society organizations and public institutions face a particular challenge: they work
                for the well-being of other people from structures that often neglect their own. Burnout,
                vicarious trauma, internal conflicts, and the lack of collective care strategies are among the
                most silent and costly challenges facing the sector.
            </p>
        </div>
        <div class="row g-4 mt-2">
            <div class="col-md-6 col-lg-4">
                <div class="card-service reveal">
                    <span class="card-service-num">01</span>
                    <h3>Institutional diagnostics</h3>
                    <p>We analyze organizational climate, psychosocial risks, and conflict dynamics with participatory methodologies that don't just measure: they spark conversation and understanding.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-4">
                <div class="card-service reveal">
                    <span class="card-service-num">02</span>
                    <h3>Listening and care spaces</h3>
                    <p>Group support processes for teams experiencing burnout, institutional crisis, or transition.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-4">
                <div class="card-service reveal">
                    <span class="card-service-num">03</span>
                    <h3>Specialized training</h3>
                    <p>Training in workplace well-being, violence prevention, gender equity, masculinities, human rights, and digital culture.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-4">
                <div class="card-service reveal">
                    <span class="card-service-num">04</span>
                    <h3>Institutional care models</h3>
                    <p>We support the design of sustainable collective care strategies tailored to each organization's identity and needs.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-4">
                <div class="card-service reveal">
                    <span class="card-service-num">05</span>
                    <h3>Facilitation and conflict management</h3>
                    <p>We support difficult conversations, mediation processes, and the building of agreements within teams and institutions.</p>
                </div>
            </div>
            <div class="col-md-6 col-lg-4">
                <div class="card-service card-service-cta reveal">
                    <h3 class="mb-3">Does your organization need care?</h3>
                    <p>Let's build a more human, equitable, and sustainable internal culture together.</p>
                    <a href="{{ site.baseurl }}/en/contact" class="btn btn-cf btn-cf-red mt-2">Let's talk</a>
                </div>
            </div>
        </div>
        <p class="section-note reveal">
            We support organizations of every size. We adapt each intervention to their context, needs,
            and capacities, always keeping the same commitment to impact and results.
        </p>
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
