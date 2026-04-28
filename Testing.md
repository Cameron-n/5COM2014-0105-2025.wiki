## Compiling

Since our project is not using a build tool (Maven/Gradle), we have to manually compile the tests and their dependencies using a standalone version of JUnit 5:

```console
javac -cp .\lib\junit-platform-console-standalone-1.13.0-M3.jar  -d out src/FairviewJUnitTests.java src/fairview/users/*.java src/fairview/talks/*.java src/fairview/system/*.java
```

And run the tests from the command line as follows:

```console
java -jar .\lib\junit-platform-console-standalone-1.13.0-M3.jar --class-path out --scan-class-path 
```

## Tests

User registration tests

<img width="535" height="185" alt="image" src="https://github.com/user-attachments/assets/40ae9eae-0e9d-4f0c-a5c2-9ad971a04c2e" />


Talk submission 

<img width="493" height="201" alt="image" src="https://github.com/user-attachments/assets/2bb4ebd5-340f-4fda-99c0-4ad8f6d963ba" />


Allocation tests

<img width="516" height="200" alt="image" src="https://github.com/user-attachments/assets/fe372ff1-3d03-4777-9ae8-c97744e94ff6" />


Review tests

<img width="503" height="155" alt="image" src="https://github.com/user-attachments/assets/7b1045ff-9076-404b-afec-00bdbf42e616" />

Ranking tests

<img width="463" height="172" alt="image" src="https://github.com/user-attachments/assets/6fa91ebd-ec79-4998-b1d4-96c7dad019d0" />


Feedback tests

<img width="482" height="189" alt="image" src="https://github.com/user-attachments/assets/aebba808-fd93-44ef-ac23-12db3c3818e4" />


System/ integration tests

<img width="529" height="176" alt="image" src="https://github.com/user-attachments/assets/9be8d410-2398-4de5-9da5-1a776904762c" />


## Results
<img width="1265" height="738" alt="image" src="https://github.com/user-attachments/assets/c176cabe-f13c-4de2-92b0-5a9cf8cc1eda" />

The system was tested using JUnit unit testing framework, which us to automatically verify individual functions within the Fairview conference system.

The test cases were based on both valid and invalid data entries to ensure the system behaved correctly under normal operation and handled error conditions as expected. Each test case was evaluated using pass/fail rather than printing outputs, so that results could be determined as P/F based on expected behavior.

Most Test cases passed successfully which confirmed that the system correctly enforced input validations, business rules and workflow constraints. However, one area of concern was identified where the system allows creation of TalkSubmission with a null applicant, indicating a missing validation check.

Overall, the system shows the correct functionality meeting most requirements. The use of JUnit testing ensured reliable and repeatable verification of system behavior. The issue with Unit test 14 provides room for future improvement with input validation.



### Unit Test 14 Fix

After further investigation, it was identified that the Unit test 14 expected an exception when creating a TalkSubmission with a null applicant, but the constructor did not throw anything. This was amended through adding a null check in the TalkSubmission constructor to make TC14 pass.

All 20 tests pass as seen below. 

<img width="378" height="749" alt="image" src="https://github.com/user-attachments/assets/cf909583-8fa3-4684-aab0-0c654159ac49" />
