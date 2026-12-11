# Lab 1: Getting Started with Geographic Information Systems

**Lab**{ .badge .badge-lab } · Due Saturday of Week 2, 11:59 pm · Prepared for by the [Week 2 hands-on session](../../handson/week-02.md)

**Civil and Construction Engineering 114 — Geomatics**

Dr. Dan Ames · Brigham Young University

*Lab assignment developed by Nathan Godfrey and Dr. Ames*

![World map with QGIS and BYU logos](images/title-hero.png)

## **Background**

Fault lines are a real issue in Utah, especially along the highly active Wasatch Front. As you may know, a fault is “a break in the earth’s crust along which movement can take place” ([Utah Geological Survey](https://geology.utah.gov/hazards/earthquakes/utah-faults/#:~:text=A%20fault%20is%20a%20break,take%20place%20causing%20an%20earthquake.)). Around here in Utah Valley, that movement can generally range from light shaking to dozens of feet of displacement. It’s crucial for civil engineers to be aware of fault lines because they can jeopardize the safety of buildings, roads, bridges, dams, and more.

Just north of BYU, we can find evidence of very recent tectonic movement. Well, recent in geologic time. On your way out of Rock Canyon on 2300 N, the fence follows a sharp drop in the ground level. According to the [BYU Geology Department](https://geology.byu.edu/fault-scarp), this was a major seismic event that happened only 400 years ago. That’s basically “last week” in geologic time. During this event, a whopping 3 meters (9.8 feet) of offset occurred.

![Annotated Google Street View of the Rock Canyon fault scarp](images/anchored1.png)

**Figure 1\.** Seismic activity visible in Provo, Utah (*from Google street view*).   
The ground here still moves in human time, too, not just geologic time. On the morning of March 18, 2020, a magnitude 5.7 earthquake centered near Magna rattled the entire Wasatch Front. It was Utah's largest earthquake since 1992, and it famously knocked the trumpet out of the Angel Moroni statue's hand atop the Salt Lake Temple. Seismologists who studied the quake concluded it likely occurred on the Wasatch fault system, the same fault system you will be mapping today. You can read more at https://earthquakes.utah.gov/magna-quake/

Engineers, geologists, and lawmakers have evolved their approach to handling faults over time. As standards have significantly changed, the Utah Geological Survey (UGS) even recommends that buyers of homes built before 1985 personally check fault maps of the area to determine if the home is near a fault ([link](https://geology.utah.gov/hazards/earthquakes/utah-faults/#toggle-id-4)). Your task today is to do something similar.

Think about different ways to make a map of fault lines in Utah. Can you do it in Google Maps? Go ahead and try. What happens? Try a Google web search for “Provo fault lines.” That brings up a link to the UGS website, where you can find this image of the Wasatch Fault (*below*). Would it be okay to use this map to check if your house is on a fault? Why or why not?

Now that you realize why and how we might want to use GIS software to solve such a problem, let’s get to it.

![Wasatch area fault map](images/figure2-fault-map.png)

**Figure 2\.** Wasatch area fault map (*from the Utah Geological Survey*).

## **Problem Statement**

You are a seismic engineer working for BYU, and you’ve been asked to identify locations that might be susceptible to shifting fault lines. As an engineer, you know that building on a fault line is a massive risk, and so you should **check for quaternary fault lines that might run through the BYU campus.**

This is an easy task in QGIS that you can accomplish by downloading an existing shapefile of Utah’s fault lines and putting a satellite basemap behind it. Sometimes simple viewing like this is all that’s needed, but only possible in GIS software.

## **Learning Objectives**

* Learn how to open and interact with QGIS software  
* Learn how to discover and download from an online source  
* Learn how to add data and XYZ tile basemaps to a QGIS project  
* Learn how to visualize GIS data with simple symbology  
* Discover and consider uses of GIS in civil and construction engineering

## **Software and Data**

* For this lab we will use the GIS software application, QGIS (also known as Quantum GIS). This is a free/open source GIS package that runs on Windows, Mac, and Linux operating systems. The software is pre-installed in the Clyde Building 234 computer lab. You can also download it and install it on your own computer from this website: [https://www.qgis.org/](https://www.qgis.org/). We will be using this version throughout the course: *“Long Term Version 3.44 (LTR)”.*   
* There are no custom data downloads for this lab. Follow the instructions to download data from the State of Utah GIS website: [https://gis.utah.gov/products/sgid/](https://gis.utah.gov/products/sgid/)

## **Step by Step Instructions**

### **Step 1: Download Data from UGRC**

1. Google “Utah GIS data”  
2. Click one of the Utah.gov links  
3. If you don’t see this page, go to the “Products\>\>SGID” page at the top (State Geographic Info Datasource)  

![UGRC SGID page with Browse our data highlighted](images/anchored2.png)

4. Click “Browse our data”  
5. Find the Geoscience category  
6. Scroll down to find “Utah Quaternary Faults”  
7. Click the first link under “Explore and Download.”  
8. Click “Download”  
9. Select the “Shapefile” download  
10. Open your downloads folder and **unzip the file you just downloaded (it will have a name like “Utah\_Quaternary\_Faults.zip”)**  
11. Repeat steps 4-10. Go to the Boundaries category instead of Geoscience and find “Utah County Boundaries” and “Utah State Boundary”

### **Step 2: Create the Map**

12. Open QGIS  
13. Create a new project by clicking the blank page in the upper left corner  
14. Drag and drop the unzipped “Utah\_Quaternary\_Faults”, “Utah”, and “Counties” folders onto the blank map space  
15. You should see a bunch of lines running mostly north-south, as well as outlines of Utah and its counties. If not, find the layers panel, right-click the faults layer, and select “Zoom to Layer(s)”  
16. **SAVE** your project\! (Do this frequently\!)  
17. Now let’s add the basemap. There are two ways to do this. **Option 1:**   
    1. Open the Data Source Manager by clicking this symbol ![Data Source Manager icon](images/image1.png)  in the top left. Find and select the “XYZ” tab on the left side of the DSM window, click “New”  
![Data Source Manager XYZ tab](images/anchored3.png)

    2. Insert the following information in the pop-up window:  

       1. Name \= Google Satellite Hybrid  
       2. URL \= https://mt1.google.com/vt/lyrs=y\&x={x}\&y={y}\&z={z}  
       3. Max. Zoom Level \= 22  
    3. Press OK  

![XYZ Connection dialog filled in](images/anchored4.png)
    4. You should now see “Google Satellite Hybrid” in the dropdown at the top. It will also be available here in future projects when you use the same computer. Click “Add” and close the DSM window.  

![Data Source Manager XYZ tab with Google Satellite Hybrid selected in the dropdown and the Add button highlighted](images/xyz-connection-added.png)
    5. You should now see a second layer on your map that looks like Google Maps’ satellite view. That’s because this layer is using the same data as your Google Maps app.

    **Option 2:** Use the QuickMapServices Plugin. Go to the Plugins menu and Plugin Manager, and search for this plugin. Install it. Then, open it from the toolbar and use its search function to find the Google (or other base maps) you want to use in your map.

    

18. **SAVE** your project  
19. Find the Layers Panel on the main QGIS window.  
20. You’ll probably see that the Google layer is above the Utah Quaternary Faults layer. Swap them by clicking and dragging one so that the faults layer is on top. This is how you rearrange layers to appear above or below each other in the display.

### **Step 3: Change the Symbology**

21. Double-click on the Utah\_Quaternary\_Faults layer in the Layers Panel  
22. Find the Symbology tab on the left side of the window that opens  
23. Review the listed default options in the large box and select one that is clearly visible over the satellite map. Increase the width if needed, and press OK. (Keep it simple this time, we’ll do more with symbology in the future)  

![Layer Properties window for Utah_Quaternary_Faults with the Symbology tab, the Width field, the list of default line styles, and the OK button highlighted](images/symbology-tab.png)

24.  Follow the same steps for the Counties and Utah boundary layers. Find any “Project Style” that is an outline.   
25. Add labels to the Counties layer. Double-click on the Counties layer and find “Labels” on the left side (It should be under “Symbology”). On the top, you’ll see a drop-down menu that says “No Labels”. Select “Single Label” then mess around with the settings until you get something you’re happy with.   
26. Now the faults and boundaries should be easier to see, and your map should look something like this:

![Example map: faults and counties over satellite imagery](images/image2.png)

27. Click and drag while holding the Shift key to draw a rectangle around Utah Lake and Provo. This is a quick way to zoom in on a selected area. Otherwise, you can navigate QGIS maps by panning/zooming with the mouse.  
28. On your new map, locate the BYU campus and observe the local fault lines to answer the question posed in the problem statement  
29. Grab a screenshot of your entire QGIS window, showing that you’ve zoomed in on the BYU campus.  
30. **SAVE** your project

## **Deliverables**

Submit a PDF file that contains:

1. Two screenshots of your entire QGIS window:  
    1. The statewide view from step 26, before you zoom in, showing the faults, the labeled county outlines, and the state boundary over the basemap  
    2. The view zoomed in on the BYU campus from step 29  
2. The answer to these questions:  
    1. What is GIS?  
    2. What is QGIS?  
    3. Do any fault lines run through the BYU campus? If so, where?  
3. Search online for an article about a real-life engineering project/study that used GIS and that is interesting to you. Paste the link, then write a short paragraph explaining the project, how GIS was used, and why you found it interesting.  
    1. [This page](https://www.esri.com/about/newsroom/esri-blog/all-articles/) at ESRI is a good place to look  
    2. Or [this page](https://www.esri.com/en-us/arcgis/products/arcgis-storymaps/contest/gallery/2023-winners), also at ESRI (contest winners for their StoryMaps software)  
    3. Or alternatively, research John Snow’s cholera map (John Snow, not Jon Snow from GoT). His work was one of the most significant uses of GIS-like methods before computers or GIS existed. Write a short paragraph to explain what he did and how it relates to GIS.  
4. The grading rubric

## **Grading Rubric**

Each line below is graded on its own. A line worth 1 point or less is all or nothing: it is in your report or it is not. A line worth more can earn partial credit, and the line says what full credit takes. A grader can only credit what is visible in your PDF, so if a line asks for something, make sure your report shows it.

Copy the rubric into your lab report and fill in your self-evaluation: the points you believe you earned on each line.

| Requirement | Points |
| --- | --- |
| **QGIS screenshots** | **/10** |
| Statewide screenshot: the satellite basemap is visible under the data | 1 |
| Statewide screenshot: the fault lines are drawn on top of the basemap, not hidden under it | 1 |
| Statewide screenshot: the fault line color and width stand out against the imagery | 1 |
| Statewide screenshot: county boundaries are drawn as outlines, with the basemap showing through | 1 |
| Statewide screenshot: the Utah state boundary is drawn as an outline | 1 |
| Statewide screenshot: county name labels are visible | 1 |
| Campus screenshot: shows the entire QGIS window, with the Layers panel listing the faults, counties, state boundary, and basemap layers | 1 |
| Campus screenshot: zoomed in on the BYU campus. Full credit: campus fills most of the map and its buildings are recognizable. 1 point if campus is in view but the map is zoomed out to the city or valley | 2 |
| Campus screenshot: the faults layer and the satellite basemap are both turned on | 1 |
| **Written answers** | **/10** |
| What is GIS: spells out what the letters stand for | 1 |
| What is GIS: explains, in your own words, what kind of data a GIS works with and what it lets you do with that data. 1 point if only one of the two is covered | 2 |
| What is GIS: gives one concrete example of a question or task a GIS is used for | 1 |
| What is QGIS: says what kind of software QGIS is and how it relates to GIS in general. 1 point if only one of the two is covered | 2 |
| What is QGIS: states one specific fact about QGIS from this lab, such as its license, the systems it runs on, or the version used in this course | 1 |
| Fault lines: states plainly whether or not any fault line runs through the BYU campus | 1 |
| Fault lines: says where the nearest fault or faults run relative to campus, using buildings, streets, or compass directions | 1 |
| Fault lines: the answer agrees with what your campus screenshot shows | 1 |
| **Article discussion** | **/10** |
| A link to the article is pasted in the report | 1 |
| The article is about a real engineering project or study that used GIS (or, for the alternative, John Snow’s cholera map) | 1 |
| Explains the project: what was studied or built, and where or by whom. 1 point if only one of the two is covered | 2 |
| Names at least one kind of data that was mapped | 1 |
| Says what was done with the mapped data or what it revealed (for the John Snow alternative, how his method relates to GIS). 1 point for a general statement that GIS was used | 2 |
| Gives a reason for your interest that is specific to this project, not a general statement that GIS is useful. 1 point for a general reason | 2 |
| Connects the project to your own interests, major, or experience | 1 |
| **Total** | **/30** |

## **Using AI on This Lab**

AI tools like ChatGPT and Gemini can be genuinely useful on this lab if you use them to learn, not to skip the learning. Ask them what a shapefile actually is, why a satellite basemap is called an XYZ tile layer, or what a cryptic QGIS error means when a layer refuses to load. You can also have an AI quiz you on GIS basics before you write your answers, or help you brainstorm search terms for finding an interesting GIS article. What is not okay: pasting the deliverable questions into an AI and copying out its answers, having it write your article paragraph for you, or describing a map you never actually made. If you use AI on this lab, say so in your report, and be ready to explain and defend every answer in your own words.

* Good: "QGIS says my layer has no CRS. What does that mean?"  
* Good: "Quiz me on the difference between GIS data and a basemap."  
* Not okay: "Write a paragraph about an engineering project that used GIS."

The screenshot must come from your own QGIS window, and every written answer should reflect your own understanding. If you cannot defend it, it is not your answer yet.

