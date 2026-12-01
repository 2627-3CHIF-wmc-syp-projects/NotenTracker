# Project Proposal - Template

## NotenTracker

- A Program where you can see your grades from every subject whenever you want.

## 1. Initial Situation

### 1.1. Current Situation

- If you want to know your grades you have to ask your teacher.
- After each test you have to ask again if it changed.

### 1.2. Potential for Improvement

- If you forget your current grade you have to ask the teacher and do the whole process again.
- Each teacher has to be asked seperately, which takes a lot of time and is very tiring.

### 1.3. Stakeholders

| Stakeholder | internal / external | Interest |
| --- | --- | --- |
| Students | Internal	| Access their current grades at any time |
| Teachers | Internal	| Manage grades efficiently and reduce repetitive questions from students |
| Development team | Internal	| Develop a functional and reliable application |
| School management | Internal	| Improve the school's digital infrastructure |
| School IT administrators | Internal	| Ensure security, reliability and maintainability |
| Parents	| External | Stay informed about their children's academic progress, where permitted |

## 2. Objectives

### 2.1. Goals

| Goal | Type | For whom | How you can tell (success criterion) |
| --- | --- | --- | --- |
| Provide a central grade overview | Outcome goal | Students | Students can view their grades for all assigned subjects on one page. |
| Simplify grade management | Outcome goal | Teachers | Teachers can add, edit and delete grades for their students. |
| Provide up-to-date information | Outcome goal | Students | Changes made by teachers are visible to students after refreshing the page. |
| Protect personal data | Outcome goal | Students and teachers | Students can only access their own grades, and teachers can only manage their assigned classes and subjects. |
| Ensure reliable core functionality | Process goal | Development team | All defined test cases for the core features pass before the final presentation. |

**Goal prioritisation:** If usability and data security conflict, data security has higher priority.

### 2.2. Non-Goals

- The system does not replace official school reports or certificates.
- The system does not provide learning materials or exercises.
- The system does not manage school timetables or student attendance.
- The system does not provide a messaging or chat function between students and teachers.
- The system does not automatically import grades from existing school management systems.

## 3. Opportunities and Risks

### Opportunities

- Reduce the time teachers spend answering questions about grades.
- Improve transparency by giving students access to their current grades.
- Help students keep track of their academic performance.
- Support the digitalisation of the school.
- Simplify the management of grades for teachers.

### Risks

| Risk | Possible consequence | Countermeasure |
| --- | --- | --- |
| Unauthorised access | Personal grades could be exposed. | Implement authentication and access control. |
| Incorrect grade calculations | Students receive incorrect information about their performance. | Test the calculation logic with different grading scenarios. |
| Data loss | Stored grades could be lost. | Implement regular backups. |
| Low acceptance by teachers | The system is not used regularly. | Provide a simple and user-friendly interface. |
| Time constraints | Important features may not be completed before the deadline. | Prioritise core features and define clear milestones. |

### Assumptions

| Assumption | Source |
| --- | --- |
| Teachers are willing to enter and update grades regularly. | - |
| The school allows digital storage of grades in the proposed system. | - |
| Teachers use different grading and weighting systems. | Development team's observations of everyday school life |

## 4. Planning



## 5. Technology

- **Language: TypeScript.** Static types catch many errors before the program runs, which matters when grades and averages have to be calculated correctly.
- **Backend framework: Node.js with Express.** It lets us use TypeScript for both frontend and backend, so the whole team works in one language.
- **Frontend: React.** It makes it easy to build reusable interface parts, such as grade tables that both the student view and the teacher view need.
- **Data storage: SQLite.** It stores all data in a single file and needs no separate database server, which keeps setup and backups simple for the school.
- **Testing: Vitest.** It works directly with TypeScript and lets us automate the test cases needed for our process goal.
- **Target platform: Web browser (desktop and mobile).** Students and teachers can use it on any device without installing anything.