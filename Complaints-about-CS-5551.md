## What is the purpose of a college class?

In college, adults are taking classes to gain a foundation in a specific area, such as Computer Science. Undergrad classes especially are meant to introduce students to brand-new topics and guide them throughout the learning process. Grad level classes may be designed with the expectation that the student already knows *how to learn* and has knowledge of the *fundamental principles of computer science*, but the purpose is also to further build upon the students' foundational knowledge to build deeper understanding in a given field.

Gradschool is expected to be more challenging and rigorous, definitely. However, I myself believe that a course and its content can be *challenging* and *rigorous* without adding undue burden on the student via class policies.

## My Teaching Ethos

### What are classes for?

I believe that classes, no matter the level, exist to instruct the student. I have seen many instructors act as if the point of a college class is for the student to *prove what they already know*, but I disagree with this. The student enrolls at a college, and pays for classes, to gain instruction. Otherwise, why would a student not stay at home and study at their own leisure?

### What is my role as a teacher?

The teacher's purpose is to provide resources, guidance, and learning experiences. Teaching does not necessarily mean handing out all the correct answers to a problem, but instead to build a framework for a student to begin teaching themselves and mastering the topics on their own. It is akin to the instructor building a playground, and the students being free to play and explore on that playground, but the ground is specifically architectured to help the student climb to heights they may not be able to achieve independently.

### How do I build my courses?

When I am designing a course, I understand that many of my students work. Especially at the community college level, but also in particular for UMKC (being a campus in a city), I understand that many students are "non-traditional", who may work office jobs, or full-time otherwise. Even if a student is a full-time student working part-time, or even a part-time student with no other urgent responsibilities, I respect the student's right to a balance between their personal life, school, work, and any other commitments they find important. I do not go into designing a course with the idea that my students should be *overworked for the sake of overwork*. Actually, I try my best to build my framework in a way that is helpful for the student to go at their own pace (within some basic schedule required by the course), that gives them freedom to also focus on other classes and responsibilities. I understand that my class is not the only class they are taking (and even if it is, the purpose of my class is not to be an all-engrossing burden on one's life.)

I like to build my courses with a regular rhythm that does not change throughout the semester, so that students can always predict how their week will go. I do not like surprising my students. A week in a course usually goes like this:

* Class day 1, I lecture on Topic A for 15 minutes. Then, the students do work in class (in class labs) for the remaining class period.
* Class day 2, I lecture on Topic B for 15 minutes. Then, the students do work in class (in class labs) for the remaining class period.
* In class labs are due on Fridays the week the topics are introduced.
* Online quizzes for the course, based on textbook reading or lecture slides, are due the Monday following the week introduced.
* Homework assignments are due the Friday the *week after* the topics are introduced.

Each item has its own purpose, and has its own difficulty level.

