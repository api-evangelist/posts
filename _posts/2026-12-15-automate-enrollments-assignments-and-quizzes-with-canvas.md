---
published: true
layout: post
title: 'Automate Enrollments, Assignments And Quizzes With Canvas'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-enrollments-assignments-and-quizzes-with-canvas.png
date: 2026-12-15 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Canvas
  - Online Courses
  - Learning & Development Management
  - Exam Prep & Quizzes
  - Education
  - EdTech
---

If you run a school, a training program or a corporate learning team, a lot of the week goes to the same clicks: putting students into courses and sections, setting up assignments, building quizzes and chasing down who turned what in. When the people and the course plans already live in another system, re-entering them by hand is where mistakes come from. [Canvas](https://apis.io/providers/canvas/) handles this work through an API, which is a way for your own software, or an AI assistant acting for you, to enroll people, create coursework and collect submissions without anyone working through the screens one at a time.

## What Canvas does

Canvas is Instructure's open-source learning management system, or LMS, the place a course lives online. K-12 schools, higher education and corporate training organizations use it to deliver courses, assessments and learner communication. Canvas exposes a REST API and a GraphQL endpoint for reading and changing courses, assignments, quizzes, grades, users, enrollments, content and account administration, and it connects to outside tools through LTI, the standard way learning tools plug into an LMS. You can find it at [instructure.com/canvas](https://www.instructure.com/canvas).

## What you can get done

### [Online Courses](https://apis.io/capabilities/online-courses/)

This is getting the right people into the right courses. When a student registers, or an employee joins a team, your system can enroll them, and you can always ask who is in what.

- `POST /v1/courses/{course_id}/enrollments` enrolls a user in a course.
- `POST /v1/sections/{section_id}/enrollments` puts a user into a specific section.
- `GET /v1/courses/{course_id}/enrollments` lists everyone enrolled in a course, students and teachers.
- `GET /v1/sections/{section_id}/enrollments` lists who is in one section.
- `GET /v1/users/{user_id}/enrollments` lists the courses one person is enrolled in.

### [Consumer Learning](https://apis.io/capabilities/consumer-learning/)

This is the coursework itself. If assignments come from a curriculum plan or a template, you can create and adjust them in bulk instead of one form at a time.

- `POST /v1/courses/{course_id}/assignments` creates an assignment.
- `GET /v1/courses/{course_id}/assignments` lists a course's assignments.
- `PUT /v1/courses/{course_id}/assignments/{id}` edits an assignment, such as its due date or points.
- `GET /v1/courses/{course_id}/assignments/{id}` reads one assignment.
- `DELETE /v1/courses/{course_id}/assignments/{id}` removes an assignment.

### [Learning & Development Management](https://apis.io/capabilities/learning-development-management/)

This is the turning-in side: who has submitted, and what. It is what you would pull into a report for advisors, managers or parents.

- `GET /v1/courses/{course_id}/assignments/{assignment_id}/submissions` lists the submissions for an assignment.
- `GET /v1/sections/{section_id}/assignments/{assignment_id}/submissions` lists one section's submissions.
- `GET /v1/courses/{course_id}/students/submissions` fetches submissions across several students and assignments at once.
- `POST /v1/courses/{course_id}/assignments/{assignment_id}/submissions` submits an assignment for a student.

### [Exam Prep & Quizzes](https://apis.io/capabilities/exam-prep-quizzes/)

This is building and maintaining quizzes. If you keep a question bank somewhere else, you can load it into Canvas and fix mistakes in place.

- `GET /v1/courses/{course_id}/quizzes/{quiz_id}/questions` lists the questions in a classic quiz.
- `POST /v1/courses/{course_id}/quizzes/{quiz_id}/questions` adds a question.
- `PUT /v1/courses/{course_id}/quizzes/{quiz_id}/questions/{id}` edits a question, even one already published.
- `DELETE /v1/courses/{course_id}/quizzes/{quiz_id}/questions/{id}` removes a question.

### [Feature Flag Management](https://apis.io/capabilities/feature-flag-management/)

For administrators, this is seeing which Canvas features are switched on for an account, a course or a person.

- `GET /v1/accounts/{account_id}/features/enabled` lists the features turned on for an account.
- `GET /v1/courses/{course_id}/features` lists the features that can be toggled for a course.
- `GET /v1/users/{user_id}/features` lists the feature previews a user can opt into.

## Ask for it in plain language

We publish a conversational overlay that maps plain questions onto these operations, so an assistant knows which call answers which question. These are the kinds of things you can ask:

- "Who is enrolled in my course, students and teachers alike?"
- "How do I add a student to a course?"
- "Which assignments in my course are overdue or still upcoming?"
- "Can I change the due date or point value of an existing assignment?"
- "Which students have turned in a given assignment in my Canvas course?"
- "Can I fix a typo in a quiz question that's already published?"

You can see one of them in the [Canvas Access Tokens Api Phrasing Overlay](https://apis.io/overlays/canvas/canvas-access-tokens-api-phrasing-overlay/).

## Getting started

Canvas is open core: an open-source project plus a commercial hosted product, with free, self-serve access; the [pricing section of the Canvas profile](https://apis.io/providers/canvas/#pricing) is where cost is tracked. Start with the [Canvas API documentation](https://canvas.instructure.com/doc/api/) and the [OAuth guide](https://canvas.instructure.com/doc/api/file.oauth.html) for getting access, then the [GraphQL docs](https://canvas.instructure.com/doc/api/file.graphql.html) and the [external tools introduction](https://canvas.instructure.com/doc/api/file.tools_intro.html) if you need them. On the [APIs.io profile](https://apis.io/providers/canvas/) you can open the individual APIs, such as the [Courses API](https://apis.io/apis/canvas/canvas-courses-api/), the [LTI Integrations](https://apis.io/apis/canvas/canvas-lti-integrations/) and the [GraphQL API](https://apis.io/apis/canvas/canvas-lms-graphql-api/).

If enrollment is your biggest chore each term, automate that first; everything else in a course hangs off who is in it.
