
# TechAssist AI - Testing and Debugging

**Student:** Orion Medrano  
**Course:** COSC 4272 - Senior Assessment  
**University:** Lamar University  
**Project:** TechAssist AI  
**Testing Date:** November 29, 2026  

## 1. Testing Objectives

The purpose of testing was to evaluate the
functionality, reliability, input handling,
and troubleshooting capabilities of TechAssist AI.

Testing focused on verifying that the application
provides appropriate diagnostic questions,
conditional troubleshooting responses, input
validation, and conversation management.

## 2. Testing Environment

- Platform: GitHub Pages
- Operating System: Windows
- Environment: Desktop web browser
- Technologies: HTML, CSS, and JavaScript
- Testing Method: Manual functional testing
- AI Development Tool: ChatGPT

## 3. Functional Testing Results

| Test ID | User Input | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-01 | My Wi-Fi is not working | Network diagnosis | Network question displayed | Pass |
| TC-02 | My computer is running slow | Performance diagnosis | Performance question displayed | Pass |
| TC-03 | Windows keeps crashing | Windows diagnosis | Windows question displayed | Pass |
| TC-04 | My monitor is not working | Hardware diagnosis | Hardware question displayed | Pass |
| TC-05 | I think I have a virus | Cybersecurity diagnosis | Security question displayed | Pass |
| TC-06 | I forgot my password | Account diagnosis | Recovery question displayed | Pass |
| TC-07 | My printer is not printing | Printer diagnosis | Printer question displayed | Pass |
| TC-08 | My application won't open | Software diagnosis | Software question displayed | Pass |

## 4. Conversation Testing

| Test ID | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-09 | Negative diagnostic response | Appropriate troubleshooting instructions | Network troubleshooting instructions displayed | Pass |
| TC-10 | Conversation context | Retain current troubleshooting category | Network context maintained | Pass |
| TC-11 | Successful issue resolution | Display successful resolution message | Resolution confirmation displayed | Pass |

## 5. Additional Validation Tests

| Test ID | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-12 | Empty input | Prevent empty submission | Empty message rejected | Pass |
| TC-13 | Input exceeding 500 characters | Display validation warning | Warning displayed correctly | Pass |
| TC-14 | Unrecognized input | Request clarification | Additional information requested | Pass |
| TC-15 | Unresolved issue | Recommend technical support | Escalation instructions displayed | Pass |
| TC-16 | Enter key | Submit user message | Message submitted successfully | Pass |
| TC-17 | Clear Conversation | Reset conversation | Messages cleared and welcome message restored | Pass |
| TC-18 | Restart command | Begin new session | Troubleshooting session restarted | Pass |
| TC-19 | Affirmative diagnostic response | Display appropriate instructions | Wireless printer instructions displayed | Pass |

## 6. Code Quality Improvements

During the source code review, several
improvements were identified and implemented
to improve application reliability,
maintainability, and user experience.

### Input Validation

A maximum input length of 500 characters
was introduced to prevent excessively
long messages.

Existing validation prevents empty messages
and duplicate submissions while the assistant
is generating a response.

Manual testing confirmed that empty messages
were rejected and messages exceeding the
maximum character limit displayed an
appropriate validation warning.

### Exception Handling

A try-catch-finally structure was implemented
within the sendMessage function.

The exception handling mechanism:

- Detects unexpected application errors.
- Records errors in the browser console.
- Displays a user-friendly error message.
- Resets the troubleshooting state.
- Restores application controls.

The exception-handling mechanism was reviewed
but was not deliberately triggered during
manual functional testing.

### Secure Message Rendering

User messages are displayed using textContent
rather than inserting user-provided HTML.

This reduces the risk of HTML and script
injection through the chat interface.

### Unexpected Input Handling

The application requests additional information
when a technical problem cannot be identified.

During an active troubleshooting session,
unexpected responses cause the application
to repeat the diagnostic question and request
a Yes or No response.

