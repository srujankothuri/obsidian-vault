
Let's take Amazon as an example.

### **Functional requirements (FR)**

These define the features, functionalities and behaviors of the application.

- Users should be able to register and log in.
    
- Users should be able to search for products.
    
- Users should be able to add products to their cart.
    
- Users should be able to make payments.
    
- Users should receive an order confirmation email.
    

Without these, the application cannot perform its intended functions.

### **Non-functional requirements (NFR)**

These define the quality, performance and constraints of the application.

- Search results should appear within 2 seconds.
    
- The application should support 100,000 concurrent users.
    
- The system should maintain 99.99% availability.
    
- Sensitive customer data should be encrypted.
    
- The application should be accessible to people with disabilities.
    

Even if all the features work, the application might still be unacceptable if it fails to meet these requirements.

## **2. Functional vs. non-functional testing**

Once developers implement these requirements, testers verify them.

**Functional requirements**

What should it do?

**Functional testing**

Does it do what was specified?

**Non-functional requirements**

How well should it work?

**Non-functional testing**

Does it meet the quality standards and constraints?

## **3. Understanding through the same feature**

Suppose you are developing a **login feature**.

|Aspect|Functional|Non-functional|
|---|---|---|
|Requirement|Users should be able to log in|Login should complete within 1 second|
|Testing|Check whether valid credentials allow login|Measure login response time|
|Requirement|Invalid passwords should be rejected|Support 10,000 simultaneous logins|
|Testing|Enter an incorrect password|Simulate 10,000 concurrent users|
|Requirement|Users should be able to reset passwords|Passwords must be stored securely|
|Testing|Verify the password reset workflow|Verify secure password hashing|

Imagine the following test results:

### **Login feature — Test results**

Login with valid credentials

Pass

Reject invalid credentials

Pass

Password reset

Pass

**Functional testing**

3/3 passed

**Login response time**

Expected: Within 1 secondActual: 8 seconds

Fail

**Concurrent user capacity**

Expected: 10,000 usersActual: 500 users

Fail

**Non-functional testing**

0/2 passed

Here, the login feature is functionally correct but fails to meet the non-functional requirements.

## **4. Types of testing under each category**

|Functional testing|Non-functional testing|
|---|---|
|Business logic testing|Performance testing|
|Input validation testing|Load testing|
|Workflow testing|Stress testing|
|Functional API testing|Scalability testing|
|Functional end-to-end testing|Reliability testing|
|Functional regression testing|Usability testing|
|Functional acceptance testing|Accessibility testing|
|Authorization behavior testing|Security testing|