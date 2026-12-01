---
marp: true
theme: cce114
paginate: true
footer: "CCE 114 · Day 21 — Introduction to CCE 414"
---

<!-- _class: lead -->
<!-- _paginate: skip -->

![bg right:45% w:95%](images/ce414-lab-collage.jpg)

![w:110](images/byu-medallion.svg)

# Introduction to CCE 414

## Engineering Applications of GIS

CCE 114 Geomatics
Civil & Construction Engineering
Brigham Young University
Dr. Dan Ames

<!-- No laptop needed for the first part of today. This is a short tour of the follow-on course, CCE 414, built from what that course actually assigned this fall: every map on the title slide is an example result from one of its labs. After the tour, the rest of class and the lab hour are Lab 12 work time. -->

<!-- stamp:begin -->
<!-- _footer: '<span>CCE 114 · Day 21 — Introduction to CCE 414<span class="updated">Last Updated: 2026-11-30</span></span><span>© 2026 Daniel P. Ames · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span>' -->
<!-- stamp:end -->

---

# Today's Goals

![bg right:32% w:88%](images/ce414-lab10-power-line.jpg)

- By the end of class you should be able to:
  - Say what **CCE 414: Engineering Applications of GIS** covers and how it differs from this course
  - Explain why every CCE 414 lab is a **ModelBuilder model** rather than a sequence of clicks
  - Name the engineering questions its labs answer: **siting**, **imagery**, **water**, **surfaces**, **routes**, **networks**
  - Decide whether CCE 414 belongs in your plan of study

<!-- Frame the hour: everything in CCE 114 has been one map, one analysis, one lab at a time. CCE 414 takes the same skills and chains them into models that answer an engineering design question, and then asks how much the answer depends on the assumptions. The map on the right is the Lab 10 result: a least-cost route for a power line from Spanish Fork Canyon to Bluffdale. -->

---

# CCE 414 at a Glance

![bg right:40% w:92%](images/ce414-lab-collage.jpg)

- **3 credit hours**; prerequisites CCE 114 (this course) and CCE 270
- **Software:** **ArcGIS Pro**, not QGIS; the concepts carry straight over
- **Eleven labs**, each a **ModelBuilder** model, then **Lab 12**: your own project
- Two lectures a week, plus a reserved **open lab hour**
- Same textbook: Bolstad's ***GIS Fundamentals***
- Offered every **Fall** semester

<!-- The software switch is the thing students ask about. Everything conceptual from CCE 114 (data models, projections, metadata, raster versus vector, buffers and overlays) transfers directly; only the buttons are in different places, and knowing both programs is worth something. Same textbook, so keep your copy. The open lab hour is a second meeting in the computer lab, reserved for the class, where students work on the week's lab with help available. The six maps on the right are example results from Labs 2, 5, 6, 9, 10 and 11. Exams: two midterms in the Testing Center and a final done in ArcGIS Pro at a lab computer. -->

---

# You Have Already Started

![bg right:42% w:94%](images/ce414-lab01-walmart.jpg)

- **Walmart Site Selection** (our Lab 11) is CCE 414's **Lab 1**, rebuilt as one model you can re-run
- **Cities Near Rivers** (our Week 10 hands-on) is the first example in CCE 414's **ModelBuilder** lecture
- The **six metadata questions** from this course open nearly every CCE 414 lab

<!-- This is the bridge slide. Three things students have just done in CCE 114 are the starting points of CCE 414. The map on the right is the example result of CCE 414's Lab 1: the same Utah County Walmart problem they solved in Lab 11, with the same three criteria (density over 5,000 people per square mile, within 2 miles of a major road, more than 2 miles from an existing store), with the recommended site starred. The Cities Near Rivers select, project, buffer and intersect they ran in QGIS in Week 10 is the worked example in CCE 414's Week 2 ModelBuilder lecture. The metadata infographic in most CCE 414 labs is literally titled "the six questions from CCE 114". Then go straight to the next slide, so nobody leaves thinking CCE 414 is a repeat. -->

---

# Not CCE 114 Again

![bg right:30% w:94%](images/ce414-step-up.jpg)

<div style="font-size: 0.64em;">

| | CCE 114 | CCE 414 |
| --- | --- | --- |
| **Credits** | 2 | **3** |
| **Class** | 50-minute sessions | 75-minute lectures, plus a lab hour |
| **A lab** | Follow the steps to one result | **Build, run, and test a model**; report, two maps, a sensitivity table |
| **Lab handout** | About 3,600 words | About **8,000** words |
| **The math** | Buffers, overlays, simple map algebra | Map algebra, **flow routing**, **kriging**, **cost surfaces**, **RMSE** |
| **Lab 12** | Your own site selection, a PDF report | Your own analysis: **video**, report, **project package** |
| **Final exam** | QGIS practical | One open problem in ArcGIS Pro, a **three-hour** block |

Same foundations, **harder questions**, and more of the thinking is yours

</div>

<!-- Say this plainly: CCE 414 is not a rerun of this course in different software. It is a 3-credit course where 114 is 2, and the labs are the main reason. A CCE 114 lab walks you to one result. A CCE 414 lab has you build a ModelBuilder model, run it, check its answer against imagery or a known value, re-run it with different assumptions and tabulate what moves, then write it up with two finished maps; each is 50 points on a five-part rubric. The word counts are the median length of the lab pages on the two course sites, without their hidden notes, and they are a fair proxy for how much each lab asks. The labs also lean on more quantitative ideas: D8 flow direction and accumulation, semivariograms, accumulated cost, error statistics. By the end, Lab 12 hands you nothing: your question, your data, your model, taught back on video. Students who did well here will do well there, but they should plan for it like a 3-credit engineering course, not an easy elective. The illustration is a flat vector image generated with gpt-image-2.5-flare on 2026-11-30 for this slide. -->

---

<!-- _class: lead -->

![bg right:50%](images/ce414-divider-modeling.jpg)

# Every Lab Is a Model

## Do the analysis once, then run it a hundred times

<!-- Transition. In CCE 114 you ran tools one at a time. In CCE 414 the whole chain is captured as a model, so it can be re-run, checked by someone else, and pushed to see which assumptions matter. -->

<!-- Anime-style cartoon generated with gpt-image-2.5-flare, October 2026; prompt in tools/divider-images/week14.json. -->

---

# Lab 1: Walmart Site Selection, as a Model

![h:360 center](images/ce414-lab01-model.svg)

- Three branches feed one answer: **population density**, **major roads**, **existing stores**
- The buffer distances are **parameters**: change a number, click Run, get a new map

<!-- The finished Lab 1 model, exported from ModelBuilder. Top branch: select Utah County, intersect the census tracts, compute density, keep tracts over 5,000 people per square mile. Middle: select major roads and buffer them 2 miles. Bottom: buffer existing Walmarts 2 miles and erase them. Students did exactly this in Lab 11 here, tool by tool. A model is also a record: a reviewer can read what you did without asking you. -->

---

# Which Assumption Moves the Answer?

![bg right:42% w:94%](images/ce414-lab10-three-routes.jpg)

- Every CCE 414 lab ends with a **sensitivity** step
- Re-run the model with different settings, tabulate the results, and say which assumptions **drive** the answer
- On the right, Lab 10: one power line route at **three weights** for following existing lines
- An engineering answer comes with **"how sure are we?"**

<!-- This is the habit CCE 414 is really trying to build. Lab 1 varies the three Walmart criteria; Lab 4 varies slope, road distance and tower density; Lab 5 varies the stream threshold; Lab 10 varies the weights in the cost surface. A model makes this cheap: each run is a number typed into a dialog. Ask the class which they would trust more, one map, or one map plus a table showing it barely moves when the assumptions change. -->

---

<!-- _class: lead -->

![bg right:50%](images/ce414-divider-imagery.jpg)

# Imagery

## Pictures of the earth as data

<!-- First theme: treating an image as numbers you can compute with, and putting an image with no coordinates onto the map. -->

<!-- Anime-style cartoon generated with gpt-image-2.5-flare, October 2026; prompt in tools/divider-images/week14.json. -->

---

# Lab 2: NDVI

![bg right:45% w:94%](images/ce414-lab02-ndvi.jpg)

- Where is the **irrigated cropland** in Utah County?
- Combine the **red** and **near-infrared** bands of a Landsat scene with **map algebra**: (NIR − Red) / (NIR + Red)
- Healthy plants reflect near-infrared strongly, so they light up
- Classify at a **threshold** (0.4), then test how the answer moves with it

<!-- From a Landsat 8 scene acquired July 12, 2025. The lecture behind it covers what a cell stores, the rule of map algebra (same cell in, same cell out), and why integer division ruins a ratio. The small red box on the map is near Elberta, where center-pivot fields show up as green circles. Students who liked our raster week will like this lab. -->

---

# Lab 3: Georectifying Historic Maps

<div class="columns" style="grid-template-columns: 1.3fr 1fr;">
<div>

![w:620 center](images/ce414-lab03-luxembourg.jpg)

</div>
<div>

- Pick an **old map**, pin it to the modern world with **control points**, then **digitize** what has changed
- **Spread** beats number: points in one corner fit that corner only
- A small **RMS error** proves less than it seems

</div>
</div>

<!-- The example is an old map of Luxembourg, georectified onto modern imagery, with the roads that are missing from the old map digitized in red. Students choose their own historic sheet. The lecture's point that sticks: a low RMS error only tells you the control points agree with each other, not that the map is right, so the lab adds an independent check. Engineers do this for real with old surveys, fire insurance maps, and channel migration. -->

---

<!-- _class: lead -->

![bg right:50%](images/ce414-divider-terrain.jpg)

# Terrain and Water

## Everything you can get from a DEM

<!-- Second theme, and the one closest to civil engineering practice: elevation data and what flows over it. -->

<!-- Anime-style cartoon generated with gpt-image-2.5-flare, October 2026; prompt in tools/divider-images/week14.json. -->

---

# Lab 4: Cell Phone Tower Placement

![bg right:45% w:94%](images/ce414-lab04-cell-towers.jpg)

- Where in Utah County should the next **cell tower** go?
- **Slope** from a DEM: under 5°
- Within **1 km** of a major highway
- Where existing towers are thin: **kernel density** under 20 per 10,000 km²
- Then **check the result against imagery**: one candidate zone is on Utah Lake

<!-- Raster and vector together: a DEM for slope, highways for access, the federal tower database for density. The orange areas are where all three criteria hold; the star is the recommended site in Goshen Valley. The check-it step is the lesson: the model happily recommends the surface of Utah Lake, because the lake is flat and near a highway. A model is only as good as the person who looks at its answer. -->

---

# Lab 5: Watershed Delineation

<div class="columns" style="grid-template-columns: 1.15fr 1fr;">
<div>

![w:560 center](images/ce414-lab05-rock-canyon.jpg)

</div>
<div>

- **Rock Canyon**, above the trailhead in Provo
- **Fill → flow direction → flow accumulation → streams → watershed**
- A watershed is always the watershed **of a pour point**
- The stream **threshold** is a choice; the lab tests it

</div>
</div>

<!-- Everything on this map came out of a bare grid of elevations: the yellow basin, the stream network, and one subwatershed per stream link. The lecture works the D8 method by hand on a five-by-five patch before the software does it. This is the workflow behind nearly every hydrologic model students will meet in water resources courses. -->

---

# Lab 6: Lake Depth Explorer

![bg right:42% w:92%](images/ce414-lab06-lake-powell.jpg)

- **Lake Powell**: what shape is the lake at every water level?
- The model **loops**: 3,500 to 3,700 ft, one shoreline per step
- Builds an **elevation–area–volume** table, the way reservoir operators think
- One foot of level is not one foot of lake

<!-- The first lab that uses iteration in ModelBuilder: a For loop runs the same few tools at every level and collects a shoreline each time. The dark blue is the lowest level, near Glen Canyon Dam; the lightest blue is the highest. The lecture covers how lake bottoms are measured and why a lake level needs a vertical datum. Each student also runs the model at five levels of their own, from their BYU ID. -->

---

# Lab 7: Flood Mapping with HAND

<div class="columns" style="grid-template-columns: 1.2fr 1fr;">
<div>

![w:580 center](images/ce414-lab07-provo-flood.jpg)

</div>
<div>

- How far does the **Provo River** reach in a 10- to 500-year flood?
- A river is **not a bathtub**: the water surface slopes downstream
- **HAND**, height above nearest drainage, measures each cell against *its own* stream
- Compare with FEMA's floodplain, and count the **buildings** reached

</div>
</div>

<!-- The map is the lower Provo River from Utah Lake upstream through Provo: the blue areas are the modeled floods, the dashed orange outline is FEMA's 1-percent-annual-chance floodplain, and the pink triangle is the USGS gage. The lecture's opening picture is a flat bathtub level along the river's long profile: one level floods the low end and misses the high end. HAND reuses Lab 5's chain plus one more tool, Flow Distance. Flows come from FEMA's published flood study and the USGS gage at Provo; each student also maps a flow of their own. -->

---

<!-- _class: lead -->

![bg right:50%](images/ce414-divider-tour.jpg)

# Surfaces, Routes, and Networks

## Rebuilding a mountain, weighing a butte, routing a line

<!-- Third theme: building surfaces from samples, measuring volumes, and finding the best path across a surface or along a road network. -->

<!-- Anime-style cartoon generated with gpt-image-2.5-flare, October 2026; prompt in tools/divider-images/week14.json. -->

---

# Lab 8: Interpolation Explorer

![h:390 center](images/ce414-lab08-interpolation.png)

Rebuild **Y Mountain** from 2,500 sample points three ways (**Thiessen**, **IDW**, **kriging**), then measure each one's error as an **RMSE**

<!-- The top row is the true DEM and the three interpolated surfaces; the bottom row is the error of each, red too high and blue too low. With 2,500 points kriging comes closest: RMSE 28.29 m for Thiessen, 20.71 m for IDW, 14.46 m for kriging. The lecture covers sampling designs, why closer points count more, and what the semivariogram does. The real lesson: you can only measure the error because the truth is known here; in practice you are interpolating exactly because it is not. -->

---

# Lab 9: Big Southern Butte

![bg right:42% w:92%](images/ce414-lab09-butte-height.jpg)

- How much **volume** is in a volcanic dome in Idaho?
- Rebuild the **plain beneath it** from points around the edge, subtract, and sum: **height × cell area**
- About **5.1 km³**, and the **base surface** is the biggest choice in the answer
- The same arithmetic as a **cut-and-fill** estimate

<!-- An earthwork problem wearing a geology hat. The lecture pairs it with cut and fill: existing versus design surface, balance grade, average end area for roads. If you can do it for a butte, you can do it for a stockpile, a landfill, a reservoir, or a road cut. The colors are the height of the butte above the rebuilt plain. -->

---

# Lab 10: Least Cost Path

![bg right:42% w:92%](images/ce414-lab10-power-line.jpg)

- Route a **high-voltage power line** from Spanish Fork Canyon to Bluffdale
- Build a **cost surface**: slope, roads, cities, existing lines
- Lakes and marshes are **barriers**
- **Distance Accumulation** and **Optimal Path As Line** find the cheapest route: about 56 km
- Then change the **weights** and watch it move

<!-- A routing problem rather than a siting problem. Every cell gets a cost, the costs are combined into one surface, and the software finds the cheapest route across it. The red line is the baseline route, 55.72 km. Ask the class what should be expensive: steep ground, water, towns, sensitive habitat. The same method is used for pipelines, canals, and highway corridors. -->

---

# Lab 11: Fire Response Coverage

<div class="columns">
<div>

![w:440 center](images/ce414-lab11-network.jpg)

</div>
<div>

![w:440 center](images/ce414-lab11-crow.jpg)

</div>
</div>

Who in Utah County lives more than **four minutes** from a fire station? Along the **road network** (left), about 57 % of residents; by **straight-line** buffer (right), under 4 %

<!-- A network analysis: a road network with drive times on every segment, a service area around each of the 42 stations, and census blocks counted inside and outside. Orange is the population outside four minutes. The punch line is the comparison: the same four minutes as a straight-line buffer leaves out 23,203 people; along the roads it is 379,054. How you measure distance changes the answer by a factor of more than ten. -->

---

# Lab 12: Choose Your Own Adventure

![bg right:40% w:90%](images/ce414-lab12-question-data-recipe.svg)

- Labs 1 to 11 hand you the **question**, the **data**, and the **recipe**
- Lab 12 takes all three away: **your** question, **your** data, **your** model
- Must use **raster and vector** data, a **ModelBuilder** model, and a finished map
- You submit a five-minute **training video** that teaches your model, not a presentation

<!-- The same idea as Lab 12 in this course, one level up. Students write the recipe themselves and then teach it on video, which is how analysis gets handed over in practice. It is individual, not a team project. -->

---

# Should You Take CCE 414?

<div class="columns">
<div>

**Take it if you**

- Enjoyed the **analysis** weeks of CCE 114
- Are headed toward **water resources**, **environmental**, or **transportation** work
- Want **ArcGIS Pro** and ModelBuilder on your résumé
- Are ready for a **3-credit** workload with substantial weekly labs

</div>
<div>

![w:340 center](images/ce414-fork-in-the-trail.jpg)

**What you get out of it**

- Siting, imagery, watershed, flood, volume, routing, and network workflows
- Models you can re-run and defend
- A portfolio of maps to show an employer

</div>
</div>

<!-- Land the plane. This is the course that turns "I have used GIS" into "I can build a GIS analysis and say how much to trust it". Encourage students to talk to you in office hours if they are unsure how it fits their plan of study. -->

---

# Want to See More?

![bg right:36% w:94%](images/ce414-watch-recording.jpg)

- Every CCE 414 lab and lecture is public: <a href="https://byu-hydroinformatics.github.io/ce414-gis-applications/" target="_blank">byu-hydroinformatics.github.io/ce414-gis-applications</a>
- Course description and prerequisites: the BYU course catalog entry for **CCE 414**
- Still not sure? Bring your plan of study to office hours: [calendly.com/dan-ames/office-hours](https://calendly.com/dan-ames/office-hours)

<!-- The CCE 414 site is the real course: every lab page, with its data and its example maps, and every lecture deck. Students who are curious can read Lab 1 tonight and recognize it as our Lab 11. The prior-year recording of this lecture was dropped in the November 30, 2026 rebuild: it showed the 2021 version of the course (ArcMap, Python scripting labs) and no longer matches what CCE 414 teaches. -->

---

# Final Thoughts

![bg right:36% w:94%](images/ce414-before-next-class.jpg)

- Spend the rest of today on **[Lab 12](https://byu-hydroinformatics.github.io/cce114-geomatics/assignments/lab-12/)**: bring a specific question
- **Thursday** is the last Lab 12 work session; the PDF is due **Saturday at 11:59 pm**
- The **Web Mapping with AI Experience** is due **Wednesday**
- Questions? Office hours: [calendly.com/dan-ames/office-hours](https://calendly.com/dan-ames/office-hours)

<!-- This deck is given on Tuesday of Week 14, before a Lab 12 work session, so this slide points at this week's deadlines. Updated 2026-11-17: it still listed Lab 10 and Week 12 from the deck's old place in the schedule. -->

<!-- Conversion notes (2026-09-02): source "14 - Intro to Engineering Applications of GIS CEEn 414.pptx" (2021). Rebuilt 2026-11-30 from the Fall 2026 CE 414 course site (repo BYU-Hydroinformatics/ce414-gis-applications), replacing the 2021 tour, which described ArcMap-era labs that are no longer taught (geocaching and GPS RMSE, atlas creation and the ArcPy scripting labs, avalanche risk, the Bear River and Iowa biofuel models, 3D visualization). The tour now follows the eleven Fall 2026 labs plus Lab 12, grouped as modeling, imagery, terrain and water, and surfaces, routes and networks; concepts on each slide come from the matching CE 414 lecture's goals. Every lab map is that lab's own example result from its page on the CE 414 site, cropped to the map frame (ArcGIS Pro 3.7.1 output; the lab pages say what was measured and how); the Lab 1 model diagram is copied unchanged from the Lab 1 page and the question-data-recipe figure from the CE 414 Week 12 deck; the Lab 8 figure is the top of its comparison sheet. Figures quoted (5,000 per sq mi and 2 mi; under 5 degrees, 1 km, 20 towers per 10,000 km2; 0.4 and July 12, 2025; 3,500 to 3,700 ft; RMSE 28.29, 20.71 and 14.46 m; 5.1 km3; 55.72 km; 379,054 and 23,203 people) were checked against the lab pages on 2026-11-30. "Offered every Fall" is carried over from the 2021 deck and was not re-verified. ArcGIS screenshots are intentional here: CE 414 uses ArcGIS Pro. -->
