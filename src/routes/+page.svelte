<script lang="ts">
  import dp from "$lib/assets/dp.jpg";
  import ecommerce1 from "$lib/assets/ecommerce1.png";
  import ecommerce2 from "$lib/assets/ecommerce2.png";
  import v1 from "$lib/assets/vid/V1.mp4";
  import v2 from "$lib/assets/vid/V2.mp4";
  import v3 from "$lib/assets/vid/V3.mp4";
  import SkillLogo from "$lib/components/SkillLogo.svelte";

  interface Project {
    title: string;
    description: string;
    tags: string[];
    image: string[];
    currentImageIndex: number;
  }

  interface VideoSample {
    label: string;
    src: string;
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
  ];

  let videoProject = {
    title: "Video Editing & AI Content",
    description:
      "I turn AI-generated clips and raw footage into engaging video content, from UGC-style promotional ads to YouTube storytelling. I aim to deliver creative, high-quality edits that capture attention, communicate your message, and meet deadlines.",
    tools: [
      "CapCut Pro – Video Editing",
      "Google Flow – AI Video Generation",
      "Higgsfield – AI Video and Image Generation",
      "ElevenLabs – AI Voiceover",
    ],
    videos: [
      { label: "V1", src: v1 },
      { label: "V2", src: v2 },
      { label: "V3", src: v3 },
    ] as VideoSample[],
  };

  interface SkillItem {
    id: string;
    name: string;
  }

  interface SkillCategory {
    title: string;
    icon: string;
    items: SkillItem[];
  }

  let skillCategories: SkillCategory[] = [
    {
      title: "Web Development",
      icon: "fas fa-code",
      items: [
        { id: "html", name: "HTML" },
        { id: "css", name: "CSS" },
        { id: "js", name: "JavaScript" },
        { id: "react", name: "React" },
        { id: "svelte", name: "Svelte" },
        { id: "angular", name: "Angular" },
        { id: "php", name: "PHP" },
        { id: "tailwind", name: "Tailwind CSS" },
        { id: "bootstrap", name: "Bootstrap" },
        { id: "vite", name: "Vite" },
      ],
    },
    {
      title: "Design",
      icon: "fas fa-palette",
      items: [
        { id: "figma", name: "Figma" },
        { id: "canva", name: "Canva" },
        { id: "photoshop", name: "Photoshop" },
      ],
    },
    {
      title: "Development Tools",
      icon: "fas fa-tools",
      items: [
        { id: "github", name: "GitHub" },
        { id: "visualstudio", name: "Visual Studio" },
        { id: "antigravity", name: "AntiGravity" },
      ],
    },
    {
      title: "Deployment & Backend",
      icon: "fas fa-cloud-upload-alt",
      items: [
        { id: "vercel", name: "Vercel" },
        { id: "appwrite", name: "Appwrite" },
      ],
    },
    {
      title: "Multimedia & AI Tools",
      icon: "fas fa-magic",
      items: [
        { id: "capcut", name: "CapCut" },
        { id: "googleflow", name: "Google Flow" },
        { id: "higgsfield", name: "Higgsfield" },
        { id: "elevenlabs", name: "ElevenLabs" },
        { id: "ai", name: "AI-Assisted Productivity Tools" },
      ],
    },
  ];

  let activeSkillCategory = "All";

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
  <p class="section-subtitle">Showcasing my work in web development and video editing</p>

  <!-- Web Development Category -->
  <div class="project-category">
    <span class="category-badge">
      <i class="fas fa-code"></i> Web Development
    </span>
  </div>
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

  <!-- Video Editing Category -->
  <div class="project-category video-category">
    <span class="category-badge">
      <i class="fas fa-film"></i> Video Editing
    </span>
  </div>
  <div class="video-project-wrapper">
    <div class="project-card video-project-card">
      <div class="video-reel-grid">
        {#each videoProject.videos as video}
          <div class="video-item">
            <span class="video-badge">{video.label}</span>
            <video
              src={video.src}
              autoplay
              muted
              loop
              playsinline
              preload="metadata"
              class="video-player"
              aria-label="Sample video edit {video.label}"
            ></video>
          </div>
        {/each}
      </div>
      <div class="project-info">
        <h3 class="project-title">{videoProject.title}</h3>
        <p class="project-description">{videoProject.description}</p>
        <div class="project-tags">
          {#each videoProject.tools as tool}
            <span class="tag tool-tag">{tool}</span>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Skills Section -->
<section class="skills-section observe-section" id="skills" class:section-visible={visible['skills']}>
  <h2 class="section-title">
    <span class="title-accent">My</span> Skills
  </h2>
  <p class="section-subtitle">Technologies, creative software, and platforms I work with</p>

  <!-- Category Filter Tabs -->
  <div class="skill-filters" role="tablist" aria-label="Skill categories">
    <button
      type="button"
      role="tab"
      aria-selected={activeSkillCategory === "All"}
      class="skill-filter-btn"
      class:active={activeSkillCategory === "All"}
      on:click={() => (activeSkillCategory = "All")}
    >
      All
    </button>
    {#each skillCategories as cat}
      <button
        type="button"
        role="tab"
        aria-selected={activeSkillCategory === cat.title}
        class="skill-filter-btn"
        class:active={activeSkillCategory === cat.title}
        on:click={() => (activeSkillCategory = cat.title)}
      >
        <i class={cat.icon}></i>
        {cat.title}
      </button>
    {/each}
  </div>

  <!-- Categorized Skill Groups -->
  <div class="skills-categories">
    {#each skillCategories.filter((c) => activeSkillCategory === "All" || c.title === activeSkillCategory) as category}
      <div class="skill-category-block">
        <div class="skill-category-header">
          <i class="{category.icon} skill-category-icon"></i>
          <h3 class="skill-category-title">{category.title}</h3>
          <span class="skill-category-count">{category.items.length}</span>
        </div>
        <div class="skills-grid">
          {#each category.items as skill, i}
            <div class="skill-card" style="animation-delay: {i * 0.05}s">
              <div class="skill-logo-box">
                <SkillLogo id={skill.id} />
              </div>
              <span class="skill-name">{skill.name}</span>
            </div>
          {/each}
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
