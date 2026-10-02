# Architecture

## Overview

The Salesforce Selenium Demo uses a deliberately small architecture designed to keep the automation understandable, maintainable, and easy to explain.

The project separates the major responsibilities of the test flow:

- test execution
- browser automation
- authentication
- Salesforce navigation
- validation
- PASS / FAIL reporting

The current MVP is intentionally simple and does not introduce additional framework layers that are not required for the demonstration.

## High-Level Architecture

```text
JUnit Test
    ↓
Selenium WebDriver
    ↓
Google Chrome
    ↓
Salesforce Login
    ↓
Authenticated Session
    ↓
Salesforce Accounts Route
    ↓
Assertion
    ↓
PASS / FAIL