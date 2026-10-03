# Engineering Decisions

## Overview

This page documents the primary engineering decisions made during development of the Salesforce Selenium Demo.

The project is intentionally small, but several implementation choices were made deliberately in response to real behavior observed during development.

The goal of this page is to explain not only what the final implementation does, but why the project moved in that direction.

## Decision 1 - Keep Credentials Outside Source Code

The test requires Salesforce credentials at runtime.

The project uses environment variables:

```text
SALESFORCE_USERNAME
SALESFORCE_PASSWORD
```

Java retrieves them using:

`System.getenv()`

## Why This Decision Was Made

Hardcoding credentials would create several problems:

- risk of accidental Git commits
- poor portability between environments
- difficult credential rotation
- unnecessary exposure of sensitive information

Using environment variables separates runtime configuration from source code.

## Result

The source repository contains no Salesforce username or password values.

## Decision 2 - Fail Early When Configuration Is Missing

Before starting browser automation, the test confirms that both required environment variables are available.

If they are not present, the test stops.

### ## Why This Decision Was Made

A missing configuration value is different from:

- a Selenium failure
- a Salesforce failure
- an authentication failure
- a navigation failure

Failing early makes the cause easier to identify.

Conceptually:

```java
Configuration Valid?`
      `|`
   `Yes|No`
      `|`
      `|----> Stop With Clear Error`
      `|`
`Continue Test`
```

### ## Result

Configuration problems are isolated before browser interaction begins.

## Decision 3 - Use Explicit Waits Instead of Fixed Delays

The automation uses WebDriverWait and ExpectedConditions.

Examples include waiting for:

- visible elements
- clickable elements
- URL changes

### Why This Decision Was Made

Web applications do not always render at identical speeds.

A fixed delay such as:

`Thread.sleep(5000);`

may be:

- unnecessarily long when the application is fast
- too short when the application is slow
- difficult to maintain

- a source of flaky behavior

Explicit waits respond to application state instead of elapsed time.

### Result
The test waits for observable conditions rather than arbitrary delays.

## Decision 4 - Support More Than One Salesforce Login State

The first implementation assumed that username and password fields would always appear together.

During execution, Salesforce sometimes presented authentication differently.

The final implementation checks whether the password field is already available and can progress through an intermediate submit step when necessary.

### Why This Decision Was Made

Third-party applications may vary their login experience depending on:

- browser state
- previous authentication
- organization policy
- Salesforce security behavior

The test needed limited flexibility without becoming an authentication framework.

### Result

The login flow can tolerate more than one expected Salesforce presentation.

## Decision 5 - Respect Identity Verification Rather Than Bypass It

New Selenium browser sessions triggered Salesforce identity-verification controls.

The project did not attempt to disable or circumvent those controls.

### Why This Decision Was Made

Identity verification is a legitimate security boundary.

An automated test should not weaken the security behavior of the application merely to simplify execution.

Instead:

```java
Salesforce Security Control
        ↓
Complete Verification Legitimately
        ↓
Establish Trusted Test Browser
        ↓
Continue Automation
```

### Result
The project uses a dedicated trusted Chrome profile.

## Decision 6 - Use a Dedicated Chrome Profile

Selenium launches Chrome using a project-specific user-data directory.

### Why This Decision Was Made

A completely new browser session could appear to Salesforce as a new device and trigger identity verification repeatedly.

A persistent automation profile allows trusted browser state to be retained between executions.

Using a dedicated profile also avoids mixing the test with the developer's normal browser profile.

### Result

The automation gains repeatability without disabling Salesforce security controls.

Decision 7 - Exclude the Chrome Profile From Git

The project includes:

`chrome-profile/`

### Why This Decision Was Made

A browser profile may contain:

- cookies
- trusted-device state
- cached authentication data
- local browser metadata

This information should not be stored in a public repository.

### Result
The trusted browser state remains local to the execution environment.

## Decision 8 - Avoid Brittle Salesforce Lightning Navigation Selectors

The first Accounts-navigation approach attempted to click the Salesforce Accounts tab using a locator similar to:

`//a[@title='Accounts']`

This failed because the expected element was not consistently available.

### Why This Decision Was Made

Salesforce Lightning can render navigation dynamically.

A UI selector tied to a specific navigation element can become brittle when:

- navigation structure changes
- the active Salesforce app changes
- elements are rendered differently
- the UI loads asynchronously

The MVP did not require validation of the navigation control itself.
The actual requirement was:

_**Confirm that the authenticated user can reach the Salesforce Accounts area.**_

## Result

The final test navigates directly to:

`/lightning/o/Account/list`

using the authenticated Salesforce organization URL.

This validates the intended application state while reducing unnecessary dependency on dynamic navigation markup.

## Decision 9 - Determine the Organization URL at Runtime

The Salesforce organization-specific base URL is not hardcoded.
The test reads the current authenticated URL and uses Java URI handling to extract:
- scheme
- host

### Why This Decision Was Made

Hardcoding the current Salesforce organization domain would unnecessarily couple the test to one environment.

Deriving it from the authenticated browser session makes the navigation logic easier to understand and more portable.

### Result

The test builds the Account route from the actual authenticated Salesforce host.

## Decision 10 - Validate Observable State

The MVP assertion checks whether the browser reaches the expected Account object route.

### Why This Decision Was Made

A Selenium action alone does not prove successful behavior.

For example:

`Click`

does not necessarily mean:

`Expected State Reached`


The automation therefore validates the resulting application state.

### Result

The test produces an explicit assertion and PASS / FAIL result.

## Decision 11 - Keep the MVP in a Single Test Class

The implementation currently places the primary workflow in one Java test class.

### Why This Decision Was Made

The project is a proof-of-concept, not a full enterprise automation framework.

Introducing:
- Page Object Model
- configuration services
- helper classes
- dependency injection
- reporting frameworks

would add complexity without being necessary to prove the core concept.

### Result

The code remains compact enough to explain from beginning to end.

## Decision 12 - Separate UI Validation From API Validation

This project focuses on Salesforce UI automation.

API testing is demonstrated separately in the Salesforce REST C# project.

### Why This Decision Was Made

UI testing and API testing answer different questions.

UI automation can validate:
- user-visible behavior
- browser interaction
- navigation
- authenticated application state

API testing can validate:
- integration contracts
- HTTP behavior
- response data
- error handling
- system-to-system communication

Keeping the demos separate makes each responsibility easier to understand.

### Result

The projects complement each other without mixing unrelated concerns.

## Decision 13 - Stop at the MVP Boundary

Once the test successfully demonstrated:

- authenticated Salesforce access
- trusted browser reuse
- Account navigation
- explicit validation
- successful Maven execution

the project entered code freeze.

### Why This Decision Was Made

Additional development would introduce new risk without materially improving the original proof-of-concept.

Possible additions such as:
- Page Object Model
- more Salesforce objects
- additional assertions
- richer reporting
- CI execution

may be useful later, but they are not required to prove the current goal.

### Result

The project remains stable and explainable.

## Decision Framework

The overall decision-making process can be summarized as:

```test
Observe Actual Behavior
        ↓
Identify the Real Problem
        ↓
Avoid Unnecessary Complexity
        ↓
Choose the Smallest Reliable Solution
        ↓
Validate the Result
        ↓
Document the Decision
```

### Workflow Testing Relevance

These decisions reflect patterns that also matter in workflow-driven systems.

For example:
- separate configuration failures from application failures
- understand authentication boundaries
- avoid brittle automation where stable interfaces exist
- validate downstream state instead of only user actions
- separate UI and API responsibilities
- stop adding complexity once the requirement is satisfied

In an Appian-style workflow environment, those same principles can help when testing processes that depend on:
- external systems
- user identity
- integration endpoints
- data transitions
- downstream application state
- multiple testing layers

## Engineering Takeaway

The final implementation was not produced by selecting the most complex architecture.

It was produced by repeatedly asking:

_**What behavior are we actually trying to prove?**_

and then selecting the smallest implementation that could prove that behavior reliably.
That principle guided the project from initial browser automation through authentication handling, navigation, validation, and eventual code freeze.