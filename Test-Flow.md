# Test Flow

## Overview

The Salesforce Selenium Demo follows a small, deterministic workflow.

The purpose of the test flow is to validate that Selenium can:

- start an automated browser session
- authenticate into Salesforce
- establish a usable authenticated state
- navigate to the Salesforce Accounts area
- verify that the expected application state was reached
- cleanly report PASS / FAIL

The flow is intentionally narrow so that each step can be understood and diagnosed independently.

## High-Level Test Flow

```text
Start Test
    ↓
Read Environment Variables
    ↓
Launch Chrome with Dedicated Profile
    ↓
Open Salesforce Login Page
    ↓
Enter Username
    ↓
Enter Password
    ↓
Submit Login
    ↓
Wait for Authentication to Complete
    ↓
Determine Authenticated Salesforce Base URL
    ↓
Navigate to Account Object Route
    ↓
Validate Account Route
    ↓
PASS / FAIL
    ↓
Close Browser

## Step 1 - Read Runtime Configuration
The test first retrieves the Salesforce credentials from environment variables:

text ```
SALESFORCE_USERNAME
SALESFORCE_PASSWORD
```

The Java test assesses these values through: 

text ```
System.getenv()
```

This allows the test to use runtime configuration without storing credentials in the repository.

If either variable is unavailable, the test stops before attempting browser automation.

This creates an early and explicit failure condition instead of allowing the test to continue with incomplete configuration.

## Step 2 - Launch Chrome

Selenium creates a new ChromeDriver instance.
The browser is launched with a dedicated Chrome profile used by this project.
Conceptually:
JUnit Test
    ↓
ChromeOptions
    ↓
Dedicated Automation Profile
    ↓
ChromeDriver
    ↓
Google Chrome

The profile allows Salesforce to retain trusted-browser information between test executions.
The profile directory is excluded from Git and remains local to the execution environment.

## Step 3 - Open Salesforce

The test navigates to:
https://login.salesforce.com/

An explicit wait is created so that the test can react to actual application state instead of relying on fixed delays.
The test does not assume that Salesforce will render every element immediately.

## Step 4 - Locate the Username Field
The test waits until the Salesforce username field is visible.
Once available, Selenium enters the username obtained from the runtime environment.
This demonstrates a basic but important automation principle:
Wait for expected state
        ↓
Interact with element

rather than:
Sleep for arbitrary time
        ↓
Hope element exists

## Step 5 - Handle the Login Flow
Salesforce login behavior can vary depending on the browser session and security state.
The test accounts for the possibility that the password field may not initially be available.
The flow is:
Enter Username
    ↓
Check for Password Field
    ↓
Password Available?
   /          \
 Yes          No
  ↓            ↓
Continue     Submit / Continue
               ↓
          Wait for Password

Once the password field is available, the test enters the password and submits the login request.

## Step 6 - Authentication and Identity Verification

During development, Salesforce identified new automated browser sessions as untrusted sessions and requested additional identity verification.
The test does not attempt to bypass this security control.
Instead, a dedicated Chrome profile was established and manually trusted through the normal Salesforce verification process.
After the profile became trusted, later executions could reuse that browser state.
This separates two responsibilities:
Security Enrollment
    = performed legitimately by the user

Automated Validation
    = performed by Selenium

## Step 7 - Confirm Authentication Completed

After login submission, Selenium waits for the browser to leave the Salesforce login URL.
The test waits for this condition:
Current URL no longer contains:
login.salesforce.com

This is used as an indication that the authentication process has completed and the browser has entered the Salesforce application.

## Step 8 - Determine the Salesforce Organization URL

Salesforce redirects the authenticated session to the organization-specific domain.
Rather than hardcoding that domain into the test, the application reads the current authenticated URL.
Java's URI class is used to extract:
- scheme
- host
Example concept:
Authenticated URL
    ↓
https://organization.example.salesforce.com/...
    ↓
Extract
    ↓
https://organization.example.salesforce.com

This base URL is then reused for Salesforce navigation.

## Step 9 - Navigate to Accounts

The initial implementation attempted to find and click the Salesforce Accounts navigation tab.
That approach depended on Salesforce Lightning UI markup and proved unreliable.
The final flow navigates directly to the authenticated Account object route:
/lightning/o/Account/list

The destination becomes:
Authenticated Salesforce Base URL
+
/lightning/o/Account/list

This allows the test to validate Account access without depending on dynamically rendered navigation controls.

## Step 10 - Validate Expected State

After navigation, Selenium waits for the browser URL to contain:
/lightning/o/Account/list

JUnit then performs an assertion against the current URL.
Conceptually:
Expected State
    =
Salesforce Account List Route

Actual State
    =
Current Browser URL

Compare
    ↓
PASS / FAIL

If the expected route is reached, the test prints:
PASS: Salesforce Accounts page loaded successfully.

## Step 11 - JUnit Result

JUnit records the result of the test execution.

A successful run produces output similar to:

Tests run: 1
Failures: 0
Errors: 0
Skipped: 0

BUILD SUCCESS

A failed assertion, missing element, authentication problem, or timeout causes the Maven test execution to report failure.

## Step 12 - Browser Cleanup
The test uses the JUnit @AfterEach lifecycle hook.
After test execution:
driver.quit();

is called when a browser session exists.
This closes the automated browser and releases the WebDriver process.

### PASS Conditions
The current MVP passes when:
- runtime credentials are available
- Salesforce login completes
- an authenticated Salesforce session is established
- the Account object route loads successfully
- the expected URL condition is satisfied

### FAIL Conditions
The test can fail when:
- required environment variables are missing
- Salesforce login fields cannot be located
- authentication does not complete
- identity verification prevents automated progression
- the authenticated route is unavailable
- the Account page does not load
- an explicit wait reaches its timeout
- the final JUnit assertion fails

### Why the Flow Is Kept Small
The test deliberately validates one primary business capability:
Can an authenticated Selenium session successfully reach the Salesforce Accounts area?

Keeping the workflow narrow provides several benefits:
- failures are easier to diagnose
- test intent remains clear
- infrastructure problems are easier to distinguish from application failures
- the demo is easy to explain
- future scenarios can be added independently if justified

### Workflow Testing Relevance
The same test-flow pattern can be applied to larger workflow-driven systems.
For example:
Business Process Begins
        ↓
User or System Action
        ↓
Authentication / Authorization
        ↓
Application State Changes
        ↓
Third-Party System Interaction
        ↓
Expected Downstream Result
        ↓
Validation

In an Appian-style workflow environment, similar automation could help validate that a process successfully reaches an external platform, produces the expected downstream state, and presents the correct result to the user.
The Salesforce Selenium Demo validates only one layer of that larger model, but the underlying approach is transferable:
- identify the expected state transition
- wait for observable behavior
- validate the result
- report an explicit outcome