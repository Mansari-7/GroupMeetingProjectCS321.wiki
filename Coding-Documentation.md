## **Event Handling**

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

## **ArrayList of Study Sessions**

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

## **Updating display of session results**

We can then make a useState() using the placeholder data to update the "state" of a group, so the results are updated and displayed in a certain way instantly. You can modify or retrieve data from the underlying groups array without using useState(), but it will not update the DOM automatically and React will not know to update your display based on that updated array.
```
const [groups, setGroups] = useState(GROUPS);
```

To handle sorting, we can use setGroups.
```
setGroups((groups) =>
  [...groups].sort((a, b) => b.compatibility - a.compatibility)
);
```
This will sort the groups by compatibility score.