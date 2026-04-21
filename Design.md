### Class Diagram

<img width="443" height="331" alt="f@irviewclassdiagram" src="https://github.com/user-attachments/assets/4cd13c4b-3185-41ea-a69c-9ae9bdf600a9" />

### Use Case

<img width="599" height="533" alt="usecasef@irview" src="https://github.com/user-attachments/assets/9bdcb8cf-f1fd-4398-95d3-d137c3455a38" />

The use case diagram represents how the different users interact with the Fairview system. It identifies the 3 main user roles: Conference Manager, Applicant, Reviewer and shows the actions each user can perform.

Applicant can register and submit talk proposal, including titles descriptions and affiliations. Reviewers can access assigned talks and submit reviews, providing a score and written feedback. The Conference Manager is responsible for configuring the conference, closing the submissions and overseeing the overall process.

This diagram helps to clearly define system functionality from a user perspective and ensure that all required interactions, such as submissions, allocation, review and feedback are supported.

### ERD

<img width="523" height="538" alt="f@irviewerd" src="https://github.com/user-attachments/assets/9d054656-0f52-449b-a837-fc0b9ea93c52" />

The ERD shows the structure of the system by showing the key entities and their relationships. The main entities include User, TalkSubmission and Review.

Each Applicant can submit multiple talk submissions, while each talk is associated with one applicant. Each talk is reviewed by up to two reviewers, and each review is linked to both a reviewer and a talk. This shows a many to many relationship between reviewers and talks, resolved through the Review entity.

The ERD ensures that data is organised correctly and supports the systems functionality, such as submission management, reviewer allocation, and feedback generation, while maintaining data integrity and reducing redundancy.  


These diagrams provided a clear start for both the system design and implementation, ensuring consistency between the requirements and the overall system.
