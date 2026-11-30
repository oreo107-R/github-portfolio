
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
provides appropriate diagnostic questions and
conditional troubleshooting responses.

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

| Test ID | Test Description | Expected Result | Status |
|---|---|---|---|
| TC-09 | Negative diagnostic response | Appropriate troubleshooting instructions | Pass |
| TC-10 | Conversation context | Retain current troubleshooting category | Pass |
| TC-11 | Successful issue resolution | Display successful resolution message | Pass |

## 5. Additional Validation Tests

The following tests are included for further
application verification.

| Test ID | Test Description | Expected Result | Status |
|---|---|---|---|
| TC-12 | Empty input | Prevent empty message submission | Pending |
| TC-13 | Input exceeding 500 characters | Display validation warning | Pending |
| TC-14 | Unrecognized technical question | Request clarification | Pending |
| TC-15 | Unresolved issue | Recommend technical support | Pending |
| TC-16 | Enter key | Submit user message | Pending |
| TC-17 | Clear Chat button | Reset conversation | Pending |
| TC-18 | Restart command | Begin new troubleshooting session | Pending |
| TC-19 | Affirmative diagnostic response | Display appropriate instructions | Pending |

## 6. Code Quality Improvements

During the source code review, several
improvements were identified and implemented.

### Input Validation

A maximum input length of 500 characters
was introduced to prevent excessively
long messages.

Existing validation prevents empty messages
and duplicate submissions while the assistant
is generating a response.

### Exception Handling

A try-catch-finally structure was implemented
within the sendMessage function.

The exception handling mechanism:

- Detects unexpected application errors.
- Records errors in the browser console.
- Displays a user-friendly error message.
- Resets the troubleshooting state.
- Restores application controls.

### Secure Message Rendering

User messages are displayed using textContent
rather than inserting user-provided HTML.

This reduces the risk of HTML and script
injection through the chat interface.

### Code Maintainability

The application uses:

- Meaningful variable names.
- Descriptive function names.
- Modular JavaScript functions.
- Source code comments.
- An organized troubleshooting knowledge base.
- Consistent coding conventions.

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

## 8. Testing Evidence

### Network Diagnosis

![Network Diagnosis](screenshots/network-diagnosis.png)

### Network Troubleshooting

![Network Solution](screenshots/network-solution.png)

### Hardware Troubleshooting

![Hardware Troubleshooting](screenshots/hardware.png)

## 9. AI-Assisted Testing and Debugging

ChatGPT assisted with reviewing the JavaScript
source code, identifying potential improvements,
developing input validation, implementing
exception handling, and preparing test cases.

The developer implemented the recommended
changes and performed manual application testing.

## 10. Testing Conclusion

Manual testing confirmed that TechAssist AI
recognizes all eight supported troubleshooting
categories and provides diagnostic questions.

Network troubleshooting also demonstrated
conditional responses, conversation context,
and successful issue resolution.

Additional validation tests are documented
for continued verification and maintenance.

The application demonstrates functional
technical troubleshooting capabilities
and AI-assisted software engineering practices.
