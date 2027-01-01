---
layout: post
title: "Reconstructing Johannisthal-Adlershof (1928): Digitizing the Birthplace of German Aviation in X-Plane 12"
date: 2026-11-04 16:22:00
wp_status: publish
---

<!-- wp:paragraph -->
<p><em>How 1928 aerial survey imagery, historic 1916 manufacturer hangar georeferencing, and multi-directional runway modeling brought Germany’s legendary Motorflugplatz back to life.</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Long before Berlin Tegel (EDDT) or Tempelhof (EDDI) dominated the skies of Central Europe, a sprawling field southeast of Berlin served as the epicentrum of early powered flight: <strong>Motorflugplatz Johannisthal-Adlershof</strong>. Opened in 1909 as Germany’s first commercial airfield, Johannisthal was not merely a landing strip, it was the industrial engine and research cradle of early 20th-century aviation.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":678,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1skz5um4bah1zkb77uchclw.png" alt="image of Motorflugplatz Johannisthal-Adlershof in X-Plane 12" class="wp-image-678" /><figcaption class="wp-element-caption"><a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Motorflugplatz Johannisthal-Adlershof in X-Plane&nbsp;12</strong></a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In modern desktop flight simulation, Johannisthal is either absent or rendered as a reduced flatland (which I previously constructed as a modern General Aviation / glider strip). At <strong>OKB-1 Creative Design Bureau</strong>, we reconstructed the field as it stood during its operational golden era in <strong>1928</strong>, restoring its multi-directional runway layout and historic aerospace manufacturing compounds directly from archival aerial survey photography.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">1. Georeferencing the Baseline: 1916 Aero-Manufacturer Anchors</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To achieve sub-meter historical alignment across X-Plane 12’s terrain mesh, we anchored our WorldEditor (WED) spatial reference framework directly to the preserved architectural footprints of <strong>1916 Imperial German aero-engine and airframe factories</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Plaintext</p>
<!-- /wp:paragraph -->

<!-- wp:code {"tokenizedLines":[[["WyBBUkNISVZBTCAxOTI4IEFFUklBTCBTVVJWRVkgXSAgICAgICBbIFdFRCBHRU9SRUZFUkVOQ0VEIExBWU9VVCBd"]],[["ICBIaXN0b3JpY2FsIEhhbmdhciBBbmNob3JzICAgICAgICAgICAgIENhbGlicmF0ZWQgUmFtcCBTdGFydHM="]],[["ICDilJzilIDilIAgQWxiYXRyb3MgRmx1Z3pldWd3ZXJrZSAgICAgICAgICAgIOKUnOKUgOKUgCBIZWF2eSBUcmFuc3BvcnQgLyBNYWlsIFJhbXAgTm9kZXM="]],[["ICDilJzilIDilIAgUnVtcGxlciwgTFZHICYgU2llbWVucy1TY2h1Y2tlcnQg4pSc4pSA4pSAIFNwZWNpYWxpemVkIEVuZ2luZSBUZXN0IFBhZHM="]],[["ICDilJTilIDilIAgRGFpbWxlciAmIEJlbnogSGFuZ2FyIENvbXBsZXhlcyAgIOKUlOKUgOKUgCBBZXJvLUNsdWIgR2VuZXJhbCBBdmlhdGlvbiBBcHJvbnM="]],[[""]],[[""]],[[""]],[[""]]]} -->
<pre class="wp-block-code"><code>&#091; ARCHIVAL 1928 AERIAL SURVEY ]       &#091; WED GEOREFERENCED LAYOUT ]
  Historical Hangar Anchors             Calibrated Ramp Starts
  ├── Albatros Flugzeugwerke            ├── Heavy Transport / Mail Ramp Nodes
  ├── Rumpler, LVG &amp; Siemens-Schuckert ├── Specialized Engine Test Pads
  └── Daimler &amp; Benz Hangar Complexes   └── Aero-Club General Aviation Aprons




