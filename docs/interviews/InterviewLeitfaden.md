# Interview Guide: NotenTracker

## Objective

Validate whether NotenTracker solves real needs for students and teachers and whether it can be operated safely by the school.

## Participants

Recommended coverage:
- At least 3 students
- At least 3 teachers
- At least 1 parent
- At least 1 member of the school IT team or another authorized IT/administration contact

Use at least 5 interviews in total. Include at least one person from each key role where possible.

## Before the interview

- Confirm the participant's role and, if relevant, the subject or class level.
- Explain that participation is voluntary and that personal or sensitive details are not required.
- Explain that the app is a project/prototype and not an official grade system.
- Ask permission before recording or taking identifying notes.
- Do not collect real student grades or passwords.

## Fixed introduction

“NotenTracker is a planned web application for viewing and managing school grades. We are researching whether it would be useful and safe. We are not asking you to provide real passwords or official grade records. There are no right or wrong answers.”

## Core questions

### Current process

1. How do you currently view or communicate grades?
2. How often do grades change or need to be checked?
3. Which questions arise most often after a grade is entered?
4. What wastes the most time in the current process?
5. What is currently difficult to understand or remember?

### Student questions

6. Which subject, semester, or yearly view would you use most often?
7. Would you need detailed grades, only subject averages, or both?
8. How would you react if the displayed result differed from the official grade record?
9. What should happen if a grade is entered incorrectly or changed later?
10. What information would make a target-grade calculation useful?

### Teacher questions

11. How do you calculate averages and semester grades today?
12. Do weighting rules differ between subjects or classes?
13. How often would you enter or update grades?
14. Would individual entry or bulk entry be more useful?
15. Who should be allowed to correct a grade, and how should corrections be recorded?
16. What is the smallest feature set that would make the system worth using?

### Parent questions

17. Which grade information would parents reasonably need?
18. Should access be continuous or limited to reporting periods?
19. What privacy concerns would you expect from students or parents?
20. Should a parent view exist in the initial version?

### IT and administration questions

21. Does the school have an identity or login system that the application can use?
22. Which hosting, database, network, and maintenance constraints apply?
23. Which data protection approval or legal review is required?
24. Who owns backups, updates, security incidents, and account removal?
25. Is SQLite acceptable, or is another database or managed service required?
26. What audit trail or retention period is required for grade changes?

## Prototype questions

Show only a representative grade overview and ask:

27. What is clear immediately?
28. What is missing or misleading?
29. Would you trust the average shown? Why or why not?
30. Which action would you perform first?
31. What would make you stop using or trusting the app?

## Closing

32. What is the most important must-have requirement?
33. What could be omitted from the first version?
34. What concern has the highest priority for you?
35. Is there a role or requirement we have not considered?

## Interview protocol template

Create one protocol per participant as `docs/interviews/Protocol-[Role]-[Number].md`.

```markdown
# Interview Protocol: [Role] [Number]

- Date:
- Interviewer:
- Participant role:
- Subject or context:
- Interview duration:
- Recording or note-taking consent:

## Summary

## Participant needs

## Pain points

## Existing process

## Requirements mentioned

## Privacy and security concerns

## Disagreements or contradictions

## Quotes (anonymized)

## Decisions or follow-ups

- [ ] Action:
- Owner:
- Due date:
```

## Rules for analysis

- Separate observations from interpretation.
- Record anonymized evidence, not names or unnecessary personal details.
- Mark uncertain statements clearly.
- Do not treat one opinion as a system-wide requirement.
- After at least 5 interviews, summarize recurring themes, contradictions, priorities, and evidence in `docs/interviews/Auswertung.md`.
