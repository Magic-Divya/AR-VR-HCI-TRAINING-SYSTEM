# ImmersiLearn — AR/VR HCI Training System

A responsive, front-end SEE project prototype built with plain HTML, CSS and JavaScript.

## Run
1. Extract the ZIP.
2. Open `index.html` in a modern browser. (For best results, use VS Code Live Server.)
3. Register a learner profile, choose a course, enrol and begin learning.

## Included
- Basic, Intermediate and Advanced pathways (9 courses / 36 modules)
- BSc, BTech and BCom learner profiles
- Registration validation and success feedback
- Course enrolment and learner dashboard
- Lesson content, mini design sprints and practical assignments
- 30-question module assessments and 50-question course finals
- Pass threshold of 70%, score tracking and progress indicators
- Certificate unlock workflow and print / save as PDF
- Browser-based spatial UI, gaze selection and comfort/safety labs
- Local progress persistence with `localStorage`

## Important project note
This is a front-end academic demonstration. Registration and progress are stored locally in the browser and are not secure accounts. The generated certificate is a demo certificate, not an accredited qualification. For a production deployment, add a backend (for example Node.js + Express), database, secure authentication, server-side assessment validation, and a unique certificate verification ID.

## Assessment bank
The app provides the requested 30-question module and 50-question final formats. It uses a built-in concept bank with scenario-based question variations to demonstrate the assessment flow. For a graded institutional deployment, replace/extend the bank with instructor-reviewed, course-specific question pools.
