# Lab 3: GPS Data Collection and Importing Into QGIS

**Lab**{ .badge .badge-lab } · Due Saturday of Week 4, 11:59 pm · Prepared for by the [Week 4 hands-on session](../../handson/week-04.md)

**Civil and Construction Engineering 114 — Geomatics**

Dr. Dan Ames · Brigham Young University

*Lab assignment developed by Nathan Godfrey and Dr. Dan Ames*

![World map with QGIS and BYU logos](images/title-hero.png)

## **Background**

Now that you are starting to gain some experience with GIS, it is time to apply that knowledge to real data obtained from the outside world. Be prepared to get out and obtain some real GPS data by performing your own basic GPS survey. 

![Cartoon GPS satellite orbiting Earth](images/satellite-art.png)

Points collected via GPS can be uploaded, visualized, and eventually analyzed as spatial data in GIS software such as QGIS. In this lab, you will collect GPS data around campus.   
Fun fact: through the 1990s the US government intentionally scrambled the civilian GPS signal (a policy called Selective Availability), so even a good receiver could be off by the length of a football field. President Clinton ordered the scrambling turned off in May 2000, and civilian accuracy improved tenfold overnight. Today a phone under open sky typically gets within about 5 meters (16 feet) of the true position — and in this lab you get to measure that error yourself. Sources: https://www.gps.gov/gps-modernization and https://archive.gps.gov/systems/gps/performance/accuracy/

This lab includes 2 parts. Part one requires you to collect some data using the GPS on your phone. Part two requires you to import the data to QGIS and make a map using it. 

## **Problem Statement**

It’s time for a scavenger hunt. Gather some GPS data and find some coordinates. You’ll visit 10 locations in total. Go try some Graham Canyon ice cream with your team after you’re done (And don’t forget to buy some for your favorite TAs)\!

After collecting data, you will learn how to create and edit your own vector data, and we’ll use point layers of your collected GPS data to discuss measurement error. You will also create a polygon layer to find the area of the BYU campus.

Next, you will need to verify the accuracy of the coordinates you converted in the field. You need to create a layout showing both your collected data points and their corrected positions. You also need to compute the area of the main section of the BYU campus (in acres), and show your polygon on the same map.

## **Learning Objectives**

* Learn how to gather GPS coordinates  
* Learn how to locate given GPS coordinates  
* Consider sources of error in a real-life situation  
* Learn how to create a .csv file  
* Learn how to import coordinates as a .csv file into QGIS  
* Learn how to create and edit vector data in QGIS  
* Learn how to use the field calculator tool in QGIS

![Cartoon folded treasure map with X marks](images/treasure-map-art.png)

## **Software and Data**

* You will use the GPS functionality on your smartphone.   
* We will also use QGIS as in past labs. We will be using this version throughout the course: *“Long Term Version 3.44 (LTR)”*.   
* There are no custom data downloads for this lab, just the data you collect as part of the assignment.   
* Google imagery will also be used as a base layer. 

**REVIEW THE deliverables section at the end of the document before continuing. You should always do this before starting any of your labs. It will help you make sense of the lab and not waste time.** 

## **Step by Step Instructions**

### **Step 1: Gather GPS Coordinates in the Field (Group Effort)**

1. Form groups of 2-3. Each member needs either a handheld GPS unit or a cell phone with GPS capabilities and an appropriate GPS app that is not Google/Apple Maps. You can find many such apps in the Apple App Store or the Google Play Store.  
2. Go to 7 of the places listed here and **collect** the Latitude and Longitude information using your phone/GPS. Each team member needs to collect their own Latitude and Longitude data at each location you visit (unless someone doesn’t have access to a GPS device or smartphone).  
    1. JSB\_Joseph – Statue of Joseph in the JSB grove area.  
    2. Tree\_Of\_Life – Tree of Life statue in front of the JSB.  
    3. Pit\_Of\_Despair – The center of the bottom floor lobby of the Testing Center.  
    4. BroMaeser – Statue in front of the Maeser building.  
    5. TheBigPi – Tau Beta Pi statue in front of the Clyde.  
    6. Crossing\_the\_Rubicon – The center of the bridge to the life science building.   
    7. Pendulum – Pendulum in the ESC entrance.  
    8. Buried\_Treasure – Underneath the X of the glass windows above the entrance to the library (on the stairs going down to the Periodicals).  
    9. Pool\_Party – JFSB fountain.  
    10. Bikes – Highest rated bike rack on campus, in between Talmage and JFSB.   
    11. BroBrigham – Brigham Young statue south of the ASB.  
    12. Busted – Bust in the 4th floor entrance to the TNRB.  
    13. MOArt – Entrance to the MOA.  
    14. Winner – Victory Bell south of the Marriott Center.  
    15. Cosmo – The Cosmo statue inside the Bookstore by the bank.  

> [!IMPORTANT]
> Use **every digit** that you get from the phone/GPS! You want to be as precise as possible with these measurements.

3. Once each team member has recorded all their latitude and longitude data points on their phone or on paper, calculate the group average latitude and longitude for each location.  
4. Using this [**online converter**](https://tagis.dep.wv.gov/convert/) (https://tagis.dep.wv.gov/convert/), convert all 7 of your averaged latitude and longitude data points into XY coordinates (in meters). In the converter, leave the input set to “Lat/Lon WGS 1984” (what your phone reports), and change the output dropdown from its “Zone 17N” default (the tool lives in West Virginia) to “UTM NAD83 Zone 12N” — the zone Provo sits in. Sanity check: for campus, your X values should land near 444,000–445,000 and your Y values near 4,455,000–4,456,000. Write or save these in a safe place; you will need them once you get into QGIS. (In class, you’ll understand why this conversion is important. For now, just know that the map you build in QGIS will be set up for a different coordinate system than the one GPS devices use.)

### **Step 2: Reverse Surveying, aka Geocaching (Group Effort)**

5. This kind of treasure hunt is older than you might think — but not much older. The day after the GPS scrambling ended in May 2000, a GPS enthusiast named Dave Ulmer buried a bucket of prizes near Portland, Oregon, posted its coordinates online, and challenged people to find it. That first "stash" grew into geocaching, with millions of caches now hidden worldwide (https://www.geocaching.com/about/history.aspx). Today you get to do the same thing, minus the bucket.  
6. Next, **go to** 3 of the following locations, record what/where each object is, and take a picture of your group at each place. These are either statues or large grates on the ground.  
    1. 40°14'52.00"N, 111°38'55.36"W (a statue)  
    2. 40°14'53.75"N, 111°38'59.34"W (a statue)  
    3. 40°14'49.73"N, 111°39'3.05"W (a vent in the ground)  
    4. 40°14'56.30"N, 111°38'54.70"W (a drain cover)  
    5. 40°14'59.03"N, 111°38'57.34"W (center of a walkway)  

> [!NOTE]
> You may be tempted to use Google Maps or a similar app to find these locations, but first try to find them manually by walking with your GPS or smartphone app.

7. Do you notice that the item you’re looking for is not at the exact location we provided? How far off is your target from the exact location? Walk to the exact spot where your GPS reads these coordinates and record an estimate of the error between the supposed object location and your manual measurement. (This should be a linear distance, e.g., “I was approximately 5 ft. away from the statue.”)  

> [!TIP]
> Use the linked site to convert from “Lat/Lon WGS 1984” to “UTM NAD83 Zone 12N”.

8. Write a short conclusion where you give your estimated error for each of these points and discuss why there might be an error. You should reference the types of GPS-related errors discussed in the readings and lecture.  
9. Read through the deliverables for the fieldwork and add them to a PDF that you will submit on Learning Suite once the QGIS steps are done as well.

![Aerial view of the BYU campus quad with the Wasatch mountains behind](images/anchored2.png)

**Figure 1\.** BYU campus. Source: Brigham Young University

### **Step 3: Import Your GPS Data into QGIS (Individual Effort)**

10. From the list of coordinates your group converted, and on your own, make a table with these three columns in Excel or Google Sheets, using the location names from Step 2:

    | name | x | y |
    | ----- | ----- | ----- |
    | JSB\_Joseph | 444563.69 | 4455249.76 |
    | … | … | … |

> [!WARNING]
> Duplicate the layout only! The location x,y points in the examples are different from what you will have.

11. Save this table as a **CSV** (comma-delimited) file named “points.csv”   

> [!TIP]
> How to save as a CSV file:
>
> 1. **Google Sheets**: *File\>\>Download\>\>Comma Separated Values (.csv)*
> 2. **Excel**: *File\>\>Save As...* then in the Save As dialog box, choose CSV (Comma delimited) and save

12. Open a new project in QGIS   
13. Open the Data Source Manager ![Data Source Manager icon](images/image2.png) and find the “Delimited Text” tab on the left side of the window (CSV files **cannot** be drag-and-dropped into the map)  
14. Click the ellipses “...” next to the File name field. Locate your “points.csv” file and click “Open.”  
15. Leave all the defaults except for “Geometry CRS.” Make sure this is set to our usual “EPSG:26912 \- NAD83 / UTM zone 12N” and click “Add” and close the window.  

    ![Data Source Manager Delimited Text tab with points.csv loaded and Geometry CRS set to EPSG:26912](images/dsm-delimited-text.png)

16. If the “Select Transformation” window appears, simply ignore it and click OK.   

    ![Select Transformation window with the OK button highlighted](images/select-transformation.png)

17. **SAVE** your project\!  
18. Add a “Google Satellite” basemap as taught in class and as shown in an earlier lab assignment.  
19. If the “Select Transformation” window appears again, simply press OK. **For this class, disregard it every time it appears and simply let it proceed by clicking OK.**

### **Step 4: Turn the Imported Points Into a Vector Layer**

20. To edit your point data, we need to convert it to a vector layer. Right-click on the points layer, and navigate to *Export\>\>Save Feature As…*   

    ![Layer right-click menu with Export and Save Features As highlighted](images/anchored4.png)

21. Input the following settings:  
    1. Format: “ESRI Shapefile”  
    2. CRS: “EPSG:26912 \- NAD83 / UTM zone 12N” ← this is a common projection for Utah that minimizes measurement errors in our region.  
    3. And use the ellipses “...” next to the “File name” box to save the file in the same folder as your project, with the name “pts\_corrected.shp”  
22. Press OK. There should now be two point layers on your map.

### **Step 5: Move the Points Onto Their True Locations**

23. Right-click anywhere on the toolbars at the top of the QGIS window. Check the “Advanced Digitizing Toolbar” option if it isn’t already. A whole new row of tools should appear at the top of the window.    

    ![Panels and Toolbars list with Advanced Digitizing Toolbar checked and highlighted](images/panels-toolbars.png)

24. Single-click on the new “pts\_corrected” layer in the Layers panel to select that layer.  
25. Click the yellow pencil icon in the toolbar to toggle editing. This enters an “edit mode” where you can change your vector data.  
26. Click the ![Move Feature icon](images/image3.png) “Move Feature” button. Now your cursor can pick up your vector points with a click and drop them somewhere else with another click. Try moving one. You can undo any edits with the “Undo” button in the toolbar until you click Save, which locks in your changes permanently.  

    ![QGIS toolbars with the toggle editing pencil, save, Add Point Feature, and Move Feature buttons highlighted](images/digitizing-toolbar.png)

27. Using the satellite view, move each of the points in “pts\_corrected” to be positioned exactly on the location they represent. With indoor objects, your best guess is fine.  
28. Use the ![Add Point Feature icon](images/image4.png) “Add Point Feature” button to add a new point to this layer. Place it on your favorite campus building (and please don’t say it’s the MARB). When it asks you to put in attributes, set the name as “favorite” and leave the X and Y fields blank.

    ![Feature Attributes dialog with name set to favorite and x and y left NULL](images/feature-attributes.png)

29. Be sure to **save** your changes (with the save button next to the yellow pencil) and toggle off editing (with the yellow pencil) when you’re done. You may also need to select the panning tool (the white hand) in the toolbar again to pan/zoom as normal.  
30. **SAVE** your project  
31. Now that you have two point layers, take a moment to compare the original GPS points with the edited layer. How far off are they? Do they all have the same amount of error?

### **Step 6: Draw a Campus Polygon**

32. Now, find the “New Shapefile Layer” button in the toolbar. Click it.  

    ![QGIS toolbar with the New Shapefile Layer button highlighted](images/new-shapefile-button.png)

33. Use the following inputs:  
    1. File name: “campus” (click on the ellipses “...” to choose where to save this new file)  
    2. Geometry Type: “Polygon”  
    3. Set the CRS to EPSG:26912 (it should be an option in the dropdown as “Project CRS”)

    ![New Shapefile Layer dialog with campus.shp, Polygon geometry, and Project CRS EPSG:26912 highlighted](images/new-shapefile-dialog.png)

34. Click OK. You should now have a new layer called “campus” in the layers panel.  
35. With the new layer selected, toggle editing again (with the yellow pencil) and use the “Add Polygon Feature” ![Add Polygon Feature icon](images/image5.png) tool. Draw a polygon by left-clicking around the BYU campus with it, following the roads in this example:

![Example polygon drawn around the BYU campus over satellite imagery, following the surrounding roads](images/anchored6.jpg)

36. When you finish the polygon, right-click to finalize the shape. When it asks for an ID, enter any number and click OK.  
37. Again, use the save button next to the yellow editing pencil, and toggle edit mode off.  
38. Change the symbology of your “campus” layer to something transparent or outline-only.

### **Step 7: Measure the Campus With the Field Calculator**

39. With the campus layer still selected in the Layers panel, find the ![Open Field Calculator icon](images/image6.png) “Open Field Calculator” button in the top toolbar. This button is a quick way to add fields to a layer's Attribute Table, such as dates, statistics, and calculations (like the area measurement you need).  

![Field Calculator dialog with output field name area, type Decimal number (real), and expression $area](images/anchored7.png)

40. Insert the following information:  
    1. Output field name: “area”  
    2. Output field type: Decimal number (real)  
    3. Expression: “$area”  
41. Click OK. This automatically opened editing mode because it changed the attribute table. Click the Save button and turn off editing mode again to prevent accidental changes.  
42. Open the attribute table for the “campus” layer by right-clicking on it in the layer panel and selecting “Open Attribute Table.”  
43. You should see a new field with a number that is approximately 1.4 million. QGIS defaults to measuring in meters, so use Google to convert that area number from square meters to acres. You should end up with a number close to 350 acres. A polygon traced along the roads that ring main campus measures about 1,444,000 square meters, or 357 acres, so anything roughly between 330 and 380 acres means you drew it sensibly. If you land far outside that, you have probably swept in the stadium and the outlying parking, or cut off part of the academic core.

![Attribute table for the campus layer showing the id field and the new area field](images/anchored8.png)

### **Step 8: Build the Map Layout**

44. Change the symbology of all layers to make the map easily readable, if you haven’t already done so.  
45. Create and export a layout that includes all the required cartographic elements (see Lab 2), displaying your data for this lab.  
46. Add a textbox to the layout that gives your final measurement for the area of campus **in acres**, and use your own name for the “Data” citation. Your layout should look something like this (with your own name, styling, and map view):

![Example map layout titled BYU Campus GPS Survey with legend, points layers, campus boundary, north arrow, scale bar, citations, and a calculated campus area box](images/example-layout.png)

## **Deliverables**

Although Part 1 is a group effort, please create and submit your OWN report that includes all of the following in a single PDF: 

**Part 1 — the fieldwork, Steps 1 to 9:**

1. A table showing all the collected GPS locations from your group, the averaged values, and the converted GPS coordinates (converted to meters), for the 7 locations you chose to find.  
2. Your group photos at the 3 locations from the surveying/geocaching section, each captioned with what the object is and where it is  
3. Your error conclusion from the geocaching section  
4. **Using an AI tool of your choice, give the AI your table of data and your error conclusions, and ask the tool to prepare a brief report of the findings with special emphasis on GPS error. Read it, think about it, and add this report to a separate section.**   
   

**Part 2 — the QGIS work, Steps 10 to 46:**

5. Your final map layout with the converted campus area value  
6. Your responses to the following questions:  
    1. Acceptability of Error: Is the level of error seen in your map acceptable for placing the corners of a building foundation? Establishing a fence line between neighbors? Identifying the flow path of a major river? Marking the centroid of a major city? Why might your answer be different in some of these cases?  
    2. Error Reduction: Given the things we’ve learned in class and in this lab, what could you do to reduce the error in your data?  
7. The grading rubric, filled in with your self-evaluation

## **Grading Rubric**

Each line below is graded on its own. A line worth 1 point or less is all or nothing: it is in your report or it is not. A line worth more can earn partial credit, and the line says what full credit takes. A grader can only credit what is visible in your PDF, so if a line asks for something, make sure your report shows it.

Copy the rubric into your lab report and fill in your self-evaluation: the points you believe you earned on each line.

| Requirement | Points |
| --- | --- |
| **GPS coordinates** | **/5** |
| Table lists the 7 locations by name, with each team member’s latitude and longitude reading at each one | 1 |
| Table gives the group average latitude and longitude for each of the 7 locations | 1 |
| Table gives a converted X and Y in meters for each of the 7 locations. 1 point if 4 to 6 locations are converted | 1.5 |
| Converted values fall in or near the campus range given in step 4 (X 444,000 to 445,000; Y 4,455,000 to 4,456,000) | 1 |
| Table or its caption states that the converted coordinates are UTM NAD83 Zone 12N | 0.5 |
| **Group photos** | **/5** |
| Photo at the first geocaching location | 1 |
| Photo at the second geocaching location | 1 |
| Photo at the third geocaching location | 1 |
| Each photo is captioned with what the object is and where it is. 0.5 point per photo | 1.5 |
| Group members are visible in the photos | 0.5 |
| **Error conclusion and AI report** | **/5** |
| Gives an estimated error as a linear distance with units for each of the 3 geocaching locations. 0.5 point per location | 1.5 |
| Names at least two sources of GPS error from the readings or lecture | 1 |
| Connects at least one of those sources to the conditions at a spot your group visited | 1 |
| AI-prepared report is included in its own labeled section | 1 |
| The AI report discusses GPS error using your group’s own data | 0.5 |
| **Map layout** | **/10** |
| Campus polygon is drawn around the main campus, following the surrounding roads | 1 |
| Campus polygon is transparent or outline-only, so the imagery and points show through | 1 |
| Original GPS points layer is shown | 1 |
| Corrected points layer is shown in a symbol that can be told apart from the original points | 1 |
| The extra point on your favorite campus building is shown and identified in the legend | 1 |
| A text box on the layout gives the campus area in acres, within 10% of 350 acres (315 to 385) | 1 |
| Satellite basemap is visible under the data | 1 |
| Title describes the map content | 0.5 |
| Legend lists both point layers and the campus polygon | 0.5 |
| North arrow | 0.5 |
| Scale bar | 0.5 |
| Neatline around the page | 0.5 |
| Citations (basemap, data credited to you, projection) and your name, class section, and lab number | 0.5 |
| **Written answers** | **/5** |
| Acceptability of Error: states the size of the error seen in your map, as a number with units | 0.5 |
| Acceptability of Error: says acceptable or not acceptable for each of the four cases (foundation corners, fence line, river flow path, city centroid) | 1 |
| Acceptability of Error: explains why the answer differs between cases by comparing the error to the accuracy each case needs | 0.5 |
| Error Reduction: gives two specific actions that would reduce the error. 1 point per action | 2 |
| Error Reduction: says which source of error each action addresses | 1 |
| **Total** | **/30** |

## **Using AI on This Lab**

This lab already asks you to use AI once on purpose: the Part 1 deliverables have you hand your data table and error conclusions to an AI tool and include the report it writes back, in its own clearly labeled section. That deliverable is the model for good AI use in this class — the AI reacts to real data you collected, and you read its output critically and decide what you think. Free ChatGPT or Gemini can help the same way elsewhere in the lab: explaining why we convert latitude/longitude to UTM Zone 12N, decoding a cryptic QGIS error, or quizzing you on GPS error sources before you write your conclusion. What AI cannot do is walk campus for you. Your coordinates, error estimates, group photos, and your own written answers (the error conclusion and the two questions in Part 2\) must come from you — never invented numbers, faked screenshots, or AI-written answers submitted as your own. If you use AI beyond the required report, say so in your submission, and be ready to explain and defend every answer as your own understanding.

* Good: "Explain the difference between lat/long in WGS84 and UTM NAD83 Zone 12N like I'm new to GIS."  
* Good: pasting a QGIS error message and asking what it means and how to fix it.  
* Not okay: asking AI to write your error conclusion, answer the Part 2 questions for you, or produce plausible-looking coordinates you never measured.
