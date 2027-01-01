---
layout: post
title: "KH-9 HEXAGON Swath B Released: Mapping the 1979 East German Altmark From Salzwedel-Ost to Osterburg-West (D3C1215-100217F017_b.tif)"
date: 2026-12-06 17:15:00
wp_status: future
---

<!-- wp:paragraph -->
<p><em>OKB-1 Creative Design Bureau continues its multi-part geospatial release series with a detailed look at Swath B—a 464-GCP Cold War reconnaissance segment capturing collectivized LPG agricultural geometry, Flugplatz Klein Gartz, and rural transport corridors across the East German Altmark on 10 April 1979.</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Following our coverage of the Inner-German Border entry in <strong>Swath A (<code>D3C1215-100217F017_a.tif</code>)</strong>, the <strong>KH-9 HEXAGON <code>D3C1215-100217F017</code></strong> reconnaissance strip moves decisively into the interior of the German Democratic Republic (<strong>GDR / DDR</strong>) with <strong>Swath B (<code>D3C1215-100217F017_b.tif</code>)</strong>, spanning from <strong>Salzwedel-Ost</strong> across the <strong>Altmark</strong> plain toward <strong>Osterburg-West</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":928,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1fpniik55ixecngwxf08wrg.jpeg" alt="USGS imagery of Salzwedel (Altstadt / Neustadt), Apenburg, Bismark (Altmark), Beetzendorf, Packebusch, and Osterburg Reconnaissance Sector." class="wp-image-928" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Salzwedel</strong></a> <strong>(</strong><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Altstadt</strong></a> <strong>/</strong> <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Neustadt</strong></a><strong>)</strong>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Apenburg</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Bismark (Altmark)</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Beetzendorf</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Packebusch</strong></a>, and <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Osterburg</strong></a> <strong>Reconnaissance Sector</strong>.</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Rectified in <strong><code>EPSG:25833</code></strong> using <strong>464 verified ground control points</strong>, a <strong>Thin Plate Spline (TPS)</strong> transformation, and <strong>Lanczos 6×6</strong> kernel resampling, Swath B is now available as a standalone GeoTIFF release for GIS analysts, historical cartographers, and flight simulation scenery developers—as well as part of the full ten-swath corridor bundle.</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><!-- wp:paragraph -->
<p><strong>Direct Access &amp; Catalogue Links:</strong></p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>👉 <strong><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank">Download Swath B — Salzwedel-Ost / Osterburg-West on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>👉 <strong><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">Get the Complete 10-Swath Corridor Bundle (Swaths A – J) on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>👉 <strong><a href="https://okb1creativedesignbureau-spec.github.io/xplane_product_of_okb1creativedesignbureau/georeference/georeference.html" target="_blank">Browse the Full OKB-1 Georeference Catalogue</a></strong></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list --></blockquote>
<!-- /wp:quote -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Why Swath B Required 464 Ground Control Points</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Out of all ten segments in roll <code>D3C1215-100217F017</code>, <strong>Swath B carries the second-highest GCP count in the entire bundle (<code>464</code> verified points, <code>ID 0 – 463</code>)</strong>—second only to the dense urban sprawl of Eastern Berlin in Swath G.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>While metropolitan districts offer sharp right-angled street grids and bridge abutments for rapid tie-point placement, the rural <strong>Altmark</strong> plain relies primarily on winding country roads, drainage channels, stream crossings, and agricultural field corners. Distributing 464 control points across the strip keeps localized panoramic film distortion tightly constrained—achieving a TPS mean error of <strong><code>4.44132e-09</code> pixels</strong> in <code>EPSG:25833</code> without distorting surrounding farmland.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Key Historical &amp; Geospatial Features Inside Swath B (10 April 1979)</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Captured under crisp early-spring lighting on <strong>10 April 1979</strong> prior to summer leaf canopy, Swath B preserves a sharp baseline of late-1970s East German rural and regional infrastructure:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Collectivized <em>LPG</em> Landscapes Across the Altmark:</strong> Around <strong>Salzwedel (Altstadt / Neustadt)</strong>, <strong>Apenburg</strong>, <strong>Bismark (Altmark)</strong>, <strong>Beetzendorf</strong>, <strong>Packebusch</strong>, and <strong>Osterburg</strong>, the imagery highlights how East German agricultural collectives (<em>LPG</em>) consolidated traditional village plots into expansive geometric cultivation blocks engineered for heavy machinery. Toggling transparency against contemporary satellite imagery in QGIS makes it straightforward to compare 1979 field boundaries against modern parcel divisions, wind turbines, and solar installations.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Flugplatz Klein Gartz &amp; Regional Aviation Reference:</strong> Swath B captures <strong>Flugplatz Klein Gartz</strong> alongside approaches near <strong>Klein Gartz</strong>, <strong>Groß Gartz</strong>, <strong>Krumke</strong>, and <strong>Seehausen</strong>—providing period-accurate ground reference for regional utility/agricultural aviation sites and surrounding terrain elevations such as <em>Butterberg (44 m)</em>, <em>Galgenberg (57 m)</em>, <em>Haidberg (57 m)</em>, <em>Mörtelberg (52 m)</em>, and <em>Rothenberg (74 m)</em>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Secondary Rail Arteries, Drainage Channels &amp; Forest Belts:</strong> Branch railway lines, crossings over the <em>Biese</em>, <em>Jeetze</em>, and <em>Aland</em> drainage systems, and managed forest edges around <strong>Winterfeld</strong>, <strong>Apenburg</strong>, and <strong>Krumke</strong> appear with clear spring shadow contrast—supporting research into dismantled rural rail spurs and legacy high-voltage powerline corridors that remain active in today's grid.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Georeferencing &amp; Technical Specifications (Swath B)</h3>
<!-- /wp:heading -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><td><strong>Specification</strong></td><td><strong>Detail</strong></td></tr></thead><tbody><tr><td><strong>Target Raster</strong></td><td><code>D3C1215-100217F017_b.tif</code> (with calibration report <code>D3C1215-100217F017_b_report.pdf</code>)</td></tr><tr><td><strong>Source Imagery</strong></td><td>Declassified USGS KH-9 HEXAGON roll <code>D3C1215-100217F017</code> (captured 10 April 1979)</td></tr><tr><td><strong>Transformation Model</strong></td><td>Thin Plate Spline (TPS)</td></tr><tr><td><strong>Resampling Kernel</strong></td><td>Lanczos 6×6</td></tr><tr><td><strong>Coordinate Reference System</strong></td><td><code>EPSG:25833</code> (ETRS89 / UTM zone 33N)</td></tr><tr><td><strong>Verified Control Points</strong></td><td>464 GCPs (<code>ID 0 – 463</code>)</td></tr><tr><td><strong>Mean Error [pixels]</strong></td><td><code>4.44132e-09</code> px</td></tr><tr><td><strong>Licensing &amp; Provenance</strong></td><td>Public-domain USGS imagery; rectified derivative cleared under <strong>CC BY 4.0</strong> (no third-party map tiles bundled)</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Complete Gazetteer of Locations Covered in Swath B</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Altensalzweidel, Altmersleben, Altstadt (Neustadt / Salzwedel), Apenburg, Arensberg, Audorf, Baars, Bade, Ballerstedt, Beese, Beesewege, Beetzendorf, Benkendorf, Biebenberg (52 m), Biese, Biesenthal, Bismark (Altmark), Boock (Altmark), Brewitz, Bruchhau / Bruchhagen, Buchwitz, Buhne, Bülitz, Bussen, Buste, Butterberg (44 m), Cheinitz, Dambeck, Depekolk, Dessau, Dobberkau, Dolchau, Döllnitz, Einwinkel, Flessau, Flugplatz Klein Gartz, Friedrichsfleiß, Friedrichshof, Galgenberg (57 m), Garlipp, Gladigau, Grävenitz, Grassau, Groß Chüden, Groß Gischau, Groß Rossau, Grünenwulsch, Hagen, Hagenau, Haidberg (57 m), Heiligenfelde, Hohen-Tramm / Hohenhenning, Jeeben, Jeetze, Käcklitz, Kahrstedt, Kämritz, Kassuhn, Kaukenberg (44 m), Kerkau, Kerkuhn, Klein Apenburg, Klein Ballerstedt, Klein Gartz, Klein Rossau, Kleinau, Königstedt, Kossebau, Kricheldorf, Krumke, Krüvese, Ladekath, Langer Berg (36 m), Leetze, Liesten, Löhne, Lübbars, Lückstedt, Lüge, Mahlsdorf, Maxdorf, Mehrin, Meßdorf, Molitz, Mörtelberg (52 m), Mosenthin, Mühlenberg (45 m), Mühlenberg (49 m), Mühlenberg / Metteberg (57 m), Möllenbeck, Natterheide, Neuendorf, Neustadt / Salzwedel, Orpensdorf, Ortwinkel, Osterburg, Packebusch, Perver, Platten, Poppau, Poritz, Pretzier, Quadendambeck, Rademin, Recklingen, Riebau, Rittleben, Ritzleben, Rönnebeck, Rothenberg (74 m), Saalfeld, Sallenthin, Sanne, Schartau, Schernikau, Schieben, Schliecksdorf, Schmersau, Schönebeck, Schorstedt, Seehausen, Siedengrieben, Siedentramm, Siedenlangenbeck, Siepe, Sienau, Späningen, Stapel, Stapen, Stappenbeck, Steinberg (32 m), Steinberg (66 m), Storbeck, Störpke, Thüritz, Trappenberg (58 m), Vahrholz, Valfitz, Vienau, Vietzen, Vissum, Vitzke, Winkelstedt, Winterfeld, Wohlenberg, Wollenrade, Wustrewe, Zedau, Zethlingen, Zierau.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":929,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="https://skyservant-pengabdilangit.github.io/WordPress.com/wp-content/uploads/2026/11/1cvk7iniml259ute1g-xoaq-1.jpeg" alt="image for georeferenced Salzwedel (Altstadt / Neustadt), Apenburg, Bismark (Altmark), Beetzendorf, Packebusch, and Osterburg Reconnaissance Sector." class="wp-image-929" /><figcaption class="wp-element-caption"><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Salzwedel</strong></a> <strong>(</strong><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Altstadt</strong></a> <strong>/</strong> <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Neustadt</strong></a><strong>)</strong>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Apenburg</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Bismark (Altmark)</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Beetzendorf</strong></a>, <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Packebusch</strong></a>, and <a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank"><strong>Osterburg</strong></a> <strong>Reconnaissance Sector</strong>.</figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Download &amp; Series Roadmap</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Load <strong><code>D3C1215-100217F017_b.tif</code></strong> directly into QGIS, ArcGIS Pro, or X-Plane WorldEditor (WED) without spending weeks placing manual tie-points:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>🚀 <strong><a href="https://creativedesigns840.gumroad.com/l/jfccit" target="_blank">Get Swath B — Salzwedel-Ost / Osterburg-West on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>📦 <strong><a href="https://creativedesigns840.gumroad.com/l/uhwffl" target="_blank">Get the Complete 10-Swath Corridor Bundle (Swaths A – J) on Gumroad</a></strong></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>🗺️ <strong><a href="https://okb1creativedesignbureau-spec.github.io/xplane_product_of_okb1creativedesignbureau/georeference/georeference.html" target="_blank">Explore the Full OKB-1 Georeference Catalogue</a></strong></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p><em>Next in the series: <strong>Swath C (<code>D3C1215-100217F017_c.tif</code>)</strong>—moving east to the <strong>Elbe River</strong> crossing around <strong>Arneburg</strong>, <strong>Storkau</strong>, and <strong>Truppenübungsplatz Klietz</strong>. Have a specific Altmark locality, railway spur, or airstrip in Swath B you are researching? Share it in the comments below.</em></p>
<!-- /wp:paragraph -->