</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>By tracing structural boundaries from historic survey maps onto the 1928 raster overlays, we designated exact ramp start positions for every iconic manufacturer that once bordered the airfield:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Albatros Flugzeugwerke Ramp</strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Rumpler Flugzeugwerke Ramp</strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Siemens-Schuckert Flugzeugwerke Ramp</strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Luftverkehrsgesellschaft (LVG) AG Ramp</strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Flugzeugbau Merkur &amp; Göricke-Werke Ramps</strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Nationale Fluggesellschaft &amp; Local Aero-Club Aprons</strong><br><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/dda1d-1l5ot_pla8tonscvhlhd66w.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/b3484-1a7ywj96irondzltjukz0tq.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/0cda5-11ryejdo56td6jdbj3ngcqq.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/2edf5-1wjzefbspp4scdy_kxgiy7g.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/24e74-1fufui-wl4bpi8nu8fhyl4g.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/c3bef-1ed5yw0na7ilgtwcjde1r4a.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/557aa-10zilya_2fe5rc76dapvrcg.png"><br><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/165e2-1sxadpjulhp5-v7aa8k4nkg.png"><br></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading -->
<h2 class="wp-block-heading">2. Multi-Directional Grass Runway System</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Before the era of single-direction paved tarmac strips, major European airfields operated open multi-directional grass landing zones to ensure aircraft could always launch and land directly into the prevailing wind.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":677,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1kp1aw86qiidsrdoylua6za.png" alt="image of Motorflugplatz Johannisthal-Adlershof in X-Plane 12" class="wp-image-677" /><figcaption class="wp-element-caption"><a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Motorflugplatz Johannisthal-Adlershof in X-Plane&nbsp;12</strong></a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>While X-Plane 12’s ATC logic requires defined runway vectors, we mapped <strong>four primary operational runway vectors</strong> intersecting across the central airfield polygon<sup></sup>.</p>
<!-- /wp:paragraph -->

<!-- wp:quote {"className":""} -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p>✈️ <strong>Operational Capability:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Unlike modern grass glider strips, Johannisthal in 1928 featured usable landing vectors <strong>exceeding 1.0 km in length</strong><sup></sup>. This gives simulator pilots ample ground roll distance to land heavy interwar airliners (Junkers G.24, F.13, Ford Trimotor), vintage warbirds, or even modern gravel-rated jets like the <strong>VFW-614</strong> or <strong>Boeing 737–200 Gravel Kit</strong>!</p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->

<!-- wp:heading -->
<h2 class="wp-block-heading">3. Industrial Infrastructure &amp; Research Compounds</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Surrounding the landing field, we populated the perimeter with detailed 3D representations of historic research facilities and engine manufacturing plants, including the precise hangar locations of early <strong>Deutsche Versuchsanstalt für Luftfahrt (DVL)</strong> facilities—the direct predecessor to modern German aerospace research centers (DLR).</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":679,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1py50voqsdjstdmguhbdeha.png" alt="image of Motorflugplatz Johannisthal-Adlershof in X-Plane 12" class="wp-image-679" /><figcaption class="wp-element-caption"><a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Motorflugplatz Johannisthal-Adlershof in X-Plane&nbsp;12</strong></a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Calibrated PBR Surface Materials:</strong> Custom grass and compacted earth polygons designed to reflect dynamic wetness and lighting under X-Plane 12’s physical atmosphere.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Historical Accuracy:</strong> Stripped away all modern 21st-century urban encroachment, restoring the expansive open perimeter boundaries of the late Weimar Republic era.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Technical Summary: Johannisthal-Adlershof 1928</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Location:</strong> Treptow-Köpenick, Berlin, Germany</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Historical Identifier:</strong> <code>EDBJ</code> / Johannisthal Feld</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Core Features:</strong> 4 multi-directional operational runway vectors, 1916 manufacturer hangar ramp starts (Albatros, Rumpler, Siemens-Schuckert, LVG, Daimler-Benz), 1.0km+ landing strips, and 1928 georeferenced raster underlays.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Compatibility:</strong> 100% Native X-Plane 12 WorldEditor (WED) pipeline.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":680,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1_aoueafsf8k8u20dqjleyw.png" alt="image of Motorflugplatz Johannisthal-Adlershof in X-Plane 12" class="wp-image-680" /><figcaption class="wp-element-caption"><a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Motorflugplatz Johannisthal-Adlershof in X-Plane&nbsp;12</strong></a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Experience the Dawn of German Flight</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Whether you are testing early biplane aerodynamics, conducting historic airmail runs across Central Europe, or pushing a modern STOL aircraft onto a 1920s turf airfield, Johannisthal-Adlershof 1928 delivers a true aviation time-machine.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>👉 <strong><a href="https://ko-fi.com/s/fcea68aeb3" target="_blank" rel="noopener">Support OKB-1 Projects &amp; Downloads on Ko-fi</a></strong><br><br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":678,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1skz5um4bah1zkb77uchclw.png" alt="image of Motorflugplatz Johannisthal-Adlershof in X-Plane 12" class="wp-image-678" /><figcaption class="wp-element-caption"><a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Motorflugplatz Johannisthal-Adlershof in X-Plane&nbsp;12</strong></a></figcaption></figure>
<!-- /wp:image -->