* **Lectures**: Introduce a topic and explain all the [foundational detals](http://edu.moosader.com/cs250-data-structures/course-content/presentations/Linked%20Lists.pdf).
* **In-class Labs**: Provide simple programming assignments with [straightforward instructions](http://edu.moosader.com/cs250-data-structures/course-content/labs/lab3-testing.html) (sometimes step-by-step, depending on course level) so that students get hands-on knowledge with the topic, cementing what was covered in the lecture.
* **Homework Assignments**: These take-home assignments require more time for problem solving and design, but also include a specification of exactly what is expected. Additionally, for foundational classes like C++ Programming and Data Structures, I often also include unit tests for students to self-assess.
* **Exams**: These exams are based on theory (foundational knowledge of how things work), terminology (being able to communicate that knowledge), and some coding (ability to turn the understanding of the theory into code.) I always let students know my expectations on the exams ahead of time, so that they do not feel like all the topics are chosen at random.

I also like to provide my students with multiple resources for learning what they need to know. The courses often include a textbook, but also my detailed [teaching slides](http://edu.moosader.com/cs250-data-structures/viewbyassignment.html) (sometimes [video lectures](http://edu.moosader.com/cs200.html), recorded and edited to be concise and accessible), and links to external webpage resources.

Finally, I find that it is also important to be organized. Disorganization causes students to miss assignments or information that they need, leads to frustration with the course, and also causes students to disengage. If you feel like how well you do in a course is somewhat *random*, it is easy to lose personal investment with the class.

I make sure to have a easy-to-follow [class website](http://edu.moosader.com/cs250-data-structures/weekbyweek.html) where they can find the class lectures, assignments, and other resources quickly and easily - all in one place. I find it easiest to maintain an external webpage, and have Canvas (the LMS) available for students to submit their assignments. Everything they need access to is on the external webpage, and everything they submit goes in one place.

### Obligatory "Bloom's Taxonomy" diagram

![Bloom's Taxonomy](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/bloom-taxonomy.jpg?raw=true)

<sub>Diagram from <a href="https://cft.vanderbilt.edu/guides-sub-pages/blooms-taxonomy/">https://cft.vanderbilt.edu/guides-sub-pages/blooms-taxonomy/</a></sub>

-----

## My complaints with CS 5551

My immediate reaction to this course is, *"This is the antithesis of everything I consider to be a good course"*. That may seem a bit dramatic, and it is definitely coming from a place of frustration. I am also quite picky with course design, just as I am with software design. After having experience building software from the ground up and working with great UX designers, any time I encounter a poorly designed user experience, it is like nails on a chalkboard.

I understand that, "this is not how *I* would do it" is not a good enough argument for anything. This is why I'm funneling this frustration into writing about why I dislike this class, why I think it is not achieving the goal of instructing students in Software Engineering topics, and why it is actually teaching poor programming practices.

### The Course Catalog

The [UMKC Course Catalog entry for CS 5551](https://catalog.umkc.edu/colleges-schools/computing-engineering-school-of/#courseinventory) is as follows:

> Current concepts in software architecture and design, comparative analysis for design, object-oriented software design, software quality criteria for evaluation of software design. Introduction to metrics, project management and managerial ethics.

From this, the goals for this class are:

* Teach about software architecture
* Teach about the design of software systems
* Teach about analyzing designs
* Teach about object-oriented design
* Teach about software quality and evaluating that quality
* Teach about software metrics
* Teach about project management
* Teach about ethical management of a software team

I feel that there are several core aspects that weaken the effectiveness of this class, which I will be going into. First, course policies present an undue burden on the students and not respecting students as human individuals with other responsibilities. Second, the presentation of course contents causes confusion, as the course information is fragmented across multiple areas and do not provide students with a clear picture of the course, the schedule, and what is expected. Third, the instruction of the topics in this class do not guide the students in building a strong foundation in the topics new to them. No resources are provided for them to self-learn appropriately, and what fragments of resources *are* provided only encourage students to build kludged-together pieces of code that are neither not maintainable nor good programming practice. Finally, assessment of students is unclear and murky, leaving students with a sense that they're being given "magic numbers" in the form of points, without any rhyme or reason as to how these numbers correlate with their work.

### 1. Course Policies create an Undue burden

UMKC is a special campus. It is in the heart of Kansas City, Missouri, and advertises this fact - *College Town. City Life.* Being a commuter college, UMKC is uniquely positioned to be most accessible university for non-traditional students: Adults with work and other responsibilities, who wish to continue their schooling in order to further - or change - their career.

It is important for instructors at UMKC to acknowledge and respect this aspect of their students' lives. I would personally argue that even a full-time student without much responsibility also deserves to have instructors respect their time and not take it for granted.

A class can be challenging and rigorous, while still making the course policies equitable to the students. A class that accommodates students isn't *babying* students, or making the course *less rigorous*. The act of being in college, in and of itself, should not be the challenging part - it is the content, the area of expertise we have jumped into. The work we must put forth, with the *guidance* of the instructor, to build the scaffolding of our understanding.

With that all said, in CS 5551 I believe an undue burden is put upon students with the restrictive assignment schedule. This is a 3 credit hour class, meeting twice a week for an hour and fifteen minutes each session. This implies a certain amount of rigor in the class, which I feel is overshot by the way the class is actually structured. 

#### ICPs (In Class Projects)

Weekly ICPs are made available on Mondays and due by Fridays, though they are expected to be done "in class" on Thursdays, along with a tutorial presented by the TAs.

The scope of the ICPs vary. Usually, the student is expected to implement only a few features, but the complexity of these features is what causes issues. Often, if a student does not have prior experience with the platform or the APIs being taught, the time it takes to implement the program will be more than the allotted class time (one hour and fifteen minutes, minus about thirty minutes of tutorial.)

Students who have no prior experience with the topic at hand will need the tutorial and TA help to even begin the assignment, and by that time they have such a short amount of time to complete it.

Additionally, many students who come to UMKC are working adults. Many of us work during the week (Monday through Friday), and do not have a full Friday available to dedicate to finishing up these weekly assignments.

Disallowing the use of the weekend - or even just Saturday - causes students to have to sacrifice time to sleep, cook and eat healthy, exercise, spend time with families, or even deal with their work responsibilities in a timely manner because of this constraint. The lack of balance in life creates frustration and anger, decreases health and happiness, and makes the student overall less effective. Lack of sleep has consequences on ones' cognitive abilities, not to mention their inter-personal communication skills (i.e., being irritable doesn't help the team dynamic.)

The scheduling of weekly ICPs causes a burden on students that *does not need to be there.* With only a small change to the structure of the course, students would be allowed to get their work done in a more reasonable time.

#### Overloading of work

In the class, there are multiple assignment types, each with their own length of time to work on and due dates. This includes the In Class Projects, but also Labs, Journal reading, presentations, and responses, the semester Project, Exams, and even a non-optional Hackathon.

In my experience so far in this class, the workload is so great that my team and I have barely had time to work on the coding of our own project - we end up getting bogged down in teaching ourselves what we need to know in order to complete the ICPs and Labs. Additionally, these ICPs' and Labs' topics appear to be only tangentially related to the semester project we are to be working on, and divert attention away from time we could be using to learn about the APIs we need and platforms we must learn. Because of this, it feels like these assignments mostly exist for the sake of making students work on *something*, rather than having a specific purpose in the grand scheme of the class.

Back in 2013, I taught CS 490 WD (Special Topics: Web Development) at UMKC. Per the course catalog, this class was to include teaching over HTML, CSS, MySQL, PHP, and JS. That is a lot for one semester. I achieved this by segmenting the course into parts - HTML first, then CSS, then PHP, then MySQL, and so on. This is similar to our CS 5551 class. Also similarly, I had students work in groups to build up a website throughout the semester. However, I also made sure students understood that the first iteration would be based around creating pages, second iteration over styling, third over back-end development, and fourth over database (with JavaScript being optional at the time). The labs in class during this time were structured so as to help the students build a *foundation* in each topic, learning a bit at a time, but building a strong understanding of the material. The homework itself was geared around helping the students build up their own semester projects over time, rather than diverting attention away from it.

As it is, I feel like the assignments in CS 5551 are a scatter-plot of topics that may or may not come in handy (e.g., we are definitely not going to use VR in our project, but it is covered in this week's tutorial), rather than a set of assignments building us up one step at a time, with a particular focus (to learn the MEAN stack).

![Two images. On the left, is a representation of assignments as different shapes of different sizes in different locations. "Disorganized assignments". On the right, brick-shaped assignments building upward to a pyramid. "Goal-oriented assignments"](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/assignments.png?raw=true)

### 2. Course Presentation causes Confusion and Frustration

No LMS (learning management system) is perfect. Most aren't even very *good*. I am **not** a fan of Canvas. Many teachers opt to build external webpages to host their course content on, because it is so much easier to build some HTML than deal with the poor UX experience that is Canvas - or Blackboard, or D2L.

Accessibility to course content and having a single, organized place for all the data was clearly the goal with the CS 5551 Google Spreadsheet document, shared with all the students. However...

![The CS 5551 spreadsheet](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/cs5551-document.png?raw=true)

... Good UX is not how I would describe it.

#### What's due?

My first complaint about this Google Doc is that the calendar on the *Schedule* page does not list all the due dates for assignments. It lists Lab due dates and Project dates, but if I were to refer to it as a student - and I do - it does not tell me what I need to look out for.

Additional information on what is due is scattered on the Tutorial-Lab tab and the Lecture-ProblemSets tab and the JournalClub tab. Thank goodness for my team, because I would have missed some of these otherwise.

There is not a singular location I can go to, to find out what I need to be aware of for the week. This causes frustration, anxiety, and uncertainty in a student, who is always paranoid that they're *missing something important*. What if they miss an assignment? Even with my day planner I carry around, and my Google Calendar to store important dates, I am not flawless at planning - and obfuscation of important class dates only makes this more difficult.

Something like a nice week-by-week breakdown view would have been appreciated:

![Week-by-week breakdown of one of my courses](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/cs250-calendar.png?raw=true)

#### My serial number is...

I understand that, in a course of 60+ students, it can be hard to take attendance and keep track of projects. Especially when they're uploading assignments via Google Forms, rather than the dedicated Learning Management System.

However, assigning each of us three numbers: Our personal student number (I'm 46), our team number (I'm 5), and our sub-team number (I'm 5-2, the second subgroup of team 5), is dehumanizing. I'm not Rachel. I'm 46. Learning my name does not matter. ```Beep beep boop boop boop.```

The idea of counting up from 1 to 63 to take attendance is nice - it certainly does speed up the attendance process - though I would argue against even taking attendance in the first place. (The students are adults, they're responsible for taking advantage of the resources they need, including class. -- But that's just my personal teaching ethos.)

For the rest of it, it feels like we're just a cog in the machine. We don't matter.

#### Where does this go?

An additional complexity added by having the separate Google Doc as well as Canvas is multiple places to upload assignments. Some assignments (Labs, Project docs) must be submitted both in Canvas as well as a Google Form. ICPs need only be submitted via the Google Form, but not Canvas.

Why the disconnect? And what happens if I turn it in on one place, but forget to in another place? Why require the students to duplicate this work?

As somebody who has used Canvas as a teacher, I **know** its grading system is not great. But it workable. And it has a system in place for allowing access to certain assignments to certain people (teachers, TAs, etc.), and a centralized system for grades to be posted and assignment progress to be tracked. 

There is no reason to duplicate the work (and the mental work required to *remember* to do this) in this manner. Host the course content on the external page, have students submit their work on the LMS.

![A screenshot of the Google Form to submit an assignment in](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/tutorail.png?raw=true)

#### Read only

This Google Doc is also read-only - which I understand. The problem I have with this is that Google Docs **does not allow copy-pasting** out of the document. If I want to email a TA or a classmate, or even copy the schedule off the schedule page (which I tried to do, but could not, so I [typed it all out in frustration](https://github.com/rjmfff/Rachels-CS-5551-repo/blob/master/README.md)).

If this were a simple webpage, this wouldn't be a problem.

Of course, student emails shouldn't just be thrown up on a public website - but hey, there's Canvas for that.

### 3. Course Instruction encourages Poor Programming Practices

As highlighted earlier, the assignments in this class feel more like random assignments pulled from the ether to give students work to do, rather than created to build a scaffolding for students to learn from and build off of.

Additionally, each ICP topic is covered for around 3 weeks, changing so quickly as to potentially give students *whiplash*.

![The current format of the class lessons](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/lessonslayout.png?raw=true)

#### Teaching myself

While being able to teach oneself is a desirable skill to have, the purpose of taking a class is to learn. The class does not need to be completely hand-holding of the students, but there is a severe lack of instruction when it comes to the technical aspects of this course, especially considering the *requirements* of the semester project.

I have a background in web and mobile development, though none with the MEAN stack. Not all students in this class will have the same background, and are possibly starting from scratch with regards to web development or mobile development, and the course content does not do a suitable job teaching them the new topics and guiding them to complete assignments.

I often find myself teaching my classmates after I take the time to teach myself. Even then, for new topics, I only teach myself the bare minimum of what I need to finish the assignment, rather than giving myself the time to build a solid foundation on the new topics. This is due to the time constraints.

What do we need to solve this? Either we need tutorials that lay things out more clearly - *Foundation, foundation, foundation* - or we need adequate time and resources to teach ourselves. Adequate resources means books, lessons, something beyond just a bit of sample code.


#### Do the bare minimum

Due to the nature of changing topics so quickly, it hardly lends itself to students actually building a solid foundation in the technology. Beyond the lack of time, **resources** are not provided for students to properly learn the topics. Two or three bits of example code are given, but from there no learning resources are provided - books, online tutorials, etc. 

One cannot learn a topic *well* just by doing Google searches, finding Stack Overflow solutions, and copying-and-pasting code to complete assignments. And that is *exactly* what we are doing.

Because of the lack of time given to a topic, the rigid due dates (again, ICPs are due on Fridays), and lack of resources provided, this encourages students to **learn wrong.** The system encourages us to build the bare minimum to get by, without understanding why we are doing what we are doing. And the industry does not need copy-paste wizards - it needs people who understand design, the structure, the underlying way the frameworks work, so that they can make the best decision for their problem domain.

We are building fragmented knowledge without a foundation, leaving us with a misshapen, gnarled understanding of the MEAN stack.

#### I don't need that

Some of these labs and in class projects feel like work for the sake of work. It is good to learn about how APIs work and how to implement them, but when an assignment covers using VR with the Android platform, it feels like something I need to **waste my time on**, rather than focusing on building our semester project - and all the design, research, coding, and reading of documentation that goes into that.

Every assignment is a new API that we use for one assignment only. That means getting new API keys, reading new documentation, building a new application, debugging new code. Why is there so much duplication of work? Is this a class on learning every current API available, or a class on *software engineering*?

I would prefer to have Thursdays as free-work-days in class, where we can work on our projects and ask questions to the TAs as they come up. This would give us time to work on our projects and learn the tools we need, but also have access to help if we have questions.

### 4. Topics covered in the course is out of scope of the topic

The point that class topics are not covered well is almost moot entirely because when it comes down to it, the topics covered in this course are **outside of the scope of the topic of Software Engineering**. Software Engineering is about the process of building software from the ground-up: working with a team and possibly a client on design, management, development, and testing. In general, this sort of course should be *language-agnostic*. 

This course feels more like a rushed programming course, poorly planned, implemented, and taught, than a course on software engineering. This also builds frustration at the amount of time students must invest in topics that are not actually related to what we had hoped to learn from this course.

### 5. Magic Numbers do not reflect Student Achievement

Finally, assessment. On our ICPs, we get some numerical score, going up to 100. Meeting the assignment requirements (per the spec, not per what is verbally stated in Thursday's tutorials) will maybe net you a 96 or 97 point score, without further commentary on why you lost a few points.

Asked in class, one TA said it was for additional styling. The document doesn't say to change the styling.

So many graded assignments I've received throughout my college career has had magic numbers - numbers that are just numbers, that don't really describe how or why I got it. No grading breakdown, no schema, nothing.

When I give exams, I give the students this:

![Math test grading schema](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/gradeschema.png?raw=true)

When I give projects, I give the students this:

![Programming assignment grading schema](https://github.com/rjmfff/CS5551_Student46_ICP/blob/master/images/gradingschema2.png?raw=true)

As students do their assignments, they understand how certain questions or features are weighted, and they understand the thresholds of how to get full credit, and what each bit of partial credit means.

Beyond getting rid of some of the guesswork as to what their grade means, this also helps *me*, as an instructor, reduce inconsistencies between grades between students. I know what it means to get full credit, or three-quarters credit, or half-credit on a given question, and I am less likely to give some students a higher score than others for the same work.

-----

## What I hope to gain from writing this

I'm not good at writing closings to things. 

I mostly am venting - I am extremely frustrated with the pointless stress this class places on my shoulders; stress that does not have to be there. It's arbitrary. A course is a system, and the system does not have to be unfair.

I do not think anyone involved in the class is purposely creating a course to be unfair to students, or purposely being lazy, or purposely being malicious. I don't think the creator of this course is sitting behind the scenes thinking, "This course must be hard for the sake of being hard! I will make the assignment deadlines short because life is suffering and suffering is life! Bwahahahaha!"

I want the class to be better. I want every class to be great. I want instructors to build purposeful and meaningful courses that achieve a goal. And I know doing this is a lot of work; this is part of why I'm so busy this semester myself.

I am not getting the things out of this class that I had hoped to. I want to learn the MEAN stack, but I am not learning the MEAN stack effectively. I do not have time to properly teach myself the MEAN stack. I want to learn about the items listed in the course catalog: project management, software metrics, code quality, testing, design, managing a team. But the resources presented in this class are only high-level and brief.

Further, I am being burdened, beyond what I think is reasonable, by class policies. I want to live a life in balance, where I can meet the responsibilities of my own jobs, get my class work done, find time to volunteer to make the Kansas City metro a better place, spend time with my husband, taking care of my health, and yes - even play video games here and there. As it is, this course has inflated to be a daily burden on me, and one that I cannot get ahead of, since the access to assignments are only made the week-of.

I want to grow and learn.

I don't feel like I'm learning much here.