## Overview
This wiki page will cover Testing information and strategies for the Providence Geeks website project. 

### Test Plan Overview
| Type        | Coverage               | Tool(s)                  | Purpose |
| ---------   | -----------------      | ------------------------ | ---- |
| Unit        | 80% of the entire code | Jest/Junit               | Test the smallest piece of function for all the features  |
| Integration | Basic load check       | Jest/Junit               | Basic load check for components and views  |
| Smoke set   | Business priority only |Nightwatch/Headless Chrome| Automated Smoke Test |
| Feature set | All features           |None/Manual               | Cover all other testable features |

#### Unit Test
* **Philosophy:** Typically, Unit testing is used to test the smallest 'unit' of a developed feature in order to confirm code's validity. 
* **Expectation:** Unit test covers 80% of all of the code for both Front-end and Back-end development; expects 0% failure rate of the entire test coverage. 
* **Tool:** [Jest](https://facebook.github.io/jest/), [JUnit](http://junit.org/junit5/)
 
#### Integration Test 
* **Philosophy:** Once your unit tests pass, we then combine individual units to conduct integration test in order to confirm validity of each feature's functionality as a group.
* **Expectation:** Integration test covers the basic load check of a feature; expects 0% failure rate of the entire test coverage. 
* **Tool:** [Jest](https://facebook.github.io/jest/), [JUnit](http://junit.org/junit5/)

#### Smoke Test: 
* **Philosophy:** The idea behind smoke test is to run a non-exhaustive set of test in order to ensure that the most important features work as expected; this helps decide that the build is stable enough to conduct more thorough testing. 
* **Expectation:** Smoke test covers and confirms the validity of functionality in the website's key features.
* **Tool:** [Nightwatch](https://github.com/nightwatchjs/nightwatch) via [headless Chrome](https://developers.google.com/web/updates/2017/04/headless-chrome)

### Resources

* Acceptance Criteria based on requirements in [Application Design](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design). 
* Defect guidelines are noted in the Front-end [Issue Template](https://github.com/ProvidenceGeeks/website-frontend/blob/develop/.github/ISSUE_TEMPLATE.md).
* Test cases //TODO