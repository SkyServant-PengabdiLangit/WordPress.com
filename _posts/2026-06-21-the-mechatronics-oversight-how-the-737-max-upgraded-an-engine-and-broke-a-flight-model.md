---
layout: post
title: "The Mechatronics Oversight: How the 737 MAX Upgraded an Engine and Broke a Flight Model"
date: 2026-06-21 12:42:46
wp_status: publish
---

<!-- wp:heading {"level":6} -->
<h6 class="wp-block-heading"></h6>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">When the original Boeing 737 first took to the skies in the late 1960s, its physical design was a masterclass in practical engineering.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">It was built with short landing gear and low underwing engine mounts, purposely keeping the fuselage low to the tarmac. This unique physical posture allowed the aircraft to operate out of remote, unpaved airfields without requiring massive airport infrastructure like passenger bridges or specialized baggage loaders. It was nimble, versatile, and quickly became the best-selling commercial airliner in aviation history.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">But as the decades rolled on, the commercial aviation market shifted. Airlines demanded higher passenger capacities, longer flight ranges, and above all, massive leaps in fuel efficiency.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To stay competitive against modern competitors like the Airbus A320, Boeing faced a difficult design bottleneck. They needed to retroactively fit massive, highly efficient high-bypass turbofan engines onto a structural airframe originally designed for slim, low-bypass engines in the 1960s.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The solution was the <strong>737 MAX</strong>. But in the world of mechatronics and aerospace engineering, forcing a legacy physical design to adapt to modern propulsion limits creates a cascade of new structural anomalies.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">The 4-Part Roadmap Overview</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>Post 1: The Ground Clearance Crisis</strong> (The 1960s legacy design vs. the demand for giant high-bypass engines).</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Post 2: The Laws of Statics</strong> (The forward engine mount, the lever arm physics, and why full power created a suicidal pitch-up moment).</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Post 3: The Single Point of Failure</strong> (The mechatronic control logic oversight, missing AoA indicators, and the unbriefed pilots).</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Post 4: Turning the Factory Lights Back On</strong> (The grounding, the complete rewrite of the sensor fusion pipeline, and the road to recertification).</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Physics of the Forward Engine Placement</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To mount the massive new CFM-LEAP engines onto the low-slung 737 MAX airframe, Boeing's engineers ran out of vertical ground clearance underneath the wings. They couldn't simply drop the engines lower, or they would scrape the runway.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Instead, designers had to shift the entire engine nacelle slightly forward and lift it upward relative to the wing's mounting pylon.</p>
<!-- /wp:paragraph -->

<!-- wp:code {"tokenizedLines":[[["T3JpZ2luYWwgNzM3OiAgW0VuZ2luZSB1bmRlcnNsdW5nIGJlbG93IHRoZSB3aW5nXSAtPiBCYWxhbmNlZCBDZW50ZXIgb2YgVGhydXN0"]],[["NzM3IE1BWDogICAgICAgW0VuZ2luZSBzaGlmdGVkIGZvcndhcmQgJiB1cHdhcmRdICAtPiBIaWdoIFRocnVzdCBjcmVhdGVzIFBpdGNoLVVwIE1vbWVudA=="]],[[""]],[[""]],[[""]]]} -->
<pre class="wp-block-code"><code>Original 737:  &#091;Engine underslung below the wing] -&gt; Balanced Center of Thrust
737 MAX:       &#091;Engine shifted forward &#038; upward]  -&gt; High Thrust creates Pitch-Up Moment



</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This structural modification solved the clearance crisis, but it introduced a severe aerodynamic flaw during high-power flight profiles, such as Takeoff and Go-Around (TOGA) mode:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>The Thrust-Line Inbalance:</strong> Because the new engines sat further ahead of the aircraft's physical center of gravity, the massive forward thrust acted as a lever arm.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The Aerodynamic Pitch-Up Moment:</strong> Under full power, the engine nacelles themselves actually generated aerodynamic lift at high angles of attack. Due to basic statics and Newton’s third law, this created a strong, uncommanded nose-pitch-up tendency.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The Stall Hazard:</strong> In aviation, an uncommanded, continuous pitch-up behavior is incredibly dangerous. If the nose rises too high, the wings lose airflow and stall, which can lead to a catastrophic loss of altitude if it happens shortly after takeoff.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To counteract this physical pitch-up tendency and satisfy regulatory airworthiness metrics without completely redesigning the airframe, Boeing turned to a software-driven solution: the <strong>Maneuvering Characteristics Augmentation System (MCAS)</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">When Software Overrides the Cockpit</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">MCAS was designed as a hidden software layer running in the flight control computer. Its job was simple: if a single Angle of Attack (AoA) sensor on the side of the nose indicated that the aircraft was pitching up too aggressively toward a stall, the MCAS computer would automatically activate the mechanical stabilizer trim screw to force the nose back down.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">In theory, it was supposed to make the heavier, nose-heavy 737 MAX handle exactly like the older, well-behaved 737 Next Generation (NG) variants.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">In practice, it exposed a fatal failure point in sensor fusion and mechatronic control logic:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true,"start":1} -->
<ol start="1" class="wp-block-list"><!-- wp:list-item -->
<li><strong>Single-Point Sensor Dependence:</strong> The original software architecture relied on data from just a single AoA sensor vane at a time. If that individual sensor suffered a mechanical failure or bird strike and fed a falsely high angle-of-attack reading into the computer, the system triggered immediately.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The Endless Automated Trim Loop:</strong> Believing the aircraft was about to stall when it was actually in perfectly level flight, MCAS would repeatedly command the tail stabilizer to drive the nose downward. Every time the pilots fought back by pulling on the control column yoke, the software reset and drove the nose down again seconds later.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The Hidden System:</strong> To make matters worse, to avoid costly simulator retraining requirements for commercial pilots, the existence of the MCAS system was completely omitted from standard flight manuals and training briefs prior to its operational deployment.</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Cost of the Flaw and the Road to Recertification</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This structural and algorithmic oversight led to two catastrophic air disasters within a six-month window: Lion Air Flight JT 610 in October 2018 off the coast of Indonesia, and Ethiopian Airlines Flight ET 302 in March 2019.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The subsequent public outcry and regulatory scrutiny forced a complete, historic worldwide grounding of the entire 737 MAX fleet, halting production at the assembly lines in Renton, Washington for nearly two years.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Resolving the MCAS flaw required Boeing's mechatronics and software teams to entirely rewrite how the flight computer processes sensory inputs. The updated flight control architecture now implements strict sensor fusion: it cross-examines data from both physical AoA sensor vanes simultaneously. If the two sensors disagree by more than a minor tolerance, MCAS completely disables itself, hands total manual control back to the pilots, and refuses to override human input.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The story of the 737 MAX remains an indispensable case study for engineering students and systems designers alike. It serves as a stark reminder that when you use software to patch a fundamental change in physical aerodynamics, your sensor processing pipelines must be flawless.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Evolutionary Posture of the Narrow-Body Jetliner</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">In commercial aerospace design, an aircraft’s physical geometry is dictated entirely by its initial operational parameters. For over half a century, the global baseline for narrow-body commercial operations has been the Boeing 737 family.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">When the original "Jurassic" variants (the 737-100 and 737-200) were conceptualized in the mid-1960s, their structural layout was highly praised as a masterclass in destination-specific engineering. Lead designer Joe Sutter engineered the airframe with exceptionally short main landing gear struts. By mounting the slim Pratt &amp; Whitney JT8D low-bypass turbofan engines flush against the underwing surface, the entire fuselage maintained a remarkably low vertical profile relative to the tarmac.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This low undercarriage design eliminated the need for complex airport infrastructure, such as dedicated passenger loading bridges or heavy mechanical baggage conveyors. The aircraft could seamlessly operate from remote, unpaved airfields using specialized gravel deflection kits, deploy its own integrated airstairs, and allow ground crews to manually load baggage into the cargo holds directly from the ground. It was nimble, self-sufficient, and rapidly achieved status as the world’s best-selling commercial airliner.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Decades later, however, this exact ground-hugging strength became a severe structural bottleneck.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Propulsion Paradigm Shift vs. Legacy Geometry</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Following the global energy crises of the 1970s and 1980s, the operational requirements of major airlines underwent a radical transformation. Priority shifted away from remote airfield independence toward massive passenger capacities, extended trans-continental ranges, and strict fuel-burn economies.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To meet these efficiency mandates, engine manufacturers developed the high-bypass turbofan engine. By utilizing a significantly larger front fan diameter to bypass massive volumes of airflow around the hot engine core rather than through it, these powerplants achieved drastic drops in specific fuel consumption.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The structural catch, however, was entirely dimensional: high-bypass engines require a massive nacelle diameter.</p>
<!-- /wp:paragraph -->

<!-- wp:code {"tokenizedLines":[[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgIFRIRSA3MzcgRU5HSU5FIEdFT01FVFJZIEVWT0xVVElPTiAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["fCAgMTk2MHMgKDczNyBKdXJhc3NpYykgICAgMTk4MHMvMjAwMHMgKDczNyBDTC9ORykgICAyMDEwcyAoNzM3IE1BWCkgICAgICB8"]],[["fCAgICAgW1NsaW0gSlQ4RF0gICAgICAgICAgICAgW0hhbXN0ZXItUG91Y2hdICAgICAgIFtHaWFudCBDRk0tTEVBUF0gICAgICB8"]],[["fCAgICAgICAgICB8ICAgICAgICAgICAgICAgICAgICAgICAgIHwgICAgICAgICAgICAgICAgICAgICB8ICAgICAgICAgICAgICB8"]],[["fCAgICAgICAgICB2ICAgICAgICAgICAgICAgICAgICAgICAgIHYgICAgICAgICAgICAgICAgICAgICB2ICAgICAgICAgICAgICB8"]],[["fCAgIEZpdHMgcGVyZmVjdGx5ICAgICAgICAgICBCb3R0b20gZmxhdHRlbmVkLCAgICAgIEZvcmNlZCBmYXIgZm9yd2FyZCAgICB8"]],[["fCAgIGZsdXNoIHVuZGVyIHdpbmcuICAgICAgIG1vdmVkIHNsaWdodGx5IGZyb250LiAgIGFuZCB0aWx0ZWQgdXB3YXJkLiAgICB8"]],[["fCAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB8"]],[["Ky0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0r"]],[[""]],[[""]],[[""]]]} -->
<pre class="wp-block-code"><code>+-------------------------------------------------------------------------+
|                  THE 737 ENGINE GEOMETRY EVOLUTION                      |
+-------------------------------------------------------------------------+
|                                                                         |
|  1960s (737 Jurassic)    1980s/2000s (737 CL/NG)   2010s (737 MAX)      |
|     &#091;Slim JT8D]             &#091;Hamster-Pouch]       &#091;Giant CFM-LEAP]      |
|          |                         |                     |              |
|          v                         v                     v              |
|   Fits perfectly           Bottom flattened,      Forced far forward    |
|   flush under wing.       moved slightly front.   and tilted upward.    |
|                                                                         |
+-------------------------------------------------------------------------+



</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">When Boeing’s primary market competitor, Airbus, introduced the clean-sheet A320 in the late 1980s, they engineered the airframe with tall landing gear legs specifically to accommodate future generations of wide-diameter engines. Boeing, conversely, remained bound to the heavily certified legacy 737 wing and fuselage architecture. This choice was driven by a corporate desire to minimize research and development costs, maintain rapid assembly line throughput, and bypass the costly flight simulator type-rating retraining requirements mandated for entirely new aircraft variants.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Shrinking the Aerodynamic and Structural Margins</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Throughout the development of the 737 Classics (CL) and Next Generation (NG) series, aeronautical engineers managed to accommodate the larger CFM-56 engines through aggressive geometric compromises. They famously flattened the bottom lip of the engine nacelle—creating its signature oval "hamster pouch" profile—relocated engine accessories to the sides of the core, and extended the engine mounts forward of the wing’s leading edge.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This configuration operated safely for decades, stabilized by an internal flight control system sub-routine known as the Speed Trim System (STS). However, by the 2010s, the introduction of the Airbus A320neo utilizing the ultra-efficient, ultra-wide CFM-LEAP engine forced Boeing to react to protect its market dominance.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The integration of the CFM-LEAP engine onto the legacy airframe resulted in the final, heaviest, and longest evolution of the family: the <strong>737 MAX</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">With the MAX variant, engineers finally exhausted their vertical ground margins. Suspending the massive CFM-LEAP engine directly beneath the 737’s legacy low-slung wings would result in insufficient engine cowling clearance during takeoff rotation, risking severe structural impact with the runway.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To maintain safe ground clearance, designers executed a radical structural realignment of the engine pylons. This modification resolved the physical space crisis, but it introduced a severe aerodynamic instability that fundamentally altered the aircraft’s natural flight mechanics.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify"><em>This is Part 1 of a 4-part case study evaluating the mechatronics and flight control evolution of the Boeing 737 MAX. In Part 2, we will analyze the raw statics of the forward engine placement, the mechanics of the lever arm problem, and the aerodynamic pitch-up moment that necessitated the development of MCAS.</em></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph {"align":"justify","className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">How do you approach safety margins when designing automated overrides in your own mechatronics projects? Do you build multi-channel redundancy into your sensor arrays from day one? Let's discuss system architecture and fault tolerance in the comments below!</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p><strong>Support the Craft:</strong> If you appreciate the rigor, time, and mechanical passion that goes into keeping traditional engineering design alive in the digital world, consider buying me a coffee on <a href="https://ko-fi.com/okb1creativedesignbureau" target="_blank" rel="noopener">Ko-fi</a>. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><a href="https://ko-fi.com/okb1creativedesignbureau">https://ko-fi.com/okb1creativedesignbureau</a></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>ADDITIONAL REFERENCES</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[1] Boeing.Boeing:HistoricalSnapshot:737CommercialTransport.2020. [https://www.boeing.com/history/products/737-classic.page]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[2] Cummins, Nicholas. BoeingVs. Airbus–EverythingYouNeedTo Know.SimpleFlying.2020.[https://simpleflying.com/boeing-vs-airbus/]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[3] Brady, Chris. History, Development.&amp;Variants of theBoeing 737. B737.org.2020. [http://www.b737.org.uk/history.htm]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[4] NASA. Newton’s Third Law. 2020. [https://www.nasa.gov/sites/default/files/atoms/files/stemonstrations newtons third-law.pdf]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[5] Brady, Chris. Boeing 737 MAX– Differences. 2020. [http://www.b737.org.uk/737maxdiffs.htm#features]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[6] Shalihah, Nur Hari Ini Dalam Sejarah: Kecelakaan Lion Air JT-610, 189 Orang Meninggal. Kompas. 2020. [https://www.kompas.com/tren/read/2020/10/29/143000465/hari-ini dalam-sejarah–kecelakaan-pesawat-lion-air-jt-610-189-orang?page=all]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[7] Evi.NoSurvivor incrashET-302: EthiopiansAirlines. JakartaPost. 2019. [https://www.thejakartapost.com/news/2019/03/10/no-survivors in-crash-of-flight-et302-ethiopian-airlines.html]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[8] Brady,Chris.TheBoeing737MAXMCASSystem.B737.org. 2020. [http://www.b737.org.uk/mcas.htm]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[9] Herianto, Devina. Six Similarities between Ethiopians ET302 and Indonesian JT610 Plane Crash. Jakarta Post. 2019. [https://www.thejakartapost.com/news/2019/03/11/six-similarities between-ethiopian-et302-and-indonesian-jt610-plane-crashes.html]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[10] /the-boeing-737-max-saga-lessons-for-software-organizations.pdf</p>
<!-- /wp:paragraph -->
