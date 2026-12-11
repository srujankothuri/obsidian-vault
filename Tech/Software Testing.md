
## 1. What is Software Testing?

Software testing is the process of evaluating a software application to verify that it works as expected, meets its requirements and is reliable enough for its intended users.

### Objectives

- Identify bugs and defects.
    
- Verify business requirements.
    
- Ensure application reliability and stability.
    
- Prevent existing features from breaking.
    
- Validate performance, security and usability.
    
- Reduce the risk of production failures.
    

---

## 2. Functional and Non-Functional Requirements

Requirements define what is expected from a software system.

### Functional Requirements (FR)

Define **what the system should do** — its features, functionalities and business logic.

Examples from an e-commerce application:

- Users should be able to register and log in.
    
- Users should be able to search for products.
    
- Users should be able to add products to their cart.
    
- Users should be able to make payments.
    
- Users should receive order confirmation emails.
    

### Non-Functional Requirements (NFR)

Define **how well the system should operate** and the constraints it must satisfy.

Examples:

- Search results should appear within 2 seconds.
    
- The application should support 100,000 concurrent users.
    
- The system should maintain 99.99% availability.
    
- Sensitive customer data should be encrypted.
    
- The application should be accessible to people with disabilities.
    

### Functional vs. Non-Functional Requirements

|Aspect|Functional|Non-Functional|
|---|---|---|
|Focus|Features and behavior|Quality and constraints|
|Question|What should it do?|How well should it work?|
|Example|User can log in|Login completes within 1 second|
|Example|User can search|Search supports 100,000 users|
|Example|User can make payments|Payments must be secure|

Non-functional requirements significantly influence system design decisions such as database selection, caching, load balancing, scaling and infrastructure.

---

## 3. Functional and Non-Functional Testing

### Functional Testing

Verifies whether the application performs its intended functions according to the specified requirements.

Examples:

- Valid credentials allow login.
    
- Invalid credentials are rejected.
    
- Discount coupons are applied correctly.
    
- Successful payments generate orders.
    

### Non-Functional Testing

Verifies whether the application meets its quality requirements and operational constraints.

Examples:

- Measuring login response time.
    
- Simulating thousands of concurrent users.
    
- Checking application security.
    
- Measuring system availability.
    

### Example: Login Feature

|Requirement|Test|Type|
|---|---|---|
|Users can log in|Enter valid credentials|Functional|
|Invalid passwords are rejected|Enter incorrect credentials|Functional|
|Users can reset passwords|Test password reset flow|Functional|
|Login completes within 1 second|Measure response time|Non-functional|
|Support 10,000 concurrent logins|Simulate concurrent users|Non-functional|
|Passwords are securely stored|Verify password hashing|Security|

An application can pass functional testing while failing non-functional testing.

For example, login works correctly but takes 8 seconds instead of the required 1 second.

### Quick Reference

|Concept|Question|
|---|---|
|Functional requirement|What should it do?|
|Non-functional requirement|How well should it work?|
|Functional testing|Is it doing what it should?|
|Non-functional testing|Is it doing it well enough?|

---

## 4. Software Testing Lifecycle — Practical Workflow

Consider an e-commerce application like Amazon.

|Phase|Testing|
|---|---|
|Requirements and design|Static testing|
|Development|Unit and component testing|
|Component integration|Integration and API testing|
|New build deployment|Smoke testing|
|QA environment|Functional, system and E2E testing|
|Quality validation|Non-functional testing|
|Bug fixes and changes|Retesting, sanity and regression testing|
|Pre-production|UAT, alpha and beta testing|
|Production|Production smoke and synthetic testing|

This is an illustrative workflow, not a mandatory sequence. In modern Agile and CI/CD environments, many of these tests run repeatedly, automatically and in parallel.

---

## 5. Types of Software Testing

### 5.1 Static Testing

Testing software artifacts without executing the application.

Examples:

- Requirement reviews.
    
- Architecture reviews.
    
- Code reviews.
    
- Static code analysis.
    
- Identifying missing or ambiguous requirements.
    

**Example:** A requirement allows customers to cancel orders but does not specify whether cancellation is allowed after shipment.

**Purpose:** Identify problems as early as possible.

### 5.2 Unit Testing

Testing individual functions, methods or classes in isolation.

**Example:** Testing a function called `calculateDiscount()`.

|Input|Expected output|
|---|---|
|$100, 10% discount|$90|
|$100, 0% discount|$100|
|$100, 100% discount|$0|
|Invalid negative discount|Error|

**Purpose:** Verify that individual pieces of code work correctly.

**Tools:** JUnit, pytest, Jest, Vitest.

### 5.3 Component Testing

Testing an individual software component independently.

**Example:** Testing the shopping cart component without connecting it to the actual payment service.

- Adding products.
    
- Removing products.
    
- Updating quantities.
    
- Calculating totals.
    

**Purpose:** Verify that an individual component functions correctly.

### 5.4 Integration Testing

Testing whether different components or services communicate and work together correctly.

**Example:**

Frontend → Backend API → Database → Payment Service

When a customer places an order, verify that the backend processes the payment and stores the order correctly.

**Purpose:** Identify problems in communication and data exchange between components.

### 5.5 API Testing

Testing API endpoints directly, without necessarily interacting with the frontend.

|API request|Expected response|
|---|---|
|`GET /products`|200 OK|
|`POST /orders` with valid data|201 Created|
|Invalid request|400 Bad Request|
|Unauthenticated request|401 Unauthorized|
|Forbidden request|403 Forbidden|

**Purpose:** Verify API responses, validation, authentication, authorization and business logic.

**Tools:** Postman, REST Assured, Supertest, pytest.

### 5.6 Smoke Testing

A quick, broad test performed to verify whether the critical functionalities of a new build are working.

**Example:**

- Does the application launch?
    
- Can users log in?
    
- Are products displayed?
    
- Can users access checkout?
    

If critical functionalities fail, the build may be rejected before detailed testing begins.

**Purpose:** Determine whether the build is stable enough for further testing or use.

**Characteristics:**

- Broad but shallow.
    
- Covers critical features.
    
- Usually quick to execute.
    
- Commonly performed after builds and deployments.
    

**Origin:** The term is commonly associated with hardware testing, where engineers powered on equipment to check for obvious failures such as smoke.

### 5.7 System Testing

Testing the entire integrated application as a complete system against its requirements.

**Example:** Testing the combined frontend, backend, database, payment and notification services.

**Purpose:** Verify the behavior of the complete software system.

System testing can include both functional and non-functional tests.

### 5.8 End-to-End Testing (E2E)

Testing a complete real-world user journey from beginning to end.

**Example:**

1. Customer registers.
    
2. Customer logs in.
    
3. Customer searches for a product.
    
4. Customer adds the product to the cart.
    
5. Customer enters a delivery address.
    
6. Customer completes payment.
    
7. Customer receives order confirmation.
    
8. Customer tracks the order.
    

**Purpose:** Verify that the complete user workflow works across the required components and services.

**Tools:** Playwright, Cypress, Selenium.

### 5.9 Retesting (Confirmation Testing)

Testing whether a specific previously identified defect has been fixed.

**Example:** A customer reports that discount coupons are not working. After the developer fixes the issue, the tester repeats the previously failing test.

**Purpose:** Confirm that a specific bug has been resolved.

### 5.10 Sanity Testing

Focused testing performed after a relatively small change or bug fix.

**Example:** After fixing a coupon-related bug, test:

- Applying coupons.
    
- Removing coupons.
    
- Updating cart totals.
    

**Purpose:** Quickly verify that the affected functionality behaves reasonably.

The exact distinction between smoke and sanity testing can vary between organizations.

### 5.11 Regression Testing

Testing whether new code changes have unintentionally broken previously working functionality.

**Example:** Amazon introduces Apple Pay as a new payment method.

Regression testing verifies that:

- Visa payments still work.
    
- Mastercard payments still work.
    
- PayPal still works.
    
- Discount coupons still work.
    
- Refunds still work.
    
- Taxes and shipping calculations are unaffected.
    

**Purpose:** Detect unintended side effects of software changes.

**Characteristics:**

- Performed after code changes.
    
- Covers existing functionality that may be affected.
    
- Can be selective or comprehensive.
    
- Frequently automated through CI/CD pipelines.
    

### 5.12 User Acceptance Testing (UAT)

Testing performed by intended users or business stakeholders to determine whether the application meets actual business needs.

**Example:** A business owner verifies that checkout, refund and discount policies match the company's requirements.

**Purpose:** Determine whether the software is acceptable for its intended use.

### 5.13 Alpha Testing

Pre-release testing performed in a controlled environment, typically within the organization.

**Purpose:** Identify problems before exposing the application to a wider audience.

### 5.14 Beta Testing

Pre-release testing performed by a limited group of external or real-world users.

**Purpose:** Collect real-world feedback and identify issues before a wider release.

### 5.15 Production Smoke Testing

Performing basic critical-functionality checks immediately after deploying to production.

**Example:** Verify that the live website loads, authentication works and products are displayed.

Use safe test accounts and controlled transactions where appropriate.

**Purpose:** Verify that the production deployment is operational.

### 5.16 Synthetic Testing

Automated scripts periodically simulate user actions against a running application.

**Example:** Every five minutes, a script checks whether the website loads and product search works.

**Purpose:** Continuously detect availability and functionality problems.

---

## 6. Non-Functional Testing Types

|Testing type|Purpose|Example|
|---|---|---|
|Performance testing|Measure system speed and efficiency|How quickly does a page load?|
|Load testing|Evaluate expected workload|Can it handle 10,000 users?|
|Stress testing|Evaluate behavior beyond normal capacity|At what point does the system fail?|
|Spike testing|Evaluate sudden workload increases|What happens during a flash sale?|
|Soak testing|Evaluate sustained workload|Can it run for 72 hours under load?|
|Scalability testing|Evaluate ability to handle growth|Can adding servers increase capacity?|
|Security testing|Identify vulnerabilities|Can users access unauthorized data?|
|Usability testing|Evaluate ease of use|Can customers easily place orders?|
|Accessibility testing|Evaluate accessibility|Does it support screen readers?|
|Compatibility testing|Evaluate different environments|Does it work on Safari and Chrome?|
|Reliability testing|Evaluate consistent operation|Does it operate without frequent failures?|
|Recovery testing|Evaluate recovery after failures|Can it recover after a database crash?|

### Performance Testing Subtypes

Performance testing is an umbrella term that includes:

- **Load testing:** Expected traffic.
    
- **Stress testing:** Beyond expected capacity.
    
- **Spike testing:** Sudden traffic increases.
    
- **Soak testing:** Sustained traffic over long periods.
    
- **Scalability testing:** Ability to handle increasing workloads.
    

**Tools:** Apache JMeter, k6, Locust, Gatling.

---

## 7. Smoke vs. Sanity vs. Regression vs. Retesting

|Aspect|Smoke|Sanity|Regression|Retesting|
|---|---|---|---|---|
|Purpose|Verify basic build stability|Verify affected functionality|Detect unintended side effects|Confirm a bug fix|
|Scope|Critical features|Changed areas|Existing functionality|Specific defect|
|Depth|Shallow|Focused|Variable, often detailed|Specific|
|When|New build or deployment|Small change or fix|Code changes|Bug fix|

### Practical Example

Suppose Amazon fixes a bug in the discount coupon feature.

- **Smoke testing:** Check whether the application launches, login works and checkout opens.
    
- **Retesting:** Check whether the previously failing coupon now works.
    
- **Sanity testing:** Check coupon application, removal and cart totals.
    
- **Regression testing:** Check whether the change broke payments, refunds, shipping calculations or other existing features.
    

### Smoke Testing vs. Regression Testing

Smoke testing and regression testing can overlap.

A test that verifies whether users can log in can be both:

- A smoke test when checking basic build stability.
    
- A regression test when checking whether recent changes broke authentication.
    

The difference is not necessarily what is tested, but **why it is tested and how thoroughly it is tested**.

Smoke test suites are often a small subset of regression test suites.

---

## 8. Classification of Software Testing

Not all testing types belong to the same category.

### Based on Testing Level — Scope

How much of the application is being tested?

- Unit testing.
    
- Component testing.
    
- Integration testing.
    
- System testing.
    
- Acceptance testing.
    

### Based on Objective

What quality or behavior is being verified?

- Functional testing.
    
- Non-functional testing.
    
- Performance testing.
    
- Security testing.
    
- Usability testing.
    
- Accessibility testing.
    

### Based on Changes and Builds

Why are we running the tests?

- Smoke testing.
    
- Sanity testing.
    
- Regression testing.
    
- Retesting.
    

### Based on Knowledge of Implementation

|Type|Description|
|---|---|
|Black-box testing|Tests external behavior without requiring knowledge of internal implementation|
|White-box testing|Tests internal code, logic and execution paths|
|Gray-box testing|Tests with partial knowledge of internal implementation|

### Based on Execution Method

|Type|Description|
|---|---|
|Manual testing|A human executes the tests|
|Automated testing|Scripts or software execute the tests|

### Based on Execution of Code

|Type|Description|
|---|---|
|Static testing|Testing without executing the software|
|Dynamic testing|Testing by executing the software|

These classifications overlap. A single test can simultaneously be an **automated, black-box, functional, end-to-end regression test**.

---

## 9. Practical Example — Adding Apple Pay

Suppose Amazon already supports credit cards and PayPal. The development team introduces Apple Pay.

|Step|Testing type|What is tested?|
|---|---|---|
|1|Static testing|Review requirements and implementation|
|2|Unit testing|Test payment validation functions|
|3|Integration testing|Verify communication with Apple Pay services|
|4|API testing|Validate payment endpoints|
|5|Smoke testing|Verify critical functionality of the new build|
|6|Functional testing|Verify successful and failed Apple Pay payments|
|7|E2E testing|Complete an order using Apple Pay|
|8|Regression testing|Verify existing payment methods still work|
|9|Performance testing|Measure payment processing time|
|10|Security testing|Verify protection of payment information|
|11|UAT|Obtain business acceptance|
|12|Production smoke testing|Verify deployment success|
|13|Synthetic testing|Continuously monitor critical functionality|

The order may vary depending on the team's development and deployment practices.

---

## 10. Testing Tools

|Tool|Common use|
|---|---|
|JUnit|Java unit testing|
|pytest|Python testing|
|Jest|JavaScript and TypeScript testing|
|Vitest|JavaScript and TypeScript testing|
|Mockito|Mocking dependencies in Java|
|Postman|API testing|
|Supertest|Node.js HTTP API testing|
|Playwright|Browser automation and E2E testing|
|Cypress|Frontend and E2E testing|
|Selenium|Browser automation|
|JMeter|Performance and load testing|
|k6|Performance and load testing|
|Locust|Python-based load testing|
|SonarQube|Static code analysis|
|OWASP ZAP|Web application security testing|
|PIT|Java mutation testing|
|GitHub Actions|Automating tests in CI/CD|

---

## 11. Quick Revision Cheat Sheet

|Testing type|Question it answers|
|---|---|
|Static|Can we identify problems without executing the code?|
|Unit|Does this individual function work?|
|Component|Does this individual component work?|
|Integration|Do these components work together?|
|API|Does this endpoint behave correctly?|
|Smoke|Is this build fundamentally working?|
|Functional|Does the feature work as required?|
|Non-functional|Does it meet quality and operational requirements?|
|System|Does the complete system work as specified?|
|E2E|Does the entire user journey work?|
|Retesting|Has this specific bug been fixed?|
|Sanity|Does the affected functionality work reasonably?|
|Regression|Did the change break existing functionality?|
|Performance|How fast and efficient is the application?|
|Load|Can it handle expected traffic?|
|Stress|What happens beyond its capacity?|
|Spike|Can it handle sudden traffic increases?|
|Soak|Can it handle sustained traffic?|
|Security|Is the application adequately protected?|
|UAT|Does it meet actual business needs?|
|Alpha|Is it ready for wider pre-release testing?|
|Beta|How does it behave with real-world users?|
|Synthetic|Is the running application still operational?|

---

## 12. Key Takeaways

- Functional requirements define what the system should do.
    
- Non-functional requirements define quality expectations and constraints.
    
- Requirements specify expectations; tests verify those expectations.
    
- Smoke testing checks basic build stability.
    
- Regression testing checks for unintended side effects of changes.
    
- Retesting confirms a particular defect has been fixed.
    
- Testing levels, objectives and execution methods are different classifications.
    
- A single test can belong to multiple testing categories.
    
- Testing is a continuous activity throughout software development, not just a final phase.
    
- Not every application requires every type of testing.
    
- Passing all tests does not guarantee that software is completely bug-free.
    

---

## Related Notes

- [[Software Development Lifecycle (SDLC)]]
    
- [[Software Testing Life Cycle (STLC)]]
    
- [[Functional and Non-Functional Requirements]]
    
- [[System Design]]
    
- [[CI-CD]]
    
- [[Test Driven Development (TDD)]]
    
- [[Behavior Driven Development (BDD)]]
    
- [[Test Pyramid]]
    
- [[Code Coverage]]
    
- [[Mutation Testing]]
    
- [[Mocking and Stubbing]]
    
- [[Performance Testing]]
    
- [[Software Quality Assurance (SQA)]]