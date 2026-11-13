# Change Log
## Changes to the Project
At the beginning of our Study Session Finder project, we mainly focused on building the user interface. We created components to display available study groups and allow students to select preferences such as group capacity, location, course, and meeting time.
During the final sprint, we expanded our focus to connecting the frontend with the backend and adding database functionality. This was necessary because our earlier version displayed predefined study groups rather than finding groups based on the student's preferences.
## When the Changes Were Identified
We identified these changes during our final sprint planning and team discussions. After reviewing our progress, we realized that the different parts of the application needed to work together so that students could use their selected preferences to search for compatible study groups.
## How We Accommodated the Changes
Our team began working with Next.js to support frontend and backend integration and SQLite for database storage.
We updated the PreferencesBar component to capture the user's selected preferences using React state and added an Apply button for submitting those selections.
We also created four UML diagrams: a conceptual class diagram, a detailed design diagram, and two sequence diagrams showing how students find and join study groups. These diagrams helped us plan how the user interface, application logic, and database should work together.
These changes reflected our decision to organize the application into separate frontend, backend, and database responsibilities, making the overall design easier to understand and maintain.