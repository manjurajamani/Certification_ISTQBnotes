# ISTQB Foundation Level – Study Notes

## Chapter 1 – Fundamentals of Testing
- Testing finds defects and gives confidence in quality. Testing is NOT the same as debugging.
- **7 testing principles:** testing shows presence of defects (not absence); exhaustive testing is impossible; early testing saves time and money; defects cluster together; pesticide paradox (same tests stop finding new bugs); testing is context dependent; absence-of-errors fallacy (bug-free ≠ useful).
- Key words: **error** (human mistake) → **defect/bug** (in the code) → **failure** (wrong behaviour seen).
- Test process: planning → monitoring & control → analysis → design → implementation → execution → completion.

## Chapter 2 – Testing Throughout the SDLC
- Test levels: **component (unit) → integration → system → acceptance**.
- Test types: functional, non-functional (performance, usability, security), black-box, white-box, change-related (confirmation + regression).
- Shift-left: test early (reviews, static testing) to find defects cheap.
- **Confirmation testing** = re-test the fix. **Regression testing** = check nothing else broke.

## Chapter 3 – Static Testing
- Static = examining work products **without running** the code (reviews, static analysis).
- Review types: informal, walkthrough, technical review, inspection (most formal).
- Review roles: author, moderator, scribe, reviewers, manager.
- Static testing finds defects early and cheaply.

## Chapter 4 – Test Analysis and Design
- **Equivalence partitioning:** divide inputs into groups that behave the same; test one from each.
- **Boundary value analysis:** test the edges (min, min-1, max, max+1).
- **Decision table testing:** combinations of conditions and actions.
- **State transition testing:** states and the events that move between them.
- **Use case testing:** follow user scenarios end to end.
- White-box: statement coverage, branch coverage.

## Chapter 5 – Managing Test Activities
- Test plan: scope, approach, resources, schedule, entry/exit criteria.
- Risk = likelihood × impact. Risk-based testing tests the riskiest areas first.
- Defect report: ID, summary, steps to reproduce, expected vs actual, severity, priority, environment, attachments.
- **Severity** = how bad the impact is. **Priority** = how soon to fix it. (Different things!)
- Configuration management keeps versions of testware under control.

## Chapter 6 – Test Tools
- Tools support: test management, static testing, test design, execution (Selenium), performance (JMeter), defect tracking (JIRA).
- Benefits: repetitive work automated, consistency, faster feedback.
- Risks: unrealistic expectations, tool cost, need for training, false confidence.
- Automation suits: stable, repeated, regression tests. Manual suits: exploratory, usability, one-time tests.