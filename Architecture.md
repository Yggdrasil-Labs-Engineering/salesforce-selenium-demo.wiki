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
```

## Component Responsibilities

### JUnit

JUnit provides the test structure and execution lifecycle.
It is responsible for:
- identifying executable tests
- running test methods
- evaluating assertions
- reporting test success or failure
- supporting cleanup through @AfterEach

### Selenium WebDriver

Selenium WebDriver controls the browser and performs UI interactions.
It is responsible for:
- launching Chrome
- locating page elements
- entering authentication information
- clicking controls
- navigating between Salesforce pages
- reading the current application state

### ChromeDriver

ChromeDriver acts as the communication layer between Selenium and Google Chrome.
Conceptually:
Java Test
    ↓
Selenium WebDriver
    ↓
ChromeDriver
    ↓
Google Chrome

The test does not directly control Chrome itself.

### Salesforce

Salesforce is the external application under test.
The automation validates that:
- authentication can complete successfully
- an authenticated browser session is established
- the Salesforce Accounts area can be reached
- the resulting application state matches the expected condition

### Authentication Architecture

Credentials are not stored in the source code.
The test retrieves credentials from runtime environment variables:
SALESFORCE_USERNAME
SALESFORCE_PASSWORD

The flow is:
PowerShell Environment
        ↓
Java System.getenv()
        ↓
Selenium Test
        ↓
Salesforce Login

This separates configuration from source code and reduces the risk of credentials being committed to Git.

### Trusted Browser Profile

Salesforce identity verification introduced an additional architectural consideration.
New browser sessions were treated as new or untrusted devices and triggered additional identity verification.
To preserve Salesforce security controls while allowing repeatable automation, the project uses a dedicated Chrome profile.
Selenium
    ↓
Dedicated Chrome Profile
    ↓
Previously trusted Salesforce browser state
    ↓
Authenticated Salesforce workflow

The browser profile is local to the test environment and is excluded from source control.
The automation does not attempt to disable or bypass Salesforce identity verification.

### Navigation Architecture
The original approach attempted to locate the Salesforce Accounts tab through the Lightning UI.
Example:
//a[@title='Accounts']

This proved brittle because Salesforce Lightning can render navigation dynamically.
The final MVP instead navigates to the authenticated Salesforce Account object route:
/lightning/o/Account/list

The base Salesforce organization URL is determined from the authenticated browser session.
Conceptually:
Authenticated Salesforce URL
        ↓
Extract scheme and host
        ↓
Build Account object route
        ↓
Navigate directly
        ↓
Validate resulting URL

This reduced dependency on dynamic navigation markup.

### Validation Architecture
The MVP performs an explicit application-state assertion.
The test verifies that the browser reached the expected Salesforce Account route.
Expected:
    /lightning/o/Account/list

Actual:
    Current browser URL

Compare
    ↓
PASS / FAIL

A successful result prints:
PASS: Salesforce Accounts page loaded successfully.

JUnit then reports the overall test result.

### Cleanup
The browser is closed after the test using:
@AfterEach

and:
driver.quit();

This prevents leftover WebDriver processes from remaining after execution.

### Design Philosophy
The architecture follows several principles:
- keep the number of layers appropriate to the scope
- avoid unnecessary abstraction in a small proof-of-concept
- separate credentials from source code
- respect external security controls
- prefer stable navigation paths over brittle selectors
- use observable application state for validation
- make failures easy to understand

### Production Considerations
A larger production framework could introduce additional components such as:
- Page Object Model
- reusable authentication services
- centralized configuration
- structured logging
- test data management
- screenshot capture
- reporting
- CI/CD integration
- parallel execution
- cross-browser support

These were intentionally excluded from the current MVP because they were not required to prove the core testing concept.
