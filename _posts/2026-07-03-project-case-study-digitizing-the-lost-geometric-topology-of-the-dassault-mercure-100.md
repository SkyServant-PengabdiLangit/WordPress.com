---
layout: post
title: "Project Case Study: Digitizing the Lost Geometric Topology of the Dassault Mercure 100"
date: 2026-07-03 14:01:37
wp_status: publish
---

<!-- wp:heading -->
<h2 class="wp-block-heading">The Data Deficit in Commercial Aerospace Heritage</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">In the execution of modern computational fluid dynamics (CFD) grids or high-fidelity flight simulation modeling, engineering archives present a major hurdle when dealing with vintage, short-haul 1970s aircraft. While standard commercial airframes like the early Boeing 737 variants are extensively documented in digital registries, the precise surface geometry for the rarest commercial projects of the jet age remains completely unmapped.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The underlying mathematical design of the <strong>Dassault Mercure 100</strong> is a prime example of this missing data gap.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":200} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/07/1cr-gmmf2_hx1ibuu8jab1q.png" alt="" class="wp-image-200" /></figure>
<!-- /wp:image -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Developed by the legendary French defense contractor Dassault, the Mercure was an ambitious attempt to port the advanced aerodynamics and structural agility of the delta-wing Mirage fighter lineage into a 150-seat commercial airliner. It was fast, highly efficient at cruise, and praised by test pilots for its responsive handling qualities.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">However, its engineering optimization proved to be its commercial undoing. It was optimized so aggressively for localized, short-haul European sectors that its minimized fuel volume capped its operational range at roughly 1,000 nautical miles. Consequently, only 12 airframes were ever built. With the few remaining models locked in static museum displays, their exact engineering lines have been completely absent from modern CAD ecosystems—until now.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Reconstruction Methodology: Parametric Surface Control</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This project was executed as a formal exercise in forensic geometric restoration rather than a quick, artistic polygonal mesh. To properly capture the complex structural flow designed by Dassault's engineering team, the entire airframe was reverse-engineered from surviving technical brochures, historical schematic offsets, and public dimension records inside SolidWorks using true parametric <strong>NURBS lofted surfaces</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">For aerodynamicists and CAD designers, establishing clean curvature continuity (G2 smoothing) while eliminating localized surface ripples along complex, blending reflection boundaries is an immense challenge.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>To achieve a wind-tunnel-grade surface mesh, the CAD reconstruction process was segmented into three primary structural blocks:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Fuselage and Swept Empennage:</strong> Developing a continuous, fluid loft from the nose cone down the cylindrical pressurized cabin section, tapering into a sharply swept, high-aspect tail assembly.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Fighter-Derived Wing Architecture:</strong> Mapping out the clean wing profiles, advanced leading-edge slat locations, and custom fairing pylons inherited from Dassault's military high-lift research.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Propulsion Systems:</strong> Rebuilding the distinctive, scale-accurate nacelle structures housing the classic under-wing Pratt &amp; Whitney JT8D low-bypass turbofans.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:code {"tokenizedLines":[[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgQUVST1NQQUNFIERJR0lUSVpBVElPTiBXT1JLRkxPVyAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgIFtBcmNoaXZhbCBQYXBlciBTa2V0Y2hlc10gLS0tPiBbUGFyYW1ldHJpYyBOVVJCUyBTdXJmYWNlIExvZnRpbmddICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgfCAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdiAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgIFtDRkQgQWVyb2R5bmFtaWMgQW5hbHlzaXNdIDwtLS0gW1dpbmQtVHVubmVsIEdyYWRlIFdhdGVydGlnaHQgTWVzaF0gICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgfCAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdiAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgW1NsaWNlci1SZWFkeSAzRCBQcmludGluZyBBc3NldHNdICAgICAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[[""]],[[""]]]} -->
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
|                                   &#091;Slicer-Ready 3D Printing Assets]        |
|                                                                            |
+----------------------------------------------------------------------------+


</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The resulting digital asset delivers an absolute mathematical blueprint that holds perfect fidelity whether it is imported into a numerical fluid solver or prepared for additive manufacturing.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Additive Manufacturing Integration: Slicer Optimization</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">While digital parametric lines preserve history on a storage drive, physical fabrication allows you to study those lines on your workbench. To share this project with scale modelers, makers, and aerospace hobbyists, the finalized geometry has been compiled into a production-ready <strong>3D Printing Toolkit (STL &amp; 3MF layouts)</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The entire mesh assembly has been structurally optimized to completely eliminate non-manifold errors, slicing anomalies, or thin-wall collapses:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>High-Resolution Watertight Splines:</strong> The meshes are cleanly stitched and pre-repaired for flawless slicing.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Universal Native Compatibility:</strong> Tested and configured for native layout loading across Cura, PrusaSlicer, Bambu Studio, and Orca-Slicer.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Parametric Scale Versatility:</strong> Exported at a baseline scale of 1:150, the geometry maintains sharp detail when scaled up or down to industry-standard 1:144, 1:72, or 1:48 model matrices.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Slicing Configurations for FDM and SLA Bench Builds</h3>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Because the CAD geometry maintains absolute scale precision, delicate flight surfaces like the wing trailing edges and engine nacelle intake lips are exceptionally thin.<sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">If you are fabricating this aircraft using a standard Fused Deposition Modeling (FDM) printer, it is highly recommended to <sup></sup>swap down to a fine <strong>0.2 mm nozzle</strong> setup to ensure your slicer does not drop these micro-scale walls. For museum-grade smoothness that fully captures these fighter-derived lines, a resin-based SLA printer will yield flawless results on your desk. &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Preserving Aerospace History</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The Mercure 100 belongs in active digital and physical spaces, not just dusty 50-year-old paper archives. By translating these vintage lines into modern interactive files, we ensure that the design choices, successes, and fascinating engineering compromises of the 1970s jet age remain accessible to the next generation of aerospace minds.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The complete launch compilation toolkit is available for <strong>€10</strong>. Every download serves as an independent, coffee-fueled research grant that goes directly toward funding the upcoming development phases of this pipeline—including full-scale open CFD aerodynamic plotting matrices and laser-cut radio cont<sup></sup>rol (RC) flight models. &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">If you want to skip the tedious blueprint tracking, grab a piece of pristine historical CAD, and support an independent student creator, you can find the repository here:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>🚀 <strong><a target="_blank" rel="noopener" href="https://payhip.com/b/oOZPV">Get the Dassault Mercure 100 3D Print Pack on Payhip</a></strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">If you drop this model into your local slicer or print it out for your display shelf, drop a comment or share your progress below—I would love to see your physical workbench configurations and completed prints. Clear skies!<sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->
