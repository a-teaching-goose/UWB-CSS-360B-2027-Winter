# CSS 360 B: Software Engineering (Winter 2027)
**University of Washington Bothell · 5 credits**

> **This syllabus is a work in progress until our first lecture on January 5.** Questions or corrections? [Email me](mailto:pengdu@uw.edu) or [join the class Discord](https://discord.gg/QjMmZ3W2R8).

---

<br>

<p align="center">
<em>“It was the best of times, it was the worst of times,<br>
it was the age of wisdom, it was the age of foolishness,<br>
it was the epoch of belief, it was the epoch of incredulity,<br>
it was the season of Light, it was the season of Darkness,<br>
it was the spring of hope, it was the winter of despair,<br>
we had everything before us, we had nothing before us,<br>
we were all going direct to Heaven, we were all going direct the other way.”</em>
</p>

<p align="right">
Charles Dickens<br>
<em>A Tale of Two Cities</em> (1859)
</p>

---

## AI can code. Now what?

*“I’ve learned programming, data structures, and algorithms. But so has AI. So what makes my skills valuable in a world where AI can write code?”*

You’ll practice deciding what’s worth building, making sense of messy requirements, and working through disagreements. You’ll also live with decisions made months ago (possibly your own). That’s how you’ll build the judgment and confidence to **engineer software in a world where writing code is no longer enough.**

## Quick reference

**[Weekly schedule](#tentative-schedule)** · **[Assignments](#assignments)** · **[Grades](#grade-distribution)** · **[AI policy](#responsible-use-of-ai-tools)**

**[Midterm · Feb 4](#midterm-and-final-exams)** · **[Final · Mar 18](#midterm-and-final-exams)** (final time subject to confirmation)

| Section | Jump to |
| --- | --- |
| [AI can code. Now what?](#ai-can-code-now-what) | What you bring to the job |
| [1. Course information](#1-course-information) | [Class and office hours](#instructor-and-contact-information) · [Prerequisites](#prerequisites) · [Communication](#class-communication) |
| [2. Course overview](#2-course-overview) | [Why study it?](#why-learn-software-engineering) · [Five perspectives](#what-is-software-engineering) · [Learning objectives](#course-learning-objectives) · [Course structure](#how-this-course-is-structured) · [In class](#what-to-expect-in-class) |
| [3. Course schedule](#3-course-schedule) | [Weekly topics and key dates](#tentative-schedule) |
| [4. Coursework and grading](#4-coursework-and-grading) | [Weights](#grade-distribution) · [Recordings](#lectures) · [Assignments](#assignments) · [Quizzes](#quizzes) · [Exams](#midterm-and-final-exams) · [Team project](#final-team-project) · [Grading rubric](#grading-rubric) |
| [5. Course materials and tools](#5-course-materials-and-tools) | [Readings](#textbooks-and-readings) · [Tools](#computer-and-development-tools) · [Recommended setup](#recommended-development-environments) |
| [6. Course policies](#6-course-policies) | [Attendance](#attendance) · [AI](#responsible-use-of-ai-tools) · [Collaboration and integrity](#academic-integrity-and-collaboration) · [Conduct](#classroom-conduct) |
| [7. Accommodations and student support](#7-accommodations-and-student-support) | [Disability accommodations](#disability-accommodations) · [Religious accommodations](#religious-accommodations) · [Weather and emergencies](#weather-and-emergency-preparedness) · [Support](#student-support) |

## 1. Course information

### Instructor and contact information

| | |
|---|---|
| **Class** | Tuesdays and Thursdays, 8:00–10:00 p.m. Pacific |
| **Location** | UW2 221 |
| **Instructor** | Peng Du ([LinkedIn](https://www.linkedin.com/in/peng-du-ph-d-14b0a11b), [Rate My Professor](https://www.ratemyprofessors.com/professor/2704152)) |
| **Email** | [pengdu@uw.edu](mailto:pengdu@uw.edu) |
| **Discord** | [Join the CSS 360 B Discord server](https://discord.gg/QjMmZ3W2R8) |
| **Office hours** | Tuesdays and Thursdays, 7:15–8:00 p.m. Pacific, before class. Location near UW2 221 to be confirmed. |

### Prerequisites

You need **one** of these [prerequisites](https://www.washington.edu/students/crscatb/css.html) to take CSS 360.

CSS 133 · CSS 143 · CSE 143 · CSS 162 · CSS 173

### Class communication

<img width="50%" alt="Class communication guidance" src="https://github.com/user-attachments/assets/4f468e74-807d-4fbb-b2fe-1efaf254e706" />

## 2. Course overview

### Why learn software engineering?

Most programming assignments come with a problem, requirements, a deadline, and a way to measure success. On the job, figuring out all four might be up to you.

> “In a world where code generation has become cheap, what has become hard is verification.”  
> **Satya Nadella**, Microsoft CEO, on [“Software engineering after code becomes cheap”](https://www.youtube.com/watch?v=0NE89Nzfk20&t=770s), *The Pragmatic Engineer* podcast.

The hard part is choosing what will serve a project over its lifetime, often before you have all the facts.

### What is software engineering?

[UW Bothell](#uw-bothells-perspective) · [Google](#googles-perspective) · [Gergely Orosz](#gergely-oroszs-perspective) · [Frederick Brooks](#the-mythical-man-month-perspective) · [CSS 360 B](#our-perspective-at-css-360-b)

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

Gergely Orosz, author of [*The Software Engineer’s Guidebook*](#textbooks-and-readings), follows a team from understanding a problem and gathering requirements to weighing options, shipping, and adapting as needs change.

</details>

#### *The Mythical Man-Month* perspective

<details>
<summary>Essential and accidental complexity</summary>

In [“The Tar Pit”](https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/ch01.xhtml), Frederick Brooks asks what it takes to turn a program that works for its author into software others can use, maintain, and integrate. If O’Reilly requires a login, try [Brown’s chapter PDF](https://cs.brown.edu/courses/cs190/2008/documents/mmm/chapter1.pdf).

In [“No Silver Bullet”](https://courses.cs.duke.edu/compsci408s/spring13/readings/no_silver_bullet.pdf), Brooks separates **essential complexity** (the problem itself) from **accidental complexity** (how we build the solution).

Take a course waitlist. Who gets the last seat, the student who signed up first or the one who needs it to graduate? A better framework won’t settle that. You need to work with the people who set the policy, then verify that the software follows it.

</details>

#### Our perspective at CSS 360 B

<details>
<summary>Five questions to ask about a product</summary>

1. **Is it worth building?** Who needs it? Could we solve the problem without new software?
2. **Can we build it?** What trade-offs will keep us on schedule and within budget?
3. **It works on my machine. Is that enough?** How will we test it in real conditions and recover when it fails?
4. **Will it still work tomorrow?** What if ten users become ten million? Who maintains it as requirements change, and at what cost?
5. **Did we solve the problem?** Who’s using it, and how can we tell whether it helped?

</details>

### Course learning objectives

By the end of the quarter, you should be able to do the following.

- **Define a problem.** Interview users, gather requirements, and decide what belongs in a minimum viable product (MVP).
- **Design a solution.** Compare alternatives, weigh trade-offs, and build mockups and prototypes.
- **Deliver as a team.** Plan work, collaborate on GitHub, review code, and resolve disagreements.
- **Evaluate quality.** Write maintainable code and automated tests. Check the result against requirements and users’ needs.
- **Operate and evolve software.** Plan for security, performance, deployment, monitoring, and recovery.
- **Explain decisions.** Defend your choices to technical and nontechnical audiences.
- **Take ownership.** Flag risks early, follow through on commitments, and take responsibility for the results.

> **Possible side effects of taking CSS 360**
>
> - You start mentally redesigning every app you open. The font is tiny, the contrast is awful, and that button is three pixels too far left.
> - You take “Invalid input” personally. *Which input? You clearly know. Tell me.*
> - You see a baffling layout on Amazon or Facebook and suspect you’re in the losing group of an A/B test.
> - You try February 29 in every date picker, just to see what happens.
> - You open the developer tools halfway through ordering lunch to see what’s taking so long.
> - Someone says “It’s a tiny change.” You wonder what else might break.
> - You check the Git history to see who wrote that code. It was you.
> - You appreciate software that quietly does exactly what you expected.
> - You get to the end of this list and think, “How could I make this easier to read?”

### How this course is structured

Most of us need to touch the hot stove before we care about best practices. In the **One-Week Startup Tour**, you’ll tackle a customer’s problem on a tight deadline, then look back at the decisions you made.

We’ll follow a career from Software Engineer I to Software Engineer II, Senior Software Engineer, and Tech Lead. With each step, more of the decision is yours.

1. Someone tells you what to build and how.
2. You know what to build. You figure out how.
3. You know the problem. You decide what to build.
4. You decide which problems are worth solving.

You’ll practice full-stack development and see how project managers and product managers approach the same decisions. My hope is that when a familiar problem comes up on the job, you’ll think, **“I got this. I’ve seen it.”**

### What to expect in class

You’ll spend most of class building software solutions and reviewing your decisions. Here’s how a typical topic unfolds.

1. **Lecture.** I’ll introduce a technique.
2. **Project.** You’ll try it on a real-world problem.
3. **Review.** Compare approaches with classmates. What surprised you? What would you change?
4. **Reading.** See how experienced engineers approached the same problem. These readings are optional.

## 3. Course schedule

### Tentative schedule

| Week | Dates | Topics | Exams and project dates |
|---|---|---|---|
| 1 | [Jan 5](https://github.com/a-teaching-goose/UWB-CSS-360B-2027-Winter-Coursework/tree/main/lectures/week-01/01-introduction), Jan 7 | Course overview, One-Week Startup Tour, Java and Git setup, process modeling | |
| 2 | Jan 12, 14 | Development environment setup, Git, GitHub, pull requests, and code review | |
| 3 | Jan 19, 21 | User discovery, requirements, project management, and lifecycle models | |
| 4 | Jan 26, 28 | Project management guest lecture, testing, and advanced testing | |
| 5 | Feb 2, 4 | Advanced testing (cont.) and code quality | Midterm: Feb 4 |
| 6 | Feb 9, 11 | UI/UX, designer guest lecture, and improv | |
| 7 | Feb 16, 18 | Communication, presentations, and guest lecture | Final project kickoff: Feb 18 |
| 8 | Feb 23, 25 | Security, performance, delivery, operations, and observability | |
| 9 | Mar 2, 4 | Team project work | |
| 10 | Mar 9, 11 | Course review | Final project presentations: Mar 11 |
| Finals week | Mar 18 | | Final exam: Mar 18 |

## 4. Coursework and grading

### Grade distribution

**Grade weights are provisional.**

| Coursework | Weight |
|---|---:|
| Assignments | 30% |
| Final team project | 20% |
| Final exam | 20% |
| Midterm exam | 15% |
| Quizzes | 10% |
| Class participation and small assignments | 5% |
| **Total** | **100%** |

### Lectures

I’ll try to record each lecture on Zoom. Recordings usually appear within two hours after class, but I can’t guarantee a recording or a posting time.

### Assignments

You’ll work on code review, security, performance, UI/UX, and monitoring.

- **GitHub** · Sign in with your class account for [lecture notes and assignments](https://github.com/a-teaching-goose/UWB-CSS-360B-2027-Winter-Coursework).
- **[Canvas](https://canvas.uw.edu/courses/1964354/assignments)** · Check deadlines and submission instructions.
- **Late work** · A point penalty applies. I’ll share details as the quarter progresses.

### Quizzes

Quizzes may take place in class. See the [grade distribution](#grade-distribution) and [AI policy](#responsible-use-of-ai-tools).

### Midterm and final exams

Both exams are **in person and closed book**.

| Exam | Date and time (Pacific) | Coverage |
| --- | --- | --- |
| Midterm | Thursday, February 4 · One hour | Material taught through the midterm |
| Final | Thursday, March 18 · 8:00–10:00 p.m. (two hours, time subject to confirmation) | Entire quarter |

I’ll announce additional exam rules.

### Final team project

> **Think it. Build it. Ship it.**

Your team will take a product from user discovery through design, implementation, testing, and delivery. We kick off **February 18** and present **March 11**. I’ll share requirements, milestones, and grading criteria as the quarter progresses.

### Grading rubric

The conversion below is provisional. For example, 95% earns a 4.0 and 75% earns a 2.0.

![Provisional percentage-to-grade conversion table](https://github.com/user-attachments/assets/01a666dc-b2aa-4c5e-ba1b-f432ebce6668)

UW Bothell uses numerical grades from 4.0 to 0.7, plus 0.0. See the [undergraduate grading scale](https://www.uwb.edu/catalog/grades) for letter equivalents.

**Exam adjustments.** If an exam proves harder than intended, I may adjust scores or thresholds after reviewing the results. I’ll explain any adjustment and how I calculated it. I’ll announce the final rubric separately.

## 5. Course materials and tools

### Textbooks and readings

**Recommended textbook** · Gergely Orosz, [*The Software Engineer’s Guidebook*](https://www.engguidebook.com/). It’s optional, but I recommend reading or listening to the whole book. It follows the same career progression we’ll explore in class. Revisit the chapters on teamwork after you’ve led a project.

- **Read** · Check [UW Libraries](https://guides.lib.uw.edu/bothell/FAQ/ebooks) for [O’Reilly access](https://www.oreilly.com/library/view/the-software-engineers/9789083381831/) or [buy the ebook from the author](https://gergelyorosz.gumroad.com/l/engguidebook).
- **Listen** · [Spotify audiobook](https://open.spotify.com/show/3fZG88euBSGgWx9bpsnwJG). Availability and listening limits depend on your plan and location.

**Conversations with Gergely Orosz**

- [Gergely Orosz reflects on *The Software Engineer’s Guidebook*](https://www.youtube.com/watch?v=U3VM_0YcSL4), *Book Overflow* on YouTube.
- [Growing as a software engineer](https://podcasts.apple.com/il/podcast/growing-as-a-software-engineer-interview/id341623264?i=1000501135885), *The Changelog*.
- [Software engineering after code becomes cheap](https://www.youtube.com/watch?v=0NE89Nzfk20), *The Pragmatic Engineer*. Orosz interviews Satya Nadella about AI, verification, and the changing work of software engineers.

**Optional readings by topic**

| Topic | Reading |
| --- | --- |
| User interviews | Rob Fitzpatrick, *The Mom Test* |
| Engineering practices | Titus Winters, Tom Manshreck, and Hyrum Wright, [*Software Engineering at Google*](https://abseil.io/resources/swe-book/html/toc.html) (free) |
| Maintainable code | Robert C. Martin, *Clean Code* · [Free sample](https://ptgmedia.pearsoncmg.com/images/9780132350884/samplepages/9780132350884.pdf) |
| Reaching customers | Geoffrey A. Moore, *Crossing the Chasm* |
| Human-centered design | Don Norman, *The Design of Everyday Things* |
| Usability | Jon Yablonski, *Laws of UX* · [Companion site](https://lawsofux.com/) |
| Test-driven development | [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/) · The ideas also apply to Python and Java. |

### Computer and development tools

You’ll need a computer with internet access. We’ll start [Java and Git setup in Week 1](https://github.com/a-teaching-goose/UWB-CSS-360B-2027-Winter-Coursework/blob/main/assignments/one-week-startup/milestone-1-2027-01-07.md) and continue setup in Week 2. We’ll also use GitHub, Python, and AWS. I’ll share software and account requirements and details about AWS costs.

#### Recommended development environments

These options are free on macOS and Windows. You can use your own setup.

- **Java** · I recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) with JDK 21 for One-Week Startup. The standard download includes the free Community Edition features.
- **Python** · I use [PyCharm](https://www.jetbrains.com/pycharm/download/) in class. Its core features stay free after the Pro trial. Prefer [VS Code](https://code.visualstudio.com/download)? Follow [Microsoft’s Python setup guide](https://code.visualstudio.com/docs/python/python-tutorial).

## 6. Course policies

### Attendance

Attendance is optional and strongly encouraged. You’re responsible for everything covered in class, including material outside the readings. In-class activities and quizzes may count toward your grade.

### Responsible use of AI tools

**Congratulations. You’ve been promoted to management.**

Before you’ve even landed your first software job, you’re already managing a developer who works around the clock, knows dozens of programming languages, and occasionally delivers complete nonsense with remarkable confidence.

Good luck.

Like a manager, you define tasks, explain what success looks like, and review the work. Think of this as another level of abstraction. A compiler handles low-level instructions. With AI, you can describe what an entire function, class, or application should do.

> **The higher the level of abstraction, the more responsibility shifts toward specifying intent and evaluating results.**

**So, can I use AI in this class? How much?**

**As much as you can take responsibility for**, within each assignment’s rules. Understand what you submit, explain your decisions, and verify that your solution solves the problem.

> **You can delegate the work. You cannot delegate the responsibility.**

Briefly disclose how you used AI. **AI is prohibited on quizzes and exams.**

### Academic integrity and collaboration

- **Individual assignments.** Discuss the problem and help each other debug. Submit your own work. If you’re unsure what’s allowed, ask me.
- **Team assignments and final project.** Collaborate as directed and describe your own contributions accurately.
- **Quizzes and exams.** Work alone.
- **All coursework.** Credit other people’s ideas and work. Academic misconduct may be reported through the university process. See [UW Bothell’s academic integrity guidance](https://www.uwb.edu/stem/undergraduate/resources/policies-and-procedures).

### Classroom conduct

Bring your questions and perspectives. Respect classmates, use devices for class activities, and silence your phone. If you need to take a call, arrive late, or leave early, please do so quietly.

## 7. Accommodations and student support

### Disability accommodations

- **Already have accommodations?** Activate them through MyDRS and contact me to discuss how they apply in class.
- **Need accommodations?** Contact [Disability Resources for Students](https://www.uwb.edu/student-affairs/drs) at [uwbdrs@uw.edu](mailto:uwbdrs@uw.edu) or 425-352-5426.

### Religious accommodations

UW provides reasonable accommodation for absences or significant hardship due to faith, conscience, or organized religious activities. See the [UW religious accommodations policy](https://registrar.washington.edu/staff-faculty/religious-accommodations-policy/) and submit the request **during the first two weeks of the course**.

### Weather and emergency preparedness

For weather-related campus closures, check the [UW Bothell website](https://www.uwb.edu/) or call the campus information hotline at 425-352-3333. Class activities will be rescheduled as needed. Review the university’s [emergency preparedness resources](https://www.uwb.edu/safety/are-you-ready).

### Student support

Students of all backgrounds and experiences are welcome. If you’re a veteran transitioning to higher education, contact me for support.

For academic support, counseling, accessibility, safety, and additional resources, see [UW Bothell School of STEM undergraduate policies and resources](https://www.uwb.edu/stem/undergraduate/resources/policies-and-procedures).
