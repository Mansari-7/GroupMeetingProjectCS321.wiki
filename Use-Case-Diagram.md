# Use Case Diagram

<img width="900" height="708" alt="Use Case Diagram" src="https://github.com/user-attachments/assets/c2207ced-1cc0-44d9-8b35-dd1a25cd2fba" />

## How to read the diagram

- **Ovals connected to Student:** goals of a Student.
- **Ovals connected to Group Leader:** goals of a Group Leader.
- **Ovals connected to Matching System:** supporting behavior performed by the system.
- **Include:** "Find compatible students" always includes "Match by course and availability".
- **Extends:** "Show partial matches" optionally extends "Find compatible students", only when no exact matches exist.
- **Generalization:** A Group Leader is a specialized Student, so a Group Leader can do everything a Student can plus manage their group.

## Actors

| Actor | Description |
|-------|-------------|
| Student | A GMU student looking for study partners. The main user of the app. |
| Group Leader | A Student who has created a study group. Inherits everything a Student can do. |
| Matching System | The part of the app that compares stored profiles and returns compatible students. It acts automatically for the student. |

## Use Cases

### 1. Create profile
- **Actor:** Student
- **Goal:** Tell the app about their courses, availability, preferred group size, and study preferences.
- **Flow:** The student enters their information, and the system creates the profile and stores it in the database.
- **Outcome:** The student can now be matched with others.

### 2. Find compatible students
- **Actor:** Student
- **Goal:** See which students have similar courses, schedules, and preferences.
- **Flow:** The student searches, and the system returns a list of compatible students, each with a short note on why it matched.
- **Includes:** Match by course and availability
- **Extended by:** Show partial matches
- **Outcome:** The student can quickly pick people who have similar schedules and preferences.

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

### 5. Invite or message students
- **Actor:** Student
- **Goal:** Reach out to people they want to study with.
- **Flow:** The student selects someone from the results and sends a message or an invite. The other student responds.
- **Outcome:** Students who agree are ready to form a group.

### 6. Create study group
- **Actor:** Group Leader
- **Goal:** Create a group and invite other compatible students to join.
- **Flow:** The leader creates a new group and adds the students who accepted the invite. The system creates the group and stores it.
- **Outcome:** A group exists with its own chat and scheduler.

### 7. Join or leave study group
- **Actor:** Student
- **Goal:** Become part of a group, or step out of one.
- **Flow:** The student accepts an invitation or joins a matching group, or leaves a group they no longer need.
- **Outcome:** The group member list is updated.

### 8. Chat in group
- **Actor:** Student
- **Goal:** Communicate with group members.
- **Flow:** The student sends messages inside the group chat, and all members see them with timestamps.
- **Outcome:** The group can coordinate without leaving the app.

### 9. Schedule sessions
- **Actor:** Student
- **Goal:** Agree on when the group meets.
- **Flow:** A member proposes meeting times, others vote or confirm, and the system shows the schedule and sends reminders.
- **Outcome:** The group has a confirmed meeting time.

After Sprint 1