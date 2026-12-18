---
layout: page
permalink: /projects/
title: Projects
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
    padding: 0.4rem 0.9rem;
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
    padding: 1.5rem;
    margin-bottom: 2rem;
    border-radius: 12px;
    border: 1px solid var(--global-divider-color, #dee2e6);
    background: var(--global-card-bg-color, #ffffff);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }
  .cisl-project-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  }
  .cisl-card-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  @media (min-width: 992px) {
    .cisl-card-grid {
      grid-template-columns: 5fr 7fr;
      align-items: center;
    }
  }
  .cisl-visual-col {
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
  }
  .cisl-figure-box {
    background: #ffffff;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    border-radius: 8px;
    padding: 0.35rem;
    text-align: center;
    overflow: hidden;
  }
  .cisl-figure-frame {
    width: 100%;
    aspect-ratio: var(--fig-ratio, 16 / 7);
    background: #ffffff;
    border-radius: 4px;
    overflow: hidden;
    position: relative;
  }
  .cisl-figure-frame object,
  .cisl-figure-frame img {
    width: 100%;
    height: 100%;
    border: none;
    display: block;
    background: #ffffff;
    object-fit: contain;
  }
  .cisl-figure-caption {
    font-size: 0.74rem;
    color: #475569;
    margin-top: 0.35rem;
    line-height: 1.35;
    text-align: left;
  }
  .cisl-metrics-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0.45rem;
    text-align: center;
  }
  .cisl-metric-pill {
    padding: 0.45rem 0.25rem;
    border-radius: 8px;
    border: 1px solid var(--global-divider-color, #e2e8f0);
    background: var(--global-bg-color, #f8fafc);
  }
  .cisl-metric-val {
    font-weight: 700;
    font-size: 0.9rem;
    color: var(--global-theme-color, #0284c7);
  }
  .cisl-metric-lbl {
    font-size: 0.68rem;
    color: var(--global-text-color-light, #64748b);
  }
  .cisl-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-bottom: 0.5rem;
  }
  .cisl-badge {
    font-size: 0.72rem;
    font-weight: 600;
    padding: 0.18rem 0.55rem;
    border-radius: 5px;
    background: rgba(2, 132, 199, 0.12);
    color: var(--global-theme-color, #0284c7);
  }
  .cisl-badge-v2v {
    font-size: 0.72rem;
    font-weight: 600;
    padding: 0.18rem 0.55rem;
    border-radius: 5px;
    background: rgba(99, 102, 241, 0.12);
    color: #4f46e5;
  }
  .cisl-badge-neutral {
    font-size: 0.72rem;
    font-weight: 500;
    padding: 0.18rem 0.55rem;
    border-radius: 5px;
    border: 1px solid var(--global-divider-color, #dee2e6);
    color: var(--global-text-color-light, #64748b);
  }
  .cisl-project-title {
    font-size: 1.25rem;
    font-weight: 700;
    margin: 0.15rem 0 0.3rem 0;
    line-height: 1.3;
  }
  .cisl-meta-line {
    font-size: 0.82rem;
    color: var(--global-text-color-light, #64748b);
    margin-bottom: 0.55rem;
    line-height: 1.45;
  }
  .cisl-stack-line {
    font-size: 0.76rem;
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    padding: 0.25rem 0.55rem;
    border-radius: 6px;
    background: var(--global-bg-color, #f1f5f9);
    border: 1px solid var(--global-divider-color, #e2e8f0);
    margin-bottom: 0.65rem;
    display: inline-block;
  }
  .cisl-body-text {
    font-size: 0.9rem;
    line-height: 1.55;
    margin-bottom: 0.6rem;
  }
  .cisl-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-top: 0.75rem;
    padding-top: 0.7rem;
    border-top: 1px solid var(--global-divider-color, #e2e8f0);
  }
  .cisl-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.36rem 0.75rem;
    font-size: 0.8rem;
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
    margin-top: 0.75rem;
    padding: 0.8rem 0.95rem;
    border-radius: 8px;
    background: var(--global-bg-color, #f8fafc);
    border: 1px solid var(--global-divider-color, #e2e8f0);
    font-size: 0.82rem;
  }
  .cisl-drawer pre {
    margin: 0;
    white-space: pre-wrap;
    font-size: 0.76rem;
  }
</style>

<div class="cisl-projects-wrap">

  <!-- Filter Bar -->
  <div class="cisl-filter-bar" role="tablist">
    <button type="button" class="cisl-filter-btn active" data-filter="all">All Cooperative Perception (3)</button>
    <button type="button" class="cisl-filter-btn" data-filter="infrastructure">Infrastructure-Based (V2I)</button>
    <button type="button" class="cisl-filter-btn" data-filter="v2v">Vehicle-to-Vehicle (V2V)</button>
  </div>

  <!-- ================================================================= -->
  <!-- PROJECT 1: VCam (Infrastructure-Based Cooperative Perception)     -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="cooperative-perception infrastructure">
    <div class="cisl-card-grid">
      <div class="cisl-visual-col">
        <div class="cisl-figure-box">
          <div class="cisl-figure-frame" style="--fig-ratio: 16 / 6.2;">
            <object data="{{ '/assets/pdf/Fig6.pdf' | relative_url }}#toolbar=0&navpanes=0&scrollbar=0&view=FitH"
                    type="application/pdf">
              <a href="{{ '/assets/pdf/Fig6.pdf' | relative_url }}" target="_blank">View VCam Overview (PDF)</a>
            </object>
          </div>
          <div class="cisl-figure-caption">
            <strong>VCam Overview:</strong> Roadside cameras project detections onto a shared top-down satellite plane (OGH + RWBF) for ego-AV self-localization (STVP).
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
            <div class="cisl-metric-val">&lt;30 ms</div>
            <div class="cisl-metric-lbl">E2E Latency</div>
          </div>
        </div>
      </div>

      <div>
        <div class="cisl-badges">
          <span class="cisl-badge">Infrastructure-Based Cooperative Perception</span>
          <span class="cisl-badge-neutral">May 2025 – Dec. 2026</span>
          <span class="cisl-badge-neutral">Submitted to ACM MobiSys 2027</span>
        </div>

        <h2 class="cisl-project-title">VCam: Extending Vehicle Vision with Existing Traffic Cameras</h2>

        <div class="cisl-meta-line">
          <strong><u>Kaleem Nawaz Khan</u></strong>, Dharmik Dineshkumar, Ananth Kamath, Hrishit Kotadia, Fawad Ahmad <em>(Rochester Institute of Technology)</em>
        </div>

        <div class="cisl-stack-line">
          Stack: ROS2, Python, OpenCV, SAM, DINOv2, Homography, Sensor Fusion
        </div>

        <p class="cisl-body-text">
          Fusing multiple 2D traffic cameras without depth is challenging, yet deploying expensive 3D sensors at every intersection is impractical. Instead of direct fusion, VCam aligns road orientations to project each camera onto a shared top-down view. It then merges duplicate vehicles based on alignment accuracy and confidence. Lastly, VCam combines GPS, past motion, and the onboard camera to locate an AV within the unified top-down view.
        </p>

        <div class="cisl-actions">
          <a href="{{ '/assets/pdf/Kaleem_Nawaz_Khan_VCIP_Mobisys_27.pdf' | relative_url }}" target="_blank" class="cisl-btn cisl-btn-primary">
            <i class="fa-regular fa-file-pdf"></i> Paper (PDF)
          </a>
          <button type="button" class="cisl-btn" onclick="toggleDrawer('vcam-bib')">
            <i class="fa-solid fa-quote-right"></i> BibTeX
          </button>
          <button type="button" class="cisl-btn" onclick="toggleDrawer('vcam-bench')">
            <i class="fa-solid fa-chart-bar"></i> Evaluation Highlights
          </button>
        </div>

        <div id="vcam-bib" class="cisl-drawer">
          <pre>@inproceedings{khan2026vcam,
  title     = {VCam: Extending Vehicle Vision with Existing Traffic Cameras},
  author    = {Khan, Kaleem Nawaz and Dineshkumar, Dharmik and Kamath, Ananth and Kotadia, Hrishit and Ahmad, Fawad},
  note      = {Submitted to ACM MobiSys 2027},
  year      = {2026}
}</pre>
        </div>

        <div id="vcam-bench" class="cisl-drawer">
          <ul style="margin: 0; padding-left: 1.2rem;">
            <li><strong>Ground-Plane Alignment:</strong> 0.3 m mean position error (7.3 px on LUMPI; 3.8 px on CARLA), outperforming D2-Net (5.3 m) and COTR (4.7 m).</li>
            <li><strong>Multi-Camera Fusion:</strong> Up to 93% recall and 90% F1-score at IoU 0.5; maintains &gt;90% recall across low to high traffic densities.</li>
            <li><strong>Lane-Level Localization:</strong> Correctly identifies ego vehicle in 96.8%–98.5% of frames on LUMPI without HD maps.</li>
            <li><strong>Real-Time Execution:</strong> 26 ms mean end-to-end latency on LUMPI (45 ms P95) and 29 ms on CARLA.</li>
          </ul>
        </div>
      </div>
    </div>
  </article>

  <!-- ================================================================= -->
  <!-- PROJECT 2: VRF (Infrastructure-Based Cooperative Perception)      -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="cooperative-perception infrastructure">
    <div class="cisl-card-grid">
      <div class="cisl-visual-col">
        <div class="cisl-figure-box">
          <div class="cisl-figure-frame" style="--fig-ratio: 16 / 8.5;">
            <object data="{{ '/assets/pdf/vrf_overview.pdf' | relative_url }}#toolbar=0&navpanes=0&scrollbar=0&view=FitH"
                    type="application/pdf">
              <a href="{{ '/assets/pdf/vrf_overview.pdf' | relative_url }}" target="_blank">View VRF Overview (PDF)</a>
            </object>
          </div>
          <div class="cisl-figure-caption">
            <strong>VRF Overview:</strong> Real-time 3D point-cloud registration and fusion between roadside infrastructure and connected vehicles.
          </div>
        </div>
      </div>

      <div>
        <div class="cisl-badges">
          <span class="cisl-badge">Infrastructure-Based Cooperative Perception</span>
          <span class="cisl-badge-neutral">ACM MobiSys 2024</span>
        </div>

        <h2 class="cisl-project-title">VRF: Vehicle Road-side Point Cloud Fusion</h2>

        <div class="cisl-meta-line">
          <strong><u>Kaleem Nawaz Khan</u></strong>, Ali Khalid, Yash Turkar, Karthik Dantu, Fawad Ahmad
        </div>

        <p class="cisl-body-text">
          Aligning and transmitting dense 3D LiDAR point clouds between roadside units and moving vehicles introduces high latency and coordinate drift. VRF performs low-latency, high-accuracy 3D point-cloud registration and cooperative fusion directly between roadside infrastructure and connected vehicles in real time.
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
    </div>
  </article>

  <!-- ================================================================= -->
  <!-- PROJECT 3: AVR (Vehicle-to-Vehicle Cooperative Perception)        -->
  <!-- ================================================================= -->
  <article class="cisl-project-card" data-categories="cooperative-perception v2v">
    <div class="cisl-card-grid">
      <div class="cisl-visual-col">
        <div class="cisl-figure-box">
          <div class="cisl-figure-frame" style="--fig-ratio: 16 / 6.5;">
            <object data="{{ '/assets/pdf/avr_overview.pdf' | relative_url }}#toolbar=0&navpanes=0&scrollbar=0&view=FitH"
                    type="application/pdf">
              <a href="{{ '/assets/pdf/avr_overview.pdf' | relative_url }}" target="_blank">View AVR Overview (PDF)</a>
            </object>
          </div>
          <div class="cisl-figure-caption">
            <strong>AVR Overview:</strong> Vehicle-to-vehicle (V2V) cooperative perception system enabling connected vehicles to share and fuse perception directly.
          </div>
        </div>
      </div>

      <div>
        <div class="cisl-badges">
          <span class="cisl-badge-v2v">Vehicle-to-Vehicle (V2V) Cooperative Perception</span>
          <span class="cisl-badge-neutral">ACM 2026</span>
        </div>

        <h2 class="cisl-project-title">AVR: Vehicle-to-Vehicle Cooperative Perception</h2>

        <div class="cisl-meta-line">
          <strong><u>Kaleem Nawaz Khan</u></strong> et al. <em>(Rochester Institute of Technology)</em>
        </div>

        <p class="cisl-body-text">
          ARC carefully navigates the trade-off between latency and accuracy for point cloud alignment. ARC uses an anchor-based alignment technique to align vehicles to a common coordinate system. It minimizes latency by using grid-based spatial reasoning to perform alignment only in overlapping regions of the point clouds. ARC reuses the same spatial reasoning to selectively share only the most relevant data among vehicles.
        </p>

        <div class="cisl-actions">
          <a href="https://dl.acm.org/doi/pdf/10.1145/3774906.3800484" target="_blank" class="cisl-btn cisl-btn-primary">
            <i class="fa-regular fa-file-pdf"></i> Paper (ACM PDF)
          </a>
          <a href="https://doi.org/10.1145/3774906.3800484" target="_blank" class="cisl-btn">
            <i class="fa-solid fa-link"></i> ACM DOI
          </a>
          <button type="button" class="cisl-btn" onclick="toggleDrawer('avr-bib')">
            <i class="fa-solid fa-quote-right"></i> BibTeX
          </button>
        </div>

        <div id="avr-bib" class="cisl-drawer">
          <pre>@inproceedings{khan2026avr,
  title     = {AVR},
  author    = {Khan, Kaleem Nawaz and others},
  year      = {2026},
  publisher = {ACM},
  doi       = {10.1145/3774906.3800484}
}</pre>
        </div>
      </div>
    </div>
  </article>

</div>

<script>
  document.querySelectorAll('.cisl-filter-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.cisl-filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const filter = btn.getAttribute('data-filter');
      document.querySelectorAll('.cisl-project-card').forEach(card => {
        const cats = card.getAttribute('data-categories') || '';
        card.style.display = (filter === 'all' || cats.includes(filter)) ? 'block' : 'none';
      });
    });
  });

  function toggleDrawer(id) {
    const el = document.getElementById(id);
    if (!el) return;
    el.style.display = (el.style.display === 'block') ? 'none' : 'block';
  }
</script>
