Our team used an Agile approach to gather, analyze, and organize the requirements for our Study Group Finder application. We started by looking at similar applications, including Meetup and FocusTown, to understand how people find groups and join study sessions. We also brainstormed ideas during our team meetings and discussed what features would be most helpful for GMU students. 

After comparing our ideas, we selected four main features: study room matchmaking, student profiles, a friend system, and study rooms. We decided that matchmaking should be our highest-priority feature because the main purpose of our application is to help students find compatible study groups based on their courses, availability, and preferences. 

To refine our requirements, each team member wrote an individual user story explaining a problem students face and how our application could help solve it. We included before-and-after scenarios to show the value of the feature. Our team then created a consolidated user story and identified three main functionalities: preference input, compatibility scoring, and room assignment. These are organized as GitHub issues under our main matchmaking feature. 

We evaluated our requirements by considering whether they address real student needs, are clear enough to guide development, and are realistic for our team to implement. We also considered how the functionalities depend on each other. For example, students must enter their preferences before the system can calculate compatibility scores and recommend suitable study rooms. We will continue refining our requirements through team discussions and feedback. 

We are using Agile methods because our requirements may change as we learn more about what students need. Feature-Driven Development (FDD) helps us focus on features that provide value to users. Extreme Programming (XP) helps us break down user stories into smaller functionalities and development tasks, with an emphasis on testing and improving the system. Scrum helps us organize our work into two-week sprints, assign responsibilities, and track progress. 

Our approach follows the four Agile values: individuals and interactions over processes and tools, working software over comprehensive documentation, customer collaboration over contract negotiation, and responding to change over following a plan. We apply these values through team communication, focusing on a useful minimum viable product (MVP), using student needs to guide our decisions, and adjusting requirements as we receive feedback. GitHub helps us keep track of features, user stories, functionalities, priorities, and sprint assignments. 

## Applying Agile During Development

During development, our team divided the project into smaller tasks and used GitHub issues to organize responsibilities. We worked on different parts of the application, including the preferences form, results display, database, backend functionality, and compatibility scoring.

In the earlier sprint, we focused mainly on creating the frontend interface using React. This allowed us to build the main components and see how students would interact with the application before connecting everything to the backend.

During the final sprint, we focused on improving the functionality and connecting the different parts of the system. We worked on using Next.js and SQLite for the backend and database, and updated the PreferencesBar component to manage student selections using React state.

We also used UML diagrams to plan how the components would interact. These included class and design diagrams, along with sequence diagrams for finding and joining study groups.

Throughout the project, we communicated during team meetings, reviewed each other's work, and used GitHub branches and pull requests to manage changes. This helped us divide responsibilities and make adjustments as the project developed.