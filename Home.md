# Salesforce Selenium Demo Wiki

## Purpose

This Wiki contains the engineering notes, design decisions, test strategy, and implementation details for the Salesforce Selenium Demo.

The project itself is intentionally small. The goal is not to build a production automation framework, but to demonstrate how Selenium can be used to validate an authenticated third-party web application while accounting for real-world concerns such as authentication, session trust, dynamic navigation, security controls, and explicit PASS / FAIL validation.

## Project Summary

The Salesforce Selenium Demo uses Java, Selenium WebDriver, JUnit, Maven, Google Chrome, and Salesforce Developer Edition.

At a high level, the test performs the following workflow:

```text
Start Selenium
    ↓
Launch Chrome
    ↓
Authenticate with Salesforce
    ↓
Establish authenticated session
    ↓
Navigate to Salesforce Accounts
    ↓
Validate expected application state
    ↓
PASS / FAIL
```

The current MVP successfully validates authenticated access to the Salesforce Accounts area.

## Why This Project Exists

Third-party applications often participate in larger business workflows.
A system may depend on:
- external platforms
- authenticated browser sessions
- APIs
- user roles
- downstream systems
- application state
- data moving between systems
Testing only one application layer may not provide enough confidence that the complete workflow behaves correctly.
This demo was created to explore how Selenium can be used to validate the UI side of an external platform while complementing API and workflow-level testing.

## Engineering Goals

The project was designed around several principles:
- keep the implementation small and explainable
- validate observable behavior
- avoid hardcoding credentials
- respect external security controls
- use explicit waits instead of arbitrary delays
- prefer stable application behavior over brittle UI selectors
- produce clear PASS / FAIL results
- document engineering decisions and limitations

## Relationship to Workflow Testing

Although this project is not Appian-specific, the testing concepts demonstrated here can support workflow-driven systems.
Examples include:
- validating an external application reached during a business process
- confirming successful authentication
- checking state transitions
- validating expected downstream behavior
- testing positive and negative workflow paths
- confirming that an integration produces the expected user-visible result
In an enterprise workflow environment, UI automation such as this would typically be used alongside API testing, integration testing, business-rule validation, and end-to-end workflow testing.

## Wiki Guide

This Wiki is organized into the following engineering topics:
- Architecture — major components and how they interact
- Test Flow — execution sequence from startup through validation
- Code Walkthrough — explanation of the current implementation
- Authentication and Trusted Browser Profile — how Salesforce identity verification affected the design
- Engineering Decisions — why specific implementation choices were made
- Workflow Testing Relevance — how the demonstrated patterns apply to workflow-heavy systems
- Security Considerations — credential handling, browser session data, and source-control protections
- Known Limitations — boundaries of the current MVP
- Troubleshooting — common failures encountered during development
- MVP and Code Freeze — current project status and change-control expectations

## Current Status
MVP COMPLETE
The current implementation is under a development code freeze.
The project currently meets its intended demonstration goals and will not receive additional functional changes unless a documented requirement justifies breaking the freeze.
Future changes should include:
- a defined user story
- acceptance criteria
- relevant Gherkin scenarios
- impact and risk discussion
- effort estimation
- explicit approval before implementation

## Engineering Principle

***Wisdom Before Action.***

The intent of this project is not to automate as much as possible.

The intent is to automate the right behavior, understand why the implementation works, and preserve enough documentation that another engineer can understand the decisions behind it.