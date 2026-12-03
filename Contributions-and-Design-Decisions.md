# Contributions and Design Decisions
## Distribution of Work
Our team divided the Study Session Finder project into different tasks so that each member could contribute to the development, design, and documentation of the application.
### Mahad Ansari
Mahad coordinated the team's work and helped manage the GitHub repository. He worked on the database and the functionality for searching study groups based on user preferences. He also helped organize tasks, review contributions, and make decisions about the project's overall direction.
### Brian Le
Brian set up the Next.js application and worked on the backend structure. His responsibilities included database search functionality and supporting the connection between the application and the stored study group information.
### Ryan Anderson
Ryan worked on the backend API and connecting the frontend with server actions and database operations. He also contributed to the GitHub Wiki and project documentation.
### Sulabh Pant
Sulabh worked on the JoinGroup functionality and its related SQL operations. He was also involved in planning how compatibility scores would be calculated to evaluate study groups against student preferences.
### Hajar Bouaicha
Hajar developed the ResultsDisplay component, which displays available study groups and their information. She also updated the PreferencesBar component to store selected preferences using React state and added an Apply button for submitting those selections.
Hajar contributed a user story, storyboard, research comparing SQLite and PostgreSQL, and four UML diagrams: a conceptual class diagram, a detailed design diagram, a sequence diagram for finding study groups, and a sequence diagram for joining study groups. She also worked on the final project documentation.
## Design Decisions
Our team organized the application into frontend, backend, and database responsibilities. This design made it easier for team members to work on separate features while keeping the overall application organized.
We used React to build the user interface and Next.js to support frontend and backend functionality. We chose SQLite for database storage because it is lightweight and suitable for the size and requirements of our project.
The PreferencesBar component was designed around four student preferences: group capacity, location, course, and meeting time. These preferences provide the information needed to search for suitable study groups.
The ResultsDisplay component was designed to present study group information clearly, including the group name, number of members, and compatibility score. Compatibility scoring was included in the design to help students compare available study groups.
The JoinGroup functionality was designed to allow students to join available groups while considering group capacity and membership information.
We also used UML diagrams to document the system's structure and behavior. The conceptual class diagram shows the main entities and their relationships. The detailed design diagram describes the application's components, while the sequence diagrams show the interactions involved in finding and joining study groups.
## Shared Development
Our team divided responsibilities across the user interface, database, search functionality, compatibility scoring, group membership, and documentation.
Mahad and Brian were responsible for database search functionality. Ryan was responsible for connecting frontend interactions with server actions and database operations. Sulabh was responsible for JoinGroup functionality and related SQL operations. Hajar handled the frontend portion of SubmitPreferences and contributed to the project documentation.
We used GitHub issues, branches, and pull requests to organize our work and review contributions. This allowed us to develop separate parts of the application while following a shared design.
Our main design goal was to keep the user interface, application logic, and database responsibilities separate. The UML diagrams documented these relationships and the interactions needed for students to submit preferences, find compatible study groups, and join study sessions.
## Endgame – Deliverable 05

### Hajar Bouaicha – Additional Contributions

- Created the AI-assisted study session search user story and five-scene storyboard ([Issue #54](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)).
- Created four additional UML diagrams for the AI assistant: conceptual class diagram, detailed design class diagram, sequence diagram for asking the AI assistant, and sequence diagram for viewing and joining a suggested session.
- Uploaded all four diagrams to the repository and submitted [Pull Request #55](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/55) for team review.
- Updated the StoryBoards and Diagrams pages in the GitHub Wiki.
- Initially proposed using existing SQLite session records to provide context for Patriot AI responses while keeping API credentials on the server.
- Implemented the AI question form component for [Issue #67](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/67), including the question input, Send button, and AI response display, submitted through [Pull Request #71](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/71).
- Restored blank input prevention, loading feedback, error handling, and prevention of repeated submissions in the integrated Next.js question form through [Pull Request #73](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/73), while preserving the existing AI connection and styling.
- Expanded the available course options in PreferencesBar through [Pull Request #52](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/52).
- Updated project documentation to reflect the Endgame design and implementation contributions.

**Implementation file:** [QuestionForm.jsx](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-question-form-fixes/src/components/QuestionForm.jsx)

**Status:** AI question form improvements submitted for peer review and runtime testing. UML diagrams submitted for peer review.


### Mahad Ansari – Additional Contributions

- Created a user story and storyboard for the AI bot
- Created four UML diagrams for the AI bot. More specifically based on the bot receiving base instructions and then understanding user questions.
-  Updating the storyboard and diagrams on the wiki

### Ryan Anderson - Additional Contributions

- User story and storyboard for AI finding best meeting times for groups
- Added a demo GIF to the README featuring the new AI assistant

### AI Assistant Design Decisions
The proposed AI assistant complements the existing preference-based search functionality. Students can ask questions in natural language and receive responses based on available study session records. If no matching sessions exist, the assistant should communicate this rather than invent results. Joining a study session remains part of the existing application workflow.
**Status:** Design documentation completed and submitted for peer review. Final AI scope, supported questions, and implementation alignment are pending confirmation.