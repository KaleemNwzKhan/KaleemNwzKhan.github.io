---
layout: page
permalink: /projects/
title: Projects
description: Research systems in cooperative perception, roadside infrastructure, and autonomous driving.
nav: true
nav_order: 2
---

<style>
  .cisl-projects-wrap {
    margin-top: 1rem;
  }
  .cisl-filter-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.75rem;
  }
  .cisl-filter-btn {
    padding: 0.4rem 0.85rem;
    font-size: 0.85rem;
    font-weight: 500;
    border-radius: 6px;
    border: 1px solid var(--global-divider-color, #dee2e6);
    background: var(--global-card-bg-color, #ffffff);
    color: var(--global-text-color, #212529);
    cursor: pointer;
    transition: all 0.2s ease;
  }
  .cisl-filter-btn:hover,
  .cisl-filter-btn.active {
    background: var(--global-theme-color, #0284c7);
    color: #ffffff;
    border-color: var(--global-theme-color, #0284c7);
  }
  .cisl-project-card {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 1.5rem;
    margin-bottom: 2rem;
    border-radius: 12px;
    border: 1px solid var(--global-divider-color, #dee2e6);
    background: var(--global-card-bg-color, #ffffff);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  @media (min-width: 992px) {
    .cisl-project-card {
      grid-template-columns: 5fr 7fr;
      align-items: start;
    }
  }
  .cisl-project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  }
  .cisl-visual-col {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .cisl-figure-box {
    background: #ffffff;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    border-radius: 8px;
    padding: 0.5rem;
    text-align: center;
  }
  .cisl-figure-box img {
    width: 100%;
    height: auto;
    border-radius: 4px;
    display: block;
  }
  .cisl-figure-caption {
    font-size: 0.75rem;
    color: #64748b;
    margin-top: 0.4rem;
    line-height: 1.35;
  }
  .cisl-metrics-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0.5rem;
    text-align: center;
  }
  .cisl-metric-pill {
    padding: 0.5rem 0.25rem;
    border-radius: 8px;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    background: var(--global-bg-color, #f8fafc);
  }
  .cisl-metric-val {
    font-weight: 700;
    font-size: 0.95rem;
    color: var(--global-theme-color, #0284c7);
  }
  .cisl-metric-lbl {
    font-size: 0.7rem;
    color: var(--global-text-color-light, #64748b);
  }
  .cisl-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 0.6rem;
  }
  .cisl-badge {
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.2rem 0.6rem;
    border-radius: 5px;
    background: rgba(2, 132, 199, 0.12);
    color: var(--global-theme-color, #0284c7);
  }
  .cisl-badge-neutral {
    font-size: 0.75rem;
    font-weight: 500;
    padding: 0.2rem 0.6rem;
    border-radius: 5px;
    border: 1px solid var(--global-divider-color, #dee2e6);
    color: var(--global-text-color-light, #64748b);
  }
  .cisl-project-title {
    font-size: 1.3rem;
    font-weight: 700;
    margin: 0.25rem 0 0.4rem 0;
    line-height: 1.35;
  }
  .cisl-authors {
    font-size: 0.88rem;
    color: var(--global-text-color-light, #64748b);
    margin-bottom: 0.85rem;
  }
  .cisl-body-text {
    font-size: 0.92rem;
    line-height: 1.6;
    margin-bottom: 0.75rem;
  }
  .cisl-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 1rem;
    padding-top: 0.85rem;
    border-top: 1px solid var(--global-divider-color, #e2e8f0);
  }
  .cisl-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.4rem 0.8rem;
    font-size: 0.82rem;
    font-weight: 500;
    border-radius: 6px;
    text-decoration: none !important;
    border: 1px solid var(--global-divider-color, #cbd5e1);
    color: var(--global-text-color, #1e293b);
    background: transparent;
    cursor: pointer;
    transition: all 0.15s ease;
  }
  .cisl-btn:hover {
    border-color: var(--global-theme-color, #0284c7);
    color: var(--global-theme-color, #0284c7);
  }
  .cisl-btn-primary {
    background: var(--global-theme-color, #0284c7);
    border-color: var(--global-theme-color, #0284c7);
    color: #ffffff !important;
  }
  .cisl-btn-primary:hover {
    opacity: 0.9;
    color: #ffffff !important;
  }
  .cisl-drawer {
    display: none;
    margin-top: 0.85rem;
    padding: 0.85rem 1rem;
    border-radius: 8px;
    background: var(--global-bg-color, #f8fafc);
    border: 1px solid var(--global-divider-color, #e2e8f0);
    font-size: 0.84rem;
  }
  .cisl-drawer pre {
    margin: 0;
    white-space: pre-wrap;
    font-size: 0.78rem;
  }
</style>

<div class="cisl-projects-wrap">

  <!-- Filter Bar -->
  <div class="cisl-filter-bar" role="tablist">
    <button type="button" class="cisl-filter-btn active" data-filter="all">All Projects (3)</button>
    <button type="button" class="cisl-filter-btn" data-filter="cooperative-perception">Cooperative Perception</button>
    <button type="button" class="cisl-filter-btn" data-filter="infrastructure">Infrastructure Systems</button>
    <button type="button" class="cisl-filter-btn" data-filter="spatial-ar">Spatial Computing / AR</button>
  </div>

  <!-- ================================================================= -->
  <!-- PROJECT 1: VCAM                                                   -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="cooperative-perception infrastructure">
    <div class="cisl-visual-col">
      <div class="cisl-figure-box">
        <img src="{{ '/assets/img/vcam_overview.png' | relative_url }}" alt="VCAM System Overview (Figure 6)">
        <div class="cisl-figure-caption">
          <strong>VCAM Architecture:</strong> Roadside cameras project detections onto a shared top-down satellite plane (OGH + RWBF) for ego-AV self-localization (STVP).
        </div>
      </div>

      <div class="cisl-metrics-grid">
        <div class="cisl-metric-pill">
          <div class="cisl-metric-val">0.3 m</div>
          <div class="cisl-metric-lbl">Mean Pos. Error</div>
        </div>
        <div class="cisl-metric-pill">
          <div class="cisl-metric-val">93%</div>
          <div class="cisl-metric-lbl">Fusion Recall</div>
        </div>
        <div class="cisl-metric-pill">
          <div class="cisl-metric-val">26 ms</div>
          <div class="cisl-metric-lbl">E2E Latency</div>
        </div>
      </div>
    </div>

    <div>
      <div class="cisl-badges">
        <span class="cisl-badge">Under Submission (2026)</span>
        <span class="cisl-badge-neutral">Cooperative Perception</span>
        <span class="cisl-badge-neutral">ROS 2 / C++</span>
      </div>

      <h2 class="cisl-project-title">VCAM: Extending Vehicle Vision with Existing Traffic Cameras</h2>

      <div class="cisl-authors">
        <strong><u>Kaleem Nawaz Khan</u></strong>, Dharmik Dineshkumar, Ananth Kamath, Hrishit Kotadia, Fawad Ahmad <em>(Rochester Institute of Technology)</em>
      </div>

      <p class="cisl-body-text">
        <strong>Motivation:</strong> Line-of-sight occlusions at intersections cause roughly 40% of vehicle crashes. Deploying 3D LiDARs at every intersection is prohibitively expensive, whereas existing 2D traffic cameras lack depth and introduce perspective stretching when fused directly.
      </p>

      <p class="cisl-body-text">
        <strong>System Design:</strong> VCAM fuses multi-angle roadside cameras into a shared georeferenced top-down satellite plane using <em>Orientation-Guided Homography (OGH)</em>, merges duplicate cross-camera detections via <em>Reliability-Weighted Bounding-Box Fusion (RWBF)</em>, and localizes the ego-AV at lane level (96.8%–98.5% accuracy) using <em>Spatio-Temporal Vehicle Positioning (STVP)</em> with only standard GPS and a front camera—requiring zero HD maps.
      </p>

      <div class="cisl-actions">
        <a href="{{ '/assets/pdf/Kaleem_Nawaz_Khan_VCIP_Mobisys_27.pdf' | relative_url }}" target="_blank" class="cisl-btn cisl-btn-primary">
          <i class="fa-regular fa-file-pdf"></i> Paper (PDF)
        </a>
        <button type="button" class="cisl-btn" onclick="toggleDrawer('vcam-bib')">
          <i class="fa-solid fa-quote-right"></i> BibTeX
        </button>
        <button type="button" class="cisl-btn" onclick="toggleDrawer('vcam-bench')">
          <i class="fa-solid fa-chart-bar"></i> Key Benchmarks
        </button>
      </div>

      <div id="vcam-bib" class="cisl-drawer">
        <pre>@inproceedings{khan2026vcam,
  title     = {VCAM: Extending Vehicle Vision with Existing Traffic Cameras},
  author    = {Khan, Kaleem Nawaz and Dineshkumar, Dharmik and Kamath, Ananth and Kotadia, Hrishit and Ahmad, Fawad},
  year      = {2026}
}</pre>
      </div>

      <div id="vcam-bench" class="cisl-drawer">
        <ul style="margin: 0; padding-left: 1.2rem;">
          <li><strong>Ground-Plane Alignment:</strong> 0.3 m mean position error (7.3 px on LUMPI; 3.8 px on CARLA), outperforming D2-Net (5.3 m) and COTR (4.7 m) baselines.</li>
          <li><strong>Multi-Camera Fusion:</strong> Up to 93% recall and 90% F1-score at IoU 0.5; maintains &gt;90% recall in high-density intersections (31–50 vehicles).</li>
          <li><strong>Real-Time Execution:</strong> 26 ms mean end-to-end latency on LUMPI (45 ms P95) via parallelized box fusion (4 ms) and candidate matching (1 ms).</li>
        </ul>
      </div>
    </div>
  </article>

  <!-- ================================================================= -->
  <!-- PROJECT 2: ARC (ACM 2026)                                         -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="spatial-ar cooperative-perception">
    <div class="cisl-visual-col">
      <div class="cisl-figure-box">
        <img src="{{ '/assets/img/arc_overview.png' | relative_url }}" alt="ARC System Architecture">
        <div class="cisl-figure-caption">
          <strong>ARC System Pipeline:</strong> Collaborative spatial sensing and low-latency edge alignment (ACM 2026).
        </div>
      </div>
    </div>

    <div>
      <div class="cisl-badges">
        <span class="cisl-badge">ACM 2026</span>
        <span class="cisl-badge-neutral">Spatial Computing / AR</span>
        <span class="cisl-badge-neutral">Mobile &amp; Edge Systems</span>
      </div>

      <h2 class="cisl-project-title">ARC: Collaborative Spatial Computing &amp; Edge-Assisted Perception</h2>

      <div class="cisl-authors">
        <strong><u>Kaleem Nawaz Khan</u></strong> et al. <em>(Rochester Institute of Technology)</em>
      </div>

      <p class="cisl-body-text">
        <strong>Overview:</strong> Published in the ACM Digital Library (DOI: <code>10.1145/3774906.3800484</code>). Replace this paragraph with your exact abstract or 3-sentence system summary from the ARC paper.
      </p>

      <div class="cisl-actions">
        <a href="https://dl.acm.org/doi/pdf/10.1145/3774906.3800484" target="_blank" class="cisl-btn cisl-btn-primary">
          <i class="fa-regular fa-file-pdf"></i> Paper (ACM PDF)
        </a>
        <a href="https://doi.org/10.1145/3774906.3800484" target="_blank" class="cisl-btn">
          <i class="fa-solid fa-link"></i> ACM DOI
        </a>
        <button type="button" class="cisl-btn" onclick="toggleDrawer('arc-bib')">
          <i class="fa-solid fa-quote-right"></i> BibTeX
        </button>
      </div>

      <div id="arc-bib" class="cisl-drawer">
        <pre>@inproceedings{khan2026arc,
  title     = {ARC},
  author    = {Khan, Kaleem Nawaz and others},
  year      = {2026},
  publisher = {ACM},
  doi       = {10.1145/3774906.3800484}
}</pre>
      </div>
    </div>
  </article>

  <!-- ================================================================= -->
  <!-- PROJECT 3: VRF (ACM MobiSys 2024)                                 -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="cooperative-perception infrastructure">
    <div class="cisl-visual-col">
      <div class="cisl-figure-box">
        <img src="{{ '/assets/img/vrf_overview.png' | relative_url }}" alt="VRF: Vehicle Road-side Point Cloud Fusion Overview">
        <div class="cisl-figure-caption">
          <strong>VRF Architecture:</strong> Real-time 3D point-cloud registration and fusion between roadside infrastructure and connected vehicles.
        </div>
      </div>
    </div>

    <div>
      <div class="cisl-badges">
        <span class="cisl-badge">ACM MobiSys 2024</span>
        <span class="cisl-badge-neutral">Cooperative Perception</span>
        <span class="cisl-badge-neutral">3D LiDAR Point Clouds</span>
      </div>

      <h2 class="cisl-project-title">VRF: Vehicle Road-side Point Cloud Fusion</h2>

      <div class="cisl-authors">
        <strong><u>Kaleem Nawaz Khan</u></strong>, Ali Khalid, Yash Turkar, Karthik Dantu, Fawad Ahmad
      </div>

      <p class="cisl-body-text">
        <strong>Motivation &amp; System Design:</strong> Roadside LiDAR units expand autonomous vehicle visibility beyond onboard sensor occlusions, but aligning and transmitting dense 3D point clouds over wireless links introduces high latency and coordinate drift. VRF enables low-latency, high-accuracy 3D point-cloud registration and fusion between roadside units and moving vehicles in real time.
      </p>

      <div class="cisl-actions">
        <a href="{{ '/assets/pdf/VRFusion_Mobisys_24.pdf' | relative_url }}" target="_blank" class="cisl-btn cisl-btn-primary">
          <i class="fa-regular fa-file-pdf"></i> Paper (PDF)
        </a>
        <button type="button" class="cisl-btn" onclick="toggleDrawer('vrf-bib')">
          <i class="fa-solid fa-quote-right"></i> BibTeX
        </button>
      </div>

      <div id="vrf-bib" class="cisl-drawer">
        <pre>@inproceedings{khan2024vrf,
  title     = {VRF: Vehicle Road-side Point Cloud Fusion},
  author    = {Khan, Kaleem Nawaz and Khalid, Ali and Turkar, Yash and Dantu, Karthik and Ahmad, Fawad},
  booktitle = {Proceedings of the 22nd Annual International Conference on Mobile Systems, Applications and Services (MobiSys)},
  pages     = {547--560},
  year      = {2024},
  publisher = {ACM}
}</pre>
      </div>
    </div>
  </article>

</div>

<script>
  // Topic Filter Logic
  document.querySelectorAll('.cisl-filter-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.cisl-filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const filter = btn.getAttribute('data-filter');
      document.querySelectorAll('.cisl-project-card').forEach(card => {
        const cats = card.getAttribute('data-categories') || '';
        card.style.display = (filter === 'all' || cats.includes(filter)) ? 'grid' : 'none';
      });
    });
  });

  // Toggle BibTeX / Benchmark Drawers
  function toggleDrawer(id) {
    const el = document.getElementById(id);
    if (!el) return;
    el.style.display = (el.style.display === 'block') ? 'none' : 'block';
  }
</script>
