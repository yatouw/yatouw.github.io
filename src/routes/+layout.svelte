<script>
  import "../app.css";
  import logo from "$lib/assets/logo.png";

  let navItems = [
    { name: "Home", href: "/" },
    { name: "Services", href: "services/" },
    { name: "Contact", href: "contact/" },
  ];

  let isMenuOpen = false;
  let scrolled = false;

  function toggleMenu() {
    isMenuOpen = !isMenuOpen;
  }

  function handleScroll() {
    scrolled = window.scrollY > 20;
  }
</script>

<svelte:window on:scroll={handleScroll} />

<nav class="nav-bar" class:nav-scrolled={scrolled}>
  <div class="container mx-auto flex justify-between items-center px-6">
    <a href="/" class="brand-title">
      <img src={logo} alt="Jayvee Logo" class="brand-logo" />
      <span class="brand-divider"></span>
      <div class="brand-text">
        <span class="brand-name">Jayvee</span>
        <span class="brand-subtitle">PORTFOLIO</span>
      </div>
    </a>

    <!-- Desktop -->
    <div class="space-x-8 hidden md:flex items-center">
      {#each navItems as item}
        <a href={item.href} class="nav-link">
          {item.name}
        </a>
      {/each}
    </div>

    <!-- Mobile Toggle Button -->
    <div class="md:hidden">
      <button
        class="menu-toggle"
        on:click={toggleMenu}
        aria-label="Toggle menu"
      >
        {#if isMenuOpen}
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        {:else}
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16m-7 6h7"
            />
          </svg>
        {/if}
      </button>
    </div>
  </div>

  <!-- Mobile Menu -->
  {#if isMenuOpen}
    <div class="mobile-menu md:hidden">
      {#each navItems as item}
        <a
          href={item.href}
          class="nav-link block py-3 px-6"
          on:click={() => (isMenuOpen = false)}
        >
          {item.name}
        </a>
      {/each}
    </div>
  {/if}
</nav>

<main class="pt-16">
  <slot />
</main>

<!-- Footer -->
<footer class="site-footer">
  <div class="footer-content">
    <p class="footer-text">
      © 2026 Jayvee. Built and Designed with <span class="highlighted-text"
        >♥</span
      > using SvelteKit hosted on GitHub Pages.
    </p>
  </div>
</footer>
