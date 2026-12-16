---
layout: page
permalink: /projects/
title: projects
description: Research systems in cooperative perception, roadside infrastructure, and autonomous driving.
nav: true
nav_order: 2
---

<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Projects | Kaleem Nawaz Khan</title>
  <meta name="description" content="Research projects by Kaleem Nawaz Khan in Cooperative Perception, Autonomous Vehicles, Spatial Computing, and Infrastructure-Assisted Sensing." />

  <!-- Google Fonts: Inter & JetBrains Mono (matches clean al-folio / academic portfolio typography) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet" />

  <!-- Font Awesome for crisp academic & UI icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            // Academic accent palette inspired by al-folio & RIT/UCR research themes
            academic: {
              50: '#f0f7ff',
              100: '#e0effe',
              500: '#0284c7',
              600: '#0369a1',
              700: '#075985',
              900: '#0c4a6e',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Custom subtle transitions & scrollbars */
    body {
      font-feature-settings: "cv02", "cv03", "cv04", "cv11";
    }
    .project-card {
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }
    .project-card:hover {
      transform: translateY(-2px);
    }
    /* Custom dashed radar/FOV animation in SVG diagrams */
    @keyframes pulseSlow {
      0%, 100% { opacity: 0.75; }
      50% { opacity: 0.35; }
    }
    .svg-pulse {
      animation: pulseSlow 3.5s infinite ease-in-out;
    }
  </style>
</head>

<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-200 antialiased selection:bg-sky-500/20 selection:text-sky-700 dark:selection:text-sky-300 transition-colors duration-200">

  <!-- ===================================================================== -->
  <!-- TOP NAVIGATION BAR (Matches kaleemnwzkhan.github.io / al-folio style) -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-40 w-full backdrop-blur-md bg-white/85 dark:bg-slate-950/85 border-b border-slate-200/80 dark:border-slate-800/80">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- Site Brand / Name -->
      <a href="https://kaleemnwzkhan.github.io/" class="flex items-center gap-2.5 group">
        <span class="font-semibold text-lg tracking-tight text-slate-900 dark:text-white group-hover:text-sky-600 dark:group-hover:text-sky-400 transition-colors">
          <span class="font-bold">Kaleem</span> Nawaz Khan
        </span>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium">
        <a href="https://kaleemnwzkhan.github.io/" class="text-slate-600 hover:text-sky-600 dark:text-slate-400 dark:hover:text-sky-400 transition-colors">
          About
        </a>
        <a href="https://kaleemnwzkhan.github.io/publications/" class="text-slate-600 hover:text-sky-600 dark:text-slate-400 dark:hover:text-sky-400 transition-colors">
          Publications
        </a>
        <a href="#top" aria-current="page" class="text-sky-600 dark:text-sky-400 font-semibold border-b-2 border-sky-600 dark:border-sky-400 py-5">
          Projects
        </a>
        <a href="https://kaleemnwzkhan.github.io/cv/" class="text-slate-600 hover:text-sky-600 dark:text-slate-400 dark:hover:text-sky-400 transition-colors">
          CV
        </a>

        <!-- Dark/Light Theme Toggle -->
        <button id="theme-toggle" type="button" aria-label="Toggle dark mode"
          class="p-2 rounded-lg text-slate-500 hover:text-slate-900 hover:bg-slate-100 dark:text-slate-400 dark:hover:text-white dark:hover:bg-slate-800 transition-colors">
          <i id="theme-icon" class="fa-solid fa-moon text-base"></i>
        </button>
      </nav>

      <!-- Mobile Menu & Theme Controls -->
      <div class="flex items-center gap-2 md:hidden">
        <button id="theme-toggle-mobile" type="button" aria-label="Toggle dark mode"
          class="p-2.5 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i id="theme-icon-mobile" class="fa-solid fa-moon"></i>
        </button>
        <button id="mobile-menu-btn" type="button" aria-label="Open navigation menu"
          class="p-2.5 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i class="fa-solid fa-bars text-lg"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 py-3 space-y-1">
      <a href="https://kaleemnwzkhan.github.io/" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">About</a>
      <a href="https://kaleemnwzkhan.github.io/publications/" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">Publications</a>
      <a href="#top" class="block px-3 py-2.5 rounded-lg text-sm font-semibold text-sky-600 dark:text-sky-400 bg-sky-50/70 dark:bg-sky-950/40">Projects</a>
      <a href="https://kaleemnwzkhan.github.io/cv/" class="block px-3 py-2.5 rounded-lg text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">CV</a>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT CONTAINER                                                -->
  <!-- ===================================================================== -->
  <main id="top" class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14">

    <!-- Page Header (Inspired by cisl.ucr.edu/research/) -->
    <section class="mb-10">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 border-b border-slate-200 dark:border-slate-800 pb-6">
        <div>
          <p class="text-xs font-mono uppercase tracking-widest text-sky-600 dark:text-sky-400 mb-2">
            Research &amp; Systems Engineering
          </p>
          <h1 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 dark:text-white">
            Research Projects
          </h1>
          <p class="mt-3 text-base sm:text-lg text-slate-600 dark:text-slate-400 max-w-3xl leading-relaxed">
            Building real-time, resilient perception and spatial computing systems that connect autonomous vehicles, roadside infrastructure, and mobile edge devices.
          </p>
        </div>
      </div>

      <!-- Research Thrust Overview Pills + Interactive Filter Controls -->
      <div class="mt-6 flex flex-wrap items-center justify-between gap-4">
        <div id="filter-bar" class="flex flex-wrap items-center gap-2" role="tablist" aria-label="Filter projects by research area">
          <button type="button" data-filter="all"
            class="filter-btn active px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-sky-600 text-white shadow-sm transition-all">
            All Projects <span class="ml-1 opacity-80">(3)</span>
          </button>
          <button type="button" data-filter="cooperative-perception"
            class="filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-400 dark:hover:border-sky-500 transition-all">
            Cooperative Perception
          </button>
          <button type="button" data-filter="infrastructure"
            class="filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-400 dark:hover:border-sky-500 transition-all">
            Infrastructure Systems
          </button>
          <button type="button" data-filter="spatial-ar"
            class="filter-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-900 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-800 hover:border-sky-400 dark:hover:border-sky-500 transition-all">
            Spatial Computing / AR
          </button>
        </div>

        <button id="toggle-guide-btn" type="button"
          class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg text-xs font-mono text-slate-500 dark:text-slate-400 bg-slate-100 dark:bg-slate-900 hover:text-sky-600 dark:hover:text-sky-400 border border-slate-200 dark:border-slate-800 transition-colors">
          <i class="fa-brands fa-github"></i>
          <span>GitHub Pages Integration Guide</span>
        </button>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- COLLAPSIBLE GITHUB PAGES INTEGRATION NOTE                           -->
    <!-- =================================================================== -->
    <section id="integration-guide" class="hidden mb-10 rounded-xl bg-slate-900 text-slate-200 border border-slate-700 p-5 sm:p-6 shadow-lg">
      <div class="flex items-start justify-between gap-4 mb-3">
        <div class="flex items-center gap-2.5">
          <span class="p-2 rounded-lg bg-sky-500/20 text-sky-400">
            <i class="fa-solid fa-code"></i>
          </span>
          <div>
            <h2 class="text-sm sm:text-base font-semibold text-white">How to Integrate into <code class="text-sky-400">kaleemnwzkhan.github.io</code></h2>
            <p class="text-xs text-slate-400">Drop-in setup for Jekyll / al-folio or static GitHub Pages</p>
          </div>
        </div>
        <button id="close-guide-btn" type="button" aria-label="Close integration guide" class="text-slate-400 hover:text-white p-1">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-xs sm:text-sm text-slate-300 leading-relaxed">
        <div class="bg-slate-800/70 rounded-lg p-4 border border-slate-700/70">
          <p class="font-semibold text-white mb-1.5">Option A: Direct Standalone Page (Fastest)</p>
          <ol class="list-decimal list-inside space-y-1 text-slate-300">
            <li>Save this file as <code class="text-sky-300">projects.html</code> (or <code class="text-sky-300">projects/index.html</code>) in the root of <code class="text-sky-300">kaleemnwzkhan.github.io</code>.</li>
            <li>Upload the VCAM preprint PDF to <code class="text-sky-300">assets/pdf/VCAM_26.pdf</code> and link it in the VCAM card.</li>
            <li>Commit and push to GitHub — live immediately at <code class="text-sky-300">kaleemnwzkhan.github.io/projects/</code>.</li>
          </ol>
        </div>
        <div class="bg-slate-800/70 rounded-lg p-4 border border-slate-700/70">
          <p class="font-semibold text-white mb-1.5">Option B: Inside Jekyll <code class="text-sky-300">_pages/projects.md</code></p>
          <ol class="list-decimal list-inside space-y-1 text-slate-300">
            <li>Add YAML frontmatter (<code class="text-sky-300">layout: page</code>, <code class="text-sky-300">permalink: /projects/</code>, <code class="text-sky-300">nav: true</code>) at the top of <code class="text-sky-300">_pages/projects.md</code>.</li>
            <li>Paste the <code class="text-sky-300">&lt;main&gt;...&lt;/main&gt;</code> project cards and script block below the frontmatter.</li>
            <li>Customize the ARC project summary block whenever you're ready.</li>
          </ol>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- RESEARCH PROJECTS LIST (CISL.UCR.EDU/RESEARCH STYLE CARDS)          -->
    <!-- =================================================================== -->
    <div id="projects-container" class="space-y-10">

      <!-- ================================================================= -->
      <!-- PROJECT 1: VCAM                                                   -->
      <!-- ================================================================= -->
      <article data-categories="cooperative-perception infrastructure"
        class="project-card bg-white dark:bg-slate-900/90 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-md overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12">

          <!-- Left Visual Column: Custom Top-Down Cooperative Camera Fusion SVG -->
          <div class="lg:col-span-5 bg-slate-100/80 dark:bg-slate-950/70 border-b lg:border-b-0 lg:border-r border-slate-200 dark:border-slate-800 p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] font-mono text-slate-500 dark:text-slate-400 mb-2">
                <span>SYSTEM ARCHITECTURE // TOP-DOWN BEV</span>
                <span class="px-2 py-0.5 rounded bg-emerald-500/10 text-emerald-700 dark:text-emerald-400 font-medium">&lt;30 ms E2E</span>
              </div>

              <!-- Crisp Interactive-Look SVG Illustration of VCAM -->
              <div class="rounded-xl overflow-hidden border border-slate-200/90 dark:border-slate-800 bg-slate-900 shadow-inner">
                <svg viewBox="0 0 420 270" class="w-full h-auto block" role="img" aria-label="VCAM top-down intersection diagram showing roadside traffic cameras projecting onto a shared bird's-eye-view plane to reveal an occluded vehicle behind a truck">
                  <defs>
                    <pattern id="grid-vcam" width="20" height="20" patternUnits="userSpaceOnUse">
                      <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#1e293b" stroke-width="0.8"/>
                    </pattern>
                    <linearGradient id="camFovGrad" x1="0" y1="0" x2="1" y2="1">
                      <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.28"/>
                      <stop offset="100%" stop-color="#38bdf8" stop-opacity="0.04"/>
                    </linearGradient>
                    <linearGradient id="occludedGrad" x1="0" y1="0" x2="1" y2="0">
                      <stop offset="0%" stop-color="#f43f5e" stop-opacity="0.34"/>
                      <stop offset="100%" stop-color="#f43f5e" stop-opacity="0.08"/>
                    </linearGradient>
                  </defs>

                  <!-- Satellite Plane Background -->
                  <rect width="420" height="270" fill="#0f172a"/>
                  <rect width="420" height="270" fill="url(#grid-vcam)"/>

                  <!-- Intersection Asphalt Roads -->
                  <rect x="155" y="0" width="110" height="270" fill="#334155"/>
                  <rect x="0" y="92" width="420" height="86" fill="#334155"/>

                  <!-- Lane Markings -->
                  <line x1="210" y1="0" x2="210" y2="85" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="6,6"/>
                  <line x1="210" y1="185" x2="210" y2="270" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="6,6"/>
                  <line x1="0" y1="135" x2="148" y2="135" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="6,6"/>
                  <line x1="272" y1="135" x2="420" y2="135" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="6,6"/>

                  <!-- Crosswalk Stripes -->
                  <g fill="#cbd5e1" opacity="0.65">
                    <rect x="275" y="98" width="14" height="5"/>
                    <rect x="275" y="109" width="14" height="5"/>
                    <rect x="275" y="120" width="14" height="5"/>
                    <rect x="275" y="131" width="14" height="5"/>
                    <rect x="275" y="142" width="14" height="5"/>
                    <rect x="275" y="153" width="14" height="5"/>
                    <rect x="275" y="164" width="14" height="5"/>
                  </g>

                  <!-- Roadside Camera Coverage Cones -->
                  <polygon points="140,78 295,62 295,195 140,175" fill="url(#camFovGrad)" stroke="#38bdf8" stroke-width="1" stroke-dasharray="4,3"/>

                  <!-- Occluded Zone behind Large Truck -->
                  <polygon points="158,136 305,94 305,172 158,158" fill="url(#occludedGrad)" stroke="#fb7185" stroke-width="1.2" stroke-dasharray="3,3" class="svg-pulse"/>

                  <!-- Ego AV (Blue) -->
                  <g transform="translate(56, 143)">
                    <rect x="0" y="0" width="44" height="22" rx="4" fill="#2563eb" stroke="#93c5fd" stroke-width="1.5"/>
                    <text x="22" y="14" font-family="Inter, sans-serif" font-size="9" font-weight="700" fill="#ffffff" text-anchor="middle">Ego AV</text>
                  </g>

                  <!-- Direct Line of Sight Cone (Blocked by Truck) -->
                  <polygon points="100,154 156,136 156,162" fill="#60a5fa" opacity="0.35"/>

                  <!-- Occluding Large Truck (Amber) -->
                  <g transform="translate(158, 134)">
                    <rect x="0" y="0" width="66" height="26" rx="4" fill="#d97706" stroke="#fcd34d" stroke-width="1.5"/>
                    <text x="33" y="16" font-family="Inter, sans-serif" font-size="9" font-weight="700" fill="#ffffff" text-anchor="middle">Large Truck</text>
                  </g>

                  <!-- Hidden Oncoming Vehicle Revealed by VCAM (Rose) -->
                  <g transform="translate(225, 36)">
                    <rect x="0" y="0" width="22" height="40" rx="4" fill="#e11d48" stroke="#fda4af" stroke-width="1.5"/>
                    <text x="11" y="23" font-family="Inter, sans-serif" font-size="8" font-weight="700" fill="#ffffff" text-anchor="middle" transform="rotate(-90 11 20)">Hidden</text>
                  </g>

                  <!-- Hidden Pedestrian on Crosswalk -->
                  <circle cx="282" cy="116" r="6" fill="#f43f5e" stroke="#ffe4e6" stroke-width="1.5"/>

                  <!-- Roadside Camera Nodes -->
                  <g transform="translate(122, 62)">
                    <rect x="0" y="0" width="26" height="18" rx="4" fill="#0284c7" stroke="#bae6fd" stroke-width="1.2"/>
                    <text x="13" y="12" font-family="JetBrains Mono, monospace" font-size="8" font-weight="700" fill="#fff" text-anchor="middle">C1</text>
                  </g>
                  <g transform="translate(274, 188)">
                    <rect x="0" y="0" width="26" height="18" rx="4" fill="#0284c7" stroke="#bae6fd" stroke-width="1.2"/>
                    <text x="13" y="12" font-family="JetBrains Mono, monospace" font-size="8" font-weight="700" fill="#fff" text-anchor="middle">C2</text>
                  </g>

                  <!-- Wireless Broadcast Arc from RSU to Ego AV -->
                  <path d="M 122 72 Q 75 88 78 140" fill="none" stroke="#34d399" stroke-width="1.5" stroke-dasharray="3,3"/>
                  <rect x="14" y="16" width="176" height="22" rx="4" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
                  <text x="102" y="30" font-family="Inter, sans-serif" font-size="9" font-weight="600" fill="#a7f3d0" text-anchor="middle">Shared Top-Down Satellite View</text>

                  <!-- Legend Footer inside SVG -->
                  <text x="210" y="256" font-family="JetBrains Mono, monospace" font-size="8.5" fill="#94a3b8" text-anchor="middle">
                    OGH Homography → RWBF Box Fusion → STVP Localization
                  </text>
                </svg>
              </div>
            </div>

            <!-- Quantitative Metrics Strip -->
            <div class="mt-4 grid grid-cols-3 gap-2 text-center">
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-sm sm:text-base font-bold text-sky-600 dark:text-sky-400">0.3 m</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">Mean Pos. Error</div>
              </div>
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-sm sm:text-base font-bold text-sky-600 dark:text-sky-400">93%</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">Fusion Recall</div>
              </div>
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-sm sm:text-base font-bold text-emerald-600 dark:text-emerald-400">26 ms</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">E2E Latency</div>
              </div>
            </div>
          </div>

          <!-- Right Narrative Column -->
          <div class="lg:col-span-7 p-6 sm:p-8 flex flex-col justify-between">
            <div>
              <!-- Badges -->
              <div class="flex flex-wrap items-center gap-2 mb-3">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-semibold bg-sky-100 text-sky-800 dark:bg-sky-950 dark:text-sky-300 border border-sky-200 dark:border-sky-800/80">
                  Preprint / Under Submission (2026)
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  Cooperative Perception
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  ROS 2 / C++
                </span>
              </div>

              <!-- Title -->
              <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white leading-snug">
                VCAM: Extending Vehicle Vision with Existing Traffic Cameras
              </h2>

              <!-- Authors -->
              <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">
                <span class="font-semibold text-slate-900 dark:text-slate-200 underline decoration-sky-500/60 underline-offset-4">Kaleem Nawaz Khan</span>,
                Dharmik Dineshkumar, Ananth Kamath, Hrishit Kotadia, Fawad Ahmad
                <span class="text-slate-400 dark:text-slate-500 ml-1">(Rochester Institute of Technology)</span>
              </p>

              <!-- Structured Problem & Approach -->
              <div class="mt-4 space-y-3 text-sm sm:text-[15px] text-slate-600 dark:text-slate-300 leading-relaxed">
                <p>
                  <strong class="font-semibold text-slate-800 dark:text-slate-100">Motivation:</strong>
                  Line-of-sight occlusions at intersections cause roughly 40% of vehicle crashes. While roadside 3D LiDARs help autonomous vehicles (AVs) see around blind spots, deploying high-resolution LiDARs at every intersection is prohibitively expensive. Existing 2D traffic cameras are ubiquitous, but fusing perspective camera views without depth introduces severe 3D object stretching.
                </p>
                <p>
                  <strong class="font-semibold text-slate-800 dark:text-slate-100">System Design:</strong>
                  VCAM fuses multi-angle roadside cameras into a shared georeferenced top-down satellite plane via three core modules:
                  <span class="text-slate-800 dark:text-slate-100 font-medium">Orientation-Guided Homography (OGH)</span> for distortion-free ground-plane projection,
                  <span class="text-slate-800 dark:text-slate-100 font-medium">Reliability-Weighted Bounding-Box Fusion (RWBF)</span> to merge duplicate cross-camera detections, and
                  <span class="text-slate-800 dark:text-slate-100 font-medium">Spatio-Temporal Vehicle Positioning (STVP)</span> for lane-level ego-AV self-localization (96.8%–98.5% accuracy) using only standard GPS and a front camera—requiring zero HD maps.
                </p>
              </div>
            </div>

            <!-- Action Buttons Bar -->
            <div class="mt-6 pt-5 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center gap-2.5">
              <a href="https://kaleemnwzkhan.github.io/assets/pdf/VCAM_26.pdf" target="_blank" rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-slate-900 text-white hover:bg-sky-600 dark:bg-sky-600 dark:hover:bg-sky-500 transition-colors shadow-sm">
                <i class="fa-regular fa-file-pdf"></i>
                <span>Paper (PDF)</span>
              </a>

              <button type="button" onclick="openBibtexModal('vcam')"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-sky-500 dark:hover:border-sky-400 transition-colors">
                <i class="fa-solid fa-quote-right text-sky-600 dark:text-sky-400"></i>
                <span>BibTeX</span>
              </button>

              <button type="button" onclick="toggleDetails('vcam-details')"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                <i class="fa-solid fa-circle-info text-slate-400"></i>
                <span>Key Benchmarks</span>
              </button>
            </div>

            <!-- Expandable Technical Highlights Drawer -->
            <div id="vcam-details" class="hidden mt-4 p-4 rounded-xl bg-slate-50 dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 text-xs sm:text-sm text-slate-600 dark:text-slate-300 space-y-1.5">
              <div class="font-semibold text-slate-900 dark:text-white mb-1">Evaluation Highlights (LUMPI Real-World &amp; CARLA Traces):</div>
              <ul class="list-disc list-inside space-y-1">
                <li><strong>Ground-Plane Alignment:</strong> 0.3 m mean position error (7.3 px on LUMPI; 3.8 px on CARLA), outperforming D2-Net (5.3 m) and COTR (4.7 m) baselines by &gt;15&times;.</li>
                <li><strong>Multi-Camera Fusion:</strong> Up to 93% recall and 90% F1-score at IoU 0.5; maintains &gt;90% recall even in high-density intersections (31–50 vehicles).</li>
                <li><strong>Real-Time Execution:</strong> 26 ms mean end-to-end latency on LUMPI (45 ms P95) and 29 ms on CARLA via parallelized bounding-box fusion (4 ms) and candidate matching (1 ms).</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

      <!-- ================================================================= -->
      <!-- PROJECT 2: ARC (ACM 2026)                                         -->
      <!-- ================================================================= -->
      <article data-categories="spatial-ar cooperative-perception"
        class="project-card bg-white dark:bg-slate-900/90 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-md overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12">

          <!-- Left Visual Column: Custom Spatial / Edge-Assisted Systems SVG -->
          <div class="lg:col-span-5 bg-slate-100/80 dark:bg-slate-950/70 border-b lg:border-b-0 lg:border-r border-slate-200 dark:border-slate-800 p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] font-mono text-slate-500 dark:text-slate-400 mb-2">
                <span>SYSTEM ARCHITECTURE // ACM 2026</span>
                <span class="px-2 py-0.5 rounded bg-indigo-500/10 text-indigo-700 dark:text-indigo-400 font-medium">DOI: 3800484</span>
              </div>

              <!-- Clean Custom Architecture Diagram SVG for ARC -->
              <div class="rounded-xl overflow-hidden border border-slate-200/90 dark:border-slate-800 bg-slate-900 shadow-inner">
                <svg viewBox="0 0 420 270" class="w-full h-auto block" role="img" aria-label="ARC system pipeline diagram showing multi-modal sensing, edge spatial alignment, and real-time collaborative rendering">
                  <defs>
                    <pattern id="grid-arc" width="20" height="20" patternUnits="userSpaceOnUse">
                      <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#1e293b" stroke-width="0.8"/>
                    </pattern>
                  </defs>

                  <rect width="420" height="270" fill="#0f172a"/>
                  <rect width="420" height="270" fill="url(#grid-arc)"/>

                  <!-- Node 1: Mobile / Client Device -->
                  <g transform="translate(24, 52)">
                    <rect x="0" y="0" width="104" height="148" rx="10" fill="#1e293b" stroke="#6366f1" stroke-width="1.5"/>
                    <rect x="12" y="14" width="80" height="22" rx="5" fill="#4f46e5"/>
                    <text x="52" y="28" font-family="Inter, sans-serif" font-size="9.5" font-weight="700" fill="#ffffff" text-anchor="middle">Client / Agent</text>
                    <text x="52" y="56" font-family="Inter, sans-serif" font-size="8.5" fill="#cbd5e1" text-anchor="middle">RGB-D / Pose</text>
                    <text x="52" y="72" font-family="Inter, sans-serif" font-size="8.5" fill="#cbd5e1" text-anchor="middle">Feature Encoding</text>
                    <rect x="14" y="88" width="76" height="44" rx="6" fill="#0f172a" stroke="#334155"/>
                    <text x="52" y="107" font-family="JetBrains Mono, monospace" font-size="8" fill="#818cf8" text-anchor="middle">Low-Latency</text>
                    <text x="52" y="120" font-family="JetBrains Mono, monospace" font-size="8" fill="#818cf8" text-anchor="middle">Telemetry</text>
                  </g>

                  <!-- Bi-directional Arrows -->
                  <path d="M 132 106 L 164 106" stroke="#38bdf8" stroke-width="2" stroke-dasharray="3,2"/>
                  <polygon points="164,102 172,106 164,110" fill="#38bdf8"/>
                  <path d="M 172 146 L 140 146" stroke="#34d399" stroke-width="2" stroke-dasharray="3,2"/>
                  <polygon points="140,142 132,146 140,150" fill="#34d399"/>

                  <!-- Node 2: ARC Core Engine -->
                  <g transform="translate(174, 38)">
                    <rect x="0" y="0" width="118" height="176" rx="10" fill="#1e293b" stroke="#38bdf8" stroke-width="1.8"/>
                    <rect x="12" y="14" width="94" height="24" rx="5" fill="#0284c7"/>
                    <text x="59" y="29" font-family="Inter, sans-serif" font-size="10" font-weight="700" fill="#ffffff" text-anchor="middle">ARC Pipeline</text>

                    <rect x="12" y="48" width="94" height="32" rx="5" fill="#0f172a" stroke="#334155"/>
                    <text x="59" y="67" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#e2e8f0" text-anchor="middle">Spatial Alignment</text>

                    <rect x="12" y="88" width="94" height="32" rx="5" fill="#0f172a" stroke="#334155"/>
                    <text x="59" y="107" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#e2e8f0" text-anchor="middle">Context Fusion</text>

                    <rect x="12" y="128" width="94" height="32" rx="5" fill="#0f172a" stroke="#334155"/>
                    <text x="59" y="147" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#34d399" text-anchor="middle">Adaptive Delivery</text>
                  </g>

                  <!-- Arrow to Shared Scene -->
                  <path d="M 296 126 L 318 126" stroke="#a78bfa" stroke-width="2"/>
                  <polygon points="318,122 326,126 318,130" fill="#a78bfa"/>

                  <!-- Node 3: Shared Spatial State -->
                  <g transform="translate(328, 62)">
                    <rect x="0" y="0" width="70" height="128" rx="10" fill="#1e293b" stroke="#a78bfa" stroke-width="1.5"/>
                    <circle cx="35" cy="40" r="16" fill="#4c1d95" stroke="#c4b5fd" stroke-width="1.5" class="svg-pulse"/>
                    <circle cx="35" cy="40" r="6" fill="#ddd6fe"/>
                    <text x="35" y="76" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#f8fafc" text-anchor="middle">Unified</text>
                    <text x="35" y="89" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#f8fafc" text-anchor="middle">3D Scene</text>
                    <text x="35" y="110" font-family="JetBrains Mono, monospace" font-size="7.5" fill="#c4b5fd" text-anchor="middle">ACM 2026</text>
                  </g>

                  <text x="210" y="252" font-family="JetBrains Mono, monospace" font-size="8.5" fill="#94a3b8" text-anchor="middle">
                    ACM Digital Library // 10.1145/3774906.3800484
                  </text>
                </svg>
              </div>
            </div>

            <!-- Publication Metadata Strip -->
            <div class="mt-4 grid grid-cols-2 gap-2 text-center">
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-xs sm:text-sm font-bold text-indigo-600 dark:text-indigo-400">ACM DL</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">Published Venue (2026)</div>
              </div>
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-xs sm:text-sm font-bold text-slate-800 dark:text-slate-200 font-mono">3774906.3800484</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">ACM DOI Identifier</div>
              </div>
            </div>
          </div>

          <!-- Right Narrative Column -->
          <div class="lg:col-span-7 p-6 sm:p-8 flex flex-col justify-between">
            <div>
              <!-- Badges -->
              <div class="flex flex-wrap items-center gap-2 mb-3">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-semibold bg-indigo-100 text-indigo-800 dark:bg-indigo-950 dark:text-indigo-300 border border-indigo-200 dark:border-indigo-800/80">
                  ACM 2026
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  Spatial Computing / AR
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  Mobile &amp; Edge Systems
                </span>
              </div>

              <!-- Title -->
              <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white leading-snug">
                ARC: Collaborative Spatial Computing &amp; Real-Time Scene Understanding
              </h2>

              <!-- Authors -->
              <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">
                <span class="font-semibold text-slate-900 dark:text-slate-200 underline decoration-sky-500/60 underline-offset-4">Kaleem Nawaz Khan</span>
                <span class="italic">et al.</span>
                <span class="text-slate-400 dark:text-slate-500 ml-1">(ACM Digital Library)</span>
              </p>

              <!-- Editable Description Block (Clearly marked for easy customization) -->
              <div class="mt-4 space-y-3 text-sm sm:text-[15px] text-slate-600 dark:text-slate-300 leading-relaxed">
                <p>
                  <strong class="font-semibold text-slate-800 dark:text-slate-100">Overview:</strong>
                  ARC investigates low-latency spatial alignment and collaborative scene perception across mobile and edge computing endpoints. By decoupling heavy geometric processing from lightweight client telemetry, ARC enables responsive, bandwidth-aware spatial awareness in dynamic real-world environments.
                </p>

                <!-- Clearly Marked Editable Callout for Abstract / Custom Notes -->
                <div class="p-3.5 rounded-xl bg-amber-50/70 dark:bg-amber-950/25 border border-dashed border-amber-300 dark:border-amber-800/70 text-xs sm:text-sm text-slate-700 dark:text-slate-300">
                  <div class="flex items-center gap-1.5 font-mono text-[11px] uppercase tracking-wider text-amber-700 dark:text-amber-400 mb-1">
                    <i class="fa-solid fa-pen-to-square"></i>
                    <span>Editable Project Summary Placeholder</span>
                  </div>
                  <p>
                    [Paste your exact ARC paper abstract, key experimental metrics, or figure caption here in <code class="text-xs font-mono bg-white/80 dark:bg-slate-900 px-1 py-0.5 rounded">projects.html</code> to tailor this card to the exact ACM publication.]
                  </p>
                </div>
              </div>
            </div>

            <!-- Action Buttons Bar -->
            <div class="mt-6 pt-5 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center gap-2.5">
              <a href="https://dl.acm.org/doi/pdf/10.1145/3774906.3800484" target="_blank" rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-slate-900 text-white hover:bg-sky-600 dark:bg-sky-600 dark:hover:bg-sky-500 transition-colors shadow-sm">
                <i class="fa-regular fa-file-pdf"></i>
                <span>Paper (ACM PDF)</span>
              </a>

              <a href="https://doi.org/10.1145/3774906.3800484" target="_blank" rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-sky-500 dark:hover:border-sky-400 transition-colors">
                <i class="fa-solid fa-arrow-up-right-from-square text-slate-400"></i>
                <span>ACM DOI</span>
              </a>

              <button type="button" onclick="openBibtexModal('arc')"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-sky-500 dark:hover:border-sky-400 transition-colors">
                <i class="fa-solid fa-quote-right text-sky-600 dark:text-sky-400"></i>
                <span>BibTeX</span>
              </button>
            </div>
          </div>
        </div>
      </article>

      <!-- ================================================================= -->
      <!-- PROJECT 3: VRF (ACM MobiSys 2024)                                 -->
      <!-- ================================================================= -->
      <article data-categories="cooperative-perception infrastructure"
        class="project-card bg-white dark:bg-slate-900/90 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-md overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12">

          <!-- Left Visual Column: Custom 3D Point-Cloud Alignment SVG -->
          <div class="lg:col-span-5 bg-slate-100/80 dark:bg-slate-950/70 border-b lg:border-b-0 lg:border-r border-slate-200 dark:border-slate-800 p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] font-mono text-slate-500 dark:text-slate-400 mb-2">
                <span>SYSTEM ARCHITECTURE // 3D LIDAR FUSION</span>
                <span class="px-2 py-0.5 rounded bg-sky-500/10 text-sky-700 dark:text-sky-400 font-medium">MobiSys '24</span>
              </div>

              <!-- Custom SVG Diagram illustrating Vehicle + Roadside LiDAR Point Cloud Fusion -->
              <div class="rounded-xl overflow-hidden border border-slate-200/90 dark:border-slate-800 bg-slate-900 shadow-inner">
                <svg viewBox="0 0 420 270" class="w-full h-auto block" role="img" aria-label="VRF 3D point cloud fusion diagram showing vehicle LiDAR rings and roadside infrastructure LiDAR rings aligning into a unified bird's-eye-view scene">
                  <defs>
                    <pattern id="grid-vrf" width="20" height="20" patternUnits="userSpaceOnUse">
                      <path d="M 20 0 L 0 0 0 20" fill="none" stroke="#1e293b" stroke-width="0.8"/>
                    </pattern>
                  </defs>

                  <rect width="420" height="270" fill="#0f172a"/>
                  <rect width="420" height="270" fill="url(#grid-vrf)"/>

                  <!-- Vehicle LiDAR Concentric Scan Rings (Blue) -->
                  <g transform="translate(135, 165)">
                    <circle cx="0" cy="0" r="82" fill="none" stroke="#3b82f6" stroke-width="1" stroke-dasharray="2,4" opacity="0.55"/>
                    <circle cx="0" cy="0" r="60" fill="none" stroke="#3b82f6" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.75"/>
                    <circle cx="0" cy="0" r="38" fill="none" stroke="#60a5fa" stroke-width="1.4" opacity="0.9"/>
                    <circle cx="0" cy="0" r="18" fill="#1d4ed8" fill-opacity="0.3" stroke="#93c5fd" stroke-width="1.2"/>
                    <rect x="-14" y="-8" width="28" height="16" rx="3" fill="#2563eb" stroke="#bfdbfe" stroke-width="1.2"/>
                    <text x="0" y="32" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#93c5fd" text-anchor="middle">Vehicle LiDAR</text>
                  </g>

                  <!-- Roadside Infrastructure LiDAR Concentric Scan Rings (Rose/Coral) -->
                  <g transform="translate(275, 102)">
                    <circle cx="0" cy="0" r="86" fill="none" stroke="#f43f5e" stroke-width="1" stroke-dasharray="2,4" opacity="0.55"/>
                    <circle cx="0" cy="0" r="62" fill="none" stroke="#f43f5e" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.75"/>
                    <circle cx="0" cy="0" r="38" fill="none" stroke="#fb7185" stroke-width="1.4" opacity="0.9"/>
                    <circle cx="0" cy="0" r="16" fill="#be123c" fill-opacity="0.35" stroke="#fda4af" stroke-width="1.2"/>
                    <circle cx="0" cy="0" r="6" fill="#f43f5e"/>
                    <text x="0" y="-24" font-family="Inter, sans-serif" font-size="8.5" font-weight="600" fill="#fda4af" text-anchor="middle">Roadside RSU LiDAR</text>
                  </g>

                  <!-- Aligned Shared 3D Bounding Boxes in Overlap Region (Emerald) -->
                  <g stroke="#10b981" stroke-width="1.8" fill="#10b981" fill-opacity="0.18">
                    <rect x="184" y="108" width="28" height="15" rx="2"/>
                    <rect x="218" y="136" width="30" height="16" rx="2"/>
                    <rect x="164" y="76" width="24" height="14" rx="2"/>
                  </g>

                  <!-- Alignment Callout Badge -->
                  <rect x="16" y="16" width="194" height="22" rx="4" fill="#064e3b" stroke="#10b981" stroke-width="1"/>
                  <text x="113" y="30" font-family="Inter, sans-serif" font-size="9" font-weight="600" fill="#a7f3d0" text-anchor="middle">Aligned 3D Point Cloud Registration</text>

                  <text x="210" y="254" font-family="JetBrains Mono, monospace" font-size="8.5" fill="#94a3b8" text-anchor="middle">
                    Low-Bandwidth V2I Point Cloud Alignment &amp; Fusion
                  </text>
                </svg>
              </div>
            </div>

            <!-- Quantitative Metrics Strip -->
            <div class="mt-4 grid grid-cols-3 gap-2 text-center">
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-xs sm:text-sm font-bold text-sky-600 dark:text-sky-400">ACM</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">MobiSys 2024</div>
              </div>
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-xs sm:text-sm font-bold text-sky-600 dark:text-sky-400">3D BEV</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">Point Fusion</div>
              </div>
              <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800">
                <div class="text-xs sm:text-sm font-bold text-emerald-600 dark:text-emerald-400">Real-Time</div>
                <div class="text-[11px] text-slate-500 dark:text-slate-400 leading-tight">V2I Wireless</div>
              </div>
            </div>
          </div>

          <!-- Right Narrative Column -->
          <div class="lg:col-span-7 p-6 sm:p-8 flex flex-col justify-between">
            <div>
              <!-- Badges -->
              <div class="flex flex-wrap items-center gap-2 mb-3">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-semibold bg-sky-100 text-sky-800 dark:bg-sky-950 dark:text-sky-300 border border-sky-200 dark:border-sky-800/80">
                  ACM MobiSys 2024
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  Cooperative Perception
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-md text-xs font-medium bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
                  3D LiDAR Sensing
                </span>
              </div>

              <!-- Title -->
              <h2 class="text-xl sm:text-2xl font-bold text-slate-900 dark:text-white leading-snug">
                VRF: Vehicle Road-side Point Cloud Fusion
              </h2>

              <!-- Authors -->
              <p class="mt-2 text-sm text-slate-600 dark:text-slate-400">
                <span class="font-semibold text-slate-900 dark:text-slate-200 underline decoration-sky-500/60 underline-offset-4">Kaleem Nawaz Khan</span>,
                Ali Khalid, Yash Turkar, Karthik Dantu, Fawad Ahmad
              </p>

              <!-- Structured Problem & Approach -->
              <div class="mt-4 space-y-3 text-sm sm:text-[15px] text-slate-600 dark:text-slate-300 leading-relaxed">
                <p>
                  <strong class="font-semibold text-slate-800 dark:text-slate-100">Motivation:</strong>
                  Autonomous vehicles rely heavily on onboard LiDAR sensors for 3D environmental awareness, yet dynamic traffic obstacles frequently occlude critical regions at busy urban intersections. Sharing full raw 3D point clouds over wireless V2I links quickly saturates network bandwidth and introduces prohibitive alignment latency.
                </p>
                <p>
                  <strong class="font-semibold text-slate-800 dark:text-slate-100">System Design:</strong>
                  VRF enables real-time, low-bandwidth cooperative perception by selectively extracting, aligning, and fusing vehicle onboard LiDAR point clouds with roadside infrastructure 3D sensors. By registering vehicle and roadside coordinate frames with minimal wireless overhead, VRF eliminates line-of-sight blind spots and expands the vehicle's effective 3D perception horizon.
                </p>
              </div>
            </div>

            <!-- Action Buttons Bar -->
            <div class="mt-6 pt-5 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center gap-2.5">
              <a href="https://kaleemnwzkhan.github.io/assets/pdf/VRFusion_Mobisys_24.pdf" target="_blank" rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-slate-900 text-white hover:bg-sky-600 dark:bg-sky-600 dark:hover:bg-sky-500 transition-colors shadow-sm">
                <i class="fa-regular fa-file-pdf"></i>
                <span>Paper (PDF)</span>
              </a>

              <button type="button" onclick="openBibtexModal('vrf')"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-200 border border-slate-200 dark:border-slate-700 hover:border-sky-500 dark:hover:border-sky-400 transition-colors">
                <i class="fa-solid fa-quote-right text-sky-600 dark:text-sky-400"></i>
                <span>BibTeX</span>
              </button>

              <button type="button" onclick="toggleDetails('vrf-details')"
                class="inline-flex items-center gap-2 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                <i class="fa-solid fa-circle-info text-slate-400"></i>
                <span>System Highlights</span>
              </button>
            </div>

            <!-- Expandable Technical Highlights Drawer -->
            <div id="vrf-details" class="hidden mt-4 p-4 rounded-xl bg-slate-50 dark:bg-slate-950/70 border border-slate-200/80 dark:border-slate-800 text-xs sm:text-sm text-slate-600 dark:text-slate-300 space-y-1.5">
              <div class="font-semibold text-slate-900 dark:text-white mb-1">Core Contributions (ACM MobiSys '24):</div>
              <ul class="list-disc list-inside space-y-1">
                <li><strong>Bandwidth-Efficient V2I Streaming:</strong> Transmits compact, high-value spatial regions rather than redundant background point clouds.</li>
                <li><strong>Cross-Perspective 3D Registration:</strong> Accurately aligns moving vehicle LiDAR frames with stationary roadside infrastructure sensors in real time.</li>
                <li><strong>Occlusion Elimination:</strong> Restores visibility of hidden vehicles and vulnerable road users behind large occluding trucks and intersection structures.</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

    </div>
  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER                                                                -->
  <!-- ===================================================================== -->
  <footer class="mt-16 border-t border-slate-200 dark:border-slate-800 bg-white/60 dark:bg-slate-950">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs sm:text-sm text-slate-500 dark:text-slate-400">
      <div>
        &copy; <span id="current-year">2026</span> Kaleem Nawaz Khan. Powered by Jekyll &amp; GitHub Pages.
      </div>
      <div class="flex items-center gap-5">
        <a href="https://kaleemnwzkhan.github.io/" class="hover:text-sky-600 dark:hover:text-sky-400 transition-colors">Home</a>
        <a href="https://kaleemnwzkhan.github.io/publications/" class="hover:text-sky-600 dark:hover:text-sky-400 transition-colors">Publications</a>
        <a href="https://github.com/kaleemnwzkhan" target="_blank" rel="noopener noreferrer" aria-label="GitHub" class="hover:text-sky-600 dark:hover:text-sky-400 transition-colors">
          <i class="fa-brands fa-github text-base"></i>
        </a>
        <a href="https://scholar.google.com" target="_blank" rel="noopener noreferrer" aria-label="Google Scholar" class="hover:text-sky-600 dark:hover:text-sky-400 transition-colors">
          <i class="fa-solid fa-graduation-cap text-base"></i>
        </a>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- BIBTEX CITATION MODAL (One-Click Copy)                                -->
  <!-- ===================================================================== -->
  <div id="bibtex-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/60 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="bibtex-modal-title">
    <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-700 max-w-2xl w-full p-5 sm:p-6 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200 dark:border-slate-800">
        <h3 id="bibtex-modal-title" class="text-base sm:text-lg font-bold text-slate-900 dark:text-white">
          BibTeX Citation
        </h3>
        <button type="button" onclick="closeBibtexModal()" aria-label="Close modal" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 dark:hover:text-white">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="mt-4">
        <textarea id="bibtex-textarea" readonly rows="9"
          class="w-full p-3.5 rounded-xl font-mono text-xs sm:text-sm bg-slate-50 dark:bg-slate-950 text-slate-800 dark:text-slate-200 border border-slate-200 dark:border-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 resize-none"></textarea>
      </div>

      <div class="mt-4 flex items-center justify-between gap-3">
        <span id="copy-feedback" class="text-xs font-medium text-emerald-600 dark:text-emerald-400 opacity-0 transition-opacity duration-200">
          <i class="fa-solid fa-check mr-1"></i> Copied to clipboard!
        </span>
        <div class="flex items-center gap-2">
          <button type="button" onclick="closeBibtexModal()"
            class="px-4 py-2 rounded-lg text-xs sm:text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
            Close
          </button>
          <button type="button" onclick="copyBibtex()"
            class="inline-flex items-center gap-2 px-4 py-2 rounded-lg text-xs sm:text-sm font-medium bg-sky-600 text-white hover:bg-sky-500 shadow-sm transition-colors">
            <i class="fa-regular fa-copy"></i>
            <span>Copy BibTeX</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT: FILTERING, BIBTEX CLIPBOARD, THEME TOGGLE & DRAWERS       -->
  <!-- ===================================================================== -->
  <script>
    // BibTeX entries extracted directly from the papers
    const BIBTEX_ENTRIES = {
      vcam: `@inproceedings{khan2026vcam,
  author    = {Khan, Kaleem Nawaz and Dineshkumar, Dharmik and Kamath, Ananth and Kotadia, Hrishit and Ahmad, Fawad},
  title     = {VCAM: Extending Vehicle Vision with Existing Traffic Cameras},
  year      = {2026},
  note      = {Preprint / Under Submission, Rochester Institute of Technology}
}`,
      arc: `@inproceedings{khan2026arc,
  author    = {Khan, Kaleem Nawaz and others},
  title     = {ARC: Collaborative Spatial Computing and Real-Time Scene Understanding},
  year      = {2026},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  doi       = {10.1145/3774906.3800484},
  url       = {https://doi.org/10.1145/3774906.3800484}
}`,
      vrf: `@inproceedings{khan2024vrf,
  author    = {Khan, Kaleem Nawaz and Khalid, Ali and Turkar, Yash and Dantu, Karthik and Ahmad, Fawad},
  title     = {VRF: Vehicle Road-side Point Cloud Fusion},
  booktitle = {Proceedings of the 22nd Annual International Conference on Mobile Systems, Applications and Services (MobiSys '24)},
  year      = {2024},
  pages     = {547--560},
  publisher = {ACM},
  url       = {https://kaleemnwzkhan.github.io/assets/pdf/VRFusion_Mobisys_24.pdf}
}`
    };

    // Theme Management (Light / Dark mode with localStorage persistence)
    const htmlEl = document.documentElement;
    const themeToggleDesktop = document.getElementById('theme-toggle');
    const themeToggleMobile = document.getElementById('theme-toggle-mobile');
    const themeIconDesktop = document.getElementById('theme-icon');
    const themeIconMobile = document.getElementById('theme-icon-mobile');

    function applyTheme(isDark) {
      if (isDark) {
        htmlEl.classList.add('dark');
        themeIconDesktop.className = 'fa-solid fa-sun text-amber-400 text-base';
        themeIconMobile.className = 'fa-solid fa-sun text-amber-400';
      } else {
        htmlEl.classList.remove('dark');
        themeIconDesktop.className = 'fa-solid fa-moon text-base';
        themeIconMobile.className = 'fa-solid fa-moon';
      }
    }

    // Initialize theme from saved preference or OS preference
    const savedTheme = localStorage.getItem('theme');
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    applyTheme(savedTheme ? savedTheme === 'dark' : prefersDark);

    function toggleTheme() {
      const nextDark = !htmlEl.classList.contains('dark');
      localStorage.setItem('theme', nextDark ? 'dark' : 'light');
      applyTheme(nextDark);
    }

    themeToggleDesktop.addEventListener('click', toggleTheme);
    themeToggleMobile.addEventListener('click', toggleTheme);

    // Mobile Navigation Menu Toggle
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });

    // GitHub Pages Integration Guide Toggle
    const toggleGuideBtn = document.getElementById('toggle-guide-btn');
    const closeGuideBtn = document.getElementById('close-guide-btn');
    const integrationGuide = document.getElementById('integration-guide');

    toggleGuideBtn.addEventListener('click', () => {
      integrationGuide.classList.toggle('hidden');
    });
    closeGuideBtn.addEventListener('click', () => {
      integrationGuide.classList.add('hidden');
    });

    // Interactive Research Area Filtering
    const filterButtons = document.querySelectorAll('.filter-btn');
    const projectCards = document.querySelectorAll('.project-card');

    filterButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        const selectedFilter = btn.getAttribute('data-filter');

        // Update active button styles
        filterButtons.forEach((b) => {
          b.classList.remove('bg-sky-600', 'text-white', 'shadow-sm');
          b.classList.add('bg-white', 'dark:bg-slate-900', 'text-slate-600', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        });
        btn.classList.remove('bg-white', 'dark:bg-slate-900', 'text-slate-600', 'dark:text-slate-300', 'border', 'border-slate-200', 'dark:border-slate-800');
        btn.classList.add('bg-sky-600', 'text-white', 'shadow-sm');

        // Show/hide matching project cards
        projectCards.forEach((card) => {
          const categories = card.getAttribute('data-categories').split(' ');
          if (selectedFilter === 'all' || categories.includes(selectedFilter)) {
            card.classList.remove('hidden');
          } else {
            card.classList.add('hidden');
          }
        });
      });
    });

    // Expandable Technical Details Drawer
    function toggleDetails(elementId) {
      const el = document.getElementById(elementId);
      if (el) {
        el.classList.toggle('hidden');
      }
    }

    // BibTeX Modal & One-Click Copy (Uses execCommand fallback for reliable iframe/browser support)
    const bibtexModal = document.getElementById('bibtex-modal');
    const bibtexTextarea = document.getElementById('bibtex-textarea');
    const copyFeedback = document.getElementById('copy-feedback');

    function openBibtexModal(projectKey) {
      bibtexTextarea.value = BIBTEX_ENTRIES[projectKey] || '';
      copyFeedback.classList.add('opacity-0');
      bibtexModal.classList.remove('hidden');
    }

    function closeBibtexModal() {
      bibtexModal.classList.add('hidden');
    }

    function copyBibtex() {
      bibtexTextarea.select();
      bibtexTextarea.setSelectionRange(0, 99999);
      try {
        document.execCommand('copy');
        copyFeedback.classList.remove('opacity-0');
        setTimeout(() => {
          copyFeedback.classList.add('opacity-0');
        }, 2500);
      } catch (err) {
        console.error('Copy failed:', err);
      }
    }

    // Close modal when clicking backdrop or pressing Escape
    bibtexModal.addEventListener('click', (e) => {
      if (e.target === bibtexModal) closeBibtexModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !bibtexModal.classList.contains('hidden')) {
        closeBibtexModal();
      }
    });

    // Set current year in footer
    document.getElementById('current-year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
