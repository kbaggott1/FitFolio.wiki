# [FitFolio](https://github.com/kbaggott1/FitFolio/wiki/Home#FitFolio)

## [Part A: Project Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#part-a-project-requirements)

### [Introduction and Motivation](https://github.com/kbaggott1/FitFolio/wiki/Home#introduction-and-motivation)
We are starting FitFolio because we believe that leading a healthy, active life should be within everyone's reach. With our instant-gratification culture, it's hard for us to stay motivated when it comes to our fitness. FitFolio is here to change that. Our mission is to help you stay committed to your workout routine, leading you toward a healthier, happier you.

### [Business Logic Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#business-logic-requirements)
Identify your data needs, user interface requirements, key required operations and any data dependencies. Highlight any validity constraints on data, user interface, and operations. Describe any “rules” that will apply. For example:

- all entries must have a name and title, but optionally an image
- all users must have a profile indicating their name, age and seating preference
- all spells must have a type, title and area of effect, but may belong to multiple schools
- all artist names must be unique; no two items may be placed in the same location

Note: This is not a set of “features”. This is a description of your acceptance critera, that is, what your application needs to be able to do in order to be considered a success.

#### [Routine Overview](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-overview)
This page lists all the routines with their title and description.

- All Exercise routines are listed on this page
- Ability to add new routine by clicking a button
- Routine can be opened by clicking them and you have the option to edit or start a workout

#### [Routine Viewer](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-viewer)
This page shows all exercises within a given routine.

- All exercises (bicep curls, bench press) are displayed as a list
- Ability to add a exercise to a routine by clicking a button
- Number of sets and reps per exercise can be entered when a workout has started

#### [About us](https://github.com/kbaggott1/FitFolio/wiki/Home#about-us)
A static page that contains details about the authors of this project. This page should specify the motivations for creating this application.

- FitFolio mission statement section
- Section describing what FitFolio is

#### [Motivation](https://github.com/kbaggott1/FitFolio/wiki/Home#motivation)
A static page that should have some motivational quotes, tips on how to stay motivated and how to maintain a strong healthy mindset.

- Section explaining why people should exercise and the benefits of it
- Section containing a list of motivational quotes

#### [Statistics](https://github.com/kbaggott1/FitFolio/wiki/Home#statistics)
A page containing graphs and stats showcasing interesting/useful data of your workouts.

- A pie chart for what muscle groups are worked out the most
- Information about average time to complete workouts
- Information about average hours spent doing routines per week

#### [Bottom Navigation Bar](https://github.com/kbaggott1/FitFolio/wiki/Home#bottom-navigation-bar)
A bottom bar with different buttons will be used to switch between pages when clicked

- A button for routines, this will bring you to the routine overview page
- A button for the statistics page
- A button for the about us page
- A button for the motivation page


## [Part B: Interface Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#part-b-interface-requirements)
Design and document a proposal for a coherent, consistent application that will meet the business logic requirements defined in Part A, as well as the technical, functional and soft requirements of the project

### [Interface Design](https://github.com/kbaggott1/FitFolio/wiki/Home#interface-design)
Describe the inspiration for your interface design. Provide detailed mock-ups of the interface, sufficient to identify the aesthetics and key functionality. This section should clearly inform front-end development.

- A mock-up should be given for each key feature.
- Mockups may be created with computer software or hand-drawn.

### [Application Features](https://github.com/kbaggott1/FitFolio/wiki/Home#application-features)
Describe the features of the application. A feature should be discussed in terms of the UI elements, user actions, the back-end functionality and the requirement(s) it is in service of. A feature should be indicated as a “Must-Have” or as a “Nice-to-Have”.

### [Coding Techniques/technologies:](https://github.com/kbaggott1/FitFolio/wiki/Home#coding-techniquestechnologies)
The core coding techniques and technologies that will be used should be documented. Document these even if they are largely in line with what we have done in class (i.e., state explicitly that you are using the Jetpack Compose framework). If you are planning to use methods not covered in class, document them in sufficient detail to inform development. Take a look at the [sample compose apps](https://github.com/android/compose-samples/tree/main) we saw in Milestone 1 for inspiration.

The goal of this design section is to be as comprehensive as possible in specifying what you will implement and how. But, you are allowed to adapt things as appropriate as development proceeds. E.g., a technique turns out to be too hard, a 3rd party tool doesn’t meet the need the way you thought it would, you identify a new technique that could add some interesting functionality, etc.

## [Part C: Project Planning](https://github.com/kbaggott1/FitFolio/wiki/Home#part-c-project-planning)
Create a development plan for successfully completing the project. The plan must include a timeline, a tasking plan and a coordination plan

### [Timeline](https://github.com/kbaggott1/FitFolio/wiki/Home#timeline)
Indicate the key milestones of the project. You will find the [course calendar](https://michaelhaaf.github.io/5A6-F23/about/calendar) and particularly the [Project Overview](https://michaelhaaf.github.io/5A6-F23/project/01-outline/) useful. Some key milestones to include in your timeline are:

- Milestone 3a: Nov 3
- Milestone 3b: Nov 17
- Milestone 4a: Dec 1
- Milestone 4b: Dec 7

Take into account Assignment deadlines from the calendar as well. Note: assignments 2-4 are designed to be complementary with project work — you will be honing skills that you can re-use/adapt for your project naturally throughout the semester. Most classes in late October and throughout November will be available for lab time, as we will have covered most course concepts. Take into account the [Academic Calendar](https://johnabbott.qc.ca/wp-content/uploads/2023/05/DAY_Academic-Calendar_2023-2024_Final_March_2023.pdf) in your planning.

### [Tasking plan](https://github.com/kbaggott1/FitFolio/wiki/Home#tasking-plan)
Indicate, as much as possible, all the tasks involved in the project and who those tasks are assigned to. You should break tasks up into subtasks as appropriate. For each task, create an issue on your GitHub Project that corresponds to that task. Each issue should be detailed with a short prose description at least one sentence long. As much as possible, indicate any dependencies between tasks.

Ideally, this section of your proposal can link to a set of issues you have created on GitHub.

All tasks should be assigned their own anticipated deadline. This is not a hard deadline, but should reflect dependencies and should guide your team’s priorities. For instance, “nice-to-Haves” should generally not be given priority over “must-haves”.

### [Coordination plan](https://github.com/kbaggott1/FitFolio/wiki/Home#coordination-plan)
Indicate how your team will work together on this project, including coding coordination (e.g., git), document coordination (e.g., git, google doc, sharepoint, etc) and communication coordination (e.g., discord, in-person meetings, etc.). The coordination plan should include a schedule of planned meetings or shared coding sessions for ensuring the team stays on track.

Note: If the coordination plan does not feel like it will work for you (e.g., teammates want to work on the weekend but you have a part-time job), then this is the time to be up-front and tell them what you can commit to and what you can’t (e.g., willing to stay after class twice a week to meet since you can’t make weekends).