---
layout: post
title: "Project Case Study: Reverse-Engineering and Digitizing the Lost Topology of the Dassault Mercure 100"
date: 2026-07-05 15:11:20
wp_status: publish
---

<!-- wp:heading -->
<h2 class="wp-block-heading">The Geometric Deficit in Aerospace Heritage</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In the execution of modern computational fluid dynamics (CFD) grids, performance optimization loops, and high-fidelity flight simulation modeling, engineers face a distinct archival hurdle when dealing with vintage, short-haul 1970s aircraft. While conceptual records and historical overviews are abundant for standard commercial platforms, the precise surface geometry for the rarest commercial projects of the jet age remains completely unmapped in digital registries.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://substackcdn.com/image/fetch/$s_!Hd3w!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6c15bd37-6c7e-48ec-b8bd-5d76cd084c5a_919x348.png" alt="" /></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The underlying mathematical design of the <strong>Dassault Mercure 100</strong> is a prime example of this data gap.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Developed by the legendary French defense contractor Dassault, the Mercure was a bold attempt to port the advanced aerodynamics and structural agility of the delta-wing Mirage fighter lineage into a 150-seat commercial airliner. It was fast, highly efficient at cruise, and praised by test pilots for its responsive, fighter-like handling qualities.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>However, its extreme engineering optimization proved to be its commercial undoing. It was designed so specifically for localized, short-haul European sectors that its minimized fuel volume capped its operational range at roughly 1,000 nautical miles. Consequently, only 12 airframes were ever built. With the few remaining models locked in static museum displays, their exact engineering lines have been completely absent from modern CAD ecosystems—until now.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Digitization Methodology: Parametric Surface Control</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>This project was executed as a formal exercise in forensic geometric restoration rather than a quick, low-poly artistic mesh. To properly capture the complex structural flow designed by Dassault's engineering team, the entire airframe was reverse-engineered from surviving technical brochures, historical schematic offsets, and public dimension records inside SolidWorks using true parametric <strong>NURBS lofted surfaces</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://substackcdn.com/image/fetch/$s_!m5gd!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F859f1cd2-614a-4778-b524-63a30ab53069_704x579.png" alt="" /></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>For aerodynamicists and CAD designers, establishing clean curvature continuity while eliminating localized surface ripples along complex, blending reflection boundaries is an immense challenge.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>To achieve a wind-tunnel-grade surface mesh, the CAD reconstruction process was segmented into three primary structural blocks:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Fuselage and Swept Empennage:</strong> Developing a continuous, fluid loft from the radar nose cone down the cylindrical pressurized cabin section, tapering into a sharply swept, high-aspect tail assembly.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Fighter-Derived Wing Architecture:</strong> Mapping out the clean wing profiles, advanced leading-edge slat locations, and custom fairing pylons inherited from Dassault's military high-lift research.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Propulsion Systems:</strong> Rebuilding the distinctive, scale-accurate nacelle structures housing the classic under-wing Pratt &amp; Whitney JT8D low-bypass turbofans.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:code {"tokenizedLines":[[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgQUVST1NQQUNFIERJR0lUSVpBVElPTiBXT1JLRkxPVyAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgIFtBcmNoaXZhbCBQYXBlciBTa2V0Y2hlc10gLS0tPiBbUGFyYW1ldHJpYyBOVVJCUyBTdXJmYWNlIExvZnRpbmddICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgfCAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdiAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgIFtDRkQgQWVyb2R5bmFtaWMgQW5hbHlzaXNdIDwtLS0gW1dpbmQtVHVubmVsIEdyYWRlIFdhdGVydGlnaHQgTWVzaF0gICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgfCAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdiAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgW1Byb2R1Y3Rpb24tUmVhZHkgRGVwbG95bWVudCBUaWVyc10gICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[[""]]]} -->
<pre class="wp-block-code"><code>+----------------------------------------------------------------------------+
|                       AEROSPACE DIGITIZATION WORKFLOW                      |
+----------------------------------------------------------------------------+
|                                                                            |
|   &#091;Archival Paper Sketches] ---&gt; &#091;Parametric NURBS Surface Lofting]        |
|                                                  |                         |
|                                                  v                         |
|   &#091;CFD Aerodynamic Analysis] &lt;--- &#091;Wind-Tunnel Grade Watertight Mesh]      |
|                                                  |                         |
|                                                  v                         |
|                                   &#091;Production-Ready Deployment Tiers]      |
|                                                                            |
+----------------------------------------------------------------------------+

</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>The resulting digital asset delivers an absolute mathematical blueprint that holds perfect fidelity whether it is imported into a numerical fluid solver or prepared for workshop fabrication.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">A Functional Design Ecosystem: Tailored Production Tiers</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To ensure this historical data delivers immediate utility across various workflows, the project architecture has been deployed across four specialized, factory-floor production tiers:</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">1. The CFD &amp; Aerodynamic Evaluation Matrix</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>For simulation hobbyists, aerodynamic researchers, and fluid dynamics students. This tier contains clean, un-deformed geometry tables ready to be meshed into external aerodynamic simulation grids to evaluate genuine 1970s fluid performance.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">2. The Additive Manufacturing Suite (STL &amp; 3MF)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Optimized directly for 3D printing applications. The model is baseline exported at a crisp 1:150 scale but holds total fidelity when scaled up or down to industry-standard 1:144, 1:72, or 1:48 layout matrices. It features fully verified slicing configurations across Cura, PrusaSlicer, Bambu Studio, and Orca-Slicer.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">3. The RC Maker &amp; Balsa Workshop Framework (DXF + 3MF)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Where traditional modeling craftsmanship meets digital metrology. Engineered explicitly for laser-cutters and scratch-builders, this specialized workshop pack provides up to <strong>48 high-resolution fuselage station cross-sections and wing rib vectors</strong> in DXF format. This allows builders to translate historical geometry seamlessly into structural balsa wood, plywood, or foam formers.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">4. Digital Topologies for Visualization</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Clean, organized mesh flows built to step directly into Blender or KeyShot for high-end rendering, digital art layouts, or historical livery asset design.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Keeping Aerospace Heritage Tangible</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The Mercure 100 belongs in active digital and physical workshops, not just dusty 50-year-old paper archives. By translating these vintage lines into modern interactive formats, we can ensure that the design choices, successes, and fascinating engineering compromises of the 1970s jet age remain accessible to the next generation of aerospace minds.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/07/87765-15vyopup1kf723pphaz3t3a.png" alt="" /></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The complete structural deployment tiers are available now for direct integration into your pipeline:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>🚀 <strong><a target="_blank" rel="noopener" href="https://payhip.com/b/ZoDzn">Explore the Dassault Mercure 100 CAD Restoration Project Pack on Payhip</a></strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If you load these files into your local slicer, map out a laser-cutting template on your balsa workbench, or drop the splines into an active numerical solver, leave a comment below—I would love to see ho<sup></sup>w this rare French airframe handles your specific creation workflow. Clear skies and happy spotting!</p>
<!-- /wp:paragraph -->
