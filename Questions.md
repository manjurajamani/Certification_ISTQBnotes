# ISTQB CTFL 4.0 – 30 Practice Questions

## Chapter 1 – Fundamentals of Testing

**Q1.** Which is a typical objective of testing?
A. To prove the software is defect-free
B. To find defects and build confidence in quality
C. To fix all defects found
D. To write the requirements
**Answer: B** — testing evaluates quality and finds defects; fixing is debugging.

**Q2.** A developer misunderstands a requirement and writes wrong code. The wrong code is called:
A. An error
B. A defect
C. A failure
D. A test basis
**Answer: B** — the human mistake (error) creates a defect in the code; a failure is when it behaves wrongly.

**Q3.** Most defects are found in a small number of modules. Which principle is this?
A. Pesticide paradox
B. Defect clustering
C. Early testing
D. Testing is context dependent
**Answer: B** — defects tend to cluster in a few areas.

**Q4.** What is the main difference between testing and debugging?
A. Testing finds defects; debugging finds and fixes the cause
B. Testing is done by developers; debugging by testers
C. They are the same activity
D. Debugging happens before testing
**Answer: A** — testing detects failures; debugging locates and fixes the defect.

**Q5.** The document from which test cases are derived is called:
A. Testware
B. Test basis
C. Test plan
D. Test report
**Answer: B** — the test basis (e.g., requirements) is the source for test cases.

## Chapter 2 – Testing Throughout the SDLC

**Q6.** Which is the correct order of test levels?
A. System → component → integration → acceptance
B. Component → integration → system → acceptance
C. Acceptance → system → integration → component
D. Integration → component → acceptance → system
**Answer: B** — testing goes from smallest part to the whole system, then acceptance.

**Q7.** Testing done by users at the developer's site before release is:
A. Beta testing
B. Alpha testing
C. Regression testing
D. Unit testing
**Answer: B** — alpha = at developer site; beta = at user site.

**Q8.** Which event triggers maintenance testing?
A. A new project starts
B. The system is modified, migrated, or retired
C. A tester joins the team
D. The test plan is written
**Answer: B** — maintenance testing follows changes to a live system.

**Q9.** Checking that the system handles 1,000 users at once is:
A. Functional testing
B. Non-functional testing
C. White-box testing
D. Confirmation testing
**Answer: B** — performance under load is a non-functional quality.

**Q10.** Confirmation testing and regression testing are both examples of:
A. Static testing
B. Change-related testing
C. Acceptance testing
D. Exploratory testing
**Answer: B** — both are done after a change (fix or modification).

## Chapter 3 – Static Testing

**Q11.** Which work product can be reviewed statically?
A. Requirements specification
B. Running application
C. Live database
D. Network traffic
**Answer: A** — documents and code can be examined without execution.

**Q12.** In a walkthrough, who leads the review?
A. The moderator
B. The author
C. The scribe
D. The manager
**Answer: B** — a walkthrough is led by the author of the document.

**Q13.** Which is a benefit of static testing?
A. Defects found early are cheaper to fix
B. It finds all defects
C. It replaces dynamic testing
D. It needs no trained reviewers
**Answer: A** — early defect detection reduces cost and time.

**Q14.** What is the correct order of the formal review process?
A. Planning → initiation → individual review → communication & analysis → fixing & reporting
B. Individual review → planning → fixing → initiation
C. Fixing → planning → individual review → communication
D. Initiation → fixing → planning → individual review
**Answer: A** — plan first, then prepare, review individually, discuss, then fix and report.

## Chapter 4 – Test Analysis and Design

**Q15.** A field accepts values 1–100. Boundary value analysis (2-value) gives:
A. 1, 50, 100
B. 0, 1, 100, 101
C. 2, 99
D. 1, 100
**Answer: B** — test just below, at, and just above each boundary.

**Q16.** For an age field 18–60, which are valid equivalence partitions?
A. Under 18, 18–60, over 60
B. 18, 30, 60
C. Even numbers, odd numbers
D. 0–100 only
**Answer: A** — one valid partition (18–60) and two invalid ones.

**Q17.** A decision table with 3 conditions (each true/false) has how many rules?
A. 3
B. 6
C. 8
D. 9
**Answer: C** — 2³ = 8 combinations.

**Q18.** A login allows 3 wrong attempts, then locks the account. Which technique fits best?
A. Boundary value analysis
B. State transition testing
C. Decision table testing
D. Equivalence partitioning
**Answer: B** — the account moves between states (active → locked) on events.

**Q19.** Following a user scenario from start to finish (e.g., buy a product) is:
A. Use case testing
B. Statement coverage
C. Static analysis
D. Load testing
**Answer: A** — use case testing follows end-to-end user interactions.

**Q20.** Which statement about coverage is TRUE?
A. 100% statement coverage guarantees 100% branch coverage
B. 100% branch coverage guarantees 100% statement coverage
C. Statement and branch coverage are the same
D. Coverage proves there are no defects
**Answer: B** — covering every branch executes every statement.

**Q21.** Testing where the tester designs and executes tests at the same time, based on experience, is:
A. Exploratory testing
B. Regression testing
C. Acceptance testing
D. Static testing
**Answer: A** — exploratory testing combines learning, design, and execution.

## Chapter 5 – Managing the Test Activities

**Q22.** The main purpose of a test plan is to:
A. List every test case
B. Define the scope, approach, resources, and schedule of testing
C. Record defects found
D. Replace the requirements
**Answer: B** — the test plan describes what will be tested, how, by whom, and when.

**Q23.** In risk-based testing, test effort is focused on:
A. The easiest features
B. Areas with the highest risk (likelihood × impact)
C. The newest code only
D. All areas equally
**Answer: B** — highest-risk areas get tested first and most.

**Q24.** Which is an example of an exit criterion?
A. Test environment is ready
B. All planned tests executed and no critical defects open
C. Requirements are approved
D. Test data is prepared
**Answer: B** — exit criteria define when testing is complete.

**Q25.** Which information is essential in a defect report?
A. Steps to reproduce, expected vs actual result, severity
B. The developer's name and salary
C. The project budget
D. The tester's opinion of the code
**Answer: A** — a defect report must let others reproduce and judge the defect.

**Q26.** Test monitoring uses metrics such as:
A. Number of test cases passed/failed and defects found
B. Lines of code written per day
C. Number of meetings held
D. Coffee consumed
**Answer: A** — metrics track progress against the plan.

## Chapter 6 – Test Tools

**Q27.** Selenium WebDriver belongs to which tool category?
A. Test management tools
B. Test execution tools
C. Static analysis tools
D. Performance tools
**Answer: B** — it executes automated functional tests in a browser.

**Q28.** Which is a benefit of test automation?
A. It finds all defects
B. Repetitive tests run consistently and fast
C. No maintenance is ever needed
D. Testers are no longer needed
**Answer: B** — automation repeats tests reliably and gives fast feedback.

**Q29.** Which is a risk of introducing a test tool?
A. Unrealistic expectations about what the tool can do
B. Faster test execution
C. Better repeatability
D. Objective measurement
**Answer: A** — tools support testing; they do not replace test thinking.

**Q30.** Before rolling out a new test tool to the whole team, you should:
A. Buy licenses for everyone immediately
B. Run a pilot project to evaluate it
C. Stop all manual testing
D. Delete old test cases
**Answer: B** — a pilot checks the tool fits the team and process.