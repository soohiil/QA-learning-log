# QA-learning-log
My journey to a QA automation engineer

## 2026-12-20
 - Decided to start with ISTQB Foundation Level Syllabus v4.0.1

## 2026-12-22
 - Studied: Chapter 1 and recalled all 7 testing principles by memory
 - What confused me? Error vs Defect vs Failure(1.2.3.)
   People make errors, code has defects and user faces failure
 - What I'll do next: Install Node and Playwright and write a login test for The Internet practice site"

## 2026-12-24
- Studied: Chapter 1 reviewed
- What needed practice:
  Testing vs QA, Testing vs debugging, 
  Work product of test activities and tasks
  What I'll do next: Write a test for a login page
## 2026-12-25
- Merry Christmas - Day off -

## 2026-12-26
- Wrote login "successful" and "login failed" tests for 'https://the-internet.herokuapp.com/login'
- Using inspect to find the type for Role and the label for Accessible name to make appropriate choices
- Accessing error-context.md to see what was on the page when my test failed.
- Would this test still pass if the feature were broken? If yes, it's not a useful test
- What confused me? getByRole and getByLabel
- getByRole('button', { name: 'Login' })
  getByLabel('Username')
- What I'll do next: Write everything down on a blank page from my memory. Review and lock in everything learnt so   far.

  ## 2026-12-27
  - Wrote 7 testing principles and 7 testing activities and their work-products from memory and did an ai generated quiz on ISTQB chapter 1 and my playwright testing knowledge
  - learned: debugging is 3 step process: defect reproduction , defect analysis and fixing , First two are not needed in case of static testing
 - Age 65 catches > written instead of >= in case of requirement age 65 and over
  - Got wrong: mixed up testing activities work-products and missed some especially for test monitoring and control, test analysis, test design and test implementation
  - Next: rewriting principles, test activity work products, testing objectives, testing in context all from memory and getting it all right. Rewriting a login test without opening the last file- will try to add a new test for fun. Start ISTQB chapter 2
