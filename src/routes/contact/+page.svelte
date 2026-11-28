<script lang="ts">
  import { onMount } from "svelte";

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

<section class="contact-section">
  <div class="contact-hero">
    <h2 class="contact-title">
      Let's <span class="highlighted-text">Connect</span>
    </h2>
    <p class="contact-description">
      Got a project idea, a question, or just want to say hi? I'd love to hear
      from you. Reach out through any of these platforms!
    </p>
  </div>

  <div class="contact-cards observe-section" id="contact-cards" class:section-visible={visible['contact-cards']}>
    <a href="https://web.facebook.com/zensi.kun" target="_blank" rel="noopener" class="contact-card facebook-card">
      <i class="fab fa-facebook-f contact-card-icon"></i>
      <span class="contact-card-label">Facebook</span>
      <span class="contact-card-hint">Message me</span>
    </a>
    <a href="https://www.tiktok.com/@aezqkmii?lang=en" target="_blank" rel="noopener" class="contact-card tiktok-card">
      <i class="fab fa-tiktok contact-card-icon"></i>
      <span class="contact-card-label">TikTok</span>
      <span class="contact-card-hint">Follow me</span>
    </a>
    <a href="https://open.spotify.com/user/31wzb3kcqmzqvnvfu3ulnjjelcpi" target="_blank" rel="noopener" class="contact-card spotify-card">
      <i class="fab fa-spotify contact-card-icon"></i>
      <span class="contact-card-label">Spotify</span>
      <span class="contact-card-hint">Listen along</span>
    </a>
    <a href="https://discord.com/users/511762466271920131" target="_blank" rel="noopener" class="contact-card discord-card">
      <i class="fab fa-discord contact-card-icon"></i>
      <span class="contact-card-label">Discord</span>
      <span class="contact-card-hint">Chat with me</span>
    </a>
  </div>

  <div class="contact-direct observe-section" id="contact-direct" class:section-visible={visible['contact-direct']}>
    <div class="direct-item">
      <i class="fas fa-phone direct-icon"></i>
      <div>
        <span class="direct-label">Phone</span>
        <a href="tel:09511186442" class="direct-value">09511186442</a>
      </div>
    </div>
    <div class="direct-item">
      <i class="fas fa-envelope direct-icon"></i>
      <div>
        <span class="direct-label">Email</span>
        <a href="mailto:jayveemayor12nj@gmail.com" class="direct-value">jayveemayor12nj@gmail.com</a>
      </div>
    </div>
  </div>
</section>
