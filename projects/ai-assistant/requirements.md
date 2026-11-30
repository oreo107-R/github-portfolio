
# TechAssist AI - Requirements Specification

**Student:** Orion Medrano  
**Course:** COSC 4272 - Senior Assessment  
**University:** Lamar University  
**Project:** TechAssist AI  
**Version:** 1.0  

## 1. Introduction

This document defines the functional and
non-functional requirements, assumptions,
and project scope for TechAssist AI.

TechAssist AI is an interactive technical
support application designed to assist users
with common technology-related problems
through automated troubleshooting guidance.

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall accept text input from users. |
| FR-02 | The system shall identify technical problems using keyword recognition. |
| FR-03 | The system shall support eight troubleshooting categories. |
| FR-04 | The system shall ask relevant diagnostic questions. |
| FR-05 | The system shall provide conditional troubleshooting instructions. |
| FR-06 | The system shall maintain conversation context during troubleshooting. |
| FR-07 | The system shall verify whether a reported issue has been resolved. |
| FR-08 | The system shall recommend professional support when necessary. |
| FR-09 | The system shall allow users to clear the conversation. |
| FR-10 | The system shall provide quick-access troubleshooting buttons. |
| FR-11 | The system shall request clarification when an issue cannot be identified. |
| FR-12 | The system shall prevent empty messages from being submitted. |
| FR-13 | The system shall allow message submission using the Enter key. |
| FR-14 | The system shall allow users to restart troubleshooting. |

### Supported Troubleshooting Categories

- Networking and Wi-Fi
- Computer performance
- Windows operating system
- Computer hardware
- Cybersecurity
- Account recovery
- Printers
- Software applications

## 3. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | The application shall provide a user-friendly interface. |
| NFR-02 | The application shall support desktop and mobile browsers. |
| NFR-03 | The application shall provide responses without unnecessary delays. |
| NFR-04 | The source code shall use meaningful variable and function names. |
| NFR-05 | The source code shall include comments explaining important functionality. |
| NFR-06 | The application shall maintain consistent visual formatting. |
| NFR-07 | The application shall handle unexpected input without crashing. |
| NFR-08 | The application shall be publicly accessible through GitHub Pages. |
| NFR-09 | The application shall not require user authentication. |
| NFR-10 | The application shall not require external AI services or API credentials. |
| NFR-11 | The application shall use a maintainable and organized code structure. |
| NFR-12 | The application shall not require users to submit sensitive personal information. |

## 4. Assumptions

- Users have access to a modern web browser.
- Users have JavaScript enabled.
- Internet access is available when accessing
  the deployed GitHub Pages application.
- Users provide relevant information about
  their technical problems.
- Troubleshooting instructions are intended
  for general technical support.
- Some technical issues may require assistance
  from a qualified professional.
- ChatGPT is used as an AI-assisted software
  development tool.
- Application responses are generated through
  predefined rules and conditional logic.

## 5. Project Scope

### In Scope

- Interactive technical support interface.
- Keyword-based problem identification.
- Eight technical troubleshooting categories.
- Contextual conversation management.
- Diagnostic follow-up questions.
- Conditional troubleshooting instructions.
- Issue resolution verification.
- Technical support escalation.
- Responsive web design.
- GitHub version control.
- GitHub Pages deployment.
- Software testing and documentation.
- AI-assisted software development.

### Out of Scope

- Live generative AI model integration.
- External AI API integration.
- User account registration.
- Database-backed conversation storage.
- Remote access to user devices.
- Automated hardware repairs.
- Enterprise ticket management systems.
- Collection of sensitive personal information.

## 6. Acceptance Criteria

The application will be considered complete
when the following conditions are satisfied:

- The application launches successfully.
- Users can submit technical support questions.
- All eight troubleshooting categories function.
- Diagnostic questions are displayed correctly.
- Conditional responses follow user input.
- Conversation context is maintained.
- Empty and unexpected inputs are handled.
- Users can clear or restart conversations.
- The application is accessible through GitHub Pages.
- Required project documentation is completed.
- Application functionality is tested and documented.

## 7. Conclusion

These requirements establish the expected
functionality, quality standards, and boundaries
of TechAssist AI.

The requirements provide a foundation for
implementation, testing, maintenance, and
future application improvements.
