
# Study Session Finder – Endgame Sprint

**Course:** CS 321  
**Deliverable:** 05 – Endgame Sprint  
**Presentation Date:** December 3, 2026  
**Final Release:** [v2.0](https://github.com/Mansari-7/GroupMeetingProjectCS321/releases/tag/v2.0)

## 1. Project Overview

Study Session Finder helps students discover and join study groups based on their academic courses, preferred meeting times, group sizes, and locations.

During the Endgame Sprint, the team extended the existing minimum viable product (MVP) by introducing an interactive AI assistant. The goal was to improve the student experience by providing natural-language assistance while preserving the existing preference-based search, compatibility scoring, and group membership functionality.

**Endgame Feature:** [Issue #54 – AI Assistant](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)

## 2. Change Log

### Requirements Changes

The original MVP focused on preference-based study session searches, compatibility scoring, and joining study groups.

During the Endgame Sprint, the requirements were expanded to include:

- An interactive AI assistant that accepts user questions.
- Assistance with navigating the application.
- Assistance with finding relevant study sessions.
- Contextual explanations of study session information and search results.
- Displaying AI-generated responses within the application.
- Preserving the existing search and group membership workflow.

### Architecture and Design Changes

The application evolved through three main versions:

| Version | Changes |
| --- | --- |
| v0.0 | Initial React prototype using JavaScript-based study session data. |
| v1.0 | Migration to Next.js and SQLite, with database-backed study sessions and compatibility scoring. |
| v2.0 | Integration of an AI assistant, contextual assistance, and an AI question interface. |

Patriot AI was initially proposed during Endgame planning. The final implementation uses Ollama with the `qwen3:4b-instruct` model.

The AI integration uses a Next.js server action, `askAI(question, context)`, to communicate with Ollama and return generated responses to the user interface.

The contextual assistance functionality can provide information such as user preferences, search results, individual study sessions, and compatibility scores to the AI service.

### When Changes Were Identified

- November 20: Scheduled GTA project meeting.
- November 21: Initial AI feature planning and discussion of technical requirements.
- November 22: Further discussion of the proposed AI interaction and design process.
- November 25: AI design diagrams submitted for review.
- December 2–3: AI interface implementation and question form refinements.
- December 3: Final presentation and v2.0 release.

### How the Team Accommodated Changes

The team developed user stories, storyboards, and UML diagrams to guide the implementation of the AI feature.

GitHub issues and pull requests were used to distribute work, track progress, and integrate changes.

The AI question form was further refined to address empty submissions, loading feedback, error handling, and repeated submissions.

Relevant documentation and implementation:

- [AI Assistant – Issue #54](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)
- [AI Design Diagrams – PR #55](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/55)
- [AI Question Form – PR #71](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/71)
- [Question Form Improvements – PR #73](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/73)

## 3. Technologies Used

| Technology | Purpose |
| --- | --- |
| JavaScript | Application logic, user interactions, and data processing. |
| React | Reusable user interface components and state management. |
| Next.js | Application framework supporting client components and server actions. |
| SQLite | Persistent storage of study session and membership information. |
| better-sqlite3 | Communication between the application and SQLite database. |
| HTML, CSS, and Tailwind CSS | User interface layout and styling. |
| Ollama | Local AI model execution and response generation. |
| Qwen3 4B Instruct | Language model used by the AI assistant. |
| Git and GitHub | Version control, collaboration, issue tracking, and code review. |
| diagrams.net | Creation of conceptual, detailed design, and sequence diagrams. |

The application follows a component-based approach with separation between the presentation, application logic, and data access responsibilities.

Patriot AI was considered during initial planning but was replaced by Ollama in the final implementation.

## 4. Contributions and Design Decisions

The team distributed Endgame responsibilities through GitHub issues, user stories, storyboards, design diagrams, and implementation tasks.

### Mahad Ansari

- Coordinated Endgame planning and task assignments.
- Communicated with the GTA regarding the AI feature requirements.
- Developed an AI assistant user story and storyboard focused on application navigation.
- Developed four AI design diagrams related to assistant instructions and understanding user questions.
- Assigned responsibility for connecting the application to the AI service.
- Updated project documentation and coordinated the final presentation.

### Brian Le

- Participated in defining the AI assistant's technical scope and architecture.
- Recommended completing design documentation before implementation.
- Assigned AI assistance user story and storyboard tasks.
- Assigned AI input validation and response output responsibilities.
- Participated in code integration and review.
- Merged the question form improvements in PR #73.

### Ryan Anderson

- Developed an AI user story and storyboard focused on finding suitable meeting times.
- Assigned responsibility for AI feature integration.
- Contributed to project documentation.
- Prepared the demonstration GIF included in the repository README.

### Sulabh Pant

- Assigned AI chatbot user story and storyboard tasks.
- Assigned responsibility for the AI popup component.
- Participated in the development of the AI feature.

### Hajar Bouaicha

- Developed the user story for finding study sessions using natural-language questions based on course and preferred meeting time.
- Created a five-scene storyboard illustrating the AI-assisted study session search workflow.
- Created four AI UML design diagrams:
  - Conceptual class diagram.
  - Detailed design diagram.
  - Ask AI assistant sequence diagram.
  - View and join study session sequence diagram.
- Submitted the four diagrams through PR #55.
- Updated the Wiki with AI storyboards and design documentation.
- Implemented the AI question form under Issue #67 and PR #71.
- Improved input validation, loading feedback, error handling, and repeated submission behavior through PR #73, merged into `nextjs_testing` on December 3.
- Expanded the available course options through PR #52.
- Contributed to Endgame documentation and the UX improvements portion of the final presentation.

### Implementation Task Distribution

| Component or Responsibility | Assigned Member | Reference |
| --- | --- | --- |
| AI popup | Sulabh Pant | [Issue #66](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/66) |
| AI question form | Hajar Bouaicha | [Issue #67](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/67) |
| Validation and output | Brian Le | [Issue #68](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/68) |
| AI integration | Ryan Anderson | [Issue #69](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/69) |
| AI connection | Mahad Ansari | [Issue #70](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/70) |

### User Stories and Storyboard Assignments

| Team Member | Documentation | References |
| --- | --- | --- |
| Mahad Ansari | AI-assisted application navigation | [Issue #56](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/56), [Issue #61](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/61) |
| Hajar Bouaicha | AI-assisted study session search | [Issue #57](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/57), [Issue #62](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/62) |
| Ryan Anderson | AI-assisted meeting time selection | [Issue #58](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/58), [Issue #63](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/63) |
| Sulabh Pant | AI chatbot user story and storyboard | [Issue #59](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/59), [Issue #60](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/60) |
| Brian Le | AI assistance interface user story and storyboard | [Issue #64](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/64) |

### Design Documentation and Source Code

- [StoryBoards](https://github.com/Mansari-7/GroupMeetingProjectCS321/wiki/StoryBoards)
- [Diagrams](https://github.com/Mansari-7/GroupMeetingProjectCS321/wiki/Diagrams)
- [AI Design Diagrams – PR #55](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/55)
- [AI Implementation – Issue #65](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/65)
- [Question Form Implementation – PR #71](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/71)
- [Question Form Refinements – PR #73](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/73)
- [Source Code](https://github.com/Mansari-7/GroupMeetingProjectCS321/tree/new_main/src)

Additional individual implementation details, shared component contribution percentages, and diagram peer-review confirmations are pending team confirmation.

### Consolidated Software Architecture

The following diagrams illustrate the evolution of the application architecture from Deliverable 04 to Deliverable 05.

#### Previous Architecture – Deliverable 04

<img width="650" alt="Deliverable 04 consolidated architecture" src="https://github.com/user-attachments/assets/388986d2-1c6a-4c2e-9541-9ff23c6ec1e1" />

The previous architecture separates the application into client, server, and database layers. The PreferencesBar and ResultsDisplay components communicate with server-side functionality to retrieve study sessions and manage group membership.

#### Final Architecture – Deliverable 05

<img width="650" alt="Deliverable 05 consolidated architecture with AI integration" src="https://github.com/user-attachments/assets/9b55b0d4-4e7e-4591-8605-002562eddf99" />

The updated architecture introduces the AskAI client component and the assistant.js server action, which communicates with Ollama.

The existing client, server, and SQLite database layers are retained, allowing AI assistance to extend the application without replacing its existing study session functionality.

### Individual Endgame Design Diagrams

#### Hajar Bouaicha

- [Conceptual Class Diagram](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/05_Conceptual_Class_Diagram.drawio)
- [Detailed Design Class Diagram](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/06_AI_Detailed_Design_Diagram.drawio)
- [Sequence Diagram: Ask AI Assistant](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/07_AI_Sequence_Ask_Assistant.drawio)
- [Sequence Diagram: View and Join Suggested Session](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/08_AI_Sequence_View_Join_Session.drawio)

**Related Issue:** [#54](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)

**Pull Request:** [#55](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/55)

**Status:** Proposed design diagrams completed and submitted for peer review. Final alignment with the implemented AI feature and peer approval remain to be confirmed.

#### Mahad Ansari

- [Conceptual Class Diagram – AI Assistant](https://github.com/user-attachments/files/35825123/Conceptual.class.diagram.AI.assistant.pdf)
- [Detailed Design Diagram – AI Assistant](https://github.com/user-attachments/files/35825156/detailed.diagram.AI.assistant.pdf)
- [Searching for Study Groups – AI Assistant](https://github.com/user-attachments/files/35825175/Searching.for.study.groups.AI.assistant.pdf)
- [How the Website Works – AI Assistant](https://github.com/user-attachments/files/35825179/how.does.the.website.work.AI.assistant.pdf)

Additional Endgame diagrams and peer-review confirmations for the remaining team members are pending confirmation.

## 5. Software Reuse

The team reused established software frameworks, libraries, and existing application components rather than implementing all functionality from scratch.

| Reused Technology | Attribution | Benefit |
| --- | --- | --- |
| React | [React Documentation](https://react.dev/) | Supports reusable UI components and state management. |
| Next.js | [Next.js Documentation](https://nextjs.org/docs) | Provides client and server functionality within one application framework. |
| SQLite | [SQLite Documentation](https://www.sqlite.org/docs.html) | Provides lightweight persistent storage without a separate database server. |
| better-sqlite3 | [WiseLibs/better-sqlite3](https://github.com/WiseLibs/better-sqlite3) | Simplifies database access from JavaScript. |
| Ollama | [Ollama](https://ollama.com/) and [Ollama Repository](https://github.com/ollama/ollama) | Enables local AI integration without developing or training a language model from scratch. |

The team also reused its existing PreferencesBar, ResultsDisplay, database functionality, compatibility scoring, and study session membership workflow.

This reuse was beneficial because it reduced duplicate development effort and allowed the team to focus on integrating AI assistance into the existing product.

The project-specific user stories, storyboards, UML diagrams, question form, and application integration were developed for Study Session Finder.

No additional third-party code reuse has been identified in the collected documentation. Additional attributions are subject to team confirmation.

## 6. Agreement Minutes with the GTA

**Scheduled Meeting:** Project Meeting 4  
**Date:** November 20, 2026  
**Time:** 4:15–4:40 PM EST  
**Format:** Zoom  
**Feature:** [Issue #54 – AI Assistant](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)

### Reported GTA Feedback

During the November 21 team meeting, Mahad reported that the GTA was accepting of the proposed AI feature overlapping with some existing search functionality.

### November 21 Follow-up Meeting

The team discussed:

- Implementing an interactive AI assistant using Patriot AI.
- Sending questions through an API and displaying responses in the application.
- Providing database-backed context for study session questions.
- Supporting questions based on user stories.
- Completing design documentation before implementation.

The team identified questions requiring additional clarification from the GTA, including:

- The expected scope of the AI assistant.
- How the three-question requirement should be implemented.
- Whether questions should be predefined or entered as natural-language text.
- How the AI assistant should access application and database information.
- How contextual assistance indicators should behave.

### November 22 Follow-up Meeting

At the time of this meeting, the team had not received a response to its follow-up questions.

To avoid delaying development, the team decided to proceed with a text-based AI assistant and develop user stories and storyboards for the proposed functionality.

The team agreed to focus on three questions based on user stories that the AI assistant should be able to answer reliably.

Mahad planned to seek further clarification from the professor.

### Agreement Status

This section is a retrospective summary based on the November 20 meeting invitation and the November 21 and 22 written meeting summaries and Otter meeting records.

Additional GTA or professor clarification, confirmed attendance, and final agreed requirements are pending team confirmation.

## 7. Final Implementation and Product Demo

The final application includes:

- Preference-based study session search.
- Course, location, group size, and meeting time preferences.
- Compatibility scores for comparing study sessions.
- Database-backed study session information.
- Study group joining and leaving functionality.
- An AI question interface.
- Contextual AI assistance.

### Main Application Components

| Component | Responsibility |
| --- | --- |
| PreferencesBar.jsx | Collects user preferences and updates study session results. |
| ResultsDisplay.jsx | Displays study sessions, compatibility scores, and group membership information. |
| Popup.jsx | AI popup interface. |
| QuestionForm.jsx | Question input, submission, and response display. |
| AskAI.jsx | Contextual AI assistance. |
| assistant.js | Server-side communication with Ollama. |
| actions.js | Server-side study session and membership operations. |
| db.js | SQLite database access and schema management. |

The AI service is accessed through a server action rather than directly from the client interface.

### Database Integration

The application uses SQLite to store study session, member, and topic information.

The existing server-side functionality retrieves study sessions and supports joining and leaving groups through database operations.

The contextual AI assistance feature uses application information passed to the server action to generate relevant responses. The AI instructions are designed to avoid inventing study sessions or compatibility information.

### Repository Structure

<img width="650" alt="Study Session Finder repository structure" src="https://github.com/user-attachments/assets/4ab59fa5-6565-4392-952e-79a911b2e96a" />

The repository structure reflects the organization of the application into components, server-side functionality, and supporting project files.

### Product Demonstration

- [Final Release v2.0](https://github.com/Mansari-7/GroupMeetingProjectCS321/releases/tag/v2.0)
- [Repository README and Demo](https://github.com/Mansari-7/GroupMeetingProjectCS321)

The application was presented on December 3, 2026.

The final release's inclusion of all subsequent branch changes and runtime verification of the three user-story-based AI questions remain to be confirmed.

## 8. Takeaways from UX Design

The main UX goal was to make finding study groups easier and more efficient for students.

### Improvement 1: Preference-Based Search

Students can select preferences such as course, group size, location, and meeting time.

This reduces the need to manually review unrelated study sessions and helps students narrow their search.

**Product screenshot:** 
<img width="850" height="427" alt="image" src="https://github.com/user-attachments/assets/330e354a-e23d-47e5-a1e1-17b4e9428d7a" />

### Improvement 2: Compatibility Scores

Study session results display compatibility scores that help students compare available groups.

This provides a clearer indication of which sessions match their preferences and supports more informed decisions.

**Product screenshot:** 
<img width="847" height="421" alt="image" src="https://github.com/user-attachments/assets/f35cf3cc-886a-4a1f-aed6-7677df94501c" />
The Circled elements are the compatibility scoring 


### Improvement 3: AI Assistance and User Feedback

The AI assistant provides an additional way for students to ask questions and understand study session information.

The user can ask question by click on the AI helper button. Based on where the button is it will give a question based on what it is around.

These improvements help make interactions clearer and reduce uncertainty while waiting for a response.

**Product screenshot:** 

<img width="762" height="692" alt="image" src="https://github.com/user-attachments/assets/98902c83-eb9b-45e6-a30e-55b18cf66095" />
The Circles are the AI helper buttons, and the box around them are the responses given based on where they where.

### Overall UX Takeaway

The team learned the importance of keeping the interface simple, providing clear feedback, and helping students discover relevant study groups without unnecessary steps.

## 9. Takeaways from Software Design

### Example 1: Identifying AI Interaction Scope Before Implementation

**Problem identified:**

During the November 21 and 22 planning meetings, the team identified uncertainty about whether the AI assistant should use predefined questions, a full chatbot, or natural-language text input.

**Design decision:**

The team addressed this during requirements and design planning by focusing on a text-based assistant supported by user stories and storyboards.

**Benefit:**

This helped establish a more focused implementation direction before coding.

**Related documentation:**

- [AI Assistant – Issue #54](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/54)
- [AI Search User Story – Issue #57](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/57)
- [AI Search Storyboard – Issue #62](https://github.com/Mansari-7/GroupMeetingProjectCS321/issues/62)

**Supporting design documentation screenshot:** Pending insertion.

### Example 2: Identifying Architecture and Integration Concerns

**Problem identified:**

The team identified concerns about how the AI would interact with the existing application and database.

Previous difficulties involving Express and Next.js also highlighted the importance of establishing a shared architecture before implementation.

**Design decision:**

The team agreed to develop design documentation before coding and created UML diagrams to represent the proposed AI interactions.

The updated consolidated architecture separates the AI client interaction from server-side AI communication while retaining the existing database and study session functionality.

**Benefit:**

This separation helps maintain clearer component responsibilities and reduces the need to duplicate existing application functionality.

**Supporting architecture documentation:**

<img width="650" alt="Updated layered architecture showing the AI client component and server-side Ollama integration" src="https://github.com/user-attachments/assets/9b55b0d4-4e7e-4591-8605-002562eddf99" />

**Related documentation:**

- [Detailed AI Design Diagram](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/06_AI_Detailed_Design_Diagram.drawio)
- [Ask AI Assistant Sequence Diagram](https://github.com/Mansari-7/GroupMeetingProjectCS321/blob/hajar-ai-design-diagrams/07_AI_Sequence_Ask_Assistant.drawio)
- [AI Design Diagrams – PR #55](https://github.com/Mansari-7/GroupMeetingProjectCS321/pull/55)

The consolidated architecture illustrates the implemented design. Additional documentation showing the original design-stage discussion can further support this example.

## 10. Takeaways from Implementation

The Endgame Sprint highlighted the importance of:

- Separating user interface responsibilities from server-side AI communication.
- Reusing existing application components and database functionality.
- Providing relevant application context to AI requests.
- Handling empty input, loading states, and errors.
- Maintaining consistent documentation throughout development.
- Using GitHub issues and pull requests to coordinate implementation and review.

The AI feature extended the existing product without replacing its core study session search and membership functionality.

## 11. Future Plans and Next Steps

Potential future development opportunities include:

- Improving AI response reliability and contextual accuracy.
- Expanding testing of user-story-based AI questions.
- Refining the user interface and interaction feedback.
- Improving study session discovery and recommendation functionality.
- Maintaining consistency between design documentation and implementation.

The specific future plans discussed during the final presentation are pending team confirmation.

## 12. Consolidated AI Assistant Storyboard

The team developed AI assistant user stories and storyboards covering application navigation, study session discovery, meeting time recommendations, and contextual assistance.

<img width="800" alt="Consolidated AI Assistant Storyboard" src="https://github.com/user-attachments/assets/7955ca37-f56d-4c79-9e1e-1a077a01add8" />

### Individual Storyboards

- [Hajar – AI-Assisted Study Session Search](https://github.com/user-attachments/files/35244989/Hajar_AI_Assistant_Storyboard_Final.pdf)
- [Mahad – AI-Assisted Application Navigation](https://github.com/user-attachments/files/35287928/Mahad.s.Storyboard.-.AI.CHATBOT.pdf)
- [Sulabh – AI Study Search](https://github.com/user-attachments/files/35363507/AI.Study.Search.pdf)
- [Brian – AI Assistance Interface](https://github.com/user-attachments/files/35685923/Assistance.storyboard_261201_085016.pdf)

### Ryan – AI-Assisted Meeting Time Selection

<img width="800" alt="Ryan AI storyboard part 1" src="https://github.com/user-attachments/assets/052b707d-45a6-486a-926e-e0fd1c882a62" />

<img width="800" alt="Ryan AI storyboard part 2" src="https://github.com/user-attachments/assets/1a88843a-ac16-4474-bd65-a1d0a4d86442" />

These storyboards represent the proposed user experiences. The final implementation scope is described in Section 7.

## 13. Remaining Endgame Verification Checklist

- [ ] Confirm GTA meeting minutes and final agreed requirements (Section 6).
- [X] Insert three product screenshots with UX explanations (Section 8).
- [ ] Complete individual contribution details and shared contribution percentages (Section 4).
- [ ] Confirm all individual design diagrams and peer approvals (Section 4).
- [ ] Review and approve PR #55.
- [ ] Complete supporting documentation screenshots for the two software design examples (Section 9).
- [ ] Confirm future plans discussed during the presentation (Section 11).
- [ ] Verify final release functionality and AI responses.
- [ ] Review the consolidated Endgame page for completeness and consistency.