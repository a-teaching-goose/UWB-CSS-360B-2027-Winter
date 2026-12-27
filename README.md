# CSS 360 B: Software Engineering (Winter 2027)
**University of Washington Bothell | Winter 2027 | 5 credits**
> **This syllabus is a work in progress until our first lecture on January 5.** If you spot an issue or have a question or comment, please [email the teacher at pengdu@uw.edu](mailto:pengdu@uw.edu) or [join our class Discord](https://discord.gg/QjMmZ3W2R8) to discuss.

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

Turns out, writing code is only part of the job. Someone still has to figure out what’s worth building, make sense of messy requirements, work through disagreements, and live with decisions made six months ago (possibly their own). You’ll practice all of that as you build the skills, judgment, and confidence to **engineer software in a world where writing code is no longer enough.**

## Quick reference

**[Weekly schedule](#tentative-schedule)** · **[Midterm on February 4 and final on March 18](#midterm-and-final-exams)** (final time subject to confirmation) · **[Grade distribution](#grade-distribution)**

| Section | Jump to |
| --- | --- |
| **[AI can code. Now what?](#ai-can-code-now-what)** | What makes my skills valuable when AI can write code? |
| **[1. Course information](#1-course-information)** | [Instructor and contact information](#instructor-and-contact-information) · [Prerequisites](#prerequisites) · [Class communication](#class-communication) |
| **[2. Course overview](#2-course-overview)** | [Why learn software engineering?](#why-learn-software-engineering) · [What is software engineering?](#what-is-software-engineering) ([UW Bothell](#uw-bothells-perspective), [Google](#googles-perspective), [Gergely Orosz](#gergely-oroszs-perspective), [*The Mythical Man-Month*](#the-mythical-man-month-perspective), [Our perspective](#our-perspective-at-css-360-b)) · [Course learning objectives](#course-learning-objectives) · [How this course is structured](#how-this-course-is-structured) · [What to expect in class](#what-to-expect-in-class) |
| **[3. Course schedule](#3-course-schedule)** | [Tentative schedule](#tentative-schedule) |
| **[4. Coursework and grading](#4-coursework-and-grading)** | [Grade distribution](#grade-distribution) · [Lectures](#lectures) · [Assignments](#assignments) · [Quizzes](#quizzes) · [Midterm and final exams](#midterm-and-final-exams) · [Final team project](#final-team-project) · [Grading rubric](#grading-rubric) |
| **[5. Course materials and tools](#5-course-materials-and-tools)** | [Textbooks and readings](#textbooks-and-readings) · [Computer and development tools](#computer-and-development-tools) · [Recommended development environments](#recommended-development-environments) |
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

In a typical programming assignment, someone has already defined the problem, written the requirements, set the deadline, and decided how to grade your work.

In industry, figuring out all four might be your job.

> “In a world where code generation has become cheap, what has become hard is verification.”  
> **Satya Nadella**, Microsoft CEO, on [“Software engineering after code becomes cheap”](https://www.youtube.com/watch?v=0NE89Nzfk20&t=770s), *The Pragmatic Engineer* podcast.

AI can help you build a solution faster. You’re still responsible for deciding whether you’re solving the right problem, whether the solution works, and whether your team can afford to maintain it.

**That’s where engineering judgment comes in.**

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

For Gergely Orosz, author of [*The Software Engineer’s Guidebook*](#textbooks-and-readings), the work begins with understanding a problem and gathering requirements. It continues as teams weigh alternatives, ship a solution, and adapt it as needs change.

</details>

#### *The Mythical Man-Month* perspective

<details>
<summary>Essential and accidental complexity</summary>

In [“The Tar Pit”](https://www.oreilly.com/library/view/mythical-man-month-the/0201835959/ch01.xhtml), the opening chapter of *The Mythical Man-Month*, Frederick Brooks asks what it takes to turn a program that works for its author into software that other people can use, maintain, and integrate into a larger system. If O’Reilly asks you to sign in, try [Brown’s chapter PDF](https://cs.brown.edu/courses/cs190/2008/documents/mmm/chapter1.pdf).

In his essay [“No Silver Bullet”](https://courses.cs.duke.edu/compsci408s/spring13/readings/no_silver_bullet.pdf), Brooks distinguishes between **essential complexity**, which comes from the problem itself, and **accidental complexity**, which comes from how we build the solution. Suppose you’re building a course registration system. AI can help you write the code for a waitlist. But who gets the next open seat when one student joined the list first and another needs the course to graduate? As an engineer, you need to uncover that conflict, work with the people responsible for the policy, and verify that the system applies it correctly.

</details>

#### Our perspective at CSS 360 B

<details>
<summary>Five questions to ask about a product</summary>

“How do we build it?” is one question. Here are five more we’ll ask throughout the quarter.

**Is this worth building?**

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

</details>

### Course learning objectives

By the end of this course, you should be able to:

- **Define a problem.** Interview users, gather requirements, and determine what belongs in a minimum viable product (MVP).
- **Design a solution.** Evaluate alternatives, make trade-offs, and create mockups and prototypes.
- **Deliver as a team.** Plan and manage work, collaborate through GitHub, review code, and resolve disagreements.
- **Evaluate quality.** Write maintainable code, design automated tests, and assess whether a solution meets its requirements and users’ needs.
- **Operate and evolve software.** Account for security, performance, deployment, monitoring, and recovery from failures.
- **Communicate engineering decisions.** Explain and defend your choices to technical and nontechnical audiences.
- **Take ownership.** Identify risks, communicate problems, follow through on commitments, and take responsibility for the results of your work.

> **Possible side effects of taking CSS 360**
>
> - You can no longer use an app or website without mentally reviewing what works, what doesn’t, and what you would have done differently.
> - You submit a form, get “Invalid input,” and immediately take it personally. *Which input? You clearly know. Tell me.*
> - You become surprisingly opinionated about font sizes, color contrast, spacing, and layout. That button is three pixels too far to the left.
> - You encounter a terrible UI on Amazon or Facebook and wonder how a company with thousands of engineers managed to ship this.
> - You start suspecting you’re in the losing group of somebody’s A/B test.
> - You enter February 29 into every date picker you meet, just to see what happens.
> - You start timing slow apps. Sometimes you open the developer tools halfway through ordering lunch.
> - You hear “It’s a tiny change” and immediately wonder how many other things might break.
> - You catch yourself asking what problem a feature solves before volunteering to build it.
> - You read a piece of code, wonder who on earth wrote it, and check the Git history. It was you.
> - You develop a newfound appreciation for software that quietly does exactly what you expect it to do.
> - You get to the end of this list and think, “How could I make this easier to read?”

### How this course is structured

The hard truth is that most of us don’t really care about software engineering best practices until we’ve “touched the hot stove” ourselves. That’s why we’ll start with the **One-Week Startup Tour**. You’ll tackle a customer’s problem on a tight deadline, then look back at the choices your team made.

Over the quarter, we’ll trace how responsibilities change from Software Engineer I to Software Engineer II, Senior Software Engineer, and Tech Lead. You’ll practice full-stack development and consider how project managers and product managers approach the same problems.

Here’s how the work changes as you take on more responsibility.

- First, someone tells you what to build and how to build it.
- Then, someone tells you what to build, and you figure out how.
- Then, someone tells you the problem, and you figure out what to build.
- Eventually, you’re expected to figure out which problems are worth solving in the first place.

You’ll follow this progression in class, on assignments, and in your final team project. My hope is that when a familiar problem comes up on the job, you’ll think, **“I got this. I’ve seen it.”**

### What to expect in class

You’ll spend much of class building software solutions to real-world problems and reviewing your decisions. Most topics follow the same four steps.

1. **Lecture.** I’ll introduce the ideas and techniques you’ll try that day.
2. **Project.** You’ll apply them to a small project and make trade-offs along the way.
3. **Review.** What surprised you? Compare approaches with classmates and decide what you’d do differently next time.
4. **Reading.** I’ll suggest optional readings so you can compare experienced engineers’ advice with what you just tried.

Learning the tools is often the easy part. The real challenge is deciding when and how to use them, understanding the trade-offs, and making decisions that serve a project throughout its lifetime, often with incomplete information.

## 3. Course schedule

### Tentative schedule

| Week | Dates | Topics | Exams and project dates |
|---|---|---|---|
| 1 | Jan 5, 7 | Course overview, One-Week Startup Tour, and process modeling | |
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
| Assignments | 30% |
| Final team project | 20% |
| Final exam | 20% |
| Midterm exam | 15% |
| Quizzes | 10% |
| Class participation and small assignments | 5% |
| **Total** | **100%** |

I’ll share assignment policies, project requirements, milestones, and grading criteria as the quarter progresses.

### Lectures

I’ll do my best to record each lecture on Zoom. Recordings are usually available within two hours after class, but I can’t guarantee a recording or a posting time.

### Assignments

Assignments cover topics such as code review, security, performance, UI/UX, and monitoring. You’ll find instructions and rubrics in the [private assignments repository](https://github.com/a-teaching-goose/UWB-CSS-360B-2027-Winter-Assignments). Sign in with the GitHub account you use for class. Check Canvas for deadlines and submission details. Late work carries a point penalty. Details will follow.

### Quizzes

Quizzes account for a provisional **10%** of the course grade.

### Midterm and final exams

Both exams are **in person and closed book**.

- **Midterm:** Thursday, February 4. One hour, covering material taught through the midterm.
- **Final exam:** Thursday, March 18. Two hours, covering the entire quarter. The expected time is 8:00–10:00 p.m. Pacific, subject to confirmation.

### Final team project

> **Think it. Build it. Ship it.**

From the **February 18** kickoff to the **March 11** presentations, your team will bring together user discovery, design, implementation, testing, and delivery.

### Grading rubric

The provisional percentage-to-grade conversion is shown below. For example, 95% corresponds to 4.0 and 75% corresponds to 2.0.

![Provisional percentage-to-grade conversion table](https://github.com/user-attachments/assets/01a666dc-b2aa-4c5e-ba1b-f432ebce6668)

UW Bothell uses numerical grades from 4.0 to 0.7, plus 0.0. See the [undergraduate grading scale](https://www.uwb.edu/catalog/grades) for the corresponding letter grades.

**Possible exam adjustment.** If an exam proves harder than intended, I may adjust scores or grading thresholds after reviewing the results. I’ll explain any adjustment and how I calculated it.

Additional exam rules and the final grading rubric will be announced.

## 5. Course materials and tools

### Textbooks and readings

**Main textbook (optional)** Gergely Orosz, [*The Software Engineer’s Guidebook*](https://www.engguidebook.com/).

I strongly recommend reading or listening to the entire book. It follows a career progression similar to ours and offers practical advice on working with teammates, delivering software, and taking on greater responsibility. It’s also a book worth revisiting as your career progresses.

You can check [UW Libraries](https://guides.lib.uw.edu/bothell/FAQ/ebooks) for online access to the [O’Reilly edition](https://www.oreilly.com/library/view/the-software-engineers/9789083381831/), or purchase the ebook from the [author](https://gergelyorosz.gumroad.com/l/engguidebook). The audiobook is also available on [Spotify](https://open.spotify.com/show/3fZG88euBSGgWx9bpsnwJG); availability and listening allowances depend on your plan and location.

**Conversations with Gergely Orosz:**

- [Gergely Orosz reflects on *The Software Engineer’s Guidebook*](https://www.youtube.com/watch?v=U3VM_0YcSL4), *Book Overflow* on YouTube.
- [Growing as a software engineer](https://podcasts.apple.com/il/podcast/growing-as-a-software-engineer-interview/id341623264?i=1000501135885), *The Changelog*.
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

You’ll need a computer and an internet connection. We’ll use **Python, Java, Git, GitHub, and AWS** and set up your development environment in Week 2.

I’ll share details about required software, accounts, and AWS costs.

#### Recommended development environments

These tools are free to use on **macOS and Windows**. If you already have a setup you like, feel free to use it.

- I recommend using **Java** in [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) with JDK 21 for the One-Week Startup database. The free Community Edition features are now part of the standard download.
- For **Python**, I use [PyCharm](https://www.jetbrains.com/pycharm/download/) in class. You can keep using its core features for free after the Pro trial ends. If you prefer [VS Code](https://code.visualstudio.com/download), follow [Microsoft’s Python setup guide](https://code.visualstudio.com/docs/python/python-tutorial) to install Python and the Python extension.

## 6. Course policies

### Attendance

Class attendance is not mandatory, but it is strongly recommended. You are responsible for learning the material covered in class, including material not found in the readings. In-class activities and quizzes may be part of the coursework.

### Responsible use of AI tools

**Can I use AI? How much?**

Yes, on assignments unless the instructions say otherwise. **Use as much AI as you can take responsibility for.** Do not use AI on quizzes, exams, or other assessments that prohibit it.

Think of AI-assisted coding as another level of abstraction. When you write Java or C++, you leave the low-level instructions to a compiler. With AI, you can describe what a function, a class, or even an entire application should do. AI can also make assumptions you never intended, especially when you leave details out.

> **The higher the level of abstraction, the more responsibility shifts toward specifying intent and evaluating results.**

**Congratulations. You’ve been promoted to management.**

Somehow, before you’ve even landed your first software job, you’re already managing a developer who works around the clock, knows dozens of programming languages, and occasionally delivers complete nonsense with remarkable confidence.

Good luck.

You’ll need to break the work into manageable tasks, explain the constraints, and decide what counts as done. That’s where your technical judgment comes in. When your developer says “All tests passed,” can you tell whether the tests covered what the user actually needed?

Whether AI helped you debug one line or wrote most of the implementation, be ready to answer these questions.

- What problem are you solving, and for whom?
- Why did you choose this approach? What trade-offs did you make?
- How did you verify that it works and meets the user’s needs?
- Where might it fail, and how would you fix or improve it?

Review and understand everything you submit. **If you used AI, include a brief note describing how you used it.** If you’re unsure how to use a tool or interpret its output, ask in class or during office hours.

> **You can delegate the work. You cannot delegate the responsibility.**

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
