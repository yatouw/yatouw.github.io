<script lang="ts">
  import { onMount } from "svelte";

  interface Service {
    icon: string;
    title: string;
    description: string;
    features: string[];
  }

  let services: Service[] = [
    {
      icon: "fas fa-code",
      title: "Web Development",
      description:
        "Building responsive, modern websites and web applications from scratch using the latest technologies.",
      features: [
        "Responsive Design",
        "Frontend & Backend",
        "API Integration",
        "Performance Optimization",
      ],
    },
    {
      icon: "fas fa-video",
      title: "Video Editing",
      description:
        "Crafting engaging video content with professional editing, transitions, effects, and color grading.",
      features: [
        "Short-form Content",
        "Motion Graphics",
        "Color Grading",
        "Sound Design",
      ],
    },
    {
      icon: "fas fa-paint-brush",
      title: "Graphic Design",
      description:
        "Creating eye-catching visuals including logos, posters, social media graphics, and brand materials.",
      features: [
        "Logo Design",
        "Social Media Assets",
        "Print Materials",
        "Brand Identity",
      ],
    },
    {
      icon: "fas fa-camera",
      title: "UI/UX Design",
      description:
        "Designing intuitive user interfaces and experiences that keep users engaged and coming back.",
      features: [
        "Wireframing",
        "Prototyping",
        "User Research",
        "Visual Design",
      ],
    },
  ];

  let visible: Record<string, boolean> = {};

  function handleIntersect(entries: IntersectionObserverEntry[]) {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        visible[entry.target.id] = true;
        visible = visible;
      }
    });
  }

  onMount(() => {
    const observer = new IntersectionObserver(handleIntersect, {
      threshold: 0.1,
    });
    document.querySelectorAll(".observe-section").forEach((el) => {
      observer.observe(el);
    });
    return () => observer.disconnect();
  });
</script>

<!-- Services Hero -->
<section class="services-hero">
  <h1 class="services-hero-title">
    What I <span class="highlighted-text">Do</span>
  </h1>
  <p class="services-hero-desc">
    From code to canvas — I offer a full range of digital creative services to
    help you stand out online.
  </p>
</section>

<!-- Services Grid -->
<section class="services-grid-section observe-section" id="services-list" class:section-visible={visible['services-list']}>
  <div class="services-grid">
    {#each services as service, i}
      <div class="service-card" style="animation-delay: {i * 0.12}s">
        <div class="service-icon-wrapper">
          <i class="{service.icon} service-icon"></i>
        </div>
        <h3 class="service-title">{service.title}</h3>
        <p class="service-description">{service.description}</p>
        <ul class="service-features">
          {#each service.features as feature}
            <li class="service-feature">
              <i class="fas fa-check feature-check"></i>
              {feature}
            </li>
          {/each}
        </ul>
      </div>
    {/each}
  </div>
</section>

<!-- Process Section -->
<section class="process-section observe-section" id="process" class:section-visible={visible['process']}>
  <h2 class="section-title">
    <span class="title-accent">My</span> Process
  </h2>
  <p class="section-subtitle">How I bring your vision to life</p>
  <div class="process-grid">
    <div class="process-step">
      <div class="step-number">01</div>
      <h3 class="step-title">Discover</h3>
      <p class="step-desc">Understanding your goals, audience, and vision through collaborative discussion.</p>
    </div>
    <div class="process-connector"><i class="fas fa-arrow-right"></i></div>
    <div class="process-step">
      <div class="step-number">02</div>
      <h3 class="step-title">Design</h3>
      <p class="step-desc">Creating wireframes and mockups until the design feels exactly right.</p>
    </div>
    <div class="process-connector"><i class="fas fa-arrow-right"></i></div>
    <div class="process-step">
      <div class="step-number">03</div>
      <h3 class="step-title">Build</h3>
      <p class="step-desc">Turning designs into reality with clean, performant, and responsive code.</p>
    </div>
    <div class="process-connector"><i class="fas fa-arrow-right"></i></div>
    <div class="process-step">
      <div class="step-number">04</div>
      <h3 class="step-title">Deliver</h3>
      <p class="step-desc">Launching and providing support to ensure everything runs smoothly.</p>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section observe-section" id="services-cta" class:section-visible={visible['services-cta']}>
  <h2 class="cta-heading">Ready to start a project?</h2>
  <p class="cta-text">Let's create something amazing together.</p>
  <a href="/contact/" class="cta-button primary-btn large-btn">
    <i class="fas fa-paper-plane"></i> Get In Touch
  </a>
</section>