The application also reminds users not to
include passwords or private information.

### Code Maintainability

The application uses:

- Meaningful variable names.
- Descriptive function names.
- Modular JavaScript functions.
- Source code comments.
- An organized troubleshooting knowledge base.
- Consistent coding conventions.
- Structured conversation management.

## 7. Debugging Procedures

The following procedures support application
debugging and maintenance:

1. Identify the unexpected application behavior.
2. Reproduce the issue using consistent input.
3. Review the relevant JavaScript functions.
4. Inspect the browser developer console.
5. Identify potential logic or validation errors.
6. Implement appropriate corrections.
7. Repeat the affected functional tests.
8. Commit meaningful improvements to GitHub.

### Improvements Implemented

| Improvement | Purpose | Verification |
|---|---|---|
| Maximum input length | Prevent excessively long messages | Passed manual testing |
| Empty input validation | Prevent invalid submissions | Passed manual testing |
| Exception handling | Improve recovery from unexpected errors | Code review |
| Conversation state management | Maintain troubleshooting context | Passed manual testing |
| Unexpected input handling | Request clarification | Passed manual testing |
| Escalation functionality | Recommend additional technical support | Passed manual testing |

## 8. Testing Evidence

### Network Diagnosis

The application correctly identifies a network
problem and displays a diagnostic question.

![Network Diagnosis](screenshots/network-diagnosis.png)

### Network Troubleshooting

The application provides conditional
troubleshooting instructions based on
the user's diagnostic response.

![Network Solution](screenshots/network-solution.png)

### Hardware Troubleshooting

The application identifies hardware-related
problems and provides diagnostic questions.

![Hardware Troubleshooting](screenshots/hardware.png)

## 9. AI-Assisted Testing and Debugging

ChatGPT assisted with reviewing the JavaScript
source code, identifying potential improvements,
developing input validation, implementing
exception handling, and preparing test cases.

The developer implemented the recommended
changes and performed manual application testing.

AI-assisted testing supported the evaluation of:

- Application functionality
- Keyword recognition
- Conversation state management
- Conditional troubleshooting responses
- Input validation
- Unexpected input handling
- Issue resolution verification
- Technical support escalation
- Conversation reset functionality

The developer reviewed application responses
and verified the documented functional
testing results.

## 10. Testing Conclusion

Manual functional testing was completed
for TechAssist AI.

| Testing Metric | Result |
|---|---|
| Total Test Cases | 19 |
| Passed | 19 |
| Failed | 0 |
| Pending | 0 |
| Pass Rate | 100% |

All eight troubleshooting categories
were successfully tested.

Testing confirmed proper conversation
management, input validation, conditional
responses, issue resolution, escalation,
and conversation reset functionality.

No functional failures were identified
during the documented manual tests.

The exception-handling mechanism was
implemented and reviewed but was not
deliberately triggered during testing.

The results represent the documented manual
test cases and do not constitute exhaustive
software testing or a comprehensive
security assessment.

The application demonstrates functional
technical troubleshooting capabilities,
software engineering best practices,
and AI-assisted software development.

## 11. Future Testing Recommendations

Future testing may include:

- Automated JavaScript unit testing.
- Cross-browser compatibility testing.
- Mobile device compatibility testing.
- Application performance testing.
- Accessibility testing.
- Additional security testing.
- Exception recovery testing.
- Expanded troubleshooting scenarios.

These recommendations provide opportunities
for continued application improvement.

## 12. Project Links

[Live TechAssist AI Application](https://oreo107-r.github.io/github-portfolio/projects/ai-assistant/)

[GitHub Source Code](https://github.com/oreo107-R/github-portfolio/tree/main/projects/ai-assistant)

[Project Planning Document](PROJECT_PLAN.md)

[Requirements Specification](requirements.md)

[AI Usage Log](AI_PROMPT_LOG.md)

[Project README](README.md)
