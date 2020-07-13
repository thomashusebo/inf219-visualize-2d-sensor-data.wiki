---

Return to [[Introduction]]

---


# Context
An ongoing collaborative project between Department of Physics and Technology, Department of Earth Science, and Department of Mathematics at UiB are currently (2020) working on creating the second iteration of a fluid-flow-rig. The fluid-flow-rig is a physical tank used to study fluid flow and convection patterns, mainly focusing on CO2 storage in geological reservoirs. Watch video below to see Jan Martin Nordbotten explain a CO2-experiment in the first iteration of the fluid-flow-rig.

The goals for the fluid-flow-rig are: 
-	to put this rig in the **public** eye to stimulate the layman understanding of processes surrounding CO2-storage.
-	to be part of a new course at UiB to **teach** students about convection patterns.
-	to contain numerous **scientific** physical experiments.

[![Klimaredningen](https://user-images.githubusercontent.com/45336748/87148981-b467fa80-c2af-11ea-9c0d-df77304901a4.PNG)](https://vimeo.com/365478057)

# The fluid flow rig
The fluid-flow-rig is a tank with a sensor net. The sensor net is 140cm high, 260cm wide and consists of 56 sensors placed in a 45-degree rotated grid pattern to capture spatial and temporal changes in resistivity during CO2 injection. Resistivity will be measured between any two adjacent sensors resulting a in a 2D dataset consisting of 91 measurements per time-step. At the start of the project the length of this timestep was unknown but assumed to be in order of seconds to minutes. The experiments will last for several days resulting in large quantities of data in need for visualization both during and after the experiments.

![Big Tank](https://user-images.githubusercontent.com/45336748/87149442-8505bd80-c2b0-11ea-95f1-18fc9a3a3376.PNG)

# About the INF219-project 

![ConceptualOverview](https://user-images.githubusercontent.com/45336748/87359643-806b2e80-c568-11ea-94d9-8e8da3e24d36.PNG)

From the picture above, the green boxes marks the main conceptual ideas of the software. It should read measurement-files placed in a directory by the instrument-unit, store this information for later inspection and produce an interactive visualization of measurements as they are being produced.

**Wanted features:**
* Read measurements files
* Store data
* Visualize results
* Open source
* Public should be able to interact with the data without interfering with the project
* Student should be able to interact
* Scientist should be able to address experiments
* Touch functionality
* Possibility to extend to web later

**Limitations – None**
* File format: May choose freely
* Existing frameworks: May choose freely
* Programming Language: May choose freely

---

Continue to [[Design and implementation]]

---