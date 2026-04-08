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
* The word 'Affiliation' was mentioned in the brief. This is meant to be the company or group they work for. Its purpose in including it appears to be to stop reviewers reviewing applicants with the same affiliation, to prevent bias. It is assumed each user has only one affiliation.

* Users have no way of being uniquely identified based on the provided information. We propose that each user has a unique id assigned when they sign up, and an email address is used as a unique username to sign in.

* It is mentioned that the 'expert reviewers' are 'registered'. However, it is also mentioned that 'all the other kinds of users can register themselves' (apart from the conference manager). Therefore, we assume that reviewers require a private code to register as a reviewer, supplied by the conference manager.

* In the edge case that there are not enough applicants to require a ranking, the process will close the applications but pause the review process. The conference manager can then manually continue the process onto the review round, or extend the deadline.

* In the edge case that there are not enough reviewers who are unaffiliated, the review process will stop and new reviewers will still be able to register. Once sufficient reviewers are registered, the process can be manually restarted by the conference manager.

* The deadline, and slots, can be defined up until the submission deadline, and end of reviews, respectively.

* Once the submissions close, no one can register.

* Since each applicant is proposing to do a talk, we assume they can only submit one talk. A newer talk will overwrite a previous talk. If an applicant needs to do multiple talks, they will have to create multiple user accounts. This is a limitation in the design for simplicity, but is a clear area that can be improved.

* A process will run at the scheduled cutoff date to close submissions. The review round, however, will end when all reviews have been submitted and thus will have no explicit date defined. A process will instead check periodically if all reviews have been completed.

* We assume the slots run consecutively, so no overlaps can happen. In this way, a start time and end time pair uniquely define a slot.

* Since we are creating the software end-to-end, there are few if any dependencies.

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
- Security and privacy via Applicant, Reviewer, and Manager account types.
- Good UI/UX design

### Development strategy
The team will use an Agile development strategy due to this being a popular and modern method of software development. Due to the small team size, modest scope, a short time-scale, more restrictive methods, such as Test Driven Development, may hinder the speed and flexibility of the project. Since the project is fairly straightforward, the team can work on different parts in parallel with minimal effort required to fix items should problems arise.

### Testing strategy
Code will be divided into classes and files. Each class or file (likely equivalent) will be unit tested. These will also function as regression tests as the software develops. The software will be hosted of GitHub and thus GitHub actions will be used to run the tests on each commit. Once the system, or a subsystem, has been created, a more broad range of tests aligning with the requirements will be run to make sure the classes interact together to provide the expected results. Since we are creating the software from scratch, the unit testing will be 'white box'. Since the overall system needs to align with the requirements, the system tests will be closer to 'black box' testing, though direct GUI testing will be out-of-scope. User acceptance testing is also out-of-scope.

### Release strategy
- A final version of the software will be released 'as-is'. It will be built in Java and thus capable of running on Windows, Mac, and Linux. An executable '.jar' file will be supplied in a folder structure suitable for adding custom data. Example data will be bundled, along with simple instructions. As mentioned, hosting is out-of-scope.

### Maintenance strategy
- Due to the software being provided 'as-is', there is long-term support or maintenance involved.

### Models (diagrams)
Diagrams, using the Unified Modelling Language (UML) will be supplied at a high-level as use-case diagrams. Then, class diagrams will be created for the integration between the software classes. This will materialize in the design phase. An ERD will also be supplied for the database design.

### Research
```diff
- Could do some research on existing systems???
```


