<style>
        :root {
            --glass-bg: rgba(255, 255, 255, 0.1);
            --glass-border: rgba(255, 255, 255, 0.2);
            --accent-blue: #3b82f6;
            --accent-red: #e11d48;
            --accent-green: #10b981;
        }

        body { margin: 0; background: #0f172a; font-family: 'Segoe UI', sans-serif; }

        /* Floating Launcher - Left Middle */
        #floating-launcher {
            position: fixed;
            left: 0;
            top: 50%;
            transform: translateY(-50%);
            z-index: 10001;
            display: flex;
            flex-direction: column;
            gap: 12px;
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(12px);
            padding: 15px 10px;
            border-radius: 0 20px 20px 0;
            border: 1px solid var(--glass-border);
            border-left: none;
            box-shadow: 5px 0 20px rgba(0,0,0,0.4);
        }

        .nav-icon {
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            color: white;
            font-size: 1.3rem;
            border-radius: 12px;
            transition: all 0.3s ease;
            background: var(--glass-bg);
        }

        .nav-icon:hover {
            background: var(--accent-blue);
            transform: translateX(5px);
        }

        .pulse { animation: heartbeat 1.5s infinite; }
        @keyframes heartbeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Overlay Styling */
        #overlay-container {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            z-index: 10002;
            background: #000;
        }

        .overlay-header {
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10003;
            display: flex;
            gap: 20px;
            width: 900%;
            justify-content: center;
        }

        .btn-ctrl {
            padding: 10px 18px;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border: 1px solid var(--glass-border);
            color: white;
            border-radius: 30px;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 400;
            transition: 0.3s;
        }

        .btn-ctrl:hover { background: var(--accent-blue); }
        .btn-close:hover { background: var(--accent-red); }
        .btn-auth { background: rgba(59, 130, 246, 0.2); border-color: var(--accent-blue); }
        .btn-auth.disabled { background: var(--accent-green); cursor: default; }

        iframe { width: 100%; height: 100%; border: none; }
    </style>



    <div id="floating-launcher">
        <div class="nav-icon pulse" onclick="toggleOverlay()" title="Open">❯</div>
        <div class="nav-icon" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">↑</div>
        <div class="nav-icon" onclick="window.scrollTo({top: document.body.scrollHeight, behavior: 'smooth'})">↓</div>
    </div>

    <div id="overlay-container">
        <div class="overlay-header">
            <button class="btn-ctrl btn-close" onclick="toggleOverlay()"> [X]</button>
            <button id="auth-btn" class="btn-ctrl btn-auth" onclick="handleAuth()">Sign in </button>
            <button class="btn-ctrl" onclick="toggleFullScreen()"> ⛶</button>
        </div>
        <iframe id="main-frame" src="https://debeatzgh.wordpress.com/"></iframe>
    </div>

<script>
    const overlay = document.getElementById('overlay-container');
    const authBtn = document.getElementById('auth-btn');
    let autoPopupInterval;

    function toggleOverlay() {
        overlay.style.display = (overlay.style.display === 'block') ? 'none' : 'block';
    }

    function toggleFullScreen() {
        if (!document.fullscreenElement) {
            overlay.requestFullscreen();
        } else {
            document.exitFullscreen();
        }
    }

    function runAutoPopup() {
        // Skip if user came from the target URL
        if (document.referrer.includes("debeatzgh1.github.io/firebase-front-end-components")) {
            console.log("Referrer match - Auto-popup suppressed.");
            return;
        }

        if (overlay.style.display !== 'block') {
            toggleOverlay();
        }
    }

    function handleAuth() {
        // Stop the loop
        clearInterval(autoPopupInterval);
        
        // Update Button Style
        authBtn.innerText = "Deactivated ";
        authBtn.classList.add('disabled');
        authBtn.onclick = null; // Disable further clicks
        
        console.log("User 'Authenticated' - Loop stopped.");
    }

    // Start the 5-second loop
    autoPopupInterval = setInterval(runAutoPopup, 6000);

    // Initial trigger
    window.onload = () => setTimeout(runAutoPopup, 1000);
</script>

<html lang="en-GB">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Creators Hub — AI tools, side hustles, digital growth resources, and creator guides.">
  <title>Creators Hub — AI Tools, Side Hustles & Digital Growth</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: "#0F2A44",
            secondary: "#1E88E5",
            accent: "#00C2A8",
            highlight: "#6C63FF",
            bg: "#F8FAFC"
          },
          fontFamily: {
            heading: ["Poppins", "sans-serif"],
            body: ["Inter", "sans-serif"]
          }
        }
      }
    };
  </script>

  <style>
    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.1); }
    }

    .animate-heartbeat {
      animation: heartbeat 1.5s infinite;
    }

    .glass-header {
      background: rgba(15, 42, 68, 0.85);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .no-scroll {
      overflow: hidden;
    }

    .dbz-banner {
      position: fixed;
      left: 60%;
      bottom: 12px;
      z-index: 90;
      width: calc(90% - 24px);
      max-width: 760px;
      height: 34px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 12px 0 16px;
      transform: translateX(-50%);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 999px;
      background: linear-gradient(90deg, #111827, #1f2937);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.18);
      color: #fff;
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .dbz-banner-content {
      display: flex;
      min-width: 0;
      align-items: center;
      gap: 10px;
      overflow: hidden;
      white-space: nowrap;
    }

    .dbz-badge {
      flex-shrink: 0;
      padding: 2px 7px;
      border-radius: 999px;
      background: #10b981;
      color: #064e3b;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.5px;
    }

    .dbz-text {
      min-width: 0;
      margin: 0;
      overflow: hidden;
      color: #f3f4f6;
      font-size: 13px;
      text-overflow: ellipsis;
    }

    .dbz-cta-btn {
      flex-shrink: 0;
      padding: 5px 12px;
      border-radius: 999px;
      background: #fff;
      color: #111827;
      text-decoration: none;
      font-size: 12px;
      font-weight: 700;
      transition: background 0.2s ease, transform 0.15s ease;
    }

    .dbz-cta-btn:hover {
      transform: scale(1.03);
      background: #10b981;
      color: #fff;
    }

    .dbz-close {
      flex-shrink: 0;
      border: none;
      padding: 0 4px 0 8px;
      background: transparent;
      color: #9ca3af;
      font-size: 18px;
      line-height: 1;
      cursor: pointer;
    }

    .dbz-close:hover {
      color: #fff;
    }

    @media (max-width: 600px) {
      .dbz-banner {
        left: 50%;
        bottom: 8px;
        height: 30px;
        padding: 0 10px 0 12px;
      }

      .dbz-text {
        font-size: 12px;
      }

      .dbz-badge {
        display: none;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .animate-heartbeat {
        animation: none;
      }
    }
  </style>
</head>

<body class="bg-bg font-body text-gray-800 transition-colors duration-300">

  <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/80 shadow-sm backdrop-blur-md">
    <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4">
      <button type="button" data-frame-url="https://debeatzgh1.github.io/--/"
        class="font-heading text-2xl font-bold text-primary transition hover:text-secondary">
        Website
      </button>

      <nav class="hidden gap-8 font-medium md:flex" aria-label="Main navigation">
        <button type="button" data-frame-url="https://debeatzgh1.github.io/Home-/"
          class="transition hover:text-secondary">Home</button>
        <button type="button" data-frame-url="https://mybrandsonline.blogspot.com/"
          class="transition hover:text-secondary">Products</button>
        <button type="button" data-frame-url="https://digimartgh.blogspot.com/"
          class="transition hover:text-secondary">Side Hustle</button>
        <button type="button" data-frame-url="https://msha.ke/debeatzgh"
          class="transition hover:text-secondary">Hub</button>
      </nav>

      <button type="button" data-frame-url="https://msha.ke/debeatzgh"
        class="rounded-xl bg-secondary px-5 py-2 text-white shadow-lg transition-all hover:scale-105 hover:bg-primary active:scale-95">
        Open Hub
      </button>
    </div>
  </header>

  <main>
    <section class="mx-auto grid max-w-7xl items-center gap-12 px-4 py-16 md:grid-cols-2">
      <div>
        <h1 class="font-heading text-4xl font-bold leading-tight text-primary md:text-5xl">
          Build smart income funnels with
          <span class="text-secondary">AI tools</span> and smart side hustles
        </h1>
        <p class="mt-6 text-lg text-gray-600">
          Premium AI tools, blogging guides, and digital products — curated to help you scale your online presence.
        </p>
        <div class="mt-8 flex flex-wrap gap-4">
          <button type="button" data-frame-url="https://mybrandsonline.blogspot.com/"
            class="rounded-xl bg-secondary px-8 py-3 text-white shadow-md transition hover:scale-105">
            View Products
          </button>
          <button type="button" data-frame-url="https://debeatzgh1.blogspot.com/"
            class="rounded-xl border-2 border-secondary px-8 py-3 font-bold text-secondary transition hover:bg-secondary hover:text-white">
            Get the Guides
          </button>
        </div>
      </div>

      <button type="button" data-frame-url="https://debeatzgh2.blogspot.com/"
        class="group relative cursor-pointer rounded-2xl text-left"
        aria-label="Open featured content">
        <div class="absolute -inset-1 rounded-2xl bg-gradient-to-r from-secondary to-accent opacity-25 blur transition duration-1000 group-hover:opacity-50"></div>
        <div class="relative overflow-hidden rounded-xl bg-white shadow-xl">
          <img
            src="https://images.unsplash.com/photo-1674027444485-cec3da58eef4"
            alt="Digital creator workspace"
            class="h-full w-full object-cover transition duration-500 group-hover:scale-105">
        </div>
      </button>
    </section>

    <section class="bg-white py-16">
      <div class="mx-auto max-w-7xl px-4">
        <div class="grid gap-8 md:grid-cols-3">

          <button type="button" data-frame-url="https://debeatzgh.wordpress.com/"
            class="cursor-pointer rounded-2xl border border-gray-100 p-8 text-left shadow-sm transition-all hover:-translate-y-2 hover:shadow-xl">
            <span class="rounded-lg bg-accent/10 px-3 py-1 text-xs font-bold text-accent">MAIN HUB</span>
            <h2 class="mt-4 font-heading text-xl font-bold">Central Link Hub</h2>
            <p class="mt-2 text-sm text-gray-600">Every tool and platform you need, consolidated in one place.</p>
          </button>

          <button type="button" data-frame-url="https://debeatzgh1.github.io/--/"
            class="cursor-pointer rounded-2xl border border-gray-100 p-8 text-left shadow-sm transition-all hover:-translate-y-2 hover:shadow-xl">
            <span class="rounded-lg bg-highlight/10 px-3 py-1 text-xs font-bold text-highlight">RESOURCES</span>
            <h2 class="mt-4 font-heading text-xl font-bold">Digital Tools</h2>
            <p class="mt-2 text-sm text-gray-600">Access exclusive AI prompts and digital asset libraries.</p>
          </button>

          <button type="button" data-frame-url="https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/"
            class="cursor-pointer rounded-2xl border border-gray-100 p-8 text-left shadow-sm transition-all hover:-translate-y-2 hover:shadow-xl">
            <span class="rounded-lg bg-secondary/10 px-3 py-1 text-xs font-bold text-secondary">STRATEGY</span>
            <h2 class="mt-4 font-heading text-xl font-bold">Side Hustle Guide</h2>
            <p class="mt-2 text-sm text-gray-600">Step-by-step blueprints for launching your digital business.</p>
          </button>

        </div>
      </div>
    </section>
  </main>

  <button type="button" data-frame-url="https://debeatzgh.wordpress.com/dkonsult/"
    class="fixed bottom-6 left-6 z-40 flex h-14 w-14 items-center justify-center rounded-full bg-accent text-2xl text-white shadow-2xl transition active:scale-95 animate-heartbeat hover:scale-110"
    aria-label="Open consultation">
    ❯
  </button>

  <div id="iframeOverlay"
    class="fixed inset-0 z-[100] hidden bg-primary/95 backdrop-blur-md"
    role="dialog"
    aria-modal="true"
    aria-label="Embedded site viewer">

    <div class="absolute inset-2 flex flex-col overflow-hidden rounded-2xl border border-white/10 bg-white shadow-2xl md:inset-6">

      <div class="glass-header flex items-center justify-between px-4 py-3 text-white">
        <div class="flex items-center gap-4">
          <button type="button" id="frameBackBtn"
            class="rounded px-2 py-1 transition hover:text-accent"
            aria-label="Navigate back">⟵</button>
          <button type="button" id="frameForwardBtn"
            class="rounded px-2 py-1 transition hover:text-accent"
            aria-label="Navigate forward">⟶</button>
        </div>

        <div class="flex items-center gap-3">
          <button type="button" id="fullscreenBtn"
            class="text-xl transition hover:text-accent"
            aria-label="Toggle fullscreen">⛶</button>
          <button type="button" id="closeBtn"
            class="rounded-full bg-red-500/20 px-4 py-1 text-sm font-bold text-red-400 transition duration-300 hover:bg-red-500 hover:text-white">
            Close
          </button>
        </div>
      </div>

      <iframe id="contentFrame"
        class="w-full flex-1 bg-white"
        title="Debeatzgh Content"
        referrerpolicy="strict-origin-when-cross-origin"></iframe>
    </div>
  </div>

  <!-- Debeatzgh Slim Floating Bottom Banner -->
  <div id="debeatzgh-floating-banner"
    class="dbz-banner"
    role="region"
    aria-label="Debeatzgh announcement">
    <div class="dbz-banner-content">
      <span class="dbz-badge">NEW</span>
      <p class="dbz-text">
        <strong>Hi Dev:</strong> Build faster with open-source Firebase Front-End Components.
      </p>
      <a
        href="https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/"
        target="_blank"
        rel="noopener noreferrer"
        class="dbz-cta-btn">
        View →
      </a>
    </div>
    <button id="dbz-close-btn"
      class="dbz-close"
      type="button"
      aria-label="Close banner">
      &times;
    </button>
  </div>

  <script>
    const frame = document.getElementById("contentFrame");
    const overlay = document.getElementById("iframeOverlay");
    const closeBtn = document.getElementById("closeBtn");
    const frameBackBtn = document.getElementById("frameBackBtn");
    const frameForwardBtn = document.getElementById("frameForwardBtn");
    const fullscreenBtn = document.getElementById("fullscreenBtn");
    const banner = document.getElementById("debeatzgh-floating-banner");
    const bannerCloseBtn = document.getElementById("dbz-close-btn");

    let previousFocus = null;

    function openFrame(url) {
      if (!url) return;

      previousFocus = document.activeElement;
      frame.src = url;
      overlay.classList.remove("hidden");
      document.body.classList.add("no-scroll");
      closeBtn.focus();
    }

    function closeFrame() {
      overlay.classList.add("hidden");
      document.body.classList.remove("no-scroll");
      frame.src = "about:blank";

      if (previousFocus) {
        previousFocus.focus();
      }
    }

    document.querySelectorAll("[data-frame-url]").forEach((button) => {
      button.addEventListener("click", () => {
        openFrame(button.dataset.frameUrl);
      });
    });

    closeBtn.addEventListener("click", closeFrame);

    frameBackBtn.addEventListener("click", () => {
      try {
        frame.contentWindow.history.back();
      } catch (error) {
        console.warn("Browser history is unavailable for this embedded page.");
      }
    });

    frameForwardBtn.addEventListener("click", () => {
      try {
        frame.contentWindow.history.forward();
      } catch (error) {
        console.warn("Browser history is unavailable for this embedded page.");
      }
    });

    fullscreenBtn.addEventListener("click", async () => {
      const viewer = overlay.querySelector(":scope > div");

      try {
        if (!document.fullscreenElement) {
          await viewer.requestFullscreen();
        } else {
          await document.exitFullscreen();
        }
      } catch (error) {
        console.warn("Fullscreen mode is unavailable.");
      }
    });

    document.addEventListener("keydown", (event) => {
      if (event.key === "Escape" && !overlay.classList.contains("hidden")) {
        closeFrame();
      }
    });

    bannerCloseBtn.addEventListener("click", () => {
      banner.style.opacity = "0";
      banner.style.transform = "translate(-50%, -16px)";
      window.setTimeout(() => banner.remove(), 250);
    });
  </script>

</body>
</html>
