---
layout: post
title: "Resurrecting Berlin Tegel (EDDT): Reactivating Ghost Navdata &amp; Cold-War Heritage in X-Plane 12"
date: 2026-10-31 16:34:00
wp_status: publish
---

<!-- wp:paragraph -->
<p><em>How geospatial raster masking, WED priority layering, and legacy navdata recovery brought Germany’s iconic hexagonal terminal back to life.</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In real-world aviation history, November 8, 2020, marked the end of an era: Berlin Tegel Airport (EDDT/TXL) officially closed its doors to commercial air traffic.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":656,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1agjel_wl3epotkzsvixzmw.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-656" /><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In vanilla X-Plane 12, this real-world decommissioning leaves simulator pilots with a ghost airfield. The default Gateway scenery reflects EDDT’s deactivated state—replete with crossed-out active runways, missing instrument approaches, stripped frequency listings, and dead taxi routing.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":655,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1undcq6uvxrtbf9moc30c-a.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-655" /><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>At <strong>OKB-1 Creative Design Bureau</strong>, we refuse to let iconic aviation heritage fade into simulator obsolescence. This release fully restores Berlin Tegel to its peak <strong>2019 operational state</strong>, reactivating legacy navigation data, instrument approaches, and active ground-routing networks so you can fly into Tegel as if it never closed.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Engineering Problem: The "Ghost Airport" Paradox</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>When an airfield is decommissioned in real life, default flight simulator databases strip out its active infrastructure:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":654,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/1cjjxsx9s7tvbykudbakaqw.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-654" /><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:code {"tokenizedLines":[[["WyBERUZBVUxUIFhQMTIgR0hPU1QgU1RBVEUgXSAgICAgICAgICAgICBbIE9LQi0xIDIwMTkgUkVTVE9SQVRJT04gXQ=="]],[["ICBEZWFjdGl2YXRlZCBOYXZpZ2F0aW9uIERhdGEgICAgICAgICAgICAgIFJlLUFjdGl2YXRlZCBJTFMgJiBWT1IgQXBwcm9hY2hlcw=="]],[["ICDilJzilIDilIAgWC1NYXJrZWQgUnVud2F5cyAgICAgICAgICAgICAgICAgICAgIOKUnOKUgOKUgCBVbm1hcmtlZCBBY3RpdmUgVGFybWFj"]],[["ICDilJzilIDilIAgTWlzc2luZyBUZXJtaW5hbCBSb3V0aW5nICAgICAgICAgICAgIOKUnOKUgOKUgCBGdWxseSBNYXBwZWQgR3JvdW5kIEFUQyBSb3V0ZXM="]],[["ICDilJTilIDilIAgQXV0b2dlbiBHaG9zdCBUb3duICAgICAgICAgICAgICAgICAgIOKUlOKUgOKUgCAyMDE5IEdlb0Jhc2lzLUJCIE9ydGhvIExheWVyaW5n"]],[[""]]]} -->
<pre class="wp-block-code"><code>&#091; DEFAULT XP12 GHOST STATE ]             &#091; OKB-1 2019 RESTORATION ]
  Deactivated Navigation Data              Re-Activated ILS &amp; VOR Approaches
  ├── X-Marked Runways                     ├── Unmarked Active Tarmac
  ├── Missing Terminal Routing             ├── Fully Mapped Ground ATC Routes
  └── Autogen Ghost Town                   └── 2019 GeoBasis-BB Ortho Layering

</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>To reverse this without breaking X-Plane 12.1.2+ engine physics and lighting, we engineered two distinct package editions tailored to different hardware setups and scenery workflows.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Two Paths to Restoration: Choose Your Edition</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">1. EDDT 2019 Gateway Modernized Edition</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>The Concept:</strong> Built directly upon an updated X-Plane 12 gateway layout framework and modernized specifically for XP12's native physics and lighting.<img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/e7c10-1knxtz0dqic1dtlshbibqva.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" target="_blank" rel="noopener">KoFi</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Best For:</strong> Pilots who prefer lightweight frame-rate efficiency, native autogen terrain integration, standard procedural airport rendering, and seamless default gateway taxi routing.<img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/9a84f-18blxxirvbnb6gmlywlbbtg.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" target="_blank" rel="noopener">KoFi</a></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">2. EDDT 2019 Orthophoto Immersive Edition</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>The Concept:</strong> A comprehensive geospatial overhaul. The entire ground surface—aprons, runways, high-speed turnoffs, and tarmac zones—was stripped and rebuilt using high-resolution georeferenced raster masks derived from <strong>GeoBasis Brandenburg (GeoBasis-BB)</strong> survey data.<img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/120cf-1nicudt8vejiumkwxwh3a7a.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" target="_blank" rel="noopener">KoFi</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Environment Detail:</strong> Custom polygon layering aligned with historical 2019 aerial imagery, featuring modified 3D Laminar assets to replicate surrounding urban Berlin layouts—including gabled residential housing blocks, dense forest coverage, and localized vehicle parking zones.<img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/a632c-1tni_v40-isxqdpj1gycuba.png" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" target="_blank" rel="noopener">KoFi</a></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p>🌐 <strong>Archival Data Mirror &amp; Attribution:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Raw packaged GeoTIFF assets utilized in this orthophoto pipeline are hosted on the<a target="_blank" rel="noopener" href="https://archive.org/details/Orthophoto_EDDT_2019">Internet Archive Mirror</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>Data License: Datenlizenz Deutschland - Namensnennung - Version 2.0 (dl-de/by-2-0).</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>Attribution Notice: Contains modified aerial imagery from GeoBasis-DE/LGB. Quelle: (c) GeoBasis-DE/LGB, dl-de/by-2-0.</em></p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Scenery Documentation &amp; Installation Guide</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To ensure X-Plane 12 loads your restored Tegel layout over default global assets, follow this installation hierarchy:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true,"start":1} -->
<ol start="1" class="wp-block-list"><!-- wp:list-item -->
<li>Download and extract the project folder: <code>EDDT - Berlin Tegel</code>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Move the entire folder into your X-Plane 12 Custom Scenery directory:<code>X-Plane 12/Custom Scenery/EDDT - Berlin Tegel/</code></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Launch X-Plane 12 once to update <code>scenery_packs.ini</code>, then close the simulator.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Open <code>Custom Scenery/scenery_packs.ini</code> in any text editor and ensure <code>EDDT - Berlin Tegel</code> sits <strong>ABOVE</strong> <code>Global Scenery/Global Airports/</code>:</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:code {"tokenizedLines":[[["U0NFTkVSWV9QQUNLIEN1c3RvbSBTY2VuZXJ5L0VERFQgLSBCZXJsaW4gVGVnZWwv"]],[["Li4u"]],[["U0NFTkVSWV9QQUNLIEdsb2JhbCBTY2VuZXJ5L0dsb2JhbCBBaXJwb3J0cy8="]],[[""]]]} -->
<pre class="wp-block-code"><code>SCENERY_PACK Custom Scenery/EDDT - Berlin Tegel/
...
SCENERY_PACK Global Scenery/Global Airports/

</code></pre>
<!-- /wp:code -->

<!-- wp:list {"ordered":true,"start":5} -->
<ol start="5" class="wp-block-list"><!-- wp:list-item -->
<li>Launch X-Plane 12 and enjoy flying to/from Tegel!</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p>🛠️ <strong>Developer &amp; WED Editing Note:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If you are modifying this package inside WorldEditor (WED), always use <code>File -&gt; Export Scenery Pack</code> to compile the binary <code>.dsf</code> file into <code>Earth nav data/+50+010/EDDT.dsf</code>. If visual changes do not reflect immediately in-sim, hit <code>Ctrl + R</code> to reload scenery or delete the cached <code>EDDT.dsf</code> prior to exporting from WED.</p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Get the Scenery &amp; Support the Bureau</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Whether you're executing an IFR approach in marginal weather using re-activated navdata or flying a low-level visual approach over West Berlin, this restoration captures the raw energy of Tegel's prime operational years.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>Whether you’re executing an IFR approach in marginal weather using re-activated navdata or flying a low-level visual approach over West Berlin, this restoration captures the raw energy of Tegel’s prime operational years.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>👉 <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank"><strong>Get the EDDT 2019 Package on KoFI</strong></a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>👉 <a href="https://archive.org/details/Orthophoto_EDDT_2019" rel="noopener" target="_blank"><strong>Get the EDDT 2019 Orthophoto here</strong></a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>👉 <a href="https://ko-fi.com/s/fcea68aeb3" rel="noopener" target="_blank"><strong>Support OKB-1 Projects on Ko-fi</strong></a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>👉 <a href="https://creativedesigns840.gumroad.com/coffee" rel="noopener" target="_blank"><strong>Buy the Bureau a Coffee</strong></a></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>As many members are aware, I have been working on restoring forgotten and historical airfields across the simulation world.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>While developing the Johannisthal Field and Devau Airstrip, I noticed that flying out of the default X-Plane 12 native Tempelhof (EDDI). Just like Tegel, it will leaves you in an empty ghost town lacking 3D objects, with layouts constrained by automated WEDbot geometry. I decided to take matters into my own hands and properly reactivate these classic historical hubs.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The pipeline currently covers Tempelhof, Tegel, and the original Schönefeld runway as a starting baseline, extending outward to historical regional airports like Munich Riem (I’ll designated as <strong>EDDMX</strong> to prevent any routing conflicts with modern Munich).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>To keep the main community sections clean and avoid cluttering existing threads, I am housing all progress updates and media under a dedicated tracking thread. You can follow the ongoing blog and newsletter updates over at the <a href="https://forums.x-plane.org/forums/topic/352603-germany-lost-airport-restoration-project/" rel="noopener" target="_blank">Germany Lost Airport Restoration Project</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Here is a look at some of the work-in-progress snapshots from the build:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":647,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/0g8vnrxtvrs9todvf.png" alt="" class="wp-image-647" /><figcaption class="wp-element-caption">Berlin Tempelhof WIP X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":662,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/0dyuw_wykz4iqxxzk.png" alt="" class="wp-image-662" /><figcaption class="wp-element-caption">Berlin Johannisthal Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":658,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/076ir3ozg0dwwzaul.png" alt="" class="wp-image-658" /><figcaption class="wp-element-caption">Konigsberg Devau Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":652,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/0inlcx_i3pr4rhzio.png" alt="" class="wp-image-652" /><figcaption class="wp-element-caption">Berlin Johhanisthal Re-Imagined X-Plane 12 available in <a href="https://ko-fi.com/s/68affec7e2" rel="noopener" target="_blank">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>If you are interested in my work, then feel free to join into <a href="https://forums.x-plane.org/forums/topic/352603-germany-lost-airport-restoration-project/" rel="noopener" target="_blank"><strong>Forum Updates</strong></a><strong>:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>I will be posting regular Work-In-Progress (WIP) development logs, screenshot breakdowns, and technical notes right here in this thread.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Early Access &amp; Testing:</strong> For community members who want to test early WIP builds and support the modeling process, early access files and supporter tiers are available on my <a href="https://ko-fi.com/okb1creativedesignbureau" target="_blank" rel="noopener">OKB-1 Ko-fi Page</a>.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>GALLERY:</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>GALLERY:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":635,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!m3QE!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8e634a4f-e95a-4df0-9a4a-9768377fee33_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f8e634a4f-e95a-4df0-9a4a-9768377fee33_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-635" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":653,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!dP2J!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffd057713-d759-49a5-9279-68832a532207_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2ffd057713-d759-49a5-9279-68832a532207_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-653" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":640,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!FOg7!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F27d9006a-89ff-4ac4-9629-739e9ead6894_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f27d9006a-89ff-4ac4-9629-739e9ead6894_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-640" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":648,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!M5p0!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4eefc758-c954-4a43-bbf2-2fafd66033d9_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f4eefc758-c954-4a43-bbf2-2fafd66033d9_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-648" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":630,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!rpXF!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F21c24361-c862-4fce-bb40-119a90ea4ab4_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f21c24361-c862-4fce-bb40-119a90ea4ab4_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-630" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":638,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!S5TP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F868d3c3f-1bc2-4426-93d3-7a99f9c4034b_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f868d3c3f-1bc2-4426-93d3-7a99f9c4034b_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-638" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":639,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!lGzb!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F199e97bd-f8f4-413e-883f-919a1dcbc2ba_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f199e97bd-f8f4-413e-883f-919a1dcbc2ba_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-639" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":627,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!SyaK!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F40c97dda-fbd4-4d8d-9a30-4b700edffc33_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f40c97dda-fbd4-4d8d-9a30-4b700edffc33_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-627" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":633,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!nSVt!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbc5ec22a-ef59-42eb-9cbc-560b12a8fffe_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fbc5ec22a-ef59-42eb-9cbc-560b12a8fffe_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-633" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":628,"width":"1000px","height":"auto","aspectRatio":"1.7761989342806395","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!OEBP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9012d787-f6c0-4ac2-94cf-1793be0ed752_1000x563.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f9012d787-f6c0-4ac2-94cf-1793be0ed752_1000x563.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-628" style="aspect-ratio:1.7761989342806395;width:1000px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":643,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!wbOV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faa5523df-f725-4c40-b054-a1b1d3ffa9d4_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2faa5523df-f725-4c40-b054-a1b1d3ffa9d4_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-643" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">Berlin Tegel EDDT Re-Imagine X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":649,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!xNjO!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2f19523e-052e-4e4e-be4a-d4a76e688536_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f2f19523e-052e-4e4e-be4a-d4a76e688536_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-649" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":659,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!5nj3!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fae66059a-1d4f-4b2b-8015-2d532befc76b_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fae66059a-1d4f-4b2b-8015-2d532befc76b_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-659" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":645,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!wbtz!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6754456d-ba69-4ace-8fad-d9adb55840d7_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f6754456d-ba69-4ace-8fad-d9adb55840d7_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-645" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":642,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!78-t!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Faf4da238-cb6c-467d-b8e2-ca66f537d2de_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2faf4da238-cb6c-467d-b8e2-ca66f537d2de_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-642" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":636,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!eoMT!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa819a1ec-2e82-4b68-8320-3926a0bef94b_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fa819a1ec-2e82-4b68-8320-3926a0bef94b_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-636" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":634,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!0gxq!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc88c6ec6-70ed-4c39-9851-bfa557baa65d_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fc88c6ec6-70ed-4c39-9851-bfa557baa65d_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-634" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":644,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!qv8S!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5c7ed6c3-6683-4fd8-9c03-1cb3c0fe4eb7_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f5c7ed6c3-6683-4fd8-9c03-1cb3c0fe4eb7_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-644" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":624,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!6bKh!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1c7d9174-1d62-4bb8-9906-36ca46514b6d_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f1c7d9174-1d62-4bb8-9906-36ca46514b6d_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-624" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":629,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!BnWV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe4ccaebb-0549-42c1-9a7c-41fd09a9de12_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fe4ccaebb-0549-42c1-9a7c-41fd09a9de12_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-629" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":650,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!jehO!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7c3ec01d-f98b-4c37-bfe7-6ea4760cde3b_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f7c3ec01d-f98b-4c37-bfe7-6ea4760cde3b_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-650" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":632,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!l1eS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fee0fe07a-1e85-491d-80df-bc7798f004ab_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fee0fe07a-1e85-491d-80df-bc7798f004ab_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-632" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":625,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!7w6n!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff59f727d-7fb1-4099-80bc-c8744a46c090_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2ff59f727d-7fb1-4099-80bc-c8744a46c090_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-625" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":637,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!aUvr!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F800704ad-a206-4bee-98f2-9f82fe151f4d_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f800704ad-a206-4bee-98f2-9f82fe151f4d_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-637" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":631,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!2G6n!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F36b073b6-bccf-44b5-a247-9435fcf24f0e_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f36b073b6-bccf-44b5-a247-9435fcf24f0e_750x422.jpg" alt="" class="wp-image-631" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" /></a><figcaption class="wp-element-caption">captiimage of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":660,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!m5JN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc336c8cb-71b1-4b93-839b-1d5798c8b8d2_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fc336c8cb-71b1-4b93-839b-1d5798c8b8d2_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-660" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>GATEWAY VERSION RE-ACTIVATED:</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":657,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!K7YP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3623890b-8cca-48d2-8fd7-5d51dd981247_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f3623890b-8cca-48d2-8fd7-5d51dd981247_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-657" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":641,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!s1Zo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F81cc1535-89d6-4d01-ada5-81ff9d22ac73_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f81cc1535-89d6-4d01-ada5-81ff9d22ac73_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-641" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":663,"width":"500px","height":"auto","aspectRatio":"1.7793594306049823","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!YZS_!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F309075e0-ea92-46e6-9c30-ab5d9290e53f_500x281.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f309075e0-ea92-46e6-9c30-ab5d9290e53f_500x281.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-663" style="aspect-ratio:1.7793594306049823;width:500px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":646,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!ATk5!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F90709efa-0d7c-4c82-876a-b8cf8384c582_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f90709efa-0d7c-4c82-876a-b8cf8384c582_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-646" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":626,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!Uv39!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F662e884d-43fc-4d2e-99f0-44e608dc7c3c_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f662e884d-43fc-4d2e-99f0-44e608dc7c3c_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-626" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":651,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!OcuM!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fab34aedf-869d-41b7-935d-461d530171ff_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2fab34aedf-869d-41b7-935d-461d530171ff_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-651" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:image {"id":661,"width":"750px","height":"auto","aspectRatio":"1.7772511848341233","linkDestination":"custom"} -->
<figure class="wp-block-image is-resized"><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!v2Et!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F856666a3-7da4-4d86-adc3-94839b3290c8_750x422.png" target="_blank" rel="noopener"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/10/https3a2f2fsubstack-post-media.s3.amazonaws.com2fpublic2fimages2f856666a3-7da4-4d86-adc3-94839b3290c8_750x422.jpg" alt="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" class="wp-image-661" style="aspect-ratio:1.7772511848341233;width:750px;height:auto" title="image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in KoFi" /></a><figcaption class="wp-element-caption">image of Berlin Tegel EDDT Re-Imagined X-Plane 12 available in <a target="_blank" rel="noopener" href="https://ko-fi.com/s/68affec7e2">KoFi</a></figcaption></figure>
<!-- /wp:image -->
