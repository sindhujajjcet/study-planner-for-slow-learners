# Plan: Study Planner for Slow Learners

**Type:** Department project
**Deadline:** 31 December 2026
**Status:** Planning only. No code has been written.

## 1. Goal

A free, offline web app that identifies slow learners and gives each a daily study plan based on important topics. It is used by faculty and students, on phones and lab computers over the college network.

## 2. Slow learner rule

A student is a slow learner if **either** is true:

1. They fail at least **one** subject. A subject counts as failed if any one of IAT 1, IAT 2 or the Model exam is below 50 out of 100.
2. They have more than 3 current arrears (4 or more), across all semesters.

The list shows each failed subject, the exam marks and the arrear count. The study plan covers the failed subjects. A student listed only for arrears gets a plan for the subject the faculty selects.

An absent exam is shown as "Absent" and is not counted as below 50.

Rule 1 applies to current exam marks only. Past arrears count only under rule 2.

## 3. Workflow

1. Faculty selects department, semester and subject.
2. Faculty uploads or types arrear counts and the marks for each subject. The list checks every subject entered.
3. The app prepares the slow learner list with the reason for each student.
4. Faculty uploads the QP template, question bank, syllabus and textbook PDF.
5. The app suggests important topics unit-wise and drafts the material.
6. Faculty edits and approves the material.
7. Faculty enters the exam date.
8. The app creates a daily plan of 3 hours for each slow learner.
9. Students study, mark topics complete and take quizzes.

## 4. Technology

| Part | Choice |
|---|---|
| Language and web framework | Python, Flask |
| Database | SQLite |
| Pages | HTML and CSS stored locally, mobile-friendly |
| Marks upload | pandas, openpyxl |
| PDF text and figures | PyMuPDF, Tesseract for scanned pages |
| Material and quiz drafting | A free local AI model run with Ollama |

Install all libraries and the AI model while internet is available. After that the app runs offline.

## 5. Modules

| Module | Contents |
|---|---|
| Login | Faculty and student roles, hashed passwords |
| Marks | Excel/CSV upload, manual entry, validation (0 to 100 or Absent) |
| Slow learners | Rule check across all subjects, list with failed subjects, export |
| Materials | File upload, tagged by subject and unit |
| Topics | Ranked by question bank frequency and QP template weightage |
| Notes | Short notes, 2-mark and long answers, textbook diagrams, practice questions |
| Approval | Faculty review, edit and publish |
| Planner | Topics spread over the days left until the exam |
| Progress | Completion marking, multiple choice quizzes |

## 6. Data to be stored

| Table | Main fields |
|---|---|
| users | login ID, password hash, role |
| students | register number, name, department, semester, arrear count |
| subjects | code, name, department, semester, exam date |
| marks | student, subject, IAT 1, IAT 2, Model |
| topics | subject, unit, title, priority, textbook pages |
| materials | topic, type, content, approved |
| plan_items | student, topic, date, hours, completed |
| quizzes | topic, question, options, answer |
| quiz_attempts | student, topic, score, date |

## 7. Schedule

| Date | Work | Done when |
|---|---|---|
| 29 December | Setup, database, login, marks entry and upload, slow learner list | A sample marks file gives the correct list |
| 30 December | Material upload, important topics, note drafting, faculty approval | One sample subject has approved topics and notes |
| 31 December | Planner, progress, quizzes, export, phone testing | A student can log in on a phone and follow the plan |

If time runs short, keep the slow learner list, approved topics and notes, and the daily plan. Drop report formatting and automatic quiz drafting first; faculty can type quiz questions.

## 8. Testing

| Arrears | Marks (IAT 1, IAT 2, Model) | Expected |
|---|---|---|
| 4 | 80, 75, 70 | Slow learner |
| 3 | 80, 75, 70 | Not listed |
| 0 | 40, 65, 70 | Slow learner |
| 0 | 50, 50, 50 | Not listed |
| 0 | Absent, 60, 70 | Not listed |
| 0 | Absent, 45, 60 | Slow learner |

Each row shows one subject, with all other subjects passed.

## 9. Risks

| Risk | Action |
|---|---|
| Local AI is slow on the computer | Use a smaller model and draft notes in advance |
| AI notes contain mistakes | Nothing is shown to students before faculty approval |
| Files arrive late | Build with dummy data first |
| Three days is very tight | Cover one sample subject only |

## 10. Needed from you

- [ ] QP template and question bank
- [ ] Syllabus and textbook PDF
- [ ] Sample marks sheet with dummy names and register numbers
- [ ] Computer details (RAM, processor, graphics card)

**Assumed unless you say otherwise:** students log in with register number and password, quizzes are multiple choice, and diagrams are taken from the textbook.
