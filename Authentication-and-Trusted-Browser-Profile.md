# Authentication and Trusted Browser Profile

## Overview

Authentication was one of the most important engineering challenges in the Salesforce Selenium Demo.

The initial assumption was simple:

```text
Open Salesforce
    ↓
Enter Username
    ↓
Enter Password
    ↓
Login
```

In practice, Salesforce applied additional identity-verification controls when Selenium launched new browser sessions.

This changed the implementation approach.

Rather than attempting to weaken or bypass Salesforce security controls, the project was adjusted to work with a dedicated trusted Chrome profile.

## Initial Login Behavior

The first working implementation used runtime credentials supplied through environment variables.

The test successfully entered:

- Salesforce username
- Salesforce password

and submitted the login request.

However, Salesforce did not always allow the automated session to continue directly into the application.

New automated browser sessions could trigger additional verification.

Observed behavior included:

- email verification
- identity confirmation
- phone-number verification prompts
- trusted-device prompts

This meant that a clean Chrome session could be treated as a new or untrusted browser each time the test ran.

## Why This Matters
This is a common concern when automating third-party systems.

Authentication is not only:

```java 
Username + Password
```

It can also depend on:

- device trust
- browser state
- identity verification
- session cookies
- security policies
- authentication history

For automated testing, these behaviors must be understood before deciding how login automation should work.

## Security Decision

The project deliberately does not attempt to bypass multi-factor authentication or identity verification.

Instead, the approach is:

```java
Respect Salesforce Security Controls
        ↓
Complete Verification Legitimately
        ↓
Establish Trusted Browser State
        ↓
Reuse Trusted Automation Profile
```

This preserves the security boundary while still allowing repeatable UI automation.

## Dedicated Chrome Profile
 The Selenium test launches Chrome with a project-specific user-data directory.

Conceptually:

```java
ChromeOptions options = new ChromeOptions();

options.addArguments(
    "--user-data-dir=<local-project-path>/chrome-profile"
);

driver = new ChromeDriver(options);
```
This causes Chrome to preserve browser state between executions.

The profile can retain information such as:

- trusted-device state
- Salesforce browser cookies
- local browser preferences
- authenticated-session metadata

The test does not depend on a user's normal Chrome profile.

Instead, the automation uses a dedicated profile created specifically for the demo.

## Trust Establishment

The first time the dedicated profile was used, Salesforce still requested identity verification.

That verification was completed manually through the normal Salesforce process.

Where Salesforce offered an option to trust the browser, that trust relationship was established through legitimate interaction.

Afterward, the same Chrome profile could be reused by Selenium.

Conceptually:

```java
First Execution
    ↓
New Automation Profile
    ↓
Salesforce Identity Verification
    ↓
Manual Verification
    ↓
Trusted Browser State Established
```

Later:

```java
Subsequent Execution
    ↓
Reuse Same Automation Profile
    ↓
Salesforce Recognizes Browser State
    ↓
Automated Login Continues
```

## Separation of Responsibilities
The authentication approach separates security enrollment from test automation.

## Security Enrollment
Performed manually when required.

Includes:

- identity verification
- trusted-browser confirmation
- any security prompts requiring human participation

## Automated Test Execution

Performed by Selenium.

Includes:

- entering credentials
- submitting login
- waiting for authentication completion
- navigating into the authenticated application
- performing assertions

This distinction is important.

Automation should validate the system without attempting to defeat the system's security model.

## Environment Variables
Credentials are supplied through:

```java
SALESFORCE_USERNAME
SALESFORCE_PASSWORD
```

Java retrieves them using:

```java
System.getenv()
```

This prevents credentials from being stored directly in the source code.

The test fails early if either variable is unavailable.

## Why the Profile Is Not Committed

The dedicated Chrome profile is excluded through .gitignore.

Example:

```java
chrome-profile/
```

This is important because a browser profile may contain:

- cookies
- cached authentication state
- session information
- local browser metadata

That information should not be stored in a public source repository.

## Authentication Test Boundary
The current MVP does not attempt to validate the complete Salesforce identity-management system.

The test is focused on this question:

_Can a known, authorized user establish an authenticated Salesforce session and reach the expected application area?_

The test is not intended to evaluate:

- Salesforce MFA effectiveness
- password policy
- identity-provider configuration
- access-token lifecycle
- account recovery
- trusted-device policy

Those would require separate security and identity test scenarios.

## Failure Modes

Authentication can fail for several reasons.

Examples include:
- missing environment variables
- invalid credentials
- password changes
- expired trusted-browser state
- additional Salesforce identity verification
- profile corruption
- changed Salesforce authentication policy
- application timeout

Each of these should be treated as a distinct failure category rather than assuming every login failure represents the same problem.

## Troubleshooting Principle

During development, authentication problems were isolated layer by layer.

For example:

```java
PowerShell sees environment variables?
        ↓
Java sees environment variables?
        ↓
Salesforce login page loaded?
        ↓
Username field available?
        ↓
Password field available?
        ↓
Login submitted?
        ↓
Verification required?
        ↓
Authenticated redirect completed?
```

This approach helped prevent unrelated problems from being grouped together.

## Engineering Decision
The trusted-profile approach was chosen because it satisfied the MVP requirements while respecting Salesforce security controls.

Alternative approaches could include:

- service-account authentication
- OAuth-based test authentication
- dedicated test users
- identity-provider test configurations
- pre-authenticated test environments

Those approaches may be more appropriate in a production automation framework, depending on organizational policy and system architecture.

## Workflow Testing Relevance

Authentication is often the first boundary crossed in an enterprise workflow.

A workflow may require:

```java
User Identity
    ↓
Authentication
    ↓
Authorization
    ↓
Application Access
    ↓
Business Process
```

If authentication fails, every downstream workflow step becomes irrelevant.

This means workflow testing should account for identity and access dependencies as part of the overall test strategy.

In a workflow platform such as Appian, similar considerations could apply when processes interact with authenticated external systems.

The testing question becomes larger than:

**_Did the user click the button?_**

It becomes:

**_Did the authorized actor successfully cross the authentication boundary and reach the expected downstream state?_**

## Engineering Takeaway

The key lesson from this implementation is that authentication behavior is part of the system under test.

It should not be treated as an inconvenience to work around.

The automation should:

- respect security controls
- understand session state
- isolate credentials
- identify authentication failure modes
- preserve a repeatable test environment
- clearly define where automation responsibility begins and ends

That approach produces more reliable testing and a more realistic representation of how enterprise systems behave.
