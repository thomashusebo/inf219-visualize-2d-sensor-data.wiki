---

Return to [[Background]]

---

## Choosing frameworks
### Storage
Measurement files are provided by the instrument by putting files into a directory. FluidFlower should collect these files and stores them before using them in the software. We need to store multiple projects and access to i.e. temporal variation of specific pixel. The open source solution to this became [SQLite](https://www.sqlite.org/index.html). A small, fast open source database engine likely to be the [most used database engine in the world](https://www.sqlite.org/mostdeployed.html). 

### Visualization
The customer wanted **touch functionality** and the option to **later bring the solution online**. Thus a browser based solution seems sensible. Another important aspect is the **multiple end-users**. The **public** should be able to explore the data without corrupting it. **Scientists** should be able to add log entries adjust project settings. And **students** should able to test their ideas in the software in the future. 

All students at UiB learn python as introductory programming language. Python is also a high level programming language with pseudo-English syntax and expansive online resources and a large active community. This could make the software quite approachable to students wanting to explore the inner workings of the software, or even add improvements.  

The chosen open source framework is [Plotly Dash](https://plotly.com/dash/). Dash is a popular framework for developing machine learning and data science web applications. It uses python, but is written on top of [Flask](https://flask.palletsprojects.com/en/1.1.x/), [React.js](https://reactjs.org/), and [Plotly.js](https://plotly.com/javascript/). The latter which again uses both [D3.js](https://d3js.org/) and [WebGL](https://www.khronos.org/webgl/) for graphic rendering. This gives the creator and arsenal of powerful tools available, all through Python.

### Security and different end-users
The main purpose of the software is to visualize and explore the data. Primarily the customer wants to rely on trust, having the assumption that none tries to sabotage the experiment. Yet a low-level fallback mechanism to prevent unintentional changes to the project is desired. 

The main action taken to prevent detrimental outcomes to a project, is to not allow any destructive behavior. 
- Any user interaction goes through a browser to a server. This server may not delete anything from the database. 
- Data collection will be done by a parallel process, unavailable to the end-user.

However, some end-users should be able to add log-entries, shutdown the software, and maybe change certain parameters. The different end-users are scientist, the student, and the layman. For security purposes I group them into two groups. The first group are those who may have access to make changes to a specific project, most likely a combination of scientists and students. The second group are those who may not alter any states of the project. I will refer to the first group as "Active Users", and the second group as "Passive Users". 

Only "Active Users" may add anything new to the project. "Passive Users" may only interact with the available data.

To separate these two groups, each project will be assigned a project password upon creation. In order to make changes to the state of the project, this password must be entered. Anyone with this password may add log-entries and tweak parameters, but never delete anything. Thus preventing unintentional changes to the project. 

Will use [bcrypt](https://pypi.org/project/bcrypt/) to hash passwords. 

## Interaction and Visualization
### Considerations for Visual Comparison
In order to identify comparative design I use [Micheal Gleicher's Considerations for Visal Comparison](https://ieeexplore.ieee.org/document/8017615). The data have resistivity values in two spatial dimensions that vary over time. Each data file received can be seen as an image of the fluid flow rig, where each cell in the grid is a pixel in this image.

1. **Identify comparative elements.**
    1. Comparing pixels in space. For any given timestamp we wish to compare each pixel to the other pixels in order to contextualize the values.
    1. Comparing pixels in time. For any given pixel, we want the ability to inspect the temporal variation of said pixel, connect this variation to the evolution of other pixels.
    1. Comparing images in time. For any two images, we want to be able to address their differences to locate structures.

2. **Identify comparative challenges.** 
    1. Comparing pixels in space is trivial. 
    1. Comparing in time domain leads to a large number of ordered targets to choose from. In an instrument stress test it is expected that one pixel may be measured in 13ms, approximately 1 second to produce one image. This yields 86'400 images a day to choose from, and 86'400 individual measurements per pixel. 
    1. Comparing all 91 pixels in time domain at once may be too much information to mentally process at once

3. **Identify comparative strategy.** 
    1. Scanning serially along time domain will allow the user to address only chunks of the data at one time. Combined 
with zooming along time domain allows the user to explore the time axis fairly easily. 
    1. Select a subset of pixels in time domain

4. **Identify comparative design.**
    1. Comparing pixels in space is trivial to achieve with juxtaposition and color.
    1. For comparing pixels in time I will use superposition in a line chart to compare the evolution of a subset of pixels.
    1. For comparing images in time, the user will select a baseline image for which other images are compared to. And by using explicit encoding to calculate the differences, display the differences as a new image.

#### Monitor versus Exploration Mode
The data will be fed continuously in real-time as a project progresses. In monitor mode the plots are updated to show the latest measurements and the user has no control over the time domain when interacting with the data. Exploration mode grants the user freedom to explore the data in time domain and plots are updated when explicitly told to. 

## Software Flow
![SoftwareFlow](https://user-images.githubusercontent.com/45336748/87153028-0e1ff300-c2b7-11ea-8582-d544c75d4109.PNG)
---

Continue to [[Results]]

---
