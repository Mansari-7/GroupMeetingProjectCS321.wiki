## Consolidated Storyboard (v0.0)
<img w-full alt="consolidated storyboard_261116_150929-1" src="https://github.com/user-attachments/assets/7bdc946d-6b39-4132-a03b-ef377a22ccb2" />

(Sulabh Pant)

<img width="479" height="280" alt="Screenshot 2026-10-29 034421" src="https://github.com/user-attachments/assets/322a31b2-b79a-4cce-97a8-7a745aebc6ec" />

In our app, the user will input the course that they are struggling with and then view the study groups that are available and then get a confirmation and then be able to talk to people.

[Mahad's Storyboard (1).pdf](https://github.com/user-attachments/files/34444707/Mahad.s.Storyboard.1.pdf)

[Hajar_Study_Group_Storyboard.pdf](https://github.com/user-attachments/files/34141802/Hajar_Study_Group_Storyboard.pdf)

(Brian)
[storyboard.PDF](https://github.com/user-attachments/files/34111008/storyboard.PDF) 

[consolidated storyboard.PDF](https://github.com/user-attachments/files/34112900/consolidated.storyboard.PDF)

### See Why a Study Group Matches My Search (Ryan)
**Persona:** Ryan is a GMU student studying computer science and is looking for a group to study for the CS 310 midterm. He is free Tue/Thu 2-5PM.
**Goal:** Find one open study group that fits his schedule before the midterm.

<img width="1000" height="700" alt="Without Feature-1" src="https://github.com/user-attachments/assets/d207d2a7-2ec9-4fba-80d9-3257af433d8e" />

<img width="1000" height="700" alt="With Feature-1" src="https://github.com/user-attachments/assets/73fccd4a-c63b-4dc3-9bf5-71719d5e2bdd" />

## How the Storyboards Helped Our Development

The storyboards helped our team understand how GMU students would interact with the Study Session Finder application. Each storyboard showed a different situation where students might need help finding a study group, comparing available groups, or choosing one that fits their preferences.

The individual storyboards also helped us identify important features for the application, such as searching by course, checking meeting times, viewing group capacity, and joining a study group. The consolidated storyboard brought these ideas together and helped the team agree on the main user experience.

During development, we used these ideas to guide our frontend design. We developed a PreferencesBar component where students can select their preferred course, group capacity, location, and meeting time. We also developed a ResultsDisplay component that shows sample study groups with their course information, meeting details, capacity, and compatibility scores.

Ryan's storyboard especially highlights the importance of helping students compare study groups without opening each group individually. This relates to our decision to display useful group information directly in the results.

The storyboards represent the intended user experience, while our implementation focused on building the main frontend components and preparing the backend and database structure. Automatic matching, compatibility scoring, and group joining were additional features that required further integration.

Overall, the storyboards helped our team connect the students' needs with our design decisions and development priorities.

## Deliverable 05 — AI Assistant Storyboards

### Consolidated Storyboard
<img w-full alt="Assistance storyboard_261203_110854-1" src="https://github.com/user-attachments/assets/7955ca37-f56d-4c79-9e1e-1a077a01add8" />

### AI-Assisted Study Session Search (Hajar Bouaicha)

**User Story:** As a student, I want to ask the AI assistant to find study sessions based on my course and preferred meeting time so that I can discover relevant study groups without manually checking every result.

**Example Question:** "Can you find CS 321 study sessions that meet in the afternoon?"

**Storyboard:** Finding a Study Session with the AI Assistant

This proposed five-scene storyboard compares the student's experience searching manually with the proposed AI-assisted experience. The student asks a natural-language question, receives study-session suggestions based on available database records, and can choose a suitable session.

**Status:** Proposed design for Deliverable 05; subject to team review and confirmation of the AI feature's scope.
[Hajar_AI_Assistant_Storyboard_Final.pdf](https://github.com/user-attachments/files/35244989/Hajar_AI_Assistant_Storyboard_Final.pdf)


### AI assisting with learning user how to use the system (Mahad Ansari)

**User Story:** A student who is new to using our product is having a hard time using our product because they have no idea how to use it. Our AI chatbot should be able to help out this student by properly outlining to the user what are the main components of our website and how to properly utilize it. 

**Example Question:** "How do I use the study group finder?"

**Storyboard:** AI assisting with learning user how to use the system.

[Mahad's Storyboard - AI CHATBOT.pdf](https://github.com/user-attachments/files/35287928/Mahad.s.Storyboard.-.AI.CHATBOT.pdf)


### AI Assisted Chatbot (Sulabh)
**User Story:** A student who is having trouble finding a group at a specific time or cannot manually navigate the website. Our chatbot will make things much easier by finding the right group for them at the perfect time with the right people.
**Example Question:** "Can you find a CS 310 group at 1 PM today?"

**Storyboard:** Finding a group at 1 PM today

[Sulabhs Storyboard- AI Study Search.pdf](https://github.com/user-attachments/files/35363507/AI.Study.Search.pdf)

### AI assisting with finding a meeting time (Ryan)

**User Story:** As a student in a study group, Ryan wants to ask the AI assistant to find a time when all his group members are available so that he can schedule a session without going back and forth in the group chat.

**Example Question:** "When can everyone in my group meet this week?"

**Storyboard:** Scheduling a group session with the AI assistant

This five scene storyboard compares the student's experience coordinating a session manually with the proposed AI assisted experience. The student asks a natural language question, receives meeting time suggestions based on the availability members have entered in the app, and can confirm a session in one step.

<img width="1000" height="700" alt="Storyboard-1" src="https://github.com/user-attachments/assets/052b707d-45a6-486a-926e-e0fd1c882a62" />
<img width="1000" height="700" alt="Storyboard-2" src="https://github.com/user-attachments/assets/1a88843a-ac16-4474-bd65-a1d0a4d86442" />

### AI assisted UI (Brian)

**User Story 1:** As a student looking at a session with a low match score and doesn't understand how this score was formed, I want AI assistance explaining what doesn't match my preferences, so that I can decide whether the session is still worth joining or whether to change a preference.

**User Story 2:** As a student who sees several ranked sessions and doesn't know why they are ranked the way they are, I want AI assistance comparing them, so that I can decide which one to join first without weighing the details myself.

**User Story 3:** As a student who doesn't know how to improve the matching based on meeting time, I want AI assistance suggesting a meeting time, so that sessions that fit my schedule get higher scores and move up the list.

**User Story 4:** As a student unfamiliar with a session's topics, I want AI explanations of them, so I can judge whether I'm ready to join.

<img w-full alt="Assistance storyboard-1" src="https://github.com/user-attachments/assets/92b53e1d-b089-4e5a-8d1f-076788ed7d28" />
<img w-full alt="Assistance storyboard-2" src="https://github.com/user-attachments/assets/73827fa9-6a0e-4a30-b63b-256f08e8c4d4" />

[Assistance storyboard_261201_085016.pdf](https://github.com/user-attachments/files/35685923/Assistance.storyboard_261201_085016.pdf)