<script lang="ts">
  import dp from "$lib/assets/dp.jpg";
  import ecommerce1 from "$lib/assets/ecommerce1.png";
  import ecommerce2 from "$lib/assets/ecommerce2.png";
  import cepa1 from "$lib/assets/cepa1.png";
  import cepa2 from "$lib/assets/cepa2.png";

  interface Project {
    title: string;
    description: string;
    tags: string[];
    image: string[];
    currentImageIndex: number;
  }

  let projects: Project[] = [
    {
      title: "E-Commerce Website",
      description:
        "A fully functional e-commerce site built with Angular and PHP.",
      tags: ["Angular", "PHP", "MySQL"],
      image: [ecommerce1, ecommerce2],
      currentImageIndex: 0,
    },
    {
      title: "CEPA Project",
      description:
        "Community Extension Participation Attendance: A platform designed to streamline community event participation.",
      tags: ["Web App", "Community", "Attendance"],
      image: [cepa1, cepa2],
      currentImageIndex: 0,
    },
  ];

  let skills = [
    { name: "HTML", icon: "fab fa-html5", level: 90 },
    { name: "CSS", icon: "fab fa-css3-alt", level: 85 },
    { name: "Svelte", icon: "fas fa-code", level: 70 },
    { name: "Angular", icon: "fab fa-angular", level: 75 },
    { name: "PHP", icon: "fab fa-php", level: 80 },
    { name: "JavaScript", icon: "fab fa-js", level: 75 },
  ];

  function toggleImage(index: number) {
    projects[index].currentImageIndex =
      (projects[index].currentImageIndex + 1) % projects[index].image.length;
  }

  // Scroll-triggered animations
  let visible: Record<string, boolean> = {};

  function handleIntersect(entries: IntersectionObserverEntry[]) {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        visible[entry.target.id] = true;
        visible = visible; // trigger reactivity
      }
    });
  }

  import { onMount } from "svelte";

  onMount(() => {
    const observer = new IntersectionObserver(handleIntersect, {
      threshold: 0.15,
    });
    document.querySelectorAll(".observe-section").forEach((el) => {
      observer.observe(el);
    });
    return () => observer.disconnect();
  });
</script>

<!-- Hero Section -->
<section class="hero-section">
  <div class="hero-content">
    <p class="hero-greeting">Hey there, I'm</p>
    <h1 class="hero-title">
      <span class="highlighted-text">Jayvee</span>
    </h1>
    <p class="hero-description">
      Web Developer & Multimedia Designer — I build functional websites and
      create engaging visual content that stands out.
    </p>
    <div class="hero-buttons">
      <a href="services/" class="cta-button primary-btn">
        <i class="fas fa-rocket"></i> View Services
      </a>
      <a href="contact/" class="cta-button secondary-btn">
        <i class="fas fa-envelope"></i> Get In Touch
      </a>
    </div>
  </div>
  <div class="hero-image-container">
    <div class="image-glow"></div>
    <img src={dp} alt="Jayvee" class="hero-image" />
  </div>

  <!-- Scroll indicator -->
  <div class="scroll-indicator">
    <div class="scroll-arrow"></div>
  </div>
</section>

<!-- Projects Section -->
<section class="projects-section observe-section" id="projects" class:section-visible={visible['projects']}>
  <h2 class="section-title">
    <span class="title-accent">Featured</span> Projects
  </h2>
  <p class="section-subtitle">Here's some of my recent work</p>
  <div class="projects-grid">
    {#each projects as project, i}
      <div class="project-card" style="animation-delay: {i * 0.15}s">
        <div class="project-image-wrapper">
          <img
            src={project.image[project.currentImageIndex]}
            alt={project.title}
            class="project-image"
          />
          {#if project.image.length > 1}
            <button on:click={() => toggleImage(i)} class="image-nav-btn" aria-label="Next image">
              <i class="fas fa-chevron-right"></i>
            </button>
          {/if}
        </div>
        <div class="project-info">
          <h3 class="project-title">{project.title}</h3>
          <p class="project-description">{project.description}</p>
          <div class="project-tags">
            {#each project.tags as tag}
              <span class="tag">{tag}</span>
            {/each}
          </div>
        </div>
      </div>
    {/each}
  </div>
</section>

<!-- Skills Section -->
<section class="skills-section observe-section" id="skills" class:section-visible={visible['skills']}>
  <h2 class="section-title">
    <span class="title-accent">My</span> Skills
  </h2>
  <p class="section-subtitle">Technologies I work with</p>
  <div class="skills-grid">
    {#each skills as skill, i}
      <div class="skill-card" style="animation-delay: {i * 0.1}s">
        <i class="{skill.icon} skill-icon"></i>
        <span class="skill-name">{skill.name}</span>
        <div class="skill-bar">
          <div
            class="skill-fill"
            style="width: {visible['skills'] ? skill.level : 0}%; transition-delay: {i * 0.1}s"
          ></div>
        </div>
      </div>
    {/each}
  </div>
</section>

<!-- CTA Section -->
<section class="cta-section observe-section" id="cta" class:section-visible={visible['cta']}>
  <h2 class="cta-heading">Have a project in mind?</h2>
  <p class="cta-text">Let's work together to bring your ideas to life.</p>
  <a href="contact/" class="cta-button primary-btn large-btn">
    <i class="fas fa-paper-plane"></i> Let's Talk
  </a>
</section>
