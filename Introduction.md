# The project goal
I need to find a solution that allows scientists, students, and public to interact with live data produced by a new instrument being built at UiB. The solution should run on windows 10 and function with touch screens and standard monitor with keyboard and mouse as input. New measurements will be registered at most once per second containing 91 individual measurements in a 7*13 grid pattern, where each project may last for days. In the long run it should be possible to compare different projects to each other, with the idea to also extend the solution to provide the live data available for interaction online.

# Challenges
There are multiple challenges connected to the task at hand:
1. **Ensure that the data cannot be corrupted by public interaction.** Anyone should be able to interact with the visualization so they should not be able to make any changes to the existing data. However, it is to be preferred if the scientist may be able to do certain adjustments. The solution should be able to have multiple end-users with different clearance at the same time. 
1. **Keep different end-users in mind**. The solution will be available to the scientists working on the instrument, students taking courses related to the instrument, and the public in general.
1. **Touch functionality.** It was specifically requested that the software should support touch functionality 
1. **Future web solution.** The solution should be possible to expand to the web. 
1. **Storage and memory concerns.** When comparing multiple projects covering several days in an interactive environment, we run the risk of putting excessive amounts of data into memory. 
1. **Communicating with the instrument.** During the project, the instrument did not exist and was being developed alongside the software. At the end of the project the instrument is still being developed.
1. **Visualization and interaction design.** Find a way that conveys the evolution of the data and allows the user to explore the data. Avoid over-complicating the software to prevent user from getting overwhelmed with information.
1. **Choosing technologies and framework.** This project had no preset preferences or guidelines, thus I may choose whichever programming language and frameworks I find suitable.
1. **Keep it open source and free.**

---

Continue to [[Background]]

---