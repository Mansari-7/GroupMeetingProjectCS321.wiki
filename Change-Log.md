# Version History

The version history can be viewed in the Releases tab of the GitHub at https://github.com/Mansari-7/GroupMeetingProjectCS321/releases.

## v2.0 (Deliverable 05)

- askAI(question, context) as a server action that calls an API on the server.
- Ollama as the AI API used.
- askAI(question, context) is called from the client when the user clicks on an AI icon, and an answer is returned to the client.

## v1.0 (Deliverable 04)

- Next.js application as a full-stack application.
- Builds on top of React.js with added backend capabilities.
- Sorts the sessions based on compatibility from preferences.
- SQLite as the database. Database now stores the sessions instead.

## v0.0 (Initial Sprint - Deliverable 03)

- A simple React.js application with only frontend capabilities.
- No compatibility calculation or sorting of sessions.
- No database functionality. Javascript array to store sessions instead of database.

# Detailed description of overall changes to the Project

At the beginning of our Study Session Finder project, we mainly focused on building the user interface. We created components to display available study groups and allow students to select preferences such as group capacity, location, course, and meeting time. During the final sprint, we expanded our focus to connecting the frontend with the backend and adding database functionality. This was necessary because our earlier version displayed predefined study groups rather than finding groups based on the student's preferences.

## When the Changes Were Identified

We identified these changes during our final sprint planning and team discussions. After reviewing our progress, we realized that the different parts of the application needed to work together so that students could use their selected preferences to search for compatible study groups.

## How We Accommodated the Changes

Our team began working with Next.js to support frontend and backend integration and SQLite for database storage. We updated the PreferencesBar component to capture the user's selected preferences using React state and added an Apply button for submitting those selections. We also created four UML diagrams: a conceptual class diagram, a detailed design diagram, and two sequence diagrams showing how students find and join study groups. These diagrams helped us plan how the user interface, application logic, and database should work together. These changes reflected our decision to organize the application into separate frontend, backend, and database responsibilities, making the overall design easier to understand and maintain.

# Endgame – Deliverable 05

## Changes to Requirements

The AI assistant extends the existing preference-based study session search by allowing students to ask natural-language questions and receive responses based on available study session information. The existing search and join functionality remains available. Patriot AI was initially proposed, but the team transitioned to Ollama to run an AI model locally. The final v2.0 release uses the qwen3:4b-instruct model.

## Changes to Architecture and Design

The updated architecture introduces an AI helper interface and server-side communication with a locally hosted AI model through Ollama. The askAI(question, context) server action processes questions and available context, including user preferences, search results, individual study sessions, and compatibility scores. The AI response is returned to the client for display.

## When the Changes Were Identified

The changes were identified during Endgame sprint planning in November 2026 to address the AI enhancement requirement for Deliverable 05.

## How We Accommodated the Changes

- Created an AI-assisted search user story and five-scene storyboard under Issue #54.
- Created four additional UML design diagrams for the proposed AI assistant.
- Submitted the diagrams for peer review through Pull Request #55 on November 25, 2026.
- Updated the StoryBoards, Diagrams, and Contributions and Design Decisions pages in the GitHub Wiki.
- Implemented the AI question form component on December 2, 2026, through Pull Request #71 for Issue #67.
- On December 3, 2026, restored input validation, loading feedback, error handling, and prevention of repeated submissions through Pull Request #73.
- Preserved the existing server-side AI connection and question form styling while improving the user interaction.

**Status:** The team has reported successfully running the application locally. The latest question form improvements and AI design diagrams have been submitted for peer review. Runtime testing of PR #73 is pending.