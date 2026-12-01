<script lang="ts">
  export let id: string;
</script>

{#if id === "html"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#E34F26" d="M3 2l1.6 18.2L12 22l7.4-1.8L21 2H3z" />
    <path fill="#EF652A" d="M12 3.5v17l6-1.5L19.3 3.5H12z" />
    <path
      fill="#FFFFFF"
      d="M12 10.2H8.6l-.2-2.3H12V5.7H6.2l.6 6.7H12v-2.2zm0 5.7l-2.6-.7-.2-1.9H7l.3 3.6 4.7 1.3v-2.3z"
    />
    <path
      fill="#EBEBEB"
      d="M12 10.2v2.2h3.1l-.3 3.1-2.8.8v2.3l4.7-1.3.6-7.1H12zm0-4.5v2.2h5.6l.2-2.2H12z"
    />
  </svg>
{:else if id === "css"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#1572B6" d="M3 2l1.6 18.2L12 22l7.4-1.8L21 2H3z" />
    <path fill="#33A9DC" d="M12 3.5v17l6-1.5L19.3 3.5H12z" />
    <path
      fill="#FFFFFF"
      d="M12 10.2H7.6l.2 2.2H12v-2.2zm0-4.5H6.2l.2 2.2H12V5.7zm0 10.2l-2.6-.7-.2-1.9H7l.3 3.6 4.7 1.3v-2.3z"
    />
    <path
      fill="#EBEBEB"
      d="M12 10.2v2.2h3.1l-.3 3.1-2.8.8v2.3l4.7-1.3.8-9.3H12v2.2z"
    />
  </svg>
{:else if id === "js"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="3" fill="#F7DF1E" />
    <path
      fill="#111827"
      d="M13.2 17.6c.4.7.9 1.2 1.8 1.2.8 0 1.3-.4 1.3-.9 0-.6-.5-.9-1.4-1.3l-.5-.2c-1.4-.6-2.3-1.3-2.3-2.9 0-1.4 1.1-2.5 2.8-2.5 1.2 0 2.1.4 2.7 1.5l-1.5 1c-.3-.6-.7-.8-1.2-.8-.6 0-.9.3-.9.8 0 .6.4.8 1.2 1.2l.5.2c1.6.7 2.5 1.4 2.5 3 0 1.7-1.3 2.7-3.1 2.7-1.7 0-2.9-.8-3.4-1.9l1.5-.9zm-6.1.2c.3.5.6.9 1.2.9.6 0 1-.2 1-1.2v-6.3h1.9v6.4c0 1.9-1.1 2.8-2.8 2.8-1.5 0-2.4-.8-2.8-1.7l1.5-.9z"
    />
  </svg>
{:else if id === "react"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <circle cx="12" cy="12" r="2.1" fill="#61DAFB" />
    <g fill="none" stroke="#61DAFB" stroke-width="1.3">
      <ellipse cx="12" cy="12" rx="9.5" ry="3.8" />
      <ellipse cx="12" cy="12" rx="9.5" ry="3.8" transform="rotate(60 12 12)" />
      <ellipse cx="12" cy="12" rx="9.5" ry="3.8" transform="rotate(120 12 12)" />
    </g>
  </svg>
{:else if id === "svelte"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path
      fill="#FF3E00"
      d="M19.3 5.2c-1.6-2.3-4.8-3-7.2-1.5L7.9 6.3c-1.6 1-2.5 2.8-2.3 4.7.1.8.4 1.5.9 2.1-.3.5-.6 1.1-.7 1.7-.2 1.9.7 3.7 2.3 4.7 1.6 1 3.7 1 5.3 0l4.2-2.6c1.6-1 2.5-2.8 2.3-4.7-.1-.8-.4-1.5-.9-2.1.3-.5.6-1.1.7-1.7.2-1.2 0-2.3-.4-3.2z"
    />
    <path
      fill="#FFFFFF"
      d="M10.7 18.6c-1.3.4-2.8-.1-3.6-1.2-.5-.7-.7-1.5-.5-2.3.1-.3.2-.5.3-.7l.2-.3.3.2c.6.5 1.3.8 2.1 1l.2.1v.2c0 .3.1.6.3.8.3.4.9.6 1.4.4.1 0 .2-.1.3-.1l4.2-2.6c.4-.2.6-.6.7-1.1 0-.4-.1-.8-.3-1.1-.3-.4-.9-.6-1.4-.4-.1 0-.2.1-.3.1l-1.6 1c-.4.3-.9.5-1.4.6-1.3.4-2.8-.1-3.6-1.2-.5-.7-.7-1.5-.5-2.3.2-.8.7-1.5 1.4-2l4.2-2.6c.4-.3.9-.5 1.4-.6 1.3-.4 2.8.1 3.6 1.2.5.7.7 1.5.5 2.3-.1.3-.2.5-.3.7l-.2.3-.3-.2c-.6-.5-1.3-.8-2.1-1l-.2-.1v-.2c0-.3-.1-.6-.3-.8-.3-.4-.9-.6-1.4-.4-.1 0-.2.1-.3.1L8.9 8.7c-.4.2-.6.6-.7 1.1 0 .4.1.8.3 1.1.3.4.9.6 1.4.4.1 0 .2-.1.3-.1l1.6-1c.4-.3.9-.5 1.4-.6 1.3-.4 2.8.1 3.6 1.2.5.7.7 1.5.5 2.3-.2.8-.7 1.5-1.4 2l-4.2 2.6c-.4.3-.9.5-1.4.6z"
    />
  </svg>
{:else if id === "angular"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#DD0031" d="M12 2L3 5.2l1.4 11.9L12 22l7.6-4.9L21 5.2 12 2z" />
    <path fill="#C3002F" d="M12 2v20l7.6-4.9L21 5.2 12 2z" />
    <path
      fill="#FFFFFF"
      d="M12 5.2L6.6 17.3h2l1.1-2.7h4.6l1.1 2.7h2L12 5.2zm1.5 7.6h-3l1.5-3.6 1.5 3.6z"
    />
  </svg>
{:else if id === "php"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <ellipse cx="12" cy="12" rx="10.5" ry="6" fill="#777BB4" />
    <text
      x="12"
      y="14.2"
      text-anchor="middle"
      fill="#FFFFFF"
      font-family="Arial, sans-serif"
      font-weight="800"
      font-style="italic"
      font-size="7.2"
    >php</text>
  </svg>
{:else if id === "tailwind"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path
      fill="#06B6D4"
      d="M12 6c-2.7 0-4.3 1.3-5 4 1-1.3 2.2-1.8 3.5-1.5.8.2 1.3.7 1.9 1.3 1 1 2.1 2.2 4.6 2.2 2.7 0 4.3-1.3 5-4-1 1.3-2.2 1.8-3.5 1.5-.8-.2-1.3-.7-1.9-1.3C15.6 7.2 14.5 6 12 6zM7 12c-2.7 0-4.3 1.3-5 4 1-1.3 2.2-1.8 3.5-1.5.8.2 1.3.7 1.9 1.3 1 1 2.1 2.2 4.6 2.2 2.7 0 4.3-1.3 5-4-1 1.3-2.2 1.8-3.5 1.5-.8-.2-1.3-.7-1.9-1.3C10.6 13.2 9.5 12 7 12z"
    />
  </svg>
{:else if id === "bootstrap"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="18" x="2" y="3" rx="4" fill="#7952B3" />
    <path
      fill="#FFFFFF"
      d="M9 7h3.8c1.7 0 2.8.8 2.8 2.2 0 1-.6 1.7-1.5 2v.1c1.2.2 1.9 1 1.9 2.2 0 1.6-1.2 2.5-3.1 2.5H9V7zm2 3.7h1.6c.8 0 1.3-.4 1.3-1.1 0-.7-.5-1.1-1.3-1.1H11v2.2zm0 3.8h1.8c.9 0 1.5-.4 1.5-1.2 0-.8-.6-1.2-1.5-1.2H11v2.4z"
    />
  </svg>
{:else if id === "vite"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <defs>
      <linearGradient id="vite-grad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#41D1FF" />
        <stop offset="100%" stop-color="#BD34FE" />
      </linearGradient>
      <linearGradient id="vite-bolt" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#FFEA83" />
        <stop offset="100%" stop-color="#FFA800" />
      </linearGradient>
    </defs>
    <path fill="url(#vite-grad)" d="M21.5 4.8L12.5 21a.6.6 0 0 1-1 0L2.5 4.8a.6.6 0 0 1 .6-.9l8.9 1.6a.6.6 0 0 0 .2 0l8.7-1.6a.6.6 0 0 1 .6.9z" />
    <path fill="url(#vite-bolt)" d="M16.2 2.5L10.3 3.7a.3.3 0 0 0-.2.3l-.4 6.2a.3.3 0 0 0 .4.3l1.6-.4c.2 0 .3.1.3.3l-.5 2.4c0 .2.1.3.3.3l1-.3c.2 0 .3.1.3.3l-.8 3.8c0 .2.2.3.4.1l4.8-9.5c.1-.2-.1-.4-.3-.3l-1.7.3c-.2 0-.3-.1-.3-.3l1.2-4.1c.1-.2-.1-.4-.3-.3z" />
  </svg>
{:else if id === "figma"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#F24E1E" d="M8.5 2A3.5 3.5 0 0 0 5 5.5 3.5 3.5 0 0 0 8.5 9H12V2H8.5z" />
    <path fill="#FF7262" d="M12 2v7h3.5a3.5 3.5 0 1 0 0-7H12z" />
    <path fill="#A259FF" d="M5 12.5A3.5 3.5 0 0 1 8.5 9H12v7H8.5A3.5 3.5 0 0 1 5 12.5z" />
    <path fill="#1ABCFE" d="M19 12.5a3.5 3.5 0 1 1-7 0 3.5 3.5 0 0 1 7 0z" />
    <path fill="#0ACF83" d="M5 19.5A3.5 3.5 0 0 1 8.5 16H12v3.5a3.5 3.5 0 1 1-7 0z" />
  </svg>
{:else if id === "canva"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <defs>
      <linearGradient id="canva-grad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#00C4CC" />
        <stop offset="100%" stop-color="#7D2AE8" />
      </linearGradient>
    </defs>
    <circle cx="12" cy="12" r="10" fill="url(#canva-grad)" />
    <path
      fill="#FFFFFF"
      d="M15.4 14.3c-.5 1.3-1.7 2.4-3.3 2.4-2.1 0-3.6-1.7-3.6-4.2 0-2.7 1.8-5.1 4.2-5.1 1.4 0 2.4.8 2.4 1.9 0 .8-.5 1.3-1.1 1.3-.5 0-.8-.3-.8-.7 0-.4.3-.6.3-.9 0-.3-.3-.6-.9-.6-1.3 0-2.4 1.8-2.4 3.9 0 1.8.9 2.9 2.1 2.9 1.1 0 1.9-.7 2.3-1.6.2-.4.7-.4.8.7z"
    />
  </svg>
{:else if id === "photoshop"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="4" fill="#001E36" stroke="#31A8FF" stroke-width="1.2" />
    <text
      x="12"
      y="15.2"
      text-anchor="middle"
      fill="#31A8FF"
      font-family="Arial, sans-serif"
      font-weight="800"
      font-size="9.5"
    >Ps</text>
  </svg>
{:else if id === "github"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path
      fill="#FFFFFF"
      d="M12 2C6.48 2 2 6.58 2 12.23c0 4.52 2.87 8.35 6.84 9.7.5.1.68-.22.68-.49 0-.24-.01-1.05-.01-1.91-2.78.62-3.37-1.21-3.37-1.21-.46-1.18-1.11-1.5-1.11-1.5-.91-.63.07-.62.07-.62 1 .07 1.53 1.06 1.53 1.06.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.06 0-1.12.39-2.03 1.03-2.75-.1-.26-.45-1.3.1-2.71 0 0 .84-.27 2.75 1.05a9.4 9.4 0 0 1 5 0c1.91-1.32 2.75-1.05 2.75-1.05.55 1.41.2 2.45.1 2.71.64.72 1.03 1.63 1.03 2.75 0 3.93-2.34 4.8-4.57 5.05.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.81 0 .27.18.6.69.49A10.22 10.22 0 0 0 22 12.23C22 6.58 17.52 2 12 2z"
    />
  </svg>
{:else if id === "visualstudio"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#5C2D91" d="M17.5 2L9 10.2 4.5 6.8 2.5 8v8l2 1.2L9 13.8l8.5 8.2 4-1.8V3.8L17.5 2z" />
    <path fill="#8661C5" d="M17.5 2v20l4-1.8V3.8L17.5 2z" />
    <path fill="#B4A0FF" d="M17.5 7.2L11.5 12l6 4.8V7.2z" />
  </svg>
{:else if id === "antigravity"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <defs>
      <linearGradient id="ag-grad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#93C5FD" />
        <stop offset="100%" stop-color="#3B82F6" />
      </linearGradient>
    </defs>
    <path
      fill="url(#ag-grad)"
      d="M12 2.5L4 20.5h3.3l1.7-4h6l1.7 4H20L12 2.5zm0 6.2l2.1 5.1H9.9L12 8.7z"
    />
    <ellipse
      cx="12"
      cy="14.5"
      rx="9.5"
      ry="2.6"
      fill="none"
      stroke="#60A5FA"
      stroke-width="1.2"
      transform="rotate(-12 12 14.5)"
    />
  </svg>
{:else if id === "vercel"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <path fill="#FFFFFF" d="M12 3L22 20H2L12 3z" />
  </svg>
{:else if id === "appwrite"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="4" fill="#FD366E" />
    <path
      fill="#FFFFFF"
      d="M12 6.2L6.8 17.5h2.4l1-2.3h3.6l1 2.3h2.4L12 6.2zm-1 7l1-2.5 1 2.5h-2z"
    />
  </svg>
{:else if id === "capcut"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="5" fill="#111827" stroke="rgba(255,255,255,0.25)" stroke-width="1.2" />
    <path
      fill="#FFFFFF"
      d="M6.5 8.5l8 4-8 4v-2l4.2-2-4.2-2v-2zm11 0v2l-4.2 2 4.2 2v2l-8-4 8-4z"
    />
  </svg>
{:else if id === "googleflow"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <defs>
      <linearGradient id="gflow-grad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#4285F4" />
        <stop offset="45%" stop-color="#34A853" />
        <stop offset="75%" stop-color="#FBBC05" />
        <stop offset="100%" stop-color="#EA4335" />
      </linearGradient>
    </defs>
    <path
      fill="url(#gflow-grad)"
      d="M4 15.5c2.2-4.5 5-7 8-7 2.5 0 3.8 1.8 5.8 1.8 1.2 0 2.2-.6 3.2-1.8-.8 3.6-3.2 6-6.2 6-2.4 0-3.6-1.8-5.6-1.8-1.6 0-3.2 1-5.2 2.8z"
    />
    <circle cx="17.5" cy="6.5" r="2" fill="#4285F4" />
  </svg>
{:else if id === "higgsfield"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="4" fill="#18181B" stroke="rgba(255,255,255,0.22)" stroke-width="1.2" />
    <path
      fill="#FFFFFF"
      d="M7 6.5h2.5v4.3h5V6.5H17v11h-2.5v-4.5h-5v4.5H7v-11z"
    />
  </svg>
{:else if id === "elevenlabs"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <rect width="20" height="20" x="2" y="2" rx="4" fill="#111827" stroke="rgba(255,255,255,0.25)" stroke-width="1.2" />
    <rect x="8.2" y="6.5" width="2.6" height="11" rx="0.6" fill="#FFFFFF" />
    <rect x="13.2" y="6.5" width="2.6" height="11" rx="0.6" fill="#FFFFFF" />
  </svg>
{:else if id === "ai"}
  <svg viewBox="0 0 24 24" class="skill-svg" aria-hidden="true">
    <defs>
      <linearGradient id="ai-grad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#93C5FD" />
        <stop offset="100%" stop-color="#3B82F6" />
      </linearGradient>
    </defs>
    <path
      fill="url(#ai-grad)"
      d="M10.5 3l1.7 4.8L17 9.5l-4.8 1.7-1.7 4.8-1.7-4.8L4 9.5l4.8-1.7L10.5 3zM18 14l1 2.5L21.5 17.5 19 18.5 18 21l-1-2.5-2.5-1 2.5-1L18 14z"
    />
  </svg>
{/if}
