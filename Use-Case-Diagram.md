# Use Case Diagram

<img width="600" height="472" alt="Use Case Diagram" src="https://github.com/user-attachments/assets/c2207ced-1cc0-44d9-8b35-dd1a25cd2fba" />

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
