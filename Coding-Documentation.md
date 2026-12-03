## v1.0

### Making a Database to store the Study Sessions

Instead of utilizing a Javascript array to store the study sessions, we can use a database.

Our project utilizes sql-lite to make sql statements to form the database. This should be automatically installed when you install all the dependencies for the project using npm. In db.js, we can specify our database below.
```
import Database from "better-sqlite3";
export const db = new Database("app.db");
db.pragma("foreign_keys = ON");
```

To create the schema and data for what we want to store in the database, we can execute the following create/insert into statements.
```
db.exec(`
CREATE TABLE IF NOT EXISTS SESSION_RESULT (
	SessionID INTEGER,
	SessionTitle TEXT,

	MeetingTime TEXT,
	Location TEXT,

	CourseName TEXT,
	StudyStyle TEXT,

	Capacity INTEGER,

	PRIMARY KEY (SessionID)
);

CREATE TABLE IF NOT EXISTS SESSION_MEMBER (
	SessionID INTEGER,
	MemberName TEXT,

	PRIMARY KEY (SessionID, MemberName),
	FOREIGN KEY (SessionID) REFERENCES SESSION_RESULT (SessionID) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS SESSION_TOPIC (
	SessionID INTEGER,
	TopicName TEXT,

	PRIMARY KEY (SessionID, TopicName),
	FOREIGN KEY (SessionID) REFERENCES SESSION_RESULT (SessionID) ON DELETE CASCADE
);

INSERT OR IGNORE INTO SESSION_RESULT
  (SessionID, SessionTitle, MeetingTime, Location, CourseName, StudyStyle, Capacity)
VALUES
  (1, 'CS 321 Study Group',   '2026-11-18 15:00', 'Fenwick Library', 'CS 321', 'Casual',       6),
  (2, 'CS 310 Midterm Prep',  '2026-11-17 15:00', 'Horizon Hall',    'CS 310', 'Focused',      5),
  (3, 'CS 367 Project Club',  '2026-11-19 16:30', 'Johnson Center',  'CS 367', 'Project work', 4);

INSERT OR IGNORE INTO SESSION_MEMBER (SessionID, MemberName) VALUES
  (1, 'Ana Torres'),
  (1, 'Ben Okafor'),
  (1, 'Sam Patel'),
  (1, 'Lee Nguyen'),
  (2, 'Dana Cruz'),
  (2, 'Eli Brooks'),
  (2, 'Maya Chen'),
  (3, 'Jo Kim'),
  (3, 'Raj Singh'),
  (3, 'Tess Wu'),
  (3, 'Omar Ali');

INSERT OR IGNORE INTO SESSION_TOPIC (SessionID, TopicName) VALUES
  (1, 'Dynamic Dispatch'),
  (2, 'Hash Tables'),
  (3, 'Memory Management');
`);
```

### **Retrieving Data from Database**

Inside actions.js, we can define server actions to execute queries from the database and retrieve data.
```
import {db} from "@/app/db";

export async function getSessions() {
	const sessions = db.prepare(`
		SELECT * FROM SESSION_RESULT
	`).all();

	return sessions;
}
```

### **Sending Client Request to Server**

We can use an event handler that handles a client request in the client component. The event handler calls a server action on the server.
```
async function handleJoin(session) {
  const members = await joinSession(session.id, "You");
  changeMembers(session.id, members);
}
```
```
function changeMembers(id, members) {
  setSessions(sessions.map((session) => (session.id === id ? {...session, members: members} : session)))
}
```
However, we also need a parent client component to share a variable (sessions) between two client components. Both client components can update sessions. To do this, we need to use props. For example, if we focus on ResultsDisplay.jsx again:
```
export default function ResultsDisplay({ sessions, onMemberChange }) { //onMemberChange is a "prop" of ResultsDisplay
```
```
async function handleJoin(session) {
  const members = await joinSession(session.id, "You");
  onMemberChange(session.id, members);
}
```
In HomeClient.jsx (the parent client component):
```
const [sessions, setSessions] = useState(initialSessions);
//The members in a session are updated and sent back to client
function changeMembers(id, members) {
  setSessions(sessions.map((session) => (session.id === id ? {...session, members: members} : session)))
}
```
```
<ResultsDisplay sessions={sessions} onMemberChange={changeMembers}/>
```

## v0.0

### **Event Handling**

React.js allows you to import useState to handle event handling. Below is an example of how to utilize event handling for buttons. You do not manually update the DOM, as that is automatically handled.

```
import { useState } from "react";

function Room() {
  const [joined, setJoined] = useState(false);

  return (
    <div>
      <button onClick={() => setJoined(true)}>
        {joined ? "Joined" : "Join Room"}
      </button>
    </div>
  );
}
```

When the user presses the join button, the button text changes from "Join Room" to "Joined", indicating the user has joined.

Note that if we want to toggle back and forth every time the user presses the button, we will need slightly different code as shown below.
```
import { useState } from "react";

function Room() {
  const [joined, setJoined] = useState(false);

  return (
    <div>
      <button onClick={() => setJoined((prev) => (!prev))}>
        {joined ? "Joined" : "Join Room"}
      </button>
    </div>
  );
}
```


### **ArrayList of Study Sessions**

.map() is a JavaScript array method that goes through every element and produces a new array of results.
Below is an example of how to use the .map() function.
```
const numbers = [1, 2, 3];

const doubled = numbers.map((num) => num * 2);

// doubled = [2, 4, 6]
```

In our study session finder app, we can use some placeholder data to make a placeholder array of results.
```
// Placeholder data
const GROUPS = [
  {
    id: 1,
    name: "CS 321 Study Group",
    course: "CS 321",
    time: "Wednesday, 3:00 PM",
    location: "Fenwick Library",
    compatibility: 95,
    capacity: 6,
    members: ["Ana Torres", "Ben Okafor", "Sam Patel", "Lee Nguyen"],
    style: "Casual",
    topics: "Dynamic Dispatch",
  },
  {
    id: 2,
    name: "CS 310 Midterm Prep",
    course: "CS 310",
    time: "Tuesday, 3:00 PM",
    location: "Horizon Hall",
    compatibility: 82,
    capacity: 5,
    members: ["Dana Cruz", "Eli Brooks", "Maya Chen"],
    style: "Focused",
    topics: "Hash Tables",
  },
  {
    id: 3,
    name: "CS 367 Project Club",
    course: "CS 367",
    time: "Thursday, 4:30 PM",
    location: "Johnson Center",
    compatibility: 64,
    capacity: 4,
    members: ["Jo Kim", "Raj Singh", "Tess Wu", "Omar Ali"],
    style: "Project work",
    topics: "Memory Management",
  },
];
```

We can use .map() and pass in an argument to a SessionResult component, so you can display the results based on what groups you have.
```
{groups.map((group) => (
<SessionResult
group={group}
/>
))}
```

### **Updating display of session results**

We can then make a useState() using the placeholder data to update the "state" of a group, so the results are updated and displayed in a certain way instantly. You can modify or retrieve data from the underlying groups array without using useState(), but it will not update the DOM automatically and React will not know to update your display based on that updated array.
```
const [groups, setGroups] = useState(GROUPS);
```