# Use Case Diagram

<img width="900" height="700" alt="Use Case Diagram-1" src="https://github.com/user-attachments/assets/3c4f6fb9-1cfa-4aa1-8285-21df3b8fe12d" />

## How to read the diagram

- **Ovals connected to Student:** goals of a Student.
- **Ovals connected to Matching System:** supporting behavior performed by the system.
- **Include:** "Find compatible groups" always includes "Match by course, availability, group size, preferences".
- **Extends:** "Show partial matches" optionally extends from "Find compatible groups", only when no exact matches exist.

## Actors

| Actor | Description |
|-------|-------------|
| Student | A GMU student looking for study partners. The main user of the app. |
| Matching System | The part of the app that compares stored profiles and returns compatible students. It acts automatically for the student. |

## Use Cases

### 1. Create profile
- **Actor:** Student
- **Goal:** Tell the app about their courses, availability, preferred group size, and study preferences.
- **Flow:** The student enters their information, and the system creates the profile and stores it in the database.
- **Outcome:** The student can now be matched with others.

### 2. Find compatible groups
- **Actor:** Student
- **Goal:** See which students and groups have similar courses, schedules, and preferences.
- **Flow:** The student searches, and the system returns a list of compatible students and groups, each with a short note on why it matched.
- **Includes:** Match by course, availability, group size, preferences
- **Extended by:** Show partial matches
- **Outcome:** The student can quickly pick people or groups who have similar schedules and preferences.

### 3. Match by course and availability (included)
- **Actor:** Matching system
- **Goal:** Compare the student's profile against others.
- **Flow:** The system reads the stored profiles, compares courses, availability, and study preferences, then ranks the results.
- **Outcome:** A ranked list is returned to "Find compatible students".

### 4. Show partial matches (extension)
- **Actor:** Matching system
- **Goal:** Avoid an empty results page.
- **Condition:** Only happens when no exact matches exist.
- **Flow:** The system returns the closest related students or groups and labels them as partial matches.
- **Outcome:** The student still sees useful options.

### 5. Filter results with options
- **Actor:** Student
- **Goal:** Filter the resulting groups to narrow down choices.
- **Flow:** The student can use the filter options to filter by time, group size, etc.
- **Outcome:** The student sees a narrowed list of groups.

### 6. Invite or message students
- **Actor:** Student
- **Goal:** Reach out to people they want to study with.
- **Flow:** The student selects someone from the results and sends a message or an invite. The other student responds.
- **Outcome:** Students who agree are ready to form a group.

### 7. Create study group
- **Actor:** Group Leader
- **Goal:** Create a group and invite other compatible students to join.
- **Flow:** The leader creates a new group and adds the students who accepted the invite. The system creates the group and stores it.
- **Outcome:** A group exists with its own chat and scheduler.

### 8. Join or leave study group
- **Actor:** Student
- **Goal:** Become part of a group, or step out of one.
- **Flow:** The student accepts an invitation or joins a matching group, or leaves a group they no longer need.
- **Outcome:** The group member list is updated.

### 9. Chat in group
- **Actor:** Student
- **Goal:** Communicate with group members.
- **Flow:** The student sends messages inside the group chat, and all members see them with timestamps.
- **Outcome:** The group can coordinate without leaving the app.

### 10. Schedule sessions
- **Actor:** Student
- **Goal:** Agree on when the group meets.
- **Flow:** A member proposes meeting times, others vote or confirm, and the system shows the schedule and sends reminders.
- **Outcome:** The group has a confirmed meeting time.

## After Sprint 1

**Changes:** We have removed the Group Leader actor because it was out of scope for the project right now (this was also done after we had gotten feedback from our professor). We also added a goal to the student for filtering results to narrow down the search. The boxed section is what our minimum viable product is. This change was made because the professor was confused on what our MVP was. We had also added the match making system to extend partial matches to the user (this was done in response to a user story made to help users find matches faster). We had also updated out diagram to include more of the preferences that the user would want to input to find the right study group for them (this change was also done in response to a user story). Lastly, we had made issues for each of the storyboard and the consolidated one (This changed happened because the GTA had commented how our repo did not have that).

## Implementation Progress and Scope

The use case diagram above represents the overall design and intended functionality of our Study Session Finder application. It includes the main interactions students would have with the system, along with additional features considered during the design process.

During development, our team focused on the study group search and matching interface. We developed a PreferencesBar component that allows students to select their preferred course, group capacity, location, and meeting time. We also developed a ResultsDisplay component that presents sample study groups with meeting information, capacity, and compatibility scores.

These components provide the frontend structure for the filtering and study group discovery use cases shown in the diagram. The displayed groups and compatibility scores are currently sample data rather than results generated by a completed matching algorithm.

Our team also worked on the Next.js backend setup and SQLite database integration to support future connections between student preferences and stored study group information.

Other use cases, including automatic matching, creating or joining groups, messaging students, group chat, and scheduling sessions, are part of the broader system design. Their inclusion in the diagram does not necessarily mean that each feature has been fully implemented.

As noted in the After Sprint 1 section, the Group Leader role was removed from the revised project scope. The earlier Create Study Group description remains as part of the original design documentation.

Overall, the diagram helped our team identify the main user interactions, define the minimum viable product, and organize development priorities throughout the project.