## Technologies Used in Our Project
### Overview
Our team used several technologies to develop the Study Session Finder application. These technologies helped us build the user interface, organize the application, prepare the backend, and work with study group information. We also used development and design tools to collaborate throughout the project.
### JavaScript
JavaScript was the main programming language used for our application. We used it with React to develop the frontend components and manage user interactions.
For example, JavaScript allows the PreferencesBar component to track selected preferences such as course, location, group capacity, and meeting time.
JavaScript was useful because it supported the interactive parts of our application and could also be used with our backend technologies.
### React.js
We used React.js to build the frontend of our application. React allows developers to divide a user interface into smaller components that can be developed and updated separately.
Our team developed components such as PreferencesBar, which collects student preferences, and ResultsDisplay, which displays study group information.
React helped us organize the frontend and divide development responsibilities between team members.
### Vite (v0.0 only)
During the earlier stages of development, our React frontend used Vite as its development and build tool.
Vite provided a local development environment that allowed us to run the frontend and see changes while developing components.
Using Vite helped simplify the initial frontend setup.
### Next.js (v1.0+)
During the later stages of development, our team began working with Next.js to support frontend and backend development.
Next.js provides a framework for organizing application pages and server-side functionality. Our team worked on using it to connect the frontend with backend functionality and database operations.
This allowed us to build on an existing application framework rather than creating the entire project structure ourselves.
### SQLite, better-sqlite3 (v1.0+)
Our team selected SQLite as the database system for storing study group information.
SQLite is a lightweight relational database that stores structured information using SQL. It was suitable for our project because it does not require a separate database server.
The database was selected to support information such as study groups, meeting details, group capacity, and membership.

We used the better-sqlite3 library in the Next.js backend setup to support communication with the SQLite database.
This library allows JavaScript code to open a SQLite database and execute SQL statements.
Using better-sqlite3 helped simplify database access during backend development.
### HTML/CSS, Tailwind CSS
HTML and CSS were used as part of our frontend development. HTML provides the structure of the user interface, while CSS controls its appearance and layout. Tailwind CSS is an extra coding abstraction on CSS that enables you to use predefined utility classes and is a utility-first framework.
Together with React, these technologies helped us create the preference selection interface and study group results display.
### Git and GitHub
Our team used Git and GitHub for version control and collaboration.
We used branches to work on different features, GitHub Issues to organize tasks, and pull requests to review and merge changes.
GitHub also provided a shared location for our repository and project Wiki documentation.
These tools helped us coordinate development and keep track of changes throughout our sprints.
### diagrams.net (draw.io)
We used diagrams.net, also known as draw.io, to create UML diagrams for our system design.
These diagrams included class diagrams and sequence diagrams showing relationships between system components and interactions involved in finding and joining study groups.
The diagrams helped us plan the application structure and communicate design decisions before and during implementation.
### Design and Development Approach
Our application followed a component-based approach on the frontend. Instead of placing the entire interface in one file, we organized it into separate React components.
We also followed an Agile development approach by dividing the project into sprints, assigning tasks, tracking progress through GitHub Issues, and integrating changes through pull requests.
For the backend, our team worked toward separating the user interface from database operations so that study group information could eventually be retrieved and updated through the application.
### Summary
Overall, these technologies helped our team develop the Study Session Finder application in stages.
JavaScript, React, HTML, CSS, and Vite supported the initial frontend development. Next.js, SQLite, and better-sqlite3 supported the backend and database work. GitHub helped us collaborate, while diagrams.net supported system design.
Together, these tools provided a foundation for developing the application's study group search, matching, and joining features.
## Endgame – Deliverable 05
### Technologies and Tools Supporting the AI Assistant
- **Patriot AI API (initial proposal):** Originally considered for generating natural-language responses. The team ultimately selected Ollama instead.
- **Ollama:** Hosts the AI model locally and generates responses based on information provided by the application.
- **Next.js:** Supports server-side AI communication through the `askAI(question, context)` server action.
- **React.js:** Supports the AI question form, Send button, and response display. Additional input validation, loading feedback, and error handling were submitted through [Pull Request #73](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/73).
- **SQLite and better-sqlite3:** Provide access to stored study session information that can be used as context for AI responses.
- **Git and GitHub:** Support version control, issue tracking, peer review, and project documentation.
- **diagrams.net (draw.io):** Used to create additional UML diagrams documenting the AI assistant's structure and interactions.
- **Layered Architecture:** Separates the client interface, server-side application logic, AI communication, and database responsibilities to improve maintainability.

**Status:** Ollama has replaced the originally proposed Patriot AI integration. The latest question form improvements and additional UML diagrams have been submitted for peer review. Runtime testing of PR #73 is pending.