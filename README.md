<style>
        :root {
            --gh-bg: #0d1117;
            --gh-border: #30363d;
            --hustle-accent: #238636;
            --text-gray: #8b949e;
        }

        /* 1. Slim Top Overlay Banner */
        .mini-hustle-card {
            position: fixed;
            top: 10px; /* Positioned at the top */
            left: 50%;
            transform: translateX(-50%);
            width: 90%;
            max-width: 450px; /* Narrower for a cleaner look */
            background: var(--gh-bg);
            border: 1px solid var(--gh-border);
            border-radius: 8px; /* Slightly sharper professional corners */
            padding: 10px 15px;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(0,0,0,0.6);
            z-index: 1000;
            overflow: hidden;
            display: flex;
            align-items: center;
            gap: 12px;
            animation: borderPulse 4s infinite;
        }

        @keyframes borderPulse {
            0% { border-color: var(--gh-border); }
            50% { border-color: var(--hustle-accent); box-shadow: 0 0 10px rgba(35, 134, 54, 0.2); }
            100% { border-color: var(--gh-border); }
        }

        /* 2. Compact Auto-Slide Content */
        .slide-container {
            flex-grow: 1;
        }

        .slide-text {
            display: none;
            font-size: 0.8rem; /* Smaller font for top overlay */
            line-height: 1.2;
            color: white;
            animation: fadeSlide 0.5s ease;
        }

        .slide-text.active { display: block; }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(-5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hustle-tag {
            background: var(--hustle-accent);
            color: white;
            font-size: 0.65rem;
            font-weight: bold;
            padding: 2px 6px;
            border-radius: 4px;
            text-transform: uppercase;
            white-space: nowrap;
        }

        /* 3. Full-Screen Iframe Overlay */
        #iframe-overlay {
            position: fixed;
            top: 0; left: 0; 
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.9);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            backdrop-filter: blur(8px);
        }

        .iframe-container {
            width: 95%; /* Wider for GitHub Page tools */
            max-width: 1200px;
            height: 90vh;
            background: #ffffff;
            border-radius: 12px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0,0,0,0.5);
        }

        .close-iframe {
            position: absolute;
            top: 10px;
            right: 15px;
            background: #f85149;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            z-index: 10001;
            font-weight: bold;
            font-size: 0.8rem;
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
    </style>



    <div class="mini-hustle-card" onclick="openHustleKit()">
        <span class="hustle-tag">NEW</span>
        
        <div class="slide-container">
            <div class="slide-text active">
                <strong>Side Hustle Tools:</strong> Launch your digital business today.
            </div>
            
            <div class="slide-text">
                <strong>Entrepreneur Ideas:</strong> Thrive in the digital economy.
            </div>

            <div class="slide-text">
                <strong>One-Stop Place:</strong> Everything you need online with AI Assistant Bot 
            </div>
        </div>

        <span style="color: var(--text-gray); font-size: 1rem;">›</span>
    </div>

    <div id="iframe-overlay" onclick="closeHustleKit(event)">
        <div class="iframe-container" onclick="event.stopPropagation()">
            <button class="close-iframe" onclick="closeHustleKit(event)">CLOSE [X]</button>
            <iframe src="https://2552d2e468c045deb8150f6717b1a0e6.elf.site" title="Side Hustle Starter Kit"></iframe>
        </div>
    </div>

    <script>
        // Auto-Slide Logic
        let currentSlide = 0;
        const slides = document.querySelectorAll('.slide-text');
        
        function rotateSlides() {
            slides[currentSlide].classList.remove('active');
            currentSlide = (currentSlide + 1) % slides.length;
            slides[currentSlide].classList.add('active');
        }

        setInterval(rotateSlides, 3500); 

        // Iframe Open/Close Logic
        function openHustleKit() {
            document.getElementById('iframe-overlay').style.display = 'flex';
            document.body.style.overflow = 'hidden'; // Prevent background scroll
        }

        function closeHustleKit(event) {
            document.getElementById('iframe-overlay').style.display = 'none';
            document.body.style.overflow = 'auto'; // Restore scroll
        }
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
