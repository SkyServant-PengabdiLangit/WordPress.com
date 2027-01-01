---
layout: post
title: "The Engineering Ancestry: From Joe Sutter's \"Sports Car\" to the Speed Trim System"
date: 2026-06-27 12:15:41
wp_status: publish
---

<!-- wp:heading {"style":{"typography":{"textAlign":"center"}}} -->
<h2 class="wp-block-heading has-text-align-center">The Historical Blueprint of 737 Propulsion Integration</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To analyze why the Boeing 737 MAX required automated software overrides to maintain safe handling criteria, engineers must trace the generational adaptations of the airframe's propulsion integration. The structural architecture of the 737 line is not a modern clean-sheet design; rather, it is a multi-generational case study in stretching a low-slung, mechanical 1960s framework to its absolute physical limits.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>This Post will be first part of The 4-Part Roadmap Overview:</p>
<!-- /wp:paragraph -->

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

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">As we explored in Part 1, Boeing was caught in a brutal competitive bottleneck. To match the fuel efficiency of the Airbus A320neo, they had to retroactively fit the massive, high-diameter CFM-LEAP engine onto the 737’s historic, low-slung 1960s airframe.</p>
<!-- /wp:paragraph -->

<!-- wp:embed {"url":"https://skyservant-pengabdilangit.github.io/WordPress.com/2026/06/21/the-mechatronics-oversight-how-the-737-max-upgraded-an-engine-and-broke-a-flight-model/","type":"wp-embed","providerNameSlug":"servant-of-the-skies-pengabdi-langit"} -->
<figure class="wp-block-embed is-type-wp-embed is-provider-servant-of-the-skies-pengabdi-langit wp-block-embed-servant-of-the-skies-pengabdi-langit"><div class="wp-block-embed__wrapper">
https://skyservant-pengabdilangit.github.io/WordPress.com/2026/06/21/the-mechatronics-oversight-how-the-737-max-upgraded-an-engine-and-broke-a-flight-model/
</div></figure>
<!-- /wp:embed -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">During the initial design phases of the mid-1960s, Boeing sought a clean, narrow-body short-haul jetliner to complement its larger three-engine 727, targeting a capacity profile of 50 to 60 passengers.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The preliminary blueprints heavily mirrored contemporary industry configurations—such as the Douglas DC-9, Sud Aviation Caravelle, BAC-111, and Fokker F-28—which placed two engines inside pods mounted at the rear of the fuselage beneath a T-tail.</p>
<!-- /wp:paragraph -->

<!-- wp:code {"tokenizedLines":[[["UmVhci1FbmdpbmUgUG9kcyAoRWFybHkgQ29uY2VwdCkgIC0tPiBIZWF2eSBhZnQgbWFzcywgY3JhbXBlZCA1LWFicmVhc3QgZnVzZWxhZ2U="]],[["U3V0dGVyJ3MgVW5kZXJ3aW5nIEJyZWFrdGhyb3VnaCAgLS0+IERpc3RyaWJ1dGVkIG1hc3MsIHNwYWNpb3VzIDYtYWJyZWFzdCBjYWJpbg=="]],[[""]],[[""]]]} -->
<pre class="wp-block-code"><code>Rear-Engine Pods (Early Concept)  --&gt; Heavy aft mass, cramped 5-abreast fuselage
Sutter&#039;s Underwing Breakthrough  --&gt; Distributed mass, spacious 6-abreast cabin


</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Lead engineer Joe Sutter rejected this industry paradigm and moved the engine nacelles to an underwing position. This structural change yielded several immediate design advantages: it relieved wing bending loads, widened the fuselage to accommodate a spacious six-abreast seating layout to outperform five-abreast competitors, and allowed for a conventional tail structure with the horizontal stabilizer mounted directly to the fuselage.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Crucially, Sutter shortened the main landing gear struts and mounted the low-bypass Pratt &amp; Whitney JT8D engines directly flush against the lower wing skin, entirely bypassing the long hanging pylons seen on larger aircraft like the Boeing 707 and Douglas DC-8.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">This short undercarriage allowed the entire fuselage to sit remarkably close to the tarmac. Early aviators praised this "Jurassic" baby Boeing for its nimble handling and sleek aerodynamics, often comparing its maneuverability to <sup></sup>a high-performance sports car.<sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Ground crews favored the low ground clearance because they could access baggage holds and perform engine maintenance directly from the tarmac without<sup></sup> requiring heavy airport infrastructure. Air<sup></sup>lines achieved unmatched cost efficiency by eliminating the flight engineer position entirely, pioneering a highly profitable two-crew cockpit model. &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">However, this low structural posture left the airframe with a vertical ground clearance margin of practically zero. It had no space to grow downward.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The Capacity Expansion Domino Effect and the "Hamster Pouch" Hack</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Following the global oil shocks of the 1970s and 1980s, commercial aviation economics shifted away from remote airfield independence. Airlines demanded vastly increased passenger capacities, heavier Maximum Take-Off Weights (MTOW), and high-bypass turbofan engines offering steep reductions in fuel burn.<sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">When Boeing updated the Jurassic series into the 737 Classics (th<sup></sup>e -300, -400, and -500<sup></sup> series), they selected the high-efficiency CFM-56 engine. However, the high-bypass ratio required a much larger fan diameter. Hanging this wide engine under Joe Sutter’s original low wings left insufficient clearance between the nacelle lip and the runwa<sup></sup>y surface. &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To bypass the multi-billion-dollar capital costs of a clean-sheet redesign, Boeing and CFM engineers engineered a series of severe hardware adaptations:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>They reduced the diameter of the front fan blades slightly.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>They flattened the lower lip of the engine intake cowl, creating the non-circular "hamster pouch" geometry. &nbsp;</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>They relocated the engine accessories from the bottom of the core to the sides. &nbsp;</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>They extended the engine mount forward of the wing’s leading edge and raised it upward. &nbsp;</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Extending the propulsion units ahead of the leading<sup></sup> edge preserved ground clearance, but moving that heavy mass forward shifted the aircraft's natural stability profile. Under high-thrust settings<sup></sup>, the forward engines began to induce an uncommanded pitch-up tendency.<sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Bypass<sup></sup>ing Type Certification: The Speed Trim System (<sup></sup>STS)</h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">To mitigate this handling quirk and ensure the new variants handled identically to legacy models, Boeing engineered an automated mechatronic layer known as the <strong>Speed Trim System (STS)</strong> on the Classics and Next Generation (NG) variants.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Operating as a background sub-routine within the flight control computer, the STS monitored airspeed, sensor data, and engine parameters. If it detected manual flight conditions under low gross weights, low airspeeds, and high engine thrust (w<sup></sup>ith N1 turbine speeds exceeding 60 percent), the system would automatically actuate the mechanical tail stabilizer trim screw to drive the nose <sup></sup>back to a balanced state.<sup></sup><sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The STS acted as a stabilizing bridge. It electronically forced an inherently nose-forward, heavy aircraf<sup></sup>t to behave exactly like the well-balanced Jurassic models. This software-driven handling imitation was a major commercial victory; it<sup></sup> simplified type-rating certification for 737 pilots and kept crew training costs low for airlines <sup></sup>by eliminating the need for expensive simulator retraining cycles. &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Scaling to the Absolute Limit<sup></sup><sup></sup></h2>
<!-- /wp:heading -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">For the next three decades, this engineering philosophy—using background software to compensate for physical aerodynamic shifts caused by larger airframes—became Boeing's standard playbook.<sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>And the airframe stretched dram<sup></sup>atically:<sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><strong>The 737-400 (Classics):</strong> Expanded by 25.5 percent in length and 36 percent in MTOW over the original design.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The 737-900ER (Next Generation):</strong> Stretched 44.8 percent longer and weighted 70 percent heavier than the 1960s baseline, featuring blended winglets.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>The 737 MAX-10 (MAX Generation):</strong> Expanded by 51 percent in length and supported a staggering 76.6 percent increase in MTOW over Joe Sutter's original sports car model, utilizing split-scimitar winglets.</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">With the advent of the MAX, the structural domino effect of matching massive modern engines with a short 1960s landing gear reached its physical breaking point. The hyper-efficient CFM-LEAP engines required an even larger diameter, forcing engineers to mount the nacelles even further forward and higher up<sup></sup> relative to the wing.<sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">The resulting forward thrust inertia ahead of the center of gravity introduce<sup></sup>d profound aerodynamic challenges. While many engineers argued the airframe had outgrown its evolutionary limits and required a total clean-sheet redesign, the rapid growth of digital flight control technologies offered an alternative route.<sup></sup><sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"className":"has-text-align-justify","style":{"typography":{"textAlign":"justify"}}} -->
<p class="has-text-align-justify">Observing that their primary market rival, the Airbus A3<sup></sup>20, had been successfully using computer-aided Fly-By-Wire flight envelope protections since 1987 to r<sup></sup>educe pilot workloads, Boeing decided to employ a s<sup></sup>imilar automated approach. They adapted the fundamental mechanical logic of the old Speed Trim System, increased its control authority, and embedded it into the flight computers of their new flagship.<sup></sup><sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>That system was named MCAS.<sup></sup><sup></sup><sup></sup> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p><em>This is Part 2 of a 4-part case study evaluating the mechatronics and flight control<sup></sup> history of the 737 MAX. In Part 3, we will dive deep into the raw physics o<sup></sup>f statics, analyzing the mechanics of the lever arm problem and the aerodynamic lift forces generated by the engine nacelles themse<sup></sup>lves during full-thrust TOGA maneuvers.</em> &nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>When a legacy mechanical architecture is stretched this far across generations, at what point should software compensation give way to a clean-sheet structural redesign? Let's analyze the limits of systems engineering in the comments below!</strong> </p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p><strong>Support the Craft:</strong> If you appreciate the rigor, time, and mechanical passion that goes into keeping traditional engineering design alive in the digital world, consider buying me a coffee on <a href="https://ko-fi.com/okb1creativedesignbureau" rel="noopener" target="_blank">Ko-fi</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><a href="https://ko-fi.com/okb1creativedesignbureau"><strong><em>Support OKB-1 CreativeDesignBureau</em></strong><br>Support OKB-1 CreativeDesignBureauko-fi.com</a><a href="https://ko-fi.com/okb1creativedesignbureau"></a></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity" />
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>ADDITIONAL REFERENCES</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[11] Endres, Gunter (2001). The Illustrated Directory of Modern Commercial ¨ Aircraft. St. Paul, Minn.: MBI Publishing Company.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[12] Sutter, Joe (2006). 747: Creating the World’s First Jumbo Jet and Other Adventures from a Life in Aviation. Washington, D.C.: Smithsonian Books.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[13] Sharpe, Michael; Shaw, Robbie (2001). Boeing 737–100 and 200. St. Paul, Minn.: MBI Publishing Company.&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[14] Brady, Chris. Boeing 737 History. 2020. [http://www.b737.org.uk/history.htm]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[15] Endres, Gunter (2001). The Illustrated Directory of Modern Commer- ¨ cial Aircraft. Osceola, Wisconsin: MBI Publishing Company. pp. 126, 128–19&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[16] Hornfeldt, Petter. Similarities Between STS 737 Classics and MCAS 737 MAX. Mentour Aviation App. 2020. [https://staging.mentourpilot.com/community/generaldiscussion/similarities-between-sts-of-737-classic-and-mcas-of-737- max/]&nbsp;</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>[17] /CHRG-116hhrg38282.pdf</p>
<!-- /wp:paragraph -->
