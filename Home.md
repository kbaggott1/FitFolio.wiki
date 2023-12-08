# [FitFolio](https://github.com/kbaggott1/FitFolio/wiki/Home#FitFolio)

## [Part A: Project Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#part-a-project-requirements)

### [Introduction and Motivation](https://github.com/kbaggott1/FitFolio/wiki/Home#introduction-and-motivation)
We are starting FitFolio because we believe that leading a healthy, active life should be within everyone's reach. With our instant-gratification culture, it's hard for us to stay motivated when it comes to our fitness. FitFolio is here to change that. Our mission is to help you stay committed to your workout routine, leading you toward a healthier, happier you.

### [Business Logic Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#business-logic-requirements)
All these following criteria must be met by the time the app is complete.

#### Database
We need to store all information in a database.

- Users Collection
- Routines Collection
- Exercises Collection

#### [Login/Sign Up](https://github.com/kbaggott1/FitFolio/wiki/Home#login-page)
A page that allows the user to login or signup to the application

- A Login Section where the user can login
  - An email textbox where the user inputs their email
  - A password textbox where the user inputs their password  
- A Signup Section where the user can Signup
  - An email textbox where the user inputs their new email
  - A password textbox where the user inputs their new password
  - A confirm password textbox where the user confirms their new password

#### [Routine Overview](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-overview)
This page lists all the routines with their title and description.

- All Exercise routines are listed on this page
  - All routines listed must display its name and description
- Routine can be opened by clicking them and you have the option to edit them
- Ability to add new routine by clicking a button
  - New routines must have a name, contain at least one exercise, and optionally a description of the routine

#### [Routine Viewer](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-viewer)
This page shows all exercises within a given routine.

- All exercises (bicep curls, bench press) are displayed as a list
- Ability to add a exercise to a routine by clicking a button
  - Exercises must have a name

#### [About us](https://github.com/kbaggott1/FitFolio/wiki/Home#about-us)
A static page that contains details about the authors of this project. This page should specify the motivations for creating this application.

- Section containing FitFolio's mission statement
- Section describing what FitFolio is

#### [Motivation](https://github.com/kbaggott1/FitFolio/wiki/Home#motivation)
A static page that should have some motivational quotes, tips on how to stay motivated and how to maintain a strong healthy mindset.

- Section explaining why people should exercise and the benefits of it
- Section containing a list of motivational quotes

#### [Bottom Navigation Bar](https://github.com/kbaggott1/FitFolio/wiki/Home#bottom-navigation-bar)
A bottom bar with different buttons will be used to switch between pages when clicked

- A button for routines, this will bring you to the routine overview page
- A button for the statistics page
- A button for the about us page
- A button for the motivation page


## [Part B: Interface Requirements](https://github.com/kbaggott1/FitFolio/wiki/Home#part-b-interface-requirements)

### [Interface Design](https://github.com/kbaggott1/FitFolio/wiki/Home#interface-design)
The visual inspiration for FitFilo's user interface can be found in various different fitness apps currently available. These apps include the Nike Workout Club, Hevy Sweat and many others. However, the color palette for our application is something we came up with ourselves. Featuring dark blues, greys and blacks allows the application to not be too abrasive visually while maintaining easy color distinction.


### [Mockups](https://github.com/kbaggott1/FitFolio/wiki/Home#mockups)

#### [About Us Page](https://github.com/kbaggott1/FitFolio/wiki/Home#about-us-page)
The "About Us" page serves to inform the user of exactly what we are trying to achieve with our fitness application. It will contain some text about motivation as developers and the issues we are looking to solve with out app. This page is non-functional, meaning there is no interactivity.

<img src="https://github.com/kbaggott1/FitFolio/assets/98350514/8b9bf519-ee34-4c93-ae1f-75934a3b8df8" alt="drawing" width="200"/>


#### [Motivation Page](https://github.com/kbaggott1/FitFolio/wiki/Home#motivation-page)
The "Motivation" page is a place where users can go to read about the benefits of exercising and the to read motivational quotes to get them ready for their workout. This page features two sections, one section called "Why Workout" which is dedicated to explain the benefits of exercise and another section filled with motivational quotes. This page will have no user interactivity or functionality.

<img src="https://github.com/kbaggott1/FitFolio/assets/98350514/837ec3f4-4af9-4576-ad40-18e9a5b91e94" alt="drawing" width="200"/>


#### [Routine Overview Page](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-overview-page)
The "Routine Preview" page is the main landing page of our application. On this page, users can find a list of all of their routines. From here they can chose to add or delete any of the routines they have. When they decide what workout they wish to follow, users can click on their desired routine and be brought to that page. This page is functional, offering lots of user input and functionality

<img src="https://github.com/kbaggott1/FitFolio/assets/98350514/ff4ba85f-bb1a-427f-88dd-84b2a6c0ac02" alt="drawing" width="200"/>


#### [Routine Viewer Page](https://github.com/kbaggott1/FitFolio/wiki/Home#routine-viewer-page)
The "Routine Viewer" page is the page where users will spend a majority of their time while using FitFolio. This is the page where users can see their workout. From here the user can add or remove exercises as well as edit the name of the routine. This is also the place where they can see and follow their workouts. This page has plenty of interactive and functional content for our users.

<img src="https://github.com/kbaggott1/FitFolio/assets/98350514/09c074b5-f07f-4f64-a5ac-eff252fedd23" alt="drawing" width="200"/>


#### [Login/Signup Page](https://github.com/kbaggott1/FitFolio/wiki/Home#login-page)
The "Login/Signup" page offers users the choice to either login or signup to our application. They default option selected is login, which prompts the user to enter their email and password. If they input an incorrect email or password they will be notified of this through input validation. If they chose to sign up, they will be prompted with those same two options as well as a confirm password textbox, this also features input validation.

<img alt="LoginPage" src="https://github.com/kbaggott1/FitFolio/assets/98350514/259412a8-5497-4ca4-ae0c-34baf8d11f24" width="200">



### [Coding Techniques/technologies:](https://github.com/kbaggott1/FitFolio/wiki/Home#coding-techniquestechnologies)
The code for FitFolio will be composed entirely of Kotlin and JetPack Compose. Our Kotlin will be used when setting up the Routine and Exercise classes. These will be stored in their own files. Jetpack Compose is used very heavily throughout the project. For our theming we chose to use the Material Theming package to get the colors and UI remaining consistent. We use  NavHost to navigate between the various pages. To add out top and bottom bars we used the build in Scaffold component. Finally, for user input, we decided to use textFields.


## [Part C: Project Planning](https://github.com/kbaggott1/FitFolio/wiki/Home#part-c-project-planning)

### [Timeline](https://github.com/kbaggott1/FitFolio/wiki/Home#timeline)

#### Milestone 3a: Nov 3
The primary focus of this milestone is to get all of the pages setup for the application. To simplify navigation this milestone will also require the creation of a navigation bar to allow for easier transition between pages. Only the barebones of the pages needs to be implemented. Content and functionality will be added in later milestones.

#### Milestone 3b: Nov 17
This milestone is going to be one of the most challenging. Over the course of this milestone we will need to complete the implementation of the bodies and content of the "About Us" and "Motivation" pages. While these should not be technically challenging but they will be time consuming. Another big aspect of this milestone is it's focus on documentation. This will ensure the codebase does not get too messy and unreadable.

#### Milestone 4a: Dec 1
This milestone will focus primarily on the back-end of the application. Tables will be added to the database to allow for the storage of user data. This is of critical importance as the statistics page cannot be implemented without the database.

#### Milestone 4b: Dec 7
The final milestone of the project boasts some of the most challenging to implement features of the entire application. The statistics page needs to be fully implemented and documented using the database finished in the previous sprint. This milestone will also have many optional "nice-to-have" features such as modifying the motivational quotes to use an API or adding sample workouts for the users.

### [Tasking plan](https://github.com/kbaggott1/FitFolio/wiki/Home#tasking-plan)

#### Must have:

- [x] Add Bottom Bar for navigation [#56](https://github.com/kbaggott1/FitFolio/issues/56)

- [x] Set up Database for FitFolio [Requirement #72](https://github.com/kbaggott1/FitFolio/issues/72)
1. - [x] Add Users Table to Database [#73](https://github.com/kbaggott1/FitFolio/issues/73)
2. - [x] Add Routines Table to Database [#74](https://github.com/kbaggott1/FitFolio/issues/74)
3. - [x] Add Exercises Table to Database [#75](https://github.com/kbaggott1/FitFolio/issues/75)
4. - [x] Create Repository Class [#86](https://github.com/kbaggott1/FitFolio/issues/86)
5. - [x] Create Users Repository Interface [#89](https://github.com/kbaggott1/FitFolio/issues/89)
6. - [x] Create Routines Repository Interface [#91](https://github.com/kbaggott1/FitFolio/issues/91)
7. - [x] Create Exercises Repository Interface [#93](https://github.com/kbaggott1/FitFolio/issues/93)
8. - [x] Implement Co-Routines [#108](https://github.com/kbaggott1/FitFolio/issues/108)

- [x] Add "About us" Page [Requirement #52](https://github.com/kbaggott1/FitFolio/issues/52)
1. - [x] Add page navigation to the "About us" page [#53](https://github.com/kbaggott1/FitFolio/issues/53)
2. - [x] Add written section in the "About us" page [#54](https://github.com/kbaggott1/FitFolio/issues/54)
3. - [x] Add documentation to the "About us" page [#55](https://github.com/kbaggott1/FitFolio/issues/55)

- [x] Add "Motivation" Page [Requirement #62](https://github.com/kbaggott1/FitFolio/issues/62)
1. - [x] Add page navigation to the "Motivation" page [#59](https://github.com/kbaggott1/FitFolio/issues/59)
2. - [x] Add written section in the "Motivation" page [#60](https://github.com/kbaggott1/FitFolio/issues/60)
3. - [x] Add documentation to the "Motivation" page [#61](https://github.com/kbaggott1/FitFolio/issues/61)

- [x] Add "Login" Page [Requirement #66](https://github.com/kbaggott1/FitFolio/issues/66)
1. - [x] Add page navigation to the "Login" page [#63](https://github.com/kbaggott1/FitFolio/issues/63)
2. - [x] Add written section in the "Login" page [#64](https://github.com/kbaggott1/FitFolio/issues/64)
3. - [x] Add documentation to the "Login" page [#65](https://github.com/kbaggott1/FitFolio/issues/65)

- [x] Add Login and Signup Functionality
1. - [x] Allow the user to sign up for an account
2. - [x] Allow the user to sign in to their account

#### Nice to have:

- [ ] Motivational Quote of the day in "Motivation" Page [#71](https://github.com/kbaggott1/FitFolio/issues/71)

### [Coordination plan](https://github.com/kbaggott1/FitFolio/wiki/Home#coordination-plan)
Meetings between teammates to organize and hash out critical details and tasks are of critical importance. Therefore, we have developed an in-depth co-ordination plan for this project. Version control for our project will be done using Git and GitHub. These platforms offer proved version control technology as well as many other additional services we will be taking full advantage of. 

Project tasks and requirements can be found in the "Projects" section of this repo. From there, our collaborators can select what tasks they are going to work on by assigning it to themselves and moving the task into the "In Progress" section. This will prevent other people from working on the same thing by accident.

Finally, our plan has allowed for a minimum of two meetings a week. These consistent meetings will ensure that questions get answered and any confusion is cleared up before it becomes a significant issue. Of course, as the project progresses, it may become apparent that two meetings are not enough. Since we are using discord, having extra impromptu meetings is not an issue whatsoever.

Meeting Schedule
- Tuesdays 7pm - 9pm
- Thursdays 7pm - 9pm
