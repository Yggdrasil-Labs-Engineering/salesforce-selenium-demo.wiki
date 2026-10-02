# Code Walkthrough

## Overview

This page explains the current `SalesforceSmokeTest.java` implementation in engineering terms.

The goal is not to document every line of Java syntax. The goal is to explain what each section of the test is responsible for, why it exists, and how the pieces work together.

The current MVP is intentionally compact so the complete flow can be understood from a single test class.

## Imports

The test imports functionality from several areas:

- Java core libraries
- JUnit
- Selenium WebDriver
- Selenium support utilities
- Java URI handling

The main responsibilities are:

- browser automation
- explicit waiting
- assertion handling
- runtime configuration
- URL parsing
- test cleanup

## Runtime Configuration

The test begins by reading Salesforce credentials from environment variables.

```java
String username = System.getenv("SALESFORCE_USERNAME");
String password = System.getenv("SALESFORCE_PASSWORD");
```
This keeps credentials outside the source code.

The test then validates that both values are present before browser execution continues.

If either value is missing, the test stops immediately.

This creates a clear configuration failure instead of allowing the browser test to continue with invalid or incomplete input.

## Credential Visibility Check

During development, temporary diagnostic output was used to verify that the Java process could actually see the configured environment variables.

Conceptually:

```java
PowerShell
    ↓
Environment Variables
    ↓
Maven
    ↓
JVM
    ↓
System.getenv()
```

This helped distinguish between:
- environment configuration problems
- Selenium problems
- Salesforce problems

The diagnostic approach was intentionally designed to confirm only whether values existed.

Credential values themselves were never printed.

## Chrome Configuration

The test creates a ChromeOptions object before creating the browser session.
The dedicated Chrome profile is configured through:

```java
options.addArguments(
    "--user-data-dir=..."
);
```

The browser is then launched using:

```java
driver = new ChromeDriver(options);
```

This allows Selenium to reuse the trusted Salesforce browser state stored in the local automation profile.

The profile itself is excluded from source control.

## Explicit Wait Configuration

The test creates a WebDriverWait instance.

Example:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(15));
```

This is used throughout the test to wait for observable application conditions.

Examples include:
- element visibility
- element clickability
- URL transitions

The intent is to avoid arbitrary delays such as:

```java
Thread.sleep(...)
```
because fixed sleeps make UI automation slower and more brittle.

## Opening Salesforce
The browser begins at:

```java
https://login.salesforce.com/
```
This establishes the starting point for the authentication workflow.
The test then waits for the username field to become visible before interacting with it.

## Username Handling
The username field is located by its element ID.

Conceptually:

```java
wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

Once the field is visible, Selenium enters the username retrieved from the environment.

This ensures that the test interacts only after Salesforce has rendered the expected control.

## Password Flow

Salesforce login behavior was not always identical between executions.

The test therefore checks whether the password field is already present.

Conceptually:

```java
Username entered
    ↓
Check for password field
```

If the password field is not yet available, the test looks for a submit or continue control and proceeds to the next login state.

The test then waits for the password field to become visible.

This supports more than one Salesforce login presentation without hardcoding one exact screen sequence.

## Login Submission
Once the password field is available:

```java
passwordField.sendKeys(password);
```

The test locates an available submit control and clicks it.

The locator allows either:

```java
input[type='submit']
```

or:

```java
button[type='submit']
```

This gives the test limited flexibility across possible Salesforce login markup.

## Authentication Completion

After login submission, the test waits for the browser to leave:

```java
login.salesforce.com
```

Conceptually:

```java
Login Page
    ↓
Credentials Submitted
    ↓
Authentication Completes
    ↓
Browser Redirects
```

The URL transition is used as an observable sign that the browser has entered the authenticated Salesforce application.

## Reading the Authenticated URL

Once authenticated, the test reads the browser's current URL.

Java's URI class is used to extract:

- scheme
- host

Example concept:

```java
https://example.my.salesforce.com/some/path
```

becomes:

```java
https://example.my.salesforce.com
```

This prevents the organization-specific Salesforce domain from being hardcoded into the source.

## Building the Account Route

The test constructs the Salesforce Account object route from the authenticated base URL.

Conceptually:

```java
Base URL
+
/lightning/o/Account/list
```

This produces the target destination for Account validation.

The browser then navigates directly to that route.

## Why Direct Navigation Is Used

The first implementation attempted to locate the Salesforce Accounts tab through the Lightning navigation UI.

That approach depended on a locator similar to:

```java
//a[@title='Accounts']
```

The selector proved unreliable because Salesforce Lightning can render navigation dynamically.

The final implementation therefore uses the authenticated Account object route instead.

This reduces dependency on dynamic UI markup while still validating that the authenticated user can access the expected Salesforce application area.

## Account Validation

After navigating to the Account route, the test waits until the current browser URL contains:

```java
/lightning/o/Account/list
```

JUnit then asserts that the expected state was reached.

```java
Conceptually:

Expected Route
    ↓
Compare
    ↓
Current Browser Route
    ↓
PASS / FAIL
```

If successful, the test prints:

```java
PASS: Salesforce Accounts page loaded successfully.
```

## JUnit Assertion

The test uses JUnit's:

```java
assertTrue(...)
```

to turn the application state into an explicit automated test result.

If the expected Account route is present:

```java
PASS
```

If it is not:

```java
FAIL
```

This allows Maven and JUnit to report the result consistently.

## Browser Cleanup

The test class includes an @AfterEach method.

Conceptually:

```java
@AfterEach
void tearDown() {
    if (driver != null) {
        driver.quit();
    }
}
```

This ensures that Chrome and the associated WebDriver process are closed after execution.

Cleanup runs whether the main workflow passes or fails.

## Current Responsibility Map

The code can be summarized as:

```java
Environment Variables
    ↓
Provide Runtime Credentials

ChromeOptions
    ↓
Provide Trusted Browser Profile

ChromeDriver
    ↓
Control Browser

WebDriverWait
    ↓
Synchronize with Application State

Selenium Locators
    ↓
Interact with Salesforce

URI
    ↓
Determine Authenticated Organization URL

JUnit Assertion
    ↓
Validate Expected State

@AfterEach
    ↓
Clean Up Browser Session
```

## Why the Code Remains Compact

The MVP intentionally keeps the test in a single class.

A larger automation framework might separate these responsibilities into:
- page objects
- configuration classes
- authentication helpers
- navigation services
- reusable assertion libraries
- test-data objects

Those abstractions were not required to prove the current concept.

Adding them would increase framework complexity without improving the MVP's primary goal:
***Demonstrate reliable authenticated Salesforce UI validation with Selenium.***

## Engineering Takeaway

The important part of the implementation is not any one Selenium command.

The value comes from combining:

- secure runtime configuration
- synchronization with real application state
- handling external authentication behavior
- stable navigation
- explicit validation
- deterministic cleanup

Together, those pieces create a small but complete third-party UI automation workflow.