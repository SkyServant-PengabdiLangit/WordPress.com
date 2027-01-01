---
layout: post
title: "Archival Geospatial Dataset: KH-9 HEXAGON Complete Corridor Bundle — Swaths A through J (D3C1215-100217F017)"
date: 2026-11-28 13:24:40
wp_status: publish
---

<!-- wp:paragraph -->
<p><em>An exhaustive technical field guide, historical landscape dossier, and orthorectification breakdown covering a continuous 10-swath, 3,282-GCP capture of declassified 10 April 1979 Cold War reconnaissance imagery across West Germany, East Germany, and western Poland—and why spending two months placing ground control points by hand is a grind you never need to repeat.</em></p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">1. The 3,282-GCP Reality Check: Why This Bundle Exists</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Anyone who has ever opened an unreferenced archival aerial or satellite scan inside QGIS knows the exact moment optimism turns into a marathon. At first, placing twenty or thirty tie-points feels straightforward. By the time you hit three hundred points on a single panoramic strip—and realize you still have nine more overlapping swaths to align across river basins, shifting agricultural grids, redeveloped urban districts, and Cold War border zones—manual georeferencing stops being a quick prep step and becomes a full-time engineering campaign.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":875,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1hcziwk86pr07i4fxcd2u4w.png" alt="image of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Long Stretch Full Swath" class="wp-image-875" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Long Stretch Full&nbsp;Swath</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Rectifying <strong>declassified USGS KH-9 HEXAGON roll <code>D3C1215-100217F017</code></strong> (captured <strong>10 April 1979</strong>) required <strong>3,282 verified ground control points (GCPs)</strong> across ten continuous segments (<strong>Swath A through Swath J</strong>). Every single tie-point had to be cross-checked against durable physical features—rural crossroads, bridge abutments, railway junctions, canal locks, church footprints, and surviving street corners—so panoramic film distortion could be resolved cleanly without tearing or warping neighboring terrain.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":873,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/17lsbbaz0-d7njjhmjsk3bg.png" alt="image of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 a tile" class="wp-image-873" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 a&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Doing that across a continuous west-to-east transect from <strong>Bad Bodenteich</strong> and the <strong>Altmark</strong> across the <strong>Elbe River</strong>, <strong>Westhavelland</strong>, <strong>Greater Berlin</strong>, and the <strong>Oder-Neisse frontier</strong> all the way to <strong>Świebodzin</strong> and <strong>Lake Lubinieckie</strong> takes roughly <strong>two months of concentrated manual work</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p><strong>Skip the Two-Month Grind — Get the Ready-to-Use Corridor Bundle:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>👉 <strong><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">Download the KH-9 HEXAGON Complete Corridor Bundle on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>👉 <strong><a href="https://okb1creativedesignbureau-spec.github.io/xplane_product_of_okb1creativedesignbureau/georeference/georeference.html" target="_blank">Browse the Full OKB-1 Georeference Catalogue</a></strong></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>All ten pre-rectified GeoTIFF swaths (<code>D3C1215-100217F017_a.tif</code> through <code>D3C1215-100217F017_j.tif</code>) come calibrated in <strong><code>EPSG:25833</code></strong> with <strong>Thin Plate Spline (TPS)</strong> transformations and <strong>Lanczos 6×6</strong> kernel resampling, letting you go straight into GIS analysis, historical cartography, or flight simulator scenery construction.</p>
<!-- /wp:paragraph --></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p>This post serves as <strong>Part 1</strong> of an upcoming series exploring the full corridor and individual swaths in granular detail—zooming in on border fortifications, former airfields, river crossings, urban districts, and cross-border land-use transformations.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">2. What Was the KH-9 HEXAGON Program—And Why Raw Archive Scans Are Just "Ungeotagged Photos"</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To appreciate why a rectified multi-swath bundle saves so much effort, it helps to understand what <strong>KH-9 HEXAGON</strong> actually was and how its imagery reaches the public today.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":871,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1rk5icq4qqbompcx-h4d52g.png" alt="image of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 b tile" class="wp-image-871" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 b&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Developed and operated during the height of the Cold War, <strong>KH-9 HEXAGON</strong> was a large-format American reconnaissance satellite system designed to solve a fundamental intelligence problem: earlier systems either gave wide-area coverage at coarse resolution or narrow spot coverage at high resolution. HEXAGON combined wide-swath panoramic stereo cameras with high-acuity mapping capabilities, allowing a single orbital pass to image vast geopolitical corridors hundreds of kilometers long while still resolving individual buildings, runway markings, rail yards, bridge spans, forest clearings, and high-voltage transmission towers.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Unlike modern Earth observation satellites that downlink digital raster arrays paired with onboard GNSS ephemeris, star-tracker attitude telemetry, and automated terrain-corrected GeoTIFF metadata, KH-9 was a <strong>physical wet-film system</strong>:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true,"start":1} -->
<ol start="1" class="wp-block-list"><!-- wp:list-item -->
<li><strong>Physical Film Strips in Orbit:</strong> Panoramic cameras exposed wide strips of high-resolution photographic film across curved platens, introducing complex non-linear optical and mechanical geometry across every frame.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Re-Entry Film Return Buckets:</strong> Exposed film rolls were spooled into recoverable re-entry capsules, ejected from orbit, and captured mid-air or recovered at sea before chemical processing on the ground.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Public Declassification as Geo-Agnostic Scans:</strong> When the U.S. Geological Survey (<strong>USGS</strong>) declassified and digitized these rolls for public access through <strong>USGS EarthExplorer</strong>, the resulting files were distributed as raw, unreferenced raster scans.</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>In practical GIS terms, a raw USGS KH-9 download is <strong>completely geo-agnostic</strong>. It has no coordinate reference system, no corner coordinates, no world file, and no internal polynomial model tying pixels to latitude and longitude. Left unrectified, a raw KH-9 strip is functionally no different from a giant, high-resolution family photograph without geotags: visually fascinating to scroll around in an image viewer, yet impossible to drop onto a map, intersect with vector shapefiles, drape over a digital elevation model (DEM), or align with modern orthophotos.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":872,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1w0ufeg9jq0ffvl9veygtjw.png" alt="image of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 c tile" class="wp-image-872" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 c&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Transforming ten raw panoramic strips into a cohesive, meter-accurate <strong><code>EPSG:25833</code> (ETRS89 / UTM zone 33N)</strong> mosaic absorbs that entire geometric burden up front—so researchers, historians, environmental analysts, and flight simulator developers can start analyzing data on day one instead of spending eight weeks placing tie-points.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">3. Why 10 April 1979 Is One of the Most Fascinating Cold War Captures Ever Released</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Among declassified Cold War reconnaissance rolls, <strong><code>D3C1215-100217F017</code></strong> stands out because a single continuous orbital swath captured <strong>three distinct political and economic landscapes</strong> on the exact same spring morning—10 April 1979—across territory that today spans <strong>two unified European nations (Germany and Poland)</strong>:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>The Federal Republic of Germany (West Germany):</strong> Rural Lower Saxony around Bad Bodenteich, Wittingen, and Hankensbüttel right up to the inner-German border zone.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The German Democratic Republic (East Germany / GDR):</strong> The Altmark agricultural belt, the Elbe crossings near Arneburg and Klietz, the Havelland lakes, divided Berlin, and the Brandenburg plains stretching east to the Oder River.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The Polish People's Republic (PRL):</strong> The border twin-city complex of Frankfurt (Oder) and Słubice, the Rzepin railway junction, the Lubusz Lakeland, and the corridor running east toward Świebodzin and Lake Lubinieckie.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":860,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1-bboqyewggkfy6midbmv2q.png" alt="geotif of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Long Stretch Full Swath" class="wp-image-860" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Long Stretch Full&nbsp;Swath</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Because all ten swaths were captured simultaneously under uniform early-spring foliage conditions (before dense summer leaf canopy obscures ground features), the imagery acts like a high-resolution X-ray of late-1970s Central European infrastructure:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Divided Germany, the Berlin Wall, and the Lesser-Known Western Perimeter:</strong> In <strong>Swath F (Greater Berlin &amp; Tegel)</strong> and <strong>Swath G (Eastern Berlin / Schöneiche)</strong>, the inner-city Berlin Wall cuts visibly through neighborhoods, canals, rail corridors, and parkland. Just as striking is what appears on the <strong>western flank of West Berlin</strong> across <strong>Swath E (Nauen / Falkensee Sector)</strong> and <strong>Swath F</strong>: the heavily engineered outer perimeter border strip separating western districts like <strong>Spandau, Staaken, Gatow, and Kladow</strong> from surrounding Brandenburg municipalities such as <strong>Falkensee, Dallgow-Döberitz, and Seeburg</strong>—a border zone far less remembered than the inner-city wall, yet starkly visible in 1979.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":870,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1jvabepjrnaymuabnjomf6q.png" alt="image of HEXAGON KH-9 1979 USGS DDR f tile" class="wp-image-870" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR f&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Former Luftwaffe Airfields Under VVS Control or Later Redeveloped:</strong> Across Brandenburg and the Altmark, pre-1945 German airfields appear either expanded into active Soviet Air Forces (<strong>VVS</strong>) installations with hardened aircraft shelters and lengthened concrete runways, or preserved in their late-1970s footprint decades before being redeveloped into residential districts, industrial parks, solar farms, or reforested nature reserves.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Cross-Border Evolution in Western Poland (Swaths H, I, and J):</strong> Crossing east from <strong>Frankfurt (Oder)</strong> into <strong>Słubice</strong>, <strong>Rzepin</strong>, <strong>Torzym</strong>, <strong>Łagów</strong>, and <strong>Świebodzin</strong> highlights dramatic multi-decade shifts—showing 1979 agricultural fields, rail marshaling yards, and forest edges prior to modern suburban housing estates (<em>osiedla</em>) and motorway corridors.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":879,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/14j5sncfrdaro1och5apfha.png" alt="image of HEXAGON KH-9 1979 USGS DDR i tile" class="wp-image-879" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR i&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Asynchronous Deforestation and Reforestation Across Three Historical States:</strong> Comparing 1979 woodland boundaries against contemporary imagery reveals distinct cycles of timber harvesting and plantation regrowth across West Germany, East Germany, and Poland—with major clearing and regeneration phases occurring earlier in certain Polish forestry sectors and shifting later across German sectors after reunification.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Legacy East German High-Voltage Powerlines Still Operating Today:</strong> High-voltage overhead transmission corridors (<em>Trassen</em>) from the East German era stand out clearly across Swaths B through H. Toggling transparency in QGIS between 1979 and 2026 shows dozens of those exact pylon paths aligned directly beneath powerlines still operating in today's unified German grid.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":874,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1jcc2-lal_xwz6v_pd5f6xa.png" alt="image of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 d tile" class="wp-image-874" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 d&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">4. Orthorectification Methodology: TPS, Lanczos 6×6, and <code>EPSG:25833</code></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Panoramic satellite photography cannot be accurately registered with simple affine transformations. Lens geometry, Earth curvature, panoramic sweep angle, and terrain relief introduce localized non-linear distortions from the center of the strip toward the edges.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Each swath in this bundle was processed using a standardized GIS workflow:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true,"start":1} -->
<ol start="1" class="wp-block-list"><!-- wp:list-item -->
<li><strong>Dense Local Control Networks (<code>218</code> to <code>539</code> GCPs per Swath):</strong> Control points were distributed densely across every strip—reaching <strong>539 GCPs</strong> in complex urban/suburban terrain around Eastern Berlin and Schöneiche (<strong>Swath G</strong>) and <strong>464 GCPs</strong> across the agricultural road grids of Salzwedel-Ost (<strong>Swath B</strong>).</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Thin Plate Spline (TPS) Transformation:</strong> TPS resolves non-linear spatial warping smoothly across dense control networks, locking verified ground features directly onto their true coordinates without rigid global shearing.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Lanczos 6×6 Kernel Resampling:</strong> Windowed sinc resampling preserves crisp edge contrast across road shoulders, railway tracks, runway markings, and building shadows without stair-stepped aliasing.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Unified Metric Projection (<code>EPSG:25833</code>):</strong> Every raster is delivered in <strong>ETRS89 / UTM zone 33N (<code>EPSG:25833</code>)</strong> for immediate edge-to-edge loading in QGIS, ArcGIS Pro, GDAL, or scenery tiling tools.</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:image {"id":880,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1bfe_ontqg8-9xinxn8tunq.png" alt="image of HEXAGON KH-9 1979 USGS DDR e tile" class="wp-image-880" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR e&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">5. Aggregated Georeferencing &amp; Technical Specifications</h3>
<!-- /wp:heading -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><td><strong>Specification</strong></td><td><strong>Value</strong></td></tr></thead><tbody><tr><td><strong>Included GeoTIFF Rasters</strong></td><td>10 Files (<code>D3C1215-100217F017_a.tif</code> – <code>D3C1215-100217F017_j.tif</code>)</td></tr><tr><td><strong>Transformation Model</strong></td><td>Thin Plate Spline (TPS)</td></tr><tr><td><strong>Resampling Kernel</strong></td><td>Lanczos 6×6</td></tr><tr><td><strong>Coordinate Reference System (CRS)</strong></td><td><code>EPSG:25833</code> (ETRS89 / UTM zone 33N)</td></tr><tr><td><strong>Combined Control Points</strong></td><td>3,282 Verified GCPs (across 10 individual QGIS georeferencing reports)</td></tr><tr><td><strong>TPS Mean Error Range</strong></td><td><code>2.28e-10</code> – <code>4.44e-09</code> px</td></tr><tr><td><strong>Capture Date</strong></td><td>10 April 1979</td></tr><tr><td><strong>Source Imagery</strong></td><td>Declassified USGS KH-9 HEXAGON roll <code>D3C1215-100217F017</code> (USGS EarthExplorer)</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:image {"id":878,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1hkojv9juffb_owyqw0b4pg.png" alt="image of HEXAGON KH-9 1979 USGS DDR g tile" class="wp-image-878" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR g&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">6. Included Swaths &amp; Calibration Matrix (Swaths A – J)</h3>
<!-- /wp:heading -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><td><strong>Swath</strong></td><td><strong>Corridor Sector</strong></td><td><strong>Target Raster</strong></td><td><strong>GCP Count</strong></td><td><strong>Mean Error [px]</strong></td></tr></thead><tbody><tr><td><strong>Swath A</strong></td><td>Bad Bodenteich Reconnaissance Sector</td><td><code>D3C1215-100217F017_a.tif</code></td><td>457 (0–456)</td><td><code>1.421e-09</code></td></tr><tr><td><strong>Swath B</strong></td><td>Salzwedel-Ost / Osterburg-West</td><td><code>D3C1215-100217F017_b.tif</code></td><td>464 (0–463)</td><td><code>4.44132e-09</code></td></tr><tr><td><strong>Swath C</strong></td><td>Arneburg Sector (Elbe River)</td><td><code>D3C1215-100217F017_c.tif</code></td><td>226 (0–225)</td><td><code>7.14556e-10</code></td></tr><tr><td><strong>Swath D</strong></td><td>Rathenow / Westhavelland</td><td><code>D3C1215-100217F017_d.tif</code></td><td>231 (0–230)</td><td><code>4.24056e-10</code></td></tr><tr><td><strong>Swath E</strong></td><td>Nauen / Falkensee Sector</td><td><code>D3C1215-100217F017_e.tif</code></td><td>218 (0–217)</td><td><code>5.89542e-10</code></td></tr><tr><td><strong>Swath F</strong></td><td>Greater Berlin &amp; Tegel</td><td><code>D3C1215-100217F017_f.tif</code></td><td>415 (0–414)</td><td><code>5.30825e-10</code></td></tr><tr><td><strong>Swath G</strong></td><td>Eastern Berlin / Schöneiche</td><td><code>D3C1215-100217F017_g.tif</code></td><td>539 (0–538)</td><td><code>4.41294e-09</code></td></tr><tr><td><strong>Swath H</strong></td><td>Oder-Neisse Border Sector</td><td><code>D3C1215-100217F017_h.tif</code></td><td>255 (0–254)</td><td><code>2.28247e-10</code></td></tr><tr><td><strong>Swath I</strong></td><td>Lubusz Voivodeship / Rzepin</td><td><code>D3C1215-100217F017_i.tif</code></td><td>259 (0–258)</td><td><code>1.21696e-09</code></td></tr><tr><td><strong>Swath J</strong></td><td>Świebodzin Corridor Extension</td><td><code>D3C1215-100217F017_j.tif</code></td><td>218 (0–217)</td><td><code>2.4074e-10</code></td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:image {"id":877,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1wkr5yt-0izmxrytgxx27pw.png" alt="image of HEXAGON KH-9 1979 USGS DDR h tile" class="wp-image-877" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR h&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">7. Sector-by-Sector Operational Overview (West to East)</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath A — Bad Bodenteich Reconnaissance Sector (<code>_a.tif</code>):</strong> Western border-entry approach spanning <strong>Bad Bodenteich</strong>, <strong>Wittingen</strong>, <strong>Hankensbüttel</strong>, and western <strong>Salzwedel</strong> (<code>457</code> GCPs; Mean Error: <code>1.421e-09</code> px). Captures the transition across the inner-German border zone between Lower Saxony (FRG) and Saxony-Anhalt/Altmark (GDR).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":867,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1ps1uaikt-gdnju5me1oacw.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath A" class="wp-image-867" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;A</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath B — Salzwedel-Ost / Osterburg-West (<code>_b.tif</code>):</strong> Western GDR interior corridor spanning <strong>Salzwedel-Ost</strong>, <strong>Beetzendorf</strong>, <strong>Apenburg</strong>, <strong>Bismark (Altmark)</strong>, and <strong>Osterburg-West</strong> (<code>464</code> GCPs; Mean Error: <code>4.44132e-09</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":864,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1cvk7iniml259ute1g-xoaq.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath A" class="wp-image-864" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;B</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath C — Arneburg Sector / Elbe River (<code>_c.tif</code>):</strong> Central-west river-crossing segment centered on <strong>Arneburg</strong>, <strong>Storkau (Elbe)</strong>, <strong>Hohengöhren</strong>, and <strong>Klietz</strong> (<code>226</code> GCPs; Mean Error: <code>7.14556e-10</code> px), featuring the Elbe River meanders and <strong>Truppenübungsplatz Klietz</strong>.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":869,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1a4uxce3jsoqu2jklsn2opg.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath C" class="wp-image-869" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;C</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath D — Rathenow / Westhavelland (<code>_d.tif</code>):</strong> Central reconnaissance segment covering <strong>Rathenow</strong>, <strong>Schollene</strong>, <strong>Hohenauen</strong>, <strong>Nennhausen</strong>, and the <strong>Westhavelland</strong> lake and canal basin (<code>231</code> GCPs; Mean Error: <code>4.24056e-10</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":862,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1sibwnlnx-dhohvrw64gasg.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath D" class="wp-image-862" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;D</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath E — Nauen / Falkensee Sector (<code>_e.tif</code>):</strong> Pre-Berlin western approach sector spanning <strong>Nauen</strong>, <strong>Brieselang</strong>, <strong>Wustermark</strong> rail yards, <strong>Elstal</strong>, <strong>Dallgow-Döberitz</strong>, and <strong>Falkensee</strong> (<code>218</code> GCPs; Mean Error: <code>5.89542e-10</code> px), showing the western perimeter of the Berlin Wall.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":865,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1q7fybexukxjzgq4kgpaa0g.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath E" class="wp-image-865" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;E</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath F — Greater Berlin &amp; Tegel (<code>_f.tif</code>):</strong> Core metropolitan swath capturing <strong>Greater Berlin</strong>, <strong>Berlin-Tegel Airport (EDDT)</strong>, <strong>Tempelhofer Feld (EDDI)</strong>, <strong>Spandau</strong>, <strong>Staaken</strong>, <strong>Charlottenburg</strong>, <strong>Tiergarten</strong>, <strong>Wedding</strong>, <strong>Prenzlauer Berg</strong>, <strong>Neukölln</strong>, and <strong>Gatow</strong> (<code>415</code> GCPs; Mean Error: <code>5.30825e-10</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":868,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1vpq98ie0cndphhx32d-qeq.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath F" class="wp-image-868" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;F</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath G — Eastern Berlin / Schöneiche (<code>_g.tif</code>):</strong> Eastern metropolitan and Brandenburg transition segment extending across <strong>Lichtenberg</strong>, <strong>Marzahn</strong>, <strong>Hellersdorf</strong>, <strong>Köpenick</strong>, <strong>Adlershof</strong>, <strong>Johannisthal</strong>, <strong>Schöneiche bei Berlin</strong>, <strong>Rüdersdorf</strong>, <strong>Erkner</strong>, and <strong>Strausberg</strong> (<code>539</code> GCPs; Mean Error: <code>4.41294e-09</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":866,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/16uddbovid9u2ju9eww9pzw.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath G" class="wp-image-866" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;G</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath H — Oder-Neisse Border Sector (<code>_h.tif</code>):</strong> Eastern Brandenburg approach to the Oder frontier spanning <strong>Fürstenwalde/Spree</strong>, <strong>Müncheberg</strong>, <strong>Seelow-Land</strong>, <strong>Briesen (Mark)</strong>, <strong>Lebus</strong>, and <strong>Mallnow</strong> (<code>255</code> GCPs; Mean Error: <code>2.28247e-10</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":863,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1hju0v9zfnsw3ofkgxnfpug.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath H" class="wp-image-863" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;H</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath I — Lubusz Voivodeship / Rzepin (<code>_i.tif</code>):</strong> Western Polish frontier corridor spanning <strong>Frankfurt (Oder)</strong>, <strong>Słubice</strong>, <strong>Rzepin</strong>, <strong>Kowalów</strong>, and western <strong>Lubusz Voivodeship</strong> (<code>259</code> GCPs; Mean Error: <code>1.21696e-09</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":861,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1k3-ongu9iwxpgdmyucdm9w.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath I" class="wp-image-861" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;I</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Swath J — Świebodzin Corridor Extension (<code>_j.tif</code>):</strong> Easternmost corridor extension spanning <strong>Torzym</strong>, <strong>Łagów</strong>, <strong>Lubrza</strong>, <strong>Mostki</strong>, and <strong>Świebodzin</strong> toward <strong>Lake Lubinieckie</strong> (<code>218</code> GCPs; Mean Error: <code>2.4074e-10</code> px).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:image {"id":876,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1y4awxtlfyfkvuta76jzzpq.jpeg" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath J" class="wp-image-876" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Georeferenced Swath&nbsp;J</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">8. Consolidated Corridor Gazetteer (All Locations Covered Across Swaths A – J)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Abbendorf, Adlershof, Ahlum, Ahrensfelde, Allersehl, Alt Isenhagen, Alt Madlitz, Alt Mahlisch, Alt Zeschdorf, Alt-Hohenschönhausen, Alt-Rüdersdorf, Alt-Treptow, Altbuchhorst, Altensalzweidel, Altenzaun, Alter Weinberg (58 m), Altlandsberg, Altmersleben, Altstadt (Neustadt / Salzwedel), Andorf, Apenburg, Arensberg, Arensdorf, Arneburg, Audorf, Baars, Baben, Bade, Ballerstedt, Bamme, Banzau, Bargów, Barnebeck, Barnewitz, Baumgarten, Baumschule, Baumschulenweg, Beelitz, Beerfelde, Beese, Beesewege, Beetzendorf, Behlendorf, Behren, Belau, Benkendorf, Beresinchen, Bergen an der Dumme, Berkau, Berkenbrück, Berlin, Bertkow, Biebenberg (52 m), Bielice, Biese, Biesendorf, Biesenthal, Billerbeck, Bismark (Altmark), Bitberge, Blankenburg, Blickwedel, Błonie, Bobrówko, Böckholz, Boddenstedt, Bodenteich, Bokel, Bollensdorf, Bombeck, Boock (Altmark), Booßen, Bornsen, Bornsenstal, Borów, Borsigwalde, Borstel, Boryszyń, Bottendorf, Brandenburg, Bredow, Bredower Forst, Breitenhees, Brewitz, Brieselang, Briesen (Mark), Brietz, Britz, Bruch, Bruchhau / Bruchhagen, Bruchmühle, Brückenberg (82 m), Buchholz, Buchow-Karpzow, Buchwitz, Bucze, Buhne, Bülitz, Burczyna, Busch, Bussen, Buste, Butterberg (44 m), Calberwisch, Carzig, Charlottenburg, Charlottenburg-Nord, Cheine, Cheinitz, Chocimle, Chüttlitz, Cibórz, Dahlem, Dahlwitz-Hoppegarten, Dalchau, Dallgow-Döberitz, Dambeck, Dankensen, Darnawa, Darnewitz, Darrigsdorf, Darsekau, Debrznica, Demnitz, Denvendorf, Depekolk, Dessau, Diesdorf, Döbberin, Dobberkau, Döbbelin / Döbbelin-Siedlung, Döberitzer Heide, Dobrosulów, Dolchau, Döllnitz, Drebenstedt, Drohe, Drzecin, Drzeńsko, Drzewce, Drzewce-Kolonia, Dulsaberg, Düsedau, Eggersdorf, Eggersdorf Nord, Eggersdorf Siedlung, Eggersdorf Süd, Eiche, Eichstedt (Altmark), Eichwald mit Teschetzschnower Schweiz und Steiler Wand, Eickhorst, Einwinkel, Elstal, Emern, Emmen, Erkner, Erpensen, Etzin, Eversdorf, Falkenberg, Falkenhagen, Falkenhagen (Mark), Falkenhagener Feld, Falkenhain, Falkenhof, Fangschleuse, Fauler See / Markendorfer Wald, Fennpfuhl, Ferchels, Ferchesar, Fichtenberg (70 m), Fichtenhöhe, Filerberg (114 m), Finkenherd, Flessau, Flugplatz Klein Gartz, Frankfurt (Oder), Fredersdorf Nord, Fredersdorf Süd, Friedenau, Friedrichsfelde, Friedrichsfleiß, Friedrichshagen, Friedrichshain, Friedrichshof, Fuchsberg (90 m), Fürstenwalde/Spree (Nord), Gajer, Galgenberg (57 m), Gannerwinkel, Garbicz, Garlipp, Garlitz, Garne, Garz, Garzau, Garzer See, Gatow, Gavendorf, Gądków Mały, Gądków Wielki, Gehrhof / Gethlingen, Geldberg (111 m), Gesundbrunnen, Gieseritz, Gladigau, Glinik, Glüsingen, Gohr, Goldbeck, Golice, Gölsdorf, Göttlin, Grabów, Grassau, Grävenitz, Grenzberg (52 m), Grodziszcze, Gronów, Groß Behnitz, Groß Chüden, Groß Ellenberg, Groß Ellingen, Groß Gerstedt, Groß Gischau, Groß Rossau, Groß Schwechten, Groß Wieblitz, Großwudicke, Grünheide (Mark), Grünenwulsch, Grunewald, Grütz, Gryżyna, Güldendorf, Gulper See, Güstau, Haage, Haferbreite, Hagen, Hagenau, Haidberg (57 m), Hakenfelde, Halensee, Hangelsberger Heide, Hankensbüttel, Hansaviertel, Haselhorst, Hasenfelde, Hassel, Havelländisches Luch, Hegermühle, Heidefeld, Heideland, Heiligenfelde, Heiligensee, Heiligenthal / Heiland, Heinersdorf, Hellersdorf, Hennickendorf, Henningen, Hermsdorf, Herzfelde, Heuerstorf, Hilmsen, Hindenburg, Höddelsen / Håddelsen, Hohen-Tramm / Hohenhenning, Hohenauen, Hohenberg-Krusemark, Hohenboddenstedt, Hohengöhren, Hohengrieben, Hohenjesar, Hohenkamern, Hohenlangenbeck, Hohennauensches Bruch, Hohenschönhausen, Holdenstedt, Holzhausen, Hönow, Hoppenrade, Huderberg (66 m), Hutberg (70 m), Iden, Industrie- und Gewerbegebiet Altmark, Isenhagen, Jacobsdorf, Jänickendorf, Jarchau, Jeeben, Jeetze, Jemiołów, Jeziory, Johannisthal, Jungfernheide, Käcklitz, Kagel, Kahlstorf, Kahrstedt, Kakau, Kakerbeck, Kallenbrock, Kalsk, Kamern, Kämritz, Karlshorst, Kassuhn, Kaukenberg (44 m), Kaulsdorf, Kemitz, Kerkau, Kerkuhn, Kersdorf, Kęszyca, Kienbaum, Klein Apenburg, Klein Ballerstedt, Klein Bösenser / Bösenser, Klein Ellingen, Klein Gartz, Klein Gerstedt, Klein Grabau / Klein Grabenstedt, Klein Pretzier, Klein Rossau, Klein Schwechten, Klein Wieblitz, Kleinau, Kleiner Butterberg (46 m), Kleiner Koppberg (106 m), Kleistau, Kliestow, Klietz, Kłódnica, Kölau, Königsmark, Königstedt, Königshorst, Konradshöhe, Köpenick, Köpenicker Bürgerheide, Köpenicker Werder, Kortenbeck, Koryta, Kosobudz, Kossebau, Kotzen, Kowalów, Kownaty, Kreuzberg, Kricheldorf, Kriele, Krummendammer Heide, Krumke, Krüvese, Kunice, Kunowicka Góra, Kupienino, Kustiner Berg (99 m), Ladekath, Lagendorf, Łagów, Łagówek, Łąkie, Langenapel, Langenbrügge, Langer Berg (36 m), Lebus, Leetze, Lehmke, Libbenichen, Lichtenberg, Lichtenow, Liebenberg, Liesten, Lietzen, Lietzener Mühlental, Lindtorf, Lisów, Löhne, Loitze, Lossow, Lübars, Lübbars, Lüben, Lubiechnia Mała, Lubiechnia Wielka, Lubień, Lubinicko, Lubogóra, Lubów, Lubrza, Lückstedt, Lüder, Lüge, Ługów, Maczków, Madlitz, Mahlitz, Mahlsdorf, Malchow, Mallnow, Maluszów, Maniszewo, Mariendorf, Markau, Markendorf, Märkisch Luch, Märkisches Viertel, Marxdorf, Marzahner Höhe / Marzahn, Masel, Maseler Wald, Maxdorf, Mehmke, Mehre, Mehrin, Meseberg, Meßdorf, Międzylesie, Mierczany, Moabit, Molden / Proitze, Molitz, Molkenberg, Möllenberg, Möllendorf, Möllenbeck, Mörtelberg (52 m), Moseier Wald, Mosenthin, Mostki, Müggelberge, Müggelheim, Müggelsee und Fredersdorfer Mühlenfließ, Müggelwerder, Muhlenberg, Mühlenberg (45 m), Mühlenberg (49 m), Mühlenberg / Metteberg (57 m), Müncheberg, Münchehofe, Müssingen, Natterheide, Nauen, Nennhausen, Nesselkamp, Neu Friedrichsdorf, Neu Madlitz, Neu Mahlisch, Neu Schollene, Neu-Hohenschönhausen, Neuendorf, Neuendorf am Speck, Neuendorf im Sande, Neuenhagen bei Berlin, Neuerburg / Lubars, Neues Gehege, Neukölln, Neumalkenberg, Neurohrbeck, Neustadt / Salzwedel, Nieder Neuendorf, Niederjesar, Niederschöneweide, Niederschönhausen, Niedźwiedź, Niekarzyn, Nienbergen, Niendorf II, Nienwohlde, Nierow, Niesulice, Nordsiedlung, Nowa Wioska, Nowe Biskupice, Nowy Dworek, Nowy Lubusz, Nuhnenvorstadt, Obere Landwehr von Bode, Oberschöneweide, Oderhänge Mallnow, Oldendorf, Orpensdorf, Ortwinkel, Osiedle Kopernika, Osiedle Zaków, Ośrodek Szkolenia Poligonowego Wojsk Lądowych Wędrzyn, Osterburg, Osterholz, Osterwohle, Paaren im Glien, Packebusch, Pagram, Pałck, Pamięcin, Pankow, Papenberge, Parey (Havellaue), Paulinenaue, Pausin, Peckensen, Perver, Petersdorf, Petershagen, Petershagen Nord, Petershagen Süd, Petersmark, Peulingen, Piłka, Pillgram, Plänterwald, Platz, Pławidło, Pniów, Podejzig, Połęcko, Poppau, Poritz, Potrzadło, Prenzlauer Berg, Pretzier, Przełazy, Przesice, Püggen, Quadendambeck, Rade, Rademin, Radoszyn, Radow, Radowek, Radzików, Rahnsdorf, Raków, Rathenow, Recklingen, Regenmantel, Rehfelde, Reinickendorf, Retzow, Rezerwat Dolina Ilanki, Rezerwat Jezioro Ratno, Rezerwat Łęgi koło Słubic, Rezerwat Mikrobio Sułowskie, Ribbeck, Riebau, Riesebruch, Rindtorf, Rittleben, Ritzleben, Rochau, Rockenthin, Rohrbek, Rohrberg (Altmark), Röhrsen, Rönnebeck, Rosengarten, Rosenhof, Rosin, Rothenberg (74 m), Rozłogi, Rüdersdorf bei Berlin, Rudgerzawice, Rummelsburg, Rusinów, Rybocice, Rychlik, Rzeczyca, Rzepin, Saalfeld, Sallenthin, Samtgemeinde Aue, Sanne, Schadeberg, Schadewont, Schafwedel, Schäpingen, Schartau, Schegger Mühlenbachtal, Schernikau, Schieben, Schinderberg, Schinne, Schliecksdorf, Schmargendorf, Schmersau, Schnega / Schnega Bahnhof, Schollene, Schollener See, Schönebeck, Schöneberg, Schöneiche bei Berlin, Schönfelde, Schönfließ (Mark), Schönhausen / Schollene, Schönhausen Damm, Schönholz, Schönwalde Siedlung, Schönwalde-Dorf, Schöpingen, Schorlibbe, Schorstedt, Schwarzberg (105 m), Schwarzholz, Schweimker Berg (104 m), Schweimker Holz, Schweimker Moor und Lüderbruch, Schweimker Mühle, Seebien, Seeblick, Seeburg, Seegefeld, Seehausen, Seelow-Land, Seewiesen, Semlin, Senzke, Serbów, Siedendolsleben, Siedengrieben, Siedenlangenbeck, Siedentramm, Siemensstadt, Sienau, Sieniawa-Osiedle Górnicze, Siepe, Sieversdorf, Skape, Słubice, Solarpark Fürstenwalde, Sollendieck, Sonderlandeplatz Eggersdorf, Spandau, Spandauer Forst, Späningen, Spithal, Sprakensehl, Staaken, Staffelde, Stapel, Stapen, Stappenbeck, Stare Biskupice, Starków, Staropole, Starościn, Stechow, Steckelsdorf, Stederdorf, Steglitz, Steimke, Steinberg (32 m), Steinberg (66 m), Steinhöfel, Stöcken, Stockheim, Storbeck, Storkau (Elbe), Störpke, Strausberg Vorstadt, Suderwittingen, Suhlendorf, Sulów, Sułów, Świebodzin, Świniary, Tangeln, Tarnawa Rzepińska, Tasdorf, Tegel, Tegeler Forst, Tempelberg, Tempelberger Forst, Tempelhofer Feld, Thieß / Thießow, Thüritz, Tiergarten, Toporów, Torzym, Trappenberg (58 m), Trebus, Tremmen, Treplin, Truppenübungsplatz Klietz, Tursk, Tylsen, Untere Havel Nord, Vahrholz, Valfitz, Varbitz, Veerßen, Vienau, Viersdorf, Vietzen, Vissum, Vitzke, Vogelsdorf, Vorwerk Steinhöfel, Wachow, Wagenitz, Waidmannslust, Waldekath, Waldheim, Waldschänke, Waldsiedlung, Walewice, Wallenberg (53 m), Walsleben, Wansdorf, Warnau, Wartenberg, Wartheplatz, Wassersuppe, Weddersehl, Wedding, Węgrzynice, Weinberg (118 m), Weißensee, Werder, Wernitz, Westend, Wettendorf, Weyhausen, Wierener, Wierener Berge, Wierstorf, Wilhelmstadt, Wilhelmsruh, Wilkowo, Wilmersdorf, Winkelstedt, Winterfeld, Wischer, Wistedt, Witostaw, Wittenau, Wittingen, Wohlenberg, Wohlgemuth, Wohlidberg (19 m), Wohningen, Wollenrade, Wollerstorf, Woltersdorf, Wötz, Wrestedt, Wulkow, Wüllmersen, Wustermark, Wustrewe, Wystok, Zagaje, Zagórze, Zawisze, Zedau, Zeestow, Żelechów, Zeschdorf, Zethlingen, Zierau, Ziethnitz, Zinndorf.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":881,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1clh_g2qjbd-jarjxmkresw.png" alt="image of HEXAGON KH-9 1979 USGS DDR j tile" class="wp-image-881" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR j&nbsp;tile</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">9. Legal Notice &amp; Data Provenance</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Source Imagery:</strong> 10 April 1979 USGS KH-9 HEXAGON reconnaissance roll <code>D3C1215-100217F017</code> (scene metadata via USGS EarthExplorer).</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Coverage Preview Note:</strong> Preview screenshots show the dataset's geographic bounding box over an OpenStreetMap basemap for spatial reference only. No OpenStreetMap, Google, or Esri tiles or vector datasets are included or distributed inside the downloadable archive.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Package Contents &amp; Licensing:</strong> The downloadable bundle contains georeferenced public-domain USGS KH-9 HEXAGON imagery (<code>D3C1215-100217F017</code>) rectified in <code>EPSG:25833</code>, cleared for commercial and derivative geospatial workflows under <strong>CC BY 4.0</strong> attribution for the processed derivative dataset.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">10. Get the Complete Bundle &amp; Explore the Full Georeference Catalogue</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Why spend two months placing 3,282 ground control points from scratch when the complete ten-swath corridor is already calibrated, verified, and ready for immediate GIS and simulation workflows?</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":875,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1hcziwk86pr07i4fxcd2u4w.png" alt="geotiff of HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Long Stretch Full Swath" class="wp-image-875" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">HEXAGON KH-9 1979 USGS DDR D3C1215–100217F017 Long Stretch Full&nbsp;Swath</a></figcaption></figure>
<!-- /wp:image -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>🚀 <strong><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">Get the KH-9 HEXAGON Complete Corridor Bundle (Swaths A – J) on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>🗺️ <strong><a href="https://okb1creativedesignbureau-spec.github.io/xplane_product_of_okb1creativedesignbureau/georeference/georeference.html" target="_blank">Browse the Full OKB-1 Georeference Catalogue</a></strong></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>This is <strong>Part 1</strong> of an ongoing series exploring every segment of roll <code>D3C1215-100217F017</code>—from the inner-German border and the Elbe crossings to divided Berlin, former Luftwaffe/VVS airfields, and the Polish corridor to Świebodzin. If you use historical orthophotos in QGIS, WorldEditor (WED), or archival cartography, leave a comment below with which sector you are researching next!</p>
<!-- /wp:paragraph -->
