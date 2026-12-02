# Software Reuse
## Overview
During the development of our Study Session Finder application, our team used existing frameworks, libraries, and development tools instead of building everything from scratch. This allowed us to focus more on the main features of our project, such as selecting student preferences, displaying study groups, and designing the matchmaking functionality.
Most of the application-specific components were developed for our project. We mainly reused existing software to support the frontend, backend, and database.
## React.js
We used React.js to build the user interface of our application. React provides a component-based structure that allows developers to create and reuse parts of an interface.
Our application includes components such as PreferencesBar and ResultsDisplay, which were developed for our Study Session Finder project using React.
Using React was beneficial because it helped us organize the interface into separate components. This also made it easier for team members to work on different parts of the application without needing to change the entire frontend.
Official documentation: https://react.dev/
## Next.js
During the final sprint, our team began using Next.js to support frontend and backend development.
Next.js provides an application structure and features for handling server-side functionality. Using this framework helped us organize the project as we worked on connecting the frontend components with the backend and database.
This was beneficial because it provided an existing framework for application development instead of requiring us to create all the supporting infrastructure ourselves.
Official documentation: https://nextjs.org/docs
## SQLite
Our team selected SQLite as the database system for storing study group information. SQLite is a lightweight database that allows applications to store and retrieve structured data.
SQLite was a practical choice for our project because it does not require a separate database server and is suitable for a relatively small application.
The database was selected to support features such as searching for study groups, checking group capacity, and managing group membership.
Official documentation: https://www.sqlite.org/docs.html
## better-sqlite3
The Next.js backend setup also uses the better-sqlite3 library to interact with SQLite through JavaScript.
This library provides methods for opening a database and executing SQL statements. Using an existing database library was beneficial because it reduced the amount of code needed to establish database connections and work with stored information.
Project repository: https://github.com/WiseLibs/better-sqlite3
## Application-Specific Components
Although our team used existing frameworks and libraries, the main application components were created for our Study Session Finder project.
These include the PreferencesBar component for collecting student preferences and the ResultsDisplay component for presenting study group information.
We also developed user stories, storyboards, and UML diagrams to guide the application's design. The diagrams describe the main entities, component relationships, and interactions involved in finding and joining study groups.

These project-specific elements were designed around our own requirements rather than taken directly from another application.

## Benefits of Software Reuse
Software reuse was beneficial because it saved development time and allowed our team to focus on the functionality that makes our application useful to students.
React helped us organize the frontend into reusable components. Next.js provided a structure for frontend and backend development. SQLite provided database storage, while better-sqlite3 supported database access through JavaScript.
Using these existing technologies also gave us access to documentation and established development practices, which made it easier to understand how the different parts of the application should work together.
Overall, software reuse helped us organize the project, divide responsibilities, and build on existing tools while developing features specific to our Study Session Finder application.
## Attribution
The external frameworks and libraries used in our project were developed and maintained by their respective authors and contributors. Their official documentation and project repositories are linked in the sections above.
Our team's application-specific components and design documents are maintained in our GitHub repository:
https://github.com/Mansari-7/GroupMeetingProjectCS321
The frameworks and libraries listed above were used as part of our development process. Any additional code reused from tutorials, online examples, or other projects should be attributed to its original author and source.
## Endgame – Deliverable 05
### Software Reuse for the AI Assistant
The proposed AI assistant builds on the existing Study Session Finder application rather than replacing its current functionality.
- **React and Next.js:** Existing frontend components and server-side functionality can support the AI assistant interface and API communication.
- **SQLite and better-sqlite3:** Existing database access functionality can be reused to retrieve study session information for AI responses.
- **Existing application components:** The proposed design reuses the current session display and joining workflow to allow students to view and join suggested study sessions.
- **Patriot AI API (proposed):** Provides natural language response generation without requiring the team to develop its own AI model. But was not used because the services did not allow for API key generation 
- **Ollama hosting services:** Provides us a means to locally host an AI model, which can be connected to our backend to be able to provide natural language response generation.  
### Benefits of Reuse
Reusing existing components and database operations is expected to reduce development time, avoid unnecessary duplication, and maintain consistency with the existing application.
### Attribution
The original framework and library sources are documented above. No additional third-party code reuse has been confirmed for the proposed AI feature. Any reused code, tutorials, or external examples identified during implementation will be attributed to their original authors and sources.
**Status:** Final software reuse details will be verified after AI implementation.