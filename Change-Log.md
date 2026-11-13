# Change Log
## Changes to the Project
At the beginning of our Study Session Finder project, we mainly focused on building the user interface. We created components to display available study groups and allow students to select preferences such as group capacity, location, course, and meeting time.
During the final sprint, we started working on connecting the frontend to the backend and adding database functionality. This was necessary because our earlier version displayed predefined study groups rather than finding groups based on the student's preferences.
## When the Changes Were Identified
We identified these changes during our final sprint planning and team discussions. After reviewing our progress, we realized that we needed to connect the different parts of the application so that the selected preferences could eventually be used to search for compatible study groups.
## How We Accommodated the Changes
Our team began working with Next.js to support frontend and backend integration and SQLite for database storage.
We also updated the PreferencesBar component to store the user's selected preferences using React state and added an Apply button. For now, the button logs the selected preferences to the console, and connecting it to the backend is still part of the integration work.
We also created four UML diagrams: a conceptual class diagram, a detailed design diagram, and two sequence diagrams showing how students would find and join study groups. These diagrams helped us plan how the user interface, application logic, and database should work together.
Overall, these changes are helping us move from a basic user interface toward a more complete application with separate layers for the frontend, business logic, and database.