Our MVP is that we need to build a study session finder app that is defined by the following functionalities:
1. The user can input preferences.
2. A compatibility score is calculated based on those preferences.
3. A display of relevant results are shown based on the compatibility score. The user can see details on why the result was relevant and choose which session to join.

Our storyboards reflect these functionalities to certain extents, such that we will have an ordered results display, details on each result, a join button, and a preferences menu. 

## v1.0+ (Deliverable 04, Deliverable 05)

We used Next.js instead of pure React.js, so the repository structure looks slightly different.
<img width="1080" height="1080" alt="studysessionfinderrepo" src="https://github.com/user-attachments/assets/4ab59fa5-6565-4392-952e-79a911b2e96a" />

## v0.0 (Initial Sprint - Deliverable 03)

In our initial sprint, we found certain aspects to be more realistic than others, and so we decided to focus on the frontend of the application only meaning there is no algorithm used to compute the results just yet.

We used React.js to build our application. Our react project directory structure is shown below.

This is a high-level description of the files used to build the React application.
<img className="w-full" alt="directoryrootstructure" src="https://github.com/user-attachments/assets/90cc9d5e-1d76-4a54-9e44-421a34467edc" />

Below is our files used in our coding implementation.
<img className="w-full" alt="srcdirectorystructure" src="https://github.com/user-attachments/assets/83daa0b0-57ab-49fb-869c-71dcff37c9be" />

## Updated Implementation
### Frontend Development
The Study Session Finder application was initially developed using React.js. The frontend includes a PreferencesBar component where students can select their preferred group capacity, location, course, and meeting time. The ResultsDisplay component shows study groups with information such as the course, meeting details, available spaces, and compatibility percentages. Each result also includes a button for joining a study group.
During the final sprint, we updated the PreferencesBar component to use React state to keep track of the student's selections. We also added an Apply button so the preferences can be submitted through a form. The current submission handler displays the selected preferences in the browser console, providing a starting point for connecting the form to the matching functionality.
### Backend and Database
The team began integrating the frontend and backend using Next.js. We selected SQLite for database storage because it is lightweight and suitable for the size of our project.
The database is intended to store study group information, including course, location, meeting time, and capacity. This information supports the search and compatibility scoring features, as well as the functionality for joining study groups.
### Matching and Compatibility Scoring
The matching feature is designed to compare a student's selected preferences with the study groups stored in the database. The main preferences are group capacity, location, course, and meeting time.
The compatibility scoring feature is intended to evaluate how closely each study group matches the student's selections. These results can then be displayed in ResultsDisplay so students can compare available groups and decide which one they want to join.
### Joining Study Groups
The application also includes plans for a JoinGroup feature. This feature uses the selected group's capacity and membership information to determine whether a student can join. Checking available space is important to prevent groups from exceeding their maximum capacity.
### UML Diagrams
To support the design of the application, we created four UML diagrams:
1. A conceptual class diagram showing the main entities and their relationships.
2. A detailed design diagram showing the frontend components and proposed application services.
3. A sequence diagram showing how students search for matching study groups.
4. A sequence diagram showing how students join a study group.
These diagrams helped the team organize the responsibilities of the frontend, application logic, and database.
### Implementation Progress
The project progressed from an initial frontend prototype toward an application that connects student preferences, study group data, compatibility scoring, and group membership. The updated PreferencesBar provides a way to collect and submit student selections, while the Next.js and SQLite work provides the foundation for the backend functionality.