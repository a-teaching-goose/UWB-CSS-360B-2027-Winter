# CSS 360 B: Software Engineering (Winter 2027)

**University of Washington Bothell | Winter 2027 | 5 credits**

## AI can code. Now what?

*“I’ve learned programming, data structures, and algorithms. But so has AI. So what makes my skills valuable in a world where AI can write code?”*

Turns out, writing code is only part of the job. Someone still has to figure out what’s worth building, make sense of messy requirements, work through disagreements, and deal with the consequences of decisions made six months ago (possibly their own). That’s what we’ll practice in this course, so you can build the skills, judgment, and confidence to **engineer software in a world where writing code is no longer enough.**

> **This syllabus is a work in progress until our first lecture on January 5.** If you spot an issue or have a question or comment, please [email the teacher at pengdu@uw.edu](mailto:pengdu@uw.edu) or [join our class Discord](https://discord.gg/QjMmZ3W2R8) to discuss.

## Quick reference

**[Weekly schedule](#tentative-schedule)** · **[Midterm on February 4 and final on March 18](#midterm-and-final-exams)** (final time subject to confirmation) · **[Grade distribution](#grade-distribution)**

| Section | Jump to |
| --- | --- |
| **[AI can code. Now what?](#ai-can-code-now-what)** | What makes my skills valuable when AI can write code? |
| **[1. Course information](#1-course-information)** | [Instructor and contact information](#instructor-and-contact-information) · [Prerequisites](#prerequisites) · [Class communication](#class-communication) |
| **[2. Course overview](#2-course-overview)** | [Why learn software engineering?](#why-learn-software-engineering) · [What is software engineering?](#what-is-software-engineering) ([UW Bothell](#uw-bothells-perspective), [Google](#googles-perspective), [Gergely Orosz](#gergely-oroszs-perspective), [*The Mythical Man-Month*](#the-mythical-man-month-perspective), [Our perspective](#our-this-css360b-perspective)) · [What you’ll be able to do](#what-youll-be-able-to-do) · [How this course is structured](#how-this-course-is-structured) · [What to expect in class](#what-to-expect-in-class) |
| **[3. Course schedule](#3-course-schedule)** | [Tentative schedule](#tentative-schedule) |
| **[4. Coursework and grading](#4-coursework-and-grading)** | [Grade distribution](#grade-distribution) · [Lectures](#lectures) · [Homework](#homework) · [Quizzes](#quizzes) · [Midterm and final exams](#midterm-and-final-exams) · [Final team project](#final-team-project) · [Grading rubric](#grading-rubric) |
| **[5. Course materials and tools](#5-course-materials-and-tools)** | [Textbooks and readings](#textbooks-and-readings) · [Computer and development tools](#computer-and-development-tools) |
| **[6. Course policies](#6-course-policies)** | [Attendance](#attendance) · [Responsible use of AI tools](#responsible-use-of-ai-tools) · [Academic integrity and collaboration](#academic-integrity-and-collaboration) · [Classroom conduct](#classroom-conduct) |
| **[7. Accommodations and student support](#7-accommodations-and-student-support)** | [Disability accommodations](#disability-accommodations) · [Religious accommodations](#religious-accommodations) · [Weather and emergency preparedness](#weather-and-emergency-preparedness) · [Student support](#student-support) |

## 1. Course information

### Instructor and contact information

| | |
|---|---|
| **Class** | Tuesdays and Thursdays, 8:00–10:00 p.m. Pacific |
| **Location** | UW2 221 |
| **Instructor** | Peng Du ([LinkedIn](https://www.linkedin.com/in/peng-du-ph-d-14b0a11b), [Rate My Professor](https://www.ratemyprofessors.com/professor/2704152)) |
| **Email** | pengdu@uw.edu |
| **Discord** | [Join the CSS 360 B Discord server](https://discord.gg/QjMmZ3W2R8) |
| **Office hours** | Tuesdays and Thursdays, 7:15–8:00 p.m. Pacific, before class. Location near UW2 221 to be determined. |

### Prerequisites

Complete **one** of the following: **CSS 133, CSS 143, CSE 143, CSS 162, or CSS 173**. The [UW Bothell course catalog](https://www.washington.edu/students/crscatb/css.html) lists these alternatives.

### Class communication

<img width="50%" alt="Class communication guidance" src="https://github.com/user-attachments/assets/4f468e74-807d-4fbb-b2fe-1efaf254e706" />

## 2. Course overview

### Why learn software engineering?

AI can help turn an idea into a polished demo in hours. But what happens when real people start using it?

> “In a world where code generation has become cheap, what has become hard is verification.”  
> **Satya Nadella**, Microsoft CEO, on [“Software engineering after code becomes cheap”](https://www.youtube.com/watch?v=0NE89Nzfk20&t=770s), *The Pragmatic Engineer* podcast.

As AI makes writing code increasingly accessible, your ability to identify the right problems, make sound engineering decisions, and evaluate the solutions AI produces becomes increasingly valuable. You are still responsible for what you deliver.

In a typical programming assignment, someone has already defined the problem, written the requirements, set the deadline, and established the grading criteria. In the software industry, figuring out what the problem is, what the requirements should be, how long the work will take, and what success looks like may all be part of your job.

As you progress in your career, the problems you’re given will become less defined, the decisions you make will affect more people, and your responsibilities will extend beyond your own code. Your ability to navigate uncertainty, make sound engineering decisions, and help others succeed will increasingly determine your opportunities for advancement.

**The goal of this course is to give you a head start in developing those skills and that mindset before you enter the industry.**

### What is software engineering?

#### UW Bothell’s perspective

<details>
<summary>Course catalog description</summary>

CSS 360 surveys the processes, tools, and techniques used in software development and quality assurance. Topics include lifecycle and process models, requirements analysis and specification, quality assurance, verification and validation, testing, and project planning and management. See the [official UW Bothell course catalog](https://www.washington.edu/students/crscatb/css.html).

</details>

#### Google’s perspective

<details>
<summary>Maintaining software over time</summary>

> “Software engineering is the set of policies, practices, and tools that are necessary to make that code useful for as long as it needs to be used and allowing collaboration across a team.”

[Read *Software Engineering at Google* online](https://abseil.io/resources/swe-book/html/toc.html).

</details>

#### Gergely Orosz’s perspective

<details>
<summary>From problem discovery to delivery</summary>

Gergely Orosz (a former software engineer and engineering manager at Microsoft and Uber, and author of our recommended reading, [*The Software Engineer’s Guidebook*](#textbooks-and-readings)) describes software engineering as a broader process than developing code. It starts with understanding the problem and gathering requirements, then continues through weighing approaches, building and shipping a solution, and maintaining and adapting it as needs change.

</details>

#### *The Mythical Man-Month* perspective

<details>
<summary>Essential and accidental complexity</summary>

In [“The Tar Pit”](https://cs.brown.edu/courses/cs190/2008/documents/mmm/chapter1.pdf), the opening chapter of *The Mythical Man-Month*, Frederick Brooks asks what it takes to turn a program that works for its author into software that other people can use, maintain, and integrate into a larger system. A central part of software engineering is **understanding where complexity comes from and deciding how to manage it**.

In his essay [“No Silver Bullet”](https://web.cse.msu.edu/~cse870/Materials/Brooks-NoSilverBullet.pdf), Brooks distinguishes between **essential complexity**, which comes from the problem itself, and **accidental complexity**, which comes from how we build the solution. Suppose you’re building a course registration system. AI can help you write the code for a waitlist. But who gets the next open seat when one student joined the list first and another needs the course to graduate? As an engineer, you need to uncover that conflict, work with the people responsible for the policy, and verify that the system applies it correctly.

</details>

#### Our (This CSS360B) perspective

<details>
<summary>Five questions to ask about a product</summary>

The key word in software engineering is **engineering**. At its core, engineering is about solving problems. Writing code is one of the tools we use to solve them.

While software development asks **“How do we build it?”**, software engineering also asks questions like these:

**Do we really need to build it? Are we building the right thing?**

- What problem are we solving, and for whom?
- Can we solve it without writing new software?

**Can we actually build it?**

- What constraints do we face? What trade-offs are we making?
- How do we build it together, on time and within budget?

**It works on my machine. Is that good enough?**

- How do we know it works under real-world conditions?
- What happens when it fails? How do we recover?

**It works today. Will it still work tomorrow?**

- What happens when ten users become ten million?
- What happens when requirements change?
- Who will maintain it, and at what cost?

**We shipped it. Did we actually solve the problem?**

- Are people using it?
- Has it made their lives any better?
- How do we know?

Learning to ask these questions and developing the **engineering judgment** to answer them is what this course is about.

</details>

### What you’ll be able to do

By the end of this course, you should be able to:

- **Define a problem.** Interview users, gather requirements, and determine what belongs in a minimum viable product (MVP).
- **Design a solution.** Evaluate alternatives, make trade-offs, and create mockups and prototypes.
- **Deliver as a team.** Plan and manage work, collaborate through GitHub, review code, and resolve disagreements.
- **Evaluate quality.** Write maintainable code, design automated tests, and assess whether a solution meets its requirements and users’ needs.
- **Operate and evolve software.** Account for security, performance, deployment, monitoring, and recovery from failures.
- **Communicate engineering decisions.** Explain and defend your choices to technical and nontechnical audiences.
- **Take ownership.** Identify risks, communicate problems, follow through on commitments, and take responsibility for the results of your work.

### How this course is structured

Unlike a typical programming class, we’ll start by first "touching the hot stove", just a little. Many lessons in software engineering come from practice, often the hard way. Until we’ve felt the heat, it can be hard to care about why a particular practice matters. We’ll begin with an activity called the **“One-Day Startup Tour,”** which gives you a quick, concrete experience of the challenges involved in building software. Then we’ll bring in the skills, methods, and tools that help teams address those challenges.

We’ll follow the growing responsibilities of a software developer, Software Engineer I, Software Engineer II, Senior Software Engineer, and Tech Lead. We’ll practice full-stack development throughout the quarter and explore software development from the perspectives of project managers and product managers.

As your responsibilities grow, so does the scope of the problems you’re expected to solve.

- First, someone tells you what to build and how to build it.
- Then, someone tells you what to build, and you figure out how.
- Then, someone tells you the problem, and you figure out what to build.
- Eventually, you’re expected to figure out which problems are worth solving in the first place.

You’ll experience this progression through lectures, hands-on exercises, homework, and the final team project. You’ll apply what you learn to real work, make decisions, and learn from the results. Our hope is that when these same problems show their dark side in your future work, you’ll have a moment of déjà vu and think, **“I got this. I’ve seen it.”**

### What to expect in class

You’ll spend much of your class time building software solutions to real-world problems and reviewing the decisions you make along the way. For most topics, we’ll follow this sequence.

1. **Lecture.** We’ll start with a short lecture on the key ideas and techniques you’ll use in the project.
2. **Project.** You’ll put those ideas to work on a small project, make trade-offs, and see what happens.
3. **Review.** We’ll hold a review session together. What did you expect? What actually happened? You’ll compare approaches with classmates and decide what you’d do differently next time.
4. **Reading.** After the review, I’ll recommend optional readings so you can compare experienced engineers’ advice with what you just tried.

The hard truth is that most of us don’t really care about software engineering best practices until we’ve “touched the hot stove” ourselves.

Learning the tools is often the easy part. The real challenge in software engineering is developing the judgment to make decisions that serve a project well throughout its lifetime, often with incomplete information. That means understanding trade-offs, anticipating consequences, and knowing when to revisit decisions as the project evolves.

That’s why we’ll keep lectures short, give you a chance to feel the heat on a small project, then use the review session and optional readings to figure out what you’ll do differently next time.

## 3. Course schedule

### Tentative schedule

| Week | Dates | Topics | Exams and project dates |
|---|---|---|---|
| 1 | Jan 5, 7 | Course overview, One-Day Startup Tour, and process modeling | |
| 2 | Jan 12, 14 | Programming setup, Git, GitHub, pull requests, and code review | |
| 3 | Jan 19, 21 | User discovery, requirements, project management, and lifecycle models | |
| 4 | Jan 26, 28 | Project management guest lecture, testing, and advanced testing | |
| 5 | Feb 2, 4 | Advanced testing (cont.) and code quality | Midterm: Feb 4 |
| 6 | Feb 9, 11 | UI/UX, designer guest lecture, and improv | |
| 7 | Feb 16, 18 | Communication, presentation, guest lecture, and final-project kickoff | Final project kickoff: Feb 18 |
| 8 | Feb 23, 25 | Security, performance, delivery, operations, and observability | |
| 9 | Mar 2, 4 | Final-project work (cont.) | |
| 10 | Mar 9, 11 | Course review | Final project presentations: Mar 11 |
| Finals week | Mar 18 | | Final exam: Mar 18 |

## 4. Coursework and grading

### Grade distribution

The following coursework weights are **provisional**.

| Coursework | Grading percentage |
|---|---:|
| Homework | 30% |
| Final team project | 20% |
| Final exam | 20% |
| Midterm exam | 15% |
| Quizzes | 10% |
| Class participation and small assignments | 5% |
| **Total** | **100%** |

Assignment policies will be announced.

### Lectures

Classes combine discussion and hands-on practice.

I’ll make every effort to record each lecture on Zoom. Recordings are usually available within two hours after class ends, but I can’t guarantee that every lecture will be recorded or that recordings will be posted within that time.

### Homework

Homework will provide practice with engineering topics such as code review, security, performance, UI/UX, and monitoring. Homework will use GitHub and Canvas, with submission instructions introduced in class. Late work is subject to a point penalty; the details will be announced.

### Quizzes

Quizzes account for a provisional **10%** of the course grade.

### Midterm and final exams

Both exams are **in person and closed book**.

- **Midterm:** Thursday, February 4. One hour, covering material taught through the midterm.
- **Final exam:** Thursday, March 18. Two hours, covering the entire quarter. The expected time is 8:00–10:00 p.m. Pacific, subject to confirmation.

### Final team project

> **Think it. Build it. Ship it.**

The final team project is provisionally **20%** of the course grade. It begins on **February 18** and runs through presentations on **March 11**. Teams will bring together user discovery, design, implementation, testing, and delivery.

Project requirements, milestones, and grading criteria will be announced.

### Grading rubric

The provisional percentage-to-grade conversion is shown below. For example, 95% corresponds to 4.0 and 75% corresponds to 2.0.

![Provisional percentage-to-grade conversion table](https://github.com/user-attachments/assets/01a666dc-b2aa-4c5e-ba1b-f432ebce6668)

UW Bothell uses numerical grades from 4.0 to 0.7, plus 0.0. See the [undergraduate grading scale](https://www.uwb.edu/catalog/grades) for the corresponding letter grades.

**Possible exam adjustment:** If an exam is more difficult than intended, the instructor may adjust scores or grading thresholds after reviewing the results. Any adjustment and its method will be communicated; an adjustment is not guaranteed.

Additional exam rules and the final grading rubric will be announced.

## 5. Course materials and tools

### Textbooks and readings

**Main textbook (optional, strongly recommended):** Gergely Orosz, [*The Software Engineer’s Guidebook*](https://www.engguidebook.com/).

I strongly recommend reading or listening to the entire book. Starting a software career involves more than writing code: you need to help your team deliver, work well with others, and take ownership of your work. This book offers practical advice and ways of thinking you can use from the start. It can help you build habits that contribute to successful projects and prepare you to take on more responsibility and grow toward promotion. The book also follows a career progression similar to the one we use to structure this course, making it a useful companion throughout the quarter and beyond. Consider purchasing a copy you can return to as you gain experience. The book is optional, and purchasing it is not required.

You can check [UW Libraries](https://guides.lib.uw.edu/bothell/FAQ/ebooks) for online access to the [O’Reilly edition](https://www.oreilly.com/library/view/the-software-engineers/9789083381831/), or purchase the ebook from the [author](https://gergelyorosz.gumroad.com/l/engguidebook). The audiobook is also available on [Spotify](https://open.spotify.com/show/3fZG88euBSGgWx9bpsnwJG); availability and listening allowances depend on your plan and location.

**Conversations with Gergely Orosz:**

- [Gergely Orosz reflects on *The Software Engineer’s Guidebook*](https://podwise.ai/episodes/4193028), *Book Overflow*. Orosz discusses the book.
- [Growing as a software engineer](https://podcasts.apple.com/il/podcast/growing-as-a-software-engineer-interview/id341623264?i=1000501135885), *The Changelog*. Orosz talks about his engineering journey and career growth.
- [Software engineering after code becomes cheap](https://www.youtube.com/watch?v=0NE89Nzfk20), *The Pragmatic Engineer*. Orosz interviews Satya Nadella about AI, verification, and the changing work of software engineers.

**Optional readings:**

- Rob Fitzpatrick, *The Mom Test*, for user discovery and interviews.
- Titus Winters, Tom Manshreck, and Hyrum Wright, *Software Engineering at Google*, for software engineering practices. [Free online edition](https://abseil.io/resources/swe-book/html/toc.html).
- Robert C. Martin, *Clean Code*, for readable and maintainable code. [Free publisher sample](https://ptgmedia.pearsoncmg.com/images/9780132350884/samplepages/9780132350884.pdf) (not the full book).
- Geoffrey A. Moore, *Crossing the Chasm*, for understanding how new products reach customers.
- Don Norman, *The Design of Everyday Things*, for human-centered design.
- Jon Yablonski, *Laws of UX*, for usability and design principles. [Free companion website](https://lawsofux.com/).
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/), for testing and TDD using Go; its principles also apply to Python and Java.

### Computer and development tools

A computer and internet connection are needed. The course uses **Python, Java, Git, GitHub, and AWS**. Development environment setup will be introduced in Week 2.

Specific software, account, and AWS cost requirements will be announced.

## 6. Course policies

### Attendance

Class attendance is not mandatory, but it is strongly recommended. You are responsible for learning the material covered in class, including material not found in the readings. In-class activities and quizzes may be part of the coursework.

### Responsible use of AI tools

**No one likes AI slop.**

AI tools can help with exploring ideas, clarifying concepts, practicing, and debugging. Effective use requires judgment and responsibility for the resulting work.

- Review, understand, and verify what you submit. You are responsible for your work, including anything produced with AI.
- Be transparent about AI assistance. Include a brief note describing how you used it.
- You may use AI to help with homework unless an assignment says otherwise.
- Do not use AI on quizzes, exams, or other assessments that prohibit it.
- If you are unsure how to use a tool or interpret its output, ask for help in class or during office hours.

Assignment-specific instructions, including those for the final team project, will be provided.

### Academic integrity and collaboration

- For individual assignments, you may discuss the problem and help each other debug, but write your own work. Ask the instructor if you are unsure what collaboration is allowed.
- For team assignments and the final team project, collaborate with your teammates as directed and accurately represent your own contributions.
- Do not collaborate on quizzes or exams.
- Credit the work and ideas of others. Academic misconduct may be reported through the university process. See [UW Bothell academic integrity guidance](https://www.uwb.edu/stem/undergraduate/resources/policies-and-procedures).

### Classroom conduct

Questions, participation, and different perspectives are welcome. Please respect your classmates, use devices for class activities, avoid distracting others, and silence your phone. If you need to take a call, arrive late, or leave early, please do so quietly.

## 7. Accommodations and student support

### Disability accommodations

If you have established accommodations, activate them through MyDRS and contact the instructor so we can discuss how they apply in this class. If you need accommodations, contact [Disability Resources for Students](https://www.uwb.edu/student-affairs/drs) at [uwbdrs@uw.edu](mailto:uwbdrs@uw.edu) or 425-352-5426.

### Religious accommodations

UW provides reasonable accommodation for absences or significant hardship due to faith, conscience, or organized religious activities. See the [UW religious accommodations policy](https://registrar.washington.edu/staff-faculty/religious-accommodations-policy/) and submit the request during the first two weeks of the course, as described in the policy.

### Weather and emergency preparedness

For weather-related campus closures, check the [UW Bothell website](https://www.uwb.edu/) or call the campus information hotline at 425-352-3333. Class activities will be rescheduled as needed. Review the university’s [emergency preparedness resources](https://www.uwb.edu/safety/are-you-ready).

### Student support

Students of all backgrounds and experiences are welcome. Veteran students are welcome to contact the instructor about support in their transition to higher education.

For academic support, counseling, accessibility, safety, and additional resources, see [UW Bothell School of STEM undergraduate policies and resources](https://www.uwb.edu/stem/undergraduate/resources/policies-and-procedures).
