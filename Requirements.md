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

## Requirements specification

### Overview

### Assumptions, constraints, and dependencies
The word 'Affiliation' was mentioned in the brief. This is meant to be the company or group they work for. Its purpose in including it appears to be to stop reviewers reviewing applicants with the same affiliation, to prevent bias. It is assumed each user has only one affiliation.

Users have no way of being uniquely identified based on the provided information. We propose that... 

### Scope

### Functional requirements

### Non-functional requirements

### Development strategy

### Testing strategy

### Release strategy

### Maintenance strategy

### Models (diagrams)

### Research



