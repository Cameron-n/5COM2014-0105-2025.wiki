# Requirements

## Discovery

### Overview
Here, we document the results of the research into the needs of the client. This analyses and summarizes [the brief](https://herts.instructure.com/courses/126298/assignments/403843), and contains answers to questions gained through [the open forum](https://herts.instructure.com/courses/126298/discussion_topics/974280). The outcome is a first draft of the requirements.

### What is the task?

Our client is F@irView, a conference talk organizer. They need software that can:
1. Allow the submission of potential talks
2. Allow the review of potential talks
3. Allocate talks based on available time-slots and review scores

There are four identified users of the system:
1. Applicants
2. Reviewers
3. The conference manager
4. The system itself

The applicants need to be able to submit their talk ideas to the system. These are then sent to two reviewers each for evaluation, with identifying information removed. Talks are scored from 1 to 10 and feedback provided. Once reviews are done, the top scored talks are assigned to the available time-slots. Feedback is provided for each talk idea.

Applicants:
- Can register on the system
- Can submit talk descriptions of up to 250 words
- Must include a title
- Must include their name
- Must include their affiliation

Reviewers:
- Can register on the system
- Can submit a score
- Must submit feedback of up to 250 characters

Conference manager:
- Can login with access to all information
- Sets a fixed number of slots
- Sets a submission deadline

System:
- Has a fixed number of slots to assign
- Has a deadline for submission
- Can allocate potential talks to reviewers
- Can allocate talks to slots by average score (random on tie)
- Can send feedback reports to applicants (with feedback and outcome but not score)

### Testing
A preliminary testing plan will involve writing the code for each class/file, unit testing that class, then creating subsystem tests once a set of classes are complete.

### Expected output
- Software for F@irView for their conference talk
- Database with test data for software demonstration
- Test scripts for the software
- Video (5-7 mins) demonstrating the software

The purpose of the software is to allow F@irView to automate their talk submission and scheduling process.

## Requirements specification

### Assumptions, constraints, and dependencies
The word 'Affiliation' was mentioned in the brief. This is meant to be the company or group they work for. Its purpose in including it appears to be to stop reviewers reviewing applicants with the same affiliation, to prevent bias. It is assumed each user has only one affiliation.

Users have no way of being uniquely identified based on the provided information. We propose that...

It is mentioned that the 'expert reviewers' are 'registered'. However, it is also mentioned that 'all the other kinds of users can register themselves' (apart from the conference manager). Therefore, we assume that reviewers require a private code to register as a reviewer, supplied by the conference manager.

In the edge case that there are not enough applicants to require a ranking...

In the edge case that there are not enough reviewers who are unaffiliated...

Since we are creating the software end-to-end, there are few if any dependencies.

### Scope
Our goal is the creation of a software product for user registering, talk submission, review submission, and talk scheduling. We will include a basic GUI to assist in this.

Aside from some test data, we are not involved in the supply of data to the system. All data is user submitted.

We are not responsible for the hosting or ongoing maintenance of the software.

### Functional requirements
- A simple GUI
- A way for applicants to submit their talk information, title, name, and affiliation
- A way for reviewers to submit their review scores and feedback
- Automatic talk scheduling
- Automatic talk feedback creation
- Automatic assignment of talks to reviewers
- Automatic close of submissions on deadline
- User registration for applicants, reviewers, and the manager
- Manager ability to input number of slots and submission deadline

### Non-functional requirements
- Security and privacy via Applicant, Reviewer, and Manager account types. (And Admin?)
- Backups and high availability (may not be needed?)
- Good UI/UX design

### Development strategy
The team will use an Agile development strategy due to this being a popular and modern method of software development. Due to the small team size, modest scope, a short time-scale, more restrictive methods, such as Test Driven Development, may hinder the speed and flexibility of the project. Since the project is fairly straightforward, the team can work on different parts in parallel with minimal effort required to fix items should problems arise.

### Testing strategy
- ...

### Release strategy
- ... (might not do release strategy?)

### Maintenance strategy
- ... (might not do maintenance?)

### Models (diagrams)
Diagrams, using the Unified Modelling Language (UML) will be supplied at a high-level as use-case diagrams. Then, class diagrams will be created for the integration between the software classes. This will materialize in the design phase. An ERD will also be supplied for the database design.

### Research
Could do some research on existing systems?


