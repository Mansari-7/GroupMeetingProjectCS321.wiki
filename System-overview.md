Studying alone is hard, and organizing a group is harder. Our study group finder is an app for GMU students that finds classmates who share your courses, your free time, and your study style. You go from “I need help in this class” to “We’re meeting Thursday at 3” in just a few taps. 
 
What you can do with it: 

**Tell us how you study**: Enter your courses, weekly availability, preferred group size, and study preferences to build your profile. 

**See who fits**: The app compares your profile with other students and shows a list of compatible students and existing groups, with a short note on why each one matched. 

**Reach out and group up**: Join an existing group by messaging the group leader or create your own group and invite compatible students. Once everyone agrees, the app creates your group. 

**Stay organized in one place**: Every group gets its own chat and shared scheduler to propose meeting times, vote and confirm, view the schedule, and get reminders.

<img width="780" height="607" alt="System overview 1" src="https://github.com/user-attachments/assets/fea0bdd3-35fb-4d04-837a-c40861387af5" />
<img width="777" height="605" alt="System overview 2" src="https://github.com/user-attachments/assets/d0613704-46a8-4a5d-a207-df750a629a9c" />

**Why students will want it**: Students often struggle to find people with similar availability, and they end up asking around or digging through group chats. This app handles that matching automatically within seconds and keeps the group’s conversation and scheduling organized in one place. 
## Implementation Status

The system overview above describes the intended functionality of our Study Group Finder application. During development, our team focused on building the user interface and preparing the backend and database structure needed to support these features.

On the frontend, we developed a PreferencesBar component that allows students to select their preferred group capacity, location, course, and meeting time. We also developed a ResultsDisplay component that presents sample study groups with information such as course, meeting details, available capacity, and compatibility scores.

During the later stages of development, the team also worked on a Next.js setup and SQLite database integration to support future connections between the frontend and stored study group information.

The matching algorithm, automatic compatibility scoring, group membership management, chat, and scheduling features are part of the overall system design. Their implementation and integration should be distinguished from the frontend components already developed.

This approach allowed our team to build the application in stages while keeping the overall goal of helping GMU students find compatible study groups.