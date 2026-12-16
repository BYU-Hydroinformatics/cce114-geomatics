---
marp: true
theme: cce114
paginate: true
footer: "CCE 114 · Day 24 — Lab 12: Choose Your Own Adventure"
---

<!-- _class: lead -->
<!-- _paginate: skip -->

![bg right:45% w:95%](images/fp-divider-project.jpg)

![w:110](images/byu-medallion.svg)

# Lab 12: Choose Your Own Adventure

## Your problem, your county, the Lab 11 workflow

CCE 114 Geomatics
Civil & Construction Engineering
Brigham Young University
Dr. Dan Ames and Dr. James Halgren

<!-- Tuesday of Week 13. Lab 12 is the final project: each student picks a site-selection problem and a Utah county and runs the Lab 11 pattern on it, on their own. Calling it a lab, not a "final project", is deliberate: it is one more lab, a little bigger, built from skills they already have. Introduce it, then spend the last part of class on sign-up and a first sketch. -->

<!-- stamp:begin -->
<!-- _footer: '<span>CCE 114 · Day 24 — Lab 12: Choose Your Own Adventure<span class="updated">Last Updated: 2026-12-16</span></span><span>© 2026 Daniel P. Ames · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></span>' -->
<!-- stamp:end -->

---
# Today's Goals

![bg right:32% w:88%](images/fp-project-pin.jpg)

By the end of class you should be able to:

- Say what **Lab 12** asks for: your own site-selection analysis, done **individually**
- Pick one of the **five problems** and a **Utah county**
- Turn your problem into **criteria, data, tools and an order**, the same four questions as Lab 11
- Say exactly what you hand in, and when

<!-- The point of the name: this is Lab 12, not a mysterious term project. Same pattern as Lab 11, a problem you choose. -->
---

# What the project asks for

![bg right:32% w:90%](images/fp-project-pin.jpg)

- Work **individually**: your own problem, your own county, your own report
- Choose one of the five problems and one **Utah county** (not Utah County; Lab 11 already did it)
- Find at least **four** appropriate datasets
- Decide which spatial analyses solve your problem, and **write the steps down first**
- Run the analyses in QGIS, then build the final map
- Report the data, the analyses, and the result — with **intermediate maps** along the way

<!-- Lab 12 is the final project, and it is individual: everyone signs up, works and submits on their own. The Lab 12 page on the course site is the specification; this slide is the summary. The "write the steps down first" line is the one that saves them the most time. -->

---

# Choose your problem

![bg right:36% w:94%](images/fp-choose-problem.jpg)

Find a suitable location for:

<div class="columns">
<div>

1. A **solar panel farm**
2. A **landfill**
3. An **airport**

</div>
<div>

4. An **LDS temple**
5. An **irrigation reservoir**

</div>
</div>

For whichever you pick: **What are the criteria? What data are required? What tools and analyses are needed? In what order?**

<!-- Give them two minutes to pick before you walk the five option slides. Any of the five works with the same tool set they used in Lab 11. -->

---

# Site selection: solar panel farm

<div class="columns">
<div>

<a href="https://www.youtube.com/watch?v=QmHzP-i-mm4" target="_blank">

![w:480](images/fp-solar-farm.jpg)

</a>

<p style="font-size:0.62em;margin-top:0;"><a href="https://www.youtube.com/watch?v=QmHzP-i-mm4" target="_blank">youtube.com/watch?v=QmHzP-i-mm4</a></p>

</div>
<div>

- What are the criteria?
- What are the data?
- What are the tools?
- What is the workflow?

</div>
</div>

<!-- Solar farms want flat ground, high solar radiation, a nearby transmission line and a road, and land that is not already built on or protected. Slope from a DEM, land cover, and transmission lines are the obvious layers. The linked video is a short piece on utility-scale solar siting; click the image to open it in a new tab. -->

---

# Site selection: landfill

<div class="columns">
<div>

![w:400](images/fp-landfill.jpg)

![w:340](images/fp-landfill-cell.jpg)

</div>
<div>

- What are the criteria?
- What are the data?
- What are the tools?
- What is the workflow?

</div>
</div>

<!-- Landfills are the classic exclusion problem: away from housing, away from streams and wells, away from floodplains, off steep slopes, on the right soils, but still within a reasonable haul distance of the population it serves. Almost all Difference and Buffer. -->

---

# Site selection: airport

<div class="columns">
<div>

![w:520](images/fp-airport.jpg)

</div>
<div>

- What are the criteria?
- What are the data?
- What are the tools?
- What is the workflow?

</div>
</div>

<!-- Airports need a long flat run of land, clear approach paths, distance from dense housing because of noise, and road access. Slope and land cover from raster data, plus population from Census blocks. -->

---

# Site selection: irrigation reservoir

<div class="columns">
<div>

![w:520](images/fp-reservoir.jpg)

</div>
<div>

- What are the criteria?
- What are the data?
- What are the tools?
- What is the workflow?

</div>
</div>

<!-- Reservoirs want a narrow valley with a large upstream drainage area, close to the farmland being served, and not on top of existing development. This one leans hardest on terrain data. -->

---

# Site selection: temple

<div class="columns">
<div>

![w:480](images/fp-temple.jpg)

</div>
<div>

- What are the criteria?
- What are the data?
- What are the tools?
- What is the workflow?

</div>
</div>

<!-- Temple siting is a membership-density and drive-time problem: far enough from existing temples, close to a large membership, visible, and on a parcel large enough to hold the building and its grounds. -->

---


# From Walmart to your own project

![bg right:36% w:94%](images/ws-carry-forward.jpg)

- Write the criteria down as **numbers with units** before you open QGIS
- Draw the **workflow diagram** on paper: layers as rectangles, tools as ovals
- Check the **CRS** of every layer before any distance-based tool
- **Clip to your study area early** so later steps run on less data
- Name intermediate layers so you can retrace your steps
- Report your **assumptions and thresholds** on the map, not just the result

<!-- The transferable part of Lab 11. Lab 12 is the same workflow on the problem and county each student just chose. The Lab 12 report asks for the workflow diagram (the biggest single rubric item), so tell them to draw it as they go rather than reverse-engineering it later. Moved here from the end of the Day 22 Walmart deck on 2026-11-17. -->


---

# What to include in your written report

![bg right:34%](images/fp-report-space.jpg)

**4 to 5 pages**, mostly graphics, with at least:

- A **cover page** and a **problem statement** — what, where, and why
- **All the data** — every layer, its source, its projection
- A **workflow diagram** of your data processing — a list of steps alone loses 5 of its 15 points
- **Maps:** at least three intermediate maps or screenshots, plus one final results map
- **Discussion and your recommendation** — the site you would pick, and why

<!-- These are the required sections from the Mapping Term Project handout this lab replaced; the rubric on the Lab 12 page is the same 60 points (problem statement 5, data 5, workflow diagram 15, maps 15, working analysis 10, write-up 10). The workflow diagram is the biggest single item, so say so, and say that a list of steps with no diagram is accepted but loses 5 of the 15. Anything they downloaded needs a source named. -->

---

# What to include in your map

![bg right:36% w:94%](images/fp-map-elements.jpg)

- All **required cartographic elements**: title, legend, scale bar, north arrow, neatline, data sources, projection
- At least one **inset map** zoomed to the selected sites
- A **point marker** on each selected site
- **IMPORTANT:** also include at least **three** maps or screenshots of your **intermediate results**, each with a caption saying which step it shows

<!-- The intermediate maps are where most of the grade separation happens. A single beautiful final map with no evidence of the processing is not a complete submission. Screenshots from the QGIS map canvas are fine for the intermediates; the final map goes through Print Layout. -->

---

# The deliverable

![bg right:36% w:94%](images/fp-deliverable-report.jpg)

- **One PDF report**, submitted online
- Due the **Saturday of Week 14**
- The PDF holds the write-up, the **intermediate maps and data** that show your processing steps, and the **final results map**
- Full instructions: [Lab 12 page](https://byu-hydroinformatics.github.io/cce114-geomatics/assignments/lab-12/)
- Closest model for the workflow: [Lab 11 — Walmart Site Selection](https://byu-hydroinformatics.github.io/cce114-geomatics/assignments/lab-11/)

<!-- One PDF. Not a folder of images, not a QGIS project file. Point them at the Lab 12 page for the full instructions; point values are on Learning Suite. -->

---

<!-- _class: activity -->

# Get started right now

![bg right:36% w:94%](images/fp-signup-sheet.jpg)

- Enter your **name**, your **selected project**, and your **selected county** in the class sign-up sheet
- Only **one or two people per county** — first come, first served
- Then, on paper: list your **criteria**, the **layers** you will need, and a first **workflow diagram**
- Keep that sketch: it is the first draft of your Lab 12 workflow diagram

<!-- TODO: the sign-up sheet link lives on Learning Suite; the 2018 deck linked a Google Sheet that is no longer current. Paste this term's sheet link here or drop it in the Learning Suite announcement before class. -->

<!-- Spend the last fifteen minutes of class on this. Before class, open the class sign-up sheet (a Lab 12 tab: name, problem, county, data needed), clear last semester's rows, and check the headers still match. Only one or two students per county, and not Utah County. Walk the room; the students who leave without a county chosen are the ones who fall behind. Common snags: a student picks Utah County anyway (it is excluded because Lab 11 used it; the point is to transfer the method), or a problem has no data (send them to the UGRC SGID browser; if the key layer does not exist, change the problem, not the county). -->

---

# The next two weeks

![bg right:36% w:94%](images/fp-work-session.jpg)

- **The rest of today, Thursday of Week 13 (Winter only; Fall has Thanksgiving), and Tuesday and Thursday of Week 14 are work sessions.** Bring your data; instructors are in the room to help
- Come with a specific question: a tool that will not run, a projection mismatch, a layer you cannot find
- No presentation: the **PDF report** is the deliverable, due the **Saturday of Week 14**
- Use the work sessions for the hard parts and do the writing and map layout on your own time

<!-- Set the expectation that work sessions are for getting unstuck, not for starting from zero. -->

---
# Final Thoughts

![bg right:36% w:94%](images/fp-before-next-class.jpg)

- Sign up with your **problem and county** before you leave
- Download at least **two** of your four datasets and open them in QGIS
- **Web Mapping with AI Experience** is due in **Week 14**
- The **Lab 12** PDF is due the **Saturday of Week 14**; there is no presentation
- Questions? Office hours: [calendly.com/dan-ames/office-hours](https://calendly.com/dan-ames/office-hours)

<!-- Built 2026-11-17 from the project half of the former Day 23 "Final Mapping Project" deck, when the final project was renamed Lab 12: Choose Your Own Adventure (the name CE 414 uses), made individual instead of pairs or groups, and moved from Thursday of Week 12 to Tuesday of Week 13. -->
