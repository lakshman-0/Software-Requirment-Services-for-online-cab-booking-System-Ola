# Software Requirements Specification

## Online Cab Booking System (Ola App)

Prepared By: [G Sai Lakshman Naidu]

## 1. Introduction

### 1.1 Purpose

This document is meant to delineate the features of the Online Cab Booking (OCB) system, so as to serve as a guide to the developers on one hand and a software validation document for the prospective client on the other. The system specializes in providing cab booking services across multiple cities, allowing users to book a cab from any location in a selected city using various vehicle types ranging from bikes to premium cars. With the fast pace of modern life, people no longer want to wait at a bus stop or struggle to find a ride, and this system offers a quick, reliable alternative at affordable rates, with options such as ride choice and pickup location selection.

### 1.2 Scope

This system allows a registered customer to book a cab, track the assigned driver, make payment for the ride, view ride history, and cancel a booking before the driver arrives. It also allows drivers to accept or reject ride requests and update their availability, and allows an administrator to manage drivers, customers, fares, and complaints.

### 1.3 Overview

This system provides an easy solution for customers to book a cab without having to physically search for one, and for drivers to find passengers through a single platform. The document first describes the system's general description and the type of users it serves, followed by the functional and non-functional requirements, interface descriptions, data flow, use cases, and test cases used to validate the system.

### 1.4 Definitions

- OCB – Online Cab Booking
- SRS – Software Requirement Specification
- GUI – Graphical User Interface
- ETA – Estimated Time of Arrival
- Stakeholder – The person who will participate in the system, e.g., Customer, Driver, Administrator

## 2. General Description

### 2.1 Product Perspective

The Online Cab Booking (OCB) application specializes in providing an online platform for a user to get a cab quickly for any location within a selected city. A person can book a cab from their office or home for immediate pickup or for a fixed future time, allowing them to reach their destination without wasting time searching for transport.

### 2.2 Product Functions

The software provides a reliable network connecting customers and drivers through a mobile application and a web interface. It enables customers to easily search for and book a nearby cab, choose a vehicle type, track the driver's location in real time, and pay through multiple payment options. Drivers can view and accept ride requests, navigate to the pickup and drop locations, and receive payments for completed trips. The administrator can monitor all bookings, manage driver registrations, set fare rules, and handle customer complaints.

### 2.3 User Characteristics

There are three types of users of this system:

- **Customer** – Any person who registers on the platform to book a cab. No technical expertise is required; only basic familiarity with using a smartphone or web browser.
- **Driver** – A registered individual who owns or operates a vehicle and accepts ride requests through the application.
- **Administrator** – A technically skilled staff member responsible for approving driver registrations, managing fares, and resolving disputes.

## 3. Specific Requirements

### 3.1 Functional Requirements

**3.1.1 Registration**
A new user (customer or driver) must register with basic details such as name, phone number, email, and (for drivers) vehicle and license details. An unregistered user cannot book or accept a ride.

**3.1.2 Login**
A registered user logs in using a valid phone number/email and an OTP or password.

**3.1.3 Cab Search and Booking**
After logging in, the customer enters the pickup and drop locations, selects a vehicle type, and confirms the booking. The system matches the request with the nearest available driver.

**3.1.4 Ride Tracking**
Once a booking is confirmed, the customer can track the driver's live location and estimated time of arrival on a map.

**3.1.5 Cancellation**
The customer or driver can cancel a ride before the trip starts; a cancellation fee may apply depending on the timing.

**3.1.6 Payment**
At the end of the ride, payment can be made through multiple modes: cash, credit/debit card, UPI, or in-app wallet. Security for online payments is provided through a secure third-party payment gateway.

**3.1.7 Rating and Feedback**
After the ride, both the customer and the driver can rate each other and leave feedback.

**3.1.8 Logout**
After completing a ride or browsing the application, the user is logged out of the session.

**3.1.9 Report Generation**
After every ride, the system generates a trip receipt as a PDF, which is sent to the customer's registered email and stored in the system database for billing and analytics.

### 3.2 Technical Issues

This system follows a client-server architecture with a mobile application (Android/iOS) as the client and a backend server handling requests. It requires a real-time location tracking service (such as GPS integration), a notification service for ride alerts, and a secure database to store user, driver, and transaction data. The backend can be built using a framework such as Node.js, Django, or Spring Boot, with a database such as MySQL or PostgreSQL, and should support commonly used mobile OS versions and web browsers.

### 3.3 User Interface Description

The key interfaces of the system include:

1. **Login/Registration Page** – Allows a new or existing user to sign in using phone number, email, and OTP/password.
2. **Home/Booking Page** – Displays a map, lets the user enter pickup and drop locations, and choose a vehicle type.
3. **Ride Tracking Screen** – Shows the driver's live location, vehicle details, and ETA.
4. **Payment Screen** – Displays the fare breakdown and available payment options.
5. **Trip History/Receipt Page** – Lists past rides and allows the user to download the PDF receipt.
6. **Driver Dashboard** – Lets drivers view incoming ride requests, accept/reject them, and navigate to the customer.
7. **Admin Panel** – Allows the administrator to manage drivers, view bookings, and handle complaints.

**App Screens**

![Login screen](images/ola-login.jpeg)

*Login screen*

![Registration screen](images/ola-register.jpeg)

*Account setup/registration screen*

![Home and booking screen](images/ola-home.jpeg)

*Home screen with destination search*

## 4. Non-Functional Requirements

### 4.1 Reliability

The system stores data on redundant servers with automatic failover so that a single server failure does not interrupt service. Regular database backups ensure that ride and payment data is not lost.

### 4.2 Availability

The system should be available 24x7 since cab bookings can occur at any time. In case of server failure, a fallback page or cached data should be shown until service is restored.

### 4.3 Security

All sensitive data, including payment details and personal information, is encrypted using SSL during transmission. The system verifies driver identity during registration and does not store plain-text passwords. Access to the backend/admin panel is restricted to authenticated administrators only.

### 4.4 Maintainability

The system is built with a modular architecture, separating the customer app, driver app, and admin panel, so that each module can be updated or fixed independently without affecting the others.

### 4.5 Portability

Since the customer and driver apps are built for widely used mobile platforms and the admin panel is web-based, the system can run on different devices (smartphones, tablets, laptops) and operating systems (Android, iOS, Windows, Linux) without major changes.

## 5. Data Flow Diagram

**Level 0 (Context Level):** The Customer and Driver send requests (booking, ride acceptance) to the OCB System, which returns responses (driver details, ETA, receipts) back to them. The Administrator sends management inputs (fare rules, approvals) and receives reports from the system.

**Level 1 (Major Processes):**

| Process | Input | Output |
| --- | --- | --- |
| 1. Registration/Login | User details, credentials | Authenticated session |
| 2. Book Ride | Pickup/drop location, vehicle type | Matched driver, fare estimate |
| 3. Track Ride | Ride ID | Live driver location, ETA |
| 4. Process Payment | Payment details | Payment confirmation, receipt |
| 5. Generate Report | Completed ride data | PDF receipt, admin analytics |

## 6. Use Case Diagram

The following table represents the use cases for each actor (in place of a graphical diagram):

| Actor | Use Cases |
| --- | --- |
| Visitor | Visit Site, Create New Account |
| Customer | Login, Book Cab, Track Ride, Make Payment, Cancel Ride, Give Feedback, View Ride History, Logout |
| Driver | Login, View Ride Requests, Accept/Reject Ride, Navigate to Location, Receive Payment, Logout |
| Administrator | Approve/Reject Driver Registration, Manage Fare Rules, View All Bookings, Handle Complaints, Logout |

## 7. Test Cases

| Test ID | Description | Input | Expected Output |
| --- | --- | --- | --- |
| TC01 | Register a new customer | Valid name, phone, email | Account created successfully |
| TC02 | Login with valid credentials | Registered phone/email + OTP | User logged in, home page shown |
| TC03 | Login with invalid credentials | Wrong OTP/password | Error message, access denied |
| TC04 | Book a cab with valid locations | Pickup and drop address | Nearest driver assigned, fare shown |
| TC05 | Cancel a ride before pickup | Active booking, cancel request | Ride cancelled, cancellation fee (if applicable) shown |
| TC06 | Make payment via UPI | Valid UPI ID, completed ride | Payment successful, receipt generated |
| TC07 | Driver rejects a ride request | Incoming ride request | Request passed to next available driver |
| TC08 | Generate trip receipt | Completed ride | PDF receipt emailed to customer |

## 8. References

1. Sommerville, I., *Software Engineering*, Pearson Education.
2. IEEE Recommended Practice for Software Requirements Specifications (IEEE 830).
3. Ola Cabs official website (for service and operational context).
