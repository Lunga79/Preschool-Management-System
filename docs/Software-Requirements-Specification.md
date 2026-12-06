# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

**Project Title:** Little Stars Preschool Digital Services System  
**Document Type:** Software Requirements Specification  
**Document Version:** 1.0  
**System Classification:** Web-Based Information Management System  
**Application Architecture:** Client-Server Architecture  
**Backend Technology:** PHP  
**Database Management System:** MySQL  
**Frontend Technologies:** HTML5, CSS3 and JavaScript  
**Development Environment:** XAMPP  
**Email Integration:** PHPMailer and Gmail SMTP  
**Target Users:** Website Visitors, Parents/Guardians, Employment Applicants and School Administrators

---

# 1. INTRODUCTION

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) is to define the functional, non-functional, technical and operational requirements of the Little Stars Preschool Digital Services System.

The document establishes a formal description of the system's intended capabilities, architectural environment, user interactions, information-processing activities, database requirements, external interfaces, security considerations and acceptance criteria.

It provides a common technical reference for the project developer, institutional stakeholders, system administrators, testers and personnel responsible for future maintenance.

The specification also establishes a basis for evaluating the system against its intended requirements. It identifies the services the application provides, the information it processes, the conditions governing its operations and the limitations of its current scope.

This document will guide the preparation of subsequent technical documentation, including system architecture diagrams, use-case models, Data Flow Diagrams (DFDs), Entity Relationship Diagrams (ERDs), database documentation, interface documentation and software testing records.

## 1.2 Project Background

Educational institutions require reliable ways of communicating institutional information, publishing school activities and making relevant services accessible to prospective parents and employees.

When these activities depend exclusively on manual communication, physical submissions or disconnected information channels, institutions may experience delays in distributing information, difficulties maintaining consistent content and increased administrative effort.

The absence of a centralised online platform can also make it difficult for prospective parents and employment applicants to obtain information about the institution and submit the required documentation remotely.

The Little Stars Preschool Digital Services System addresses these requirements through a database-driven web application that combines a public institutional website with selected administrative and application-processing functions.

The public interface provides access to institutional information, photographs, school calendar events, employment opportunities and electronic application facilities.

The administrative interface provides authenticated access to selected content-management operations. These include maintaining gallery content, publishing employment vacancies and managing calendar events.

The application also processes electronic admission and employment applications. Submitted information is stored in a MySQL database, while supporting documents are maintained in designated server directories. The application uses PHPMailer and Gmail SMTP for configured email communication.

The system therefore provides a centralised digital channel for institutional information delivery, selected website administration and electronic application submission.

## 1.3 Problem Statement

Little Stars Preschool requires an accessible digital platform through which members of the public can obtain institutional information and prospective parents and employees can interact with the school.

Without an integrated platform, the institution may encounter the following operational challenges:

1. **Information accessibility:** Parents, guardians and prospective employees may have difficulty obtaining institutional information and school announcements remotely.
2. **Fragmented communication:** Information about school activities, admissions and employment opportunities may be distributed through separate communication channels.
3. **Manual application submission:** Applicants may depend on physical submissions or separate communication methods to provide personal information and supporting documents.
4. **Document organisation:** Application information and supporting documents may be difficult to organise when they are handled independently.
5. **Content maintenance:** Updating school photographs, employment vacancies and calendar events may require direct technical intervention if administrative interfaces are unavailable.
6. **Application acknowledgement:** Applicants may not receive timely confirmation that their submissions have been received.
7. **Administrative workload:** Repetitive information distribution and application-related communication may increase the workload of school personnel.

The system addresses these challenges by providing centralised online information access, structured application forms, database-backed content management, document uploads and configured email communication.

## 1.4 Project Objectives

### 1.4.1 General Objective

To develop and implement a database-driven web-based digital services system that improves institutional information accessibility, facilitates electronic application submission and supports the administration of selected website content at Little Stars Preschool.

### 1.4.2 Specific Objectives

The system aims to:

1. Provide a centralised public website for presenting institutional information.
2. Organise website navigation to provide access to the principal public services.
3. Provide a gallery through which school photographs can be published and viewed.
4. Provide a calendar through which school activities and events can be published.
5. Support the creation, retrieval, modification and deletion of employment vacancy information.
6. Provide an electronic admission application facility for parents and guardians.
7. Provide an electronic employment application facility for prospective employees.
8. Store application records and website content in a centralised relational database.
9. Support the storage of uploaded images and application documents.
10. Integrate email communication for configured administrative notifications and applicant acknowledgements.
11. Restrict administrative operations through administrator authentication and session verification.
12. Establish an application structure that can be maintained and extended in subsequent development phases.

## 1.5 Scope of the System

The system covers public institutional information delivery, selected website content-management operations and electronic application submission.

Its scope consists of the following subsystems.

### 1.5.1 Public Website Subsystem

The public website provides visitors with access to institutional information through designated web pages.

Its principal functions include:

- Homepage presentation.
- Institutional information.
- Gallery access.
- School calendar access.
- Careers and employment opportunity access.
- Navigation between public website sections.
- Access to the admission application facility.

### 1.5.2 Gallery Management Subsystem

The gallery subsystem supports the uploading, storage and retrieval of school photographs.

The administrative interface allows an authorised administrator to submit image files with associated descriptive information, including category and description.

Image metadata is stored in the database, while the corresponding image files are maintained in the designated upload directory.

The public gallery retrieves available records and displays their associated images.

### 1.5.3 School Calendar Management Subsystem

The calendar subsystem supports the publication and maintenance of school events.

The administrator can create, retrieve, modify and delete calendar records. The database structure identifies the principal event attributes as the event title, scheduled date and description.

The public calendar retrieves and displays available events.

### 1.5.4 Employment Opportunity Management Subsystem

The employment opportunity subsystem supports the publication and maintenance of job vacancies.

The administrator can create vacancies, modify existing vacancy information and delete records.

The identified jobs database structure includes a vacancy title, description and status. The status field distinguishes between open and closed vacancies.

Public users can retrieve available employment opportunities and access the corresponding application facility.

### 1.5.5 Admission Application Processing Subsystem

The admission application subsystem enables parents and guardians to submit prospective learner information electronically.

The application form captures parent or guardian contact information, prospective learner information and supporting proof-of-payment documentation.

The application validates the submitted receipt file, transfers an accepted file to the designated storage directory and stores the associated application information in the MySQL database.

The application also attempts to send an administrative email notification following successful database insertion.

Applicant acknowledgement functionality must be verified against the final application source code before it is classified as an implemented capability.

### 1.5.6 Employment Application Processing Subsystem

The employment application subsystem enables prospective employees to apply for advertised vacancies.

The application captures the applicant's personal and contact information and the selected employment position. It also accepts the supporting recruitment documents specified by the application form:

- Curriculum Vitae (CV).
- Identification document.
- Academic certificates.

The application record and associated document references are stored in the `job_applications` database table.

The application supports administrative email notification and applicant acknowledgement functionality. The exact delivery behaviour, email content and failure handling must be verified against the final recruitment application source code.

### 1.5.7 Administrative Access Control Subsystem

The administrative access subsystem provides a login interface and session-based access restrictions for protected administrative pages.

An administrator must authenticate before accessing restricted management functionality.

The protected administrative operations include the available gallery, employment vacancy and calendar management functions.

The security of the existing administrator credential storage requires improvement before production deployment.

### 1.5.8 System Exclusions

The current project scope does not include the following capabilities:

- Full learner registration and enrolment management.
- Student academic and examination records.
- Attendance tracking.
- Teacher and employee payroll management.
- Parent and learner self-service accounts.
- Online tuition payment processing.
- Automated recruitment shortlisting.
- Application status tracking.
- Automated admission approval or rejection.
- Advanced business intelligence dashboards.
- Automated financial reporting.

These functions may be considered in future development phases following additional requirements analysis and institutional approval.

## 1.6 Definitions and Abbreviations

**SRS:** Software Requirements Specification.

**CRUD:** Create, Read, Update and Delete.

**PHP:** Hypertext Preprocessor.

**MySQL:** Relational database management system.

**HTML5:** Hypertext Markup Language, version 5.

**CSS3:** Cascading Style Sheets, version 3.

**SMTP:** Simple Mail Transfer Protocol.

**PHPMailer:** PHP library used for email composition and transmission.

**XAMPP:** Local development environment incorporating Apache, MySQL and PHP.

**HTTP:** Hypertext Transfer Protocol.

**HTTPS:** Hypertext Transfer Protocol Secure.

**DFD:** Data Flow Diagram.

**ERD:** Entity Relationship Diagram.

**DBMS:** Database Management System.

**UI:** User Interface.

**CRUD interface:** An interface that supports the creation, retrieval, modification and deletion of records.

**Applicant:** An individual submitting an admission or employment application.

**Administrator:** An authorised user responsible for managing selected system functions.

**Data persistence:** Retention of information in permanent storage beyond the duration of an individual application request.

**Authentication:** Verification of a user's identity before granting access to protected functionality.

**Session management:** The mechanism used to maintain an authenticated state across multiple application requests.

**File validation:** Verification that an uploaded file satisfies the application's accepted file requirements.

## 1.7 References and Development Basis

This specification is based on the functional structure of the Little Stars Preschool application, its available PHP source-code excerpts, database export, administrative interfaces, application-processing operations and email integration.

The application source code and the `preschool` database schema are the principal implementation references for verifying the requirements.

Where a feature has not been conclusively verified, the specification identifies it as requiring implementation review rather than presenting it as an established capability.

---

# 2. OVERALL SYSTEM DESCRIPTION

## 2.1 Product Perspective

The Little Stars Preschool Digital Services System is a web-based application that operates using a client-server architecture.

Users interact with the system through a web browser. The browser sends requests to the web server, where PHP scripts process the requests, perform application operations and communicate with the MySQL database.

The system uses filesystem storage for uploaded images and application documents. PHPMailer provides the application-level email interface, while Gmail SMTP provides the configured external email transmission service.

The application can be logically divided into the following components:

1. **Presentation layer:** Public and administrative interfaces implemented primarily using HTML5 and CSS3, with JavaScript where required.
2. **Application layer:** PHP scripts responsible for request processing, input validation, authentication, file handling and application operations.
3. **Data layer:** MySQL database containing administrator information, application records, calendar events, gallery metadata, employment vacancies and other stored information.
4. **File storage layer:** Server directories containing uploaded images, admission receipts and recruitment documents.
5. **Communication layer:** PHPMailer and Gmail SMTP for configured email communication.

These components represent logical responsibilities within the application. They do not imply that each component operates on a separate physical server.

## 2.1.1 Logical System Architecture

The logical request flow is represented as follows:

```text
Website Visitor / Parent / Applicant / Administrator
                         |
                         v
                    Web Browser
                         |
                         v
                 HTTP / HTTPS Request
                         |
                         v
                  Apache Web Server
                         |
                         v
                    PHP Application
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     MySQL Database  File Storage   Email Service
                                      |
                                      v
                                  PHPMailer
                                      |
                                      v
                                  Gmail SMTP
```

The PHP application coordinates communication with the database, filesystem and configured email service.

## 2.2 System Modules and Functional Responsibilities

The system contains the following principal functional areas:

**Public website:** Presents institutional information and provides navigation to public services.

**Gallery:** Supports image publication, storage and retrieval.

**Calendar:** Supports the publication and retrieval of school events.

**Careers:** Presents employment opportunities and provides access to the application process.

**Admissions:** Processes electronic admission applications and supporting receipt documents.

**Employment applications:** Processes recruitment submissions and supporting documents.

**Administration:** Provides protected access to selected website content-management operations.

**Email integration:** Supports configured administrative notifications and applicant communication.

**Database:** Provides persistent storage for application records and website information.

## 2.3 User Classes and Characteristics

### 2.3.1 Public Visitors

Public visitors access the website without administrator authentication.

They can retrieve institutional information, view published photographs, access calendar events, browse employment opportunities and navigate available public services.

They are not authorised to perform administrative content-management operations.

### 2.3.2 Parents and Guardians

Parents and guardians use the admission application facility.

They provide the required contact information, prospective learner information and supporting payment receipt.

They are expected to provide accurate information and submit documents in the formats accepted by the application.

### 2.3.3 Employment Applicants

Employment applicants use the careers and recruitment facilities.

They select an advertised position, provide their personal information and submit the required recruitment documents.

The application stores the submitted applicant information and the selected employment position.

Where applicant acknowledgement is enabled, the email should use the applicant's submitted full name and the selected vacancy title.

### 2.3.4 Administrator

The administrator is an authenticated user responsible for maintaining selected website content.

The administrator can access the available administrative interfaces to manage gallery content, employment vacancies and calendar events.

Administrative access is controlled through the application's authentication and session-verification mechanisms.

## 2.4 Operating Environment

### 2.4.1 Development Server Environment

| Component | Development specification |
|---|---|
| Operating system | Microsoft Windows 11 |
| Web server | Apache |
| Server-side runtime | PHP |
| Database server | MySQL |
| Development stack | XAMPP |
| Application storage | Local server filesystem |
| Email service | Gmail SMTP |
| Email library | PHPMailer |

The exact PHP and MySQL versions used by the final deployed application must be documented during deployment.

### 2.4.2 Client Environment

The client environment consists of a desktop, laptop, tablet or smartphone with a compatible web browser.

The interface uses standard web technologies and is intended to support access from different viewport sizes.

Browser compatibility and responsive behaviour must be verified through testing on the browsers and devices selected for deployment.

## 2.5 Design and Implementation Constraints

The application is subject to the following constraints:

1. It must operate in a PHP-compatible web server environment.
2. MySQL must be available for persistent database operations.
3. Required PHP extensions must be enabled.
4. The application must remain compatible with its configured database structure.
5. The web server must have the necessary permissions to write to designated upload directories.
6. File uploads must comply with PHP upload configuration limits.
7. Email transmission depends on the availability and correct configuration of the SMTP service.
8. PHPMailer dependencies must be available in the application environment.
9. Protected administrative pages must verify the authenticated session before executing restricted operations.
10. Uploaded files must be restricted to the formats accepted by the relevant application form.
11. Sensitive application documents must not be exposed through unrestricted public access.
12. Production deployment must use configuration values appropriate to the hosting environment.

## 2.6 Assumptions and Dependencies

The specification assumes that:

- Users have access to a compatible web browser.
- The production hosting environment supports the required PHP and MySQL functionality.
- The database service is operational.
- The configured database tables are available.
- The server can access the required application directories.
- Applicants provide accurate information and valid supporting documents.
- The administrator maintains authorised login credentials.
- PHPMailer and its dependencies are available.
- The configured email account and SMTP service are operational when email communication is required.

The application depends on Apache, PHP, MySQL, filesystem permissions, PHPMailer and the external SMTP service.

---

# 3. FUNCTIONAL REQUIREMENTS SPECIFICATION

Functional requirements describe the operations and services provided by the application.

Each requirement is assigned a unique identifier to support implementation tracking, testing and requirements traceability.

The priority classifications are:

**High:** Essential to the system's principal operation.

**Medium:** Important supporting functionality.

**Low:** Additional functionality that does not prevent the core system from operating if temporarily unavailable.

## 3.1 Public Website

### FR-01: Public Website Accessibility

**Priority:** High

The system shall provide a publicly accessible website through which visitors can retrieve institutional information without administrator authentication.

**Verification:** Open the public website without administrator credentials and confirm that the public interface is accessible.

### FR-02: Institutional Information Presentation

**Priority:** High

The system shall present institutional information through the designated public website pages.

**Verification:** Open the relevant pages and confirm that the expected institutional information is displayed.

### FR-03: Website Navigation

**Priority:** High

The system shall provide navigation controls that allow users to access the principal public website sections.

**Verification:** Follow each navigation link and confirm that it opens the intended page.

### FR-04: Responsive Presentation

**Priority:** Medium

The website shall provide a usable interface across supported desktop and mobile viewport dimensions.

**Verification:** Inspect the public pages at selected desktop and mobile screen dimensions.

## 3.2 Gallery Management

### FR-05: Gallery Image Upload

**Priority:** High

The system shall allow an authenticated administrator to upload image files through the gallery administration interface.

The upload operation shall accept the associated descriptive information required by the gallery, including category and description.

**Input:** Image file, category and description.

**Processing:** Validate the uploaded file, transfer it to the designated storage directory and save the associated metadata.

**Output:** Stored image file and corresponding gallery record.

**Verification:** Upload an accepted image and confirm that the image file and database record are available.

### FR-06: Gallery Image Retrieval

**Priority:** High

The system shall retrieve available gallery records and display their corresponding images through the public gallery interface.

**Verification:** Confirm that stored gallery images can be retrieved and displayed.

### FR-07: Gallery Metadata Management

**Priority:** Medium

The system shall associate gallery images with their relevant descriptive information.

The identified metadata includes category and description.

**Verification:** Inspect a stored gallery record and confirm that the associated information corresponds to the uploaded image.

### FR-08: Gallery Image Validation

**Priority:** High

The system shall validate uploaded image files before accepting them for storage.

The validation mechanism should examine file content and type rather than relying exclusively on the submitted filename extension.

**Verification:** Submit a valid image and an invalid file and confirm that the application accepts or rejects them appropriately.

## 3.3 School Calendar Management

### FR-09: Calendar Event Creation

**Priority:** High

The system shall allow an authenticated administrator to create school calendar events.

Each event shall contain the event title, scheduled date and description.

**Verification:** Create an event and confirm that it is stored in the database.

### FR-10: Calendar Event Retrieval

**Priority:** High

The system shall retrieve calendar events from the database and present them through the public calendar interface.

Where chronological ordering is required, events shall be presented according to their scheduled dates.

**Verification:** Create multiple events with different dates and confirm that they are retrieved and displayed correctly.

### FR-11: Calendar Event Modification

**Priority:** High

The system shall allow an authenticated administrator to retrieve and modify an existing calendar event.

The updated information shall be persisted in the database.

**Verification:** Edit an event and confirm that the revised information is displayed.

### FR-12: Calendar Event Deletion

**Priority:** High

The system shall allow an authenticated administrator to delete an existing calendar event.

**Verification:** Delete an event and confirm that it is no longer retrieved by the public calendar interface.

### FR-13: Multiline Event Description Presentation

**Priority:** Medium

The system shall preserve intended line breaks in calendar event descriptions when displaying the information.

**Verification:** Submit a description containing multiple paragraphs and confirm that the line breaks are retained.

## 3.4 Employment Opportunity Management

### FR-14: Employment Vacancy Creation

**Priority:** High

The system shall allow an authenticated administrator to create employment vacancy records.

Each vacancy shall contain the relevant position title and description.

**Verification:** Create a vacancy and confirm that the record is stored in the jobs database table.

### FR-15: Employment Vacancy Retrieval

**Priority:** High

The system shall retrieve available employment vacancy records and present them through the public careers interface.

The vacancy status shall be considered when determining which opportunities are available for application.

**Verification:** Create an open vacancy and confirm that it is accessible through the careers page.

### FR-16: Employment Vacancy Modification

**Priority:** High

The system shall allow an authenticated administrator to retrieve and modify existing employment vacancy information.

**Verification:** Edit a vacancy and confirm that the updated information is reflected in the database and public interface.

### FR-17: Employment Vacancy Deletion

**Priority:** High

The system shall allow an authenticated administrator to delete an existing employment vacancy record.

**Verification:** Delete a vacancy and confirm that it is no longer displayed as an available opportunity.

### FR-18: Vacancy Status Management

**Priority:** Medium

The system shall maintain the employment vacancy status represented in the database by the `open` and `closed` values.

The public application process should not permit new applications for vacancies that are closed.

**Verification:** Change a vacancy's status and confirm that the public careers and application interfaces respond appropriately.

### FR-19: Vacancy-Specific Application Access

**Priority:** High

The system shall associate an employment application with the selected vacancy.

The application shall retrieve the relevant vacancy information using its identifier and present the correct position title.

**Verification:** Access the application interface from different vacancies and confirm that the selected position is correctly identified.

## 3.5 Admission Application Processing

### FR-20: Admission Application Interface

**Priority:** High

The system shall provide an online admission application interface for parents and guardians.

The interface shall collect the required parent or guardian information and prospective learner information.

### FR-21: Admission Data Validation

**Priority:** High

The system shall validate required admission application fields before processing the submission.

The submitted email address shall be checked using an appropriate email validation mechanism.

### FR-22: Admission Receipt Upload

**Priority:** High

The system shall accept proof-of-payment documents in the supported formats.

The available application code identifies the following accepted file types:

- JPEG.
- PNG.
- PDF.

The application shall validate the uploaded file and transfer an accepted document to the designated upload directory.

### FR-23: Admission Application Persistence

**Priority:** High

The system shall store successfully submitted admission application information in the `applications` database table.

The identified attributes are:

- `parent_name`
- `parent_email`
- `parent_phone`
- `child_name`
- `child_age`
- `receipt`

The table also contains an `id` identifier and a `created_at` timestamp.

### FR-24: Admission Administrator Notification

**Priority:** High

Following successful database insertion, the system shall attempt to transmit an email notification to the configured administrative email address.

The email operation shall be treated separately from database persistence.

### FR-25: Admission Applicant Acknowledgement

**Priority:** Medium

The system should send an acknowledgement to the applicant's submitted email address confirming receipt of the admission application.

This requirement must be verified against the final application source code before the functionality is classified as implemented.

### FR-26: Admission Submission Feedback

**Priority:** High

The system shall provide appropriate feedback concerning the outcome of an admission submission.

Successful database persistence shall not be reported as unsuccessful solely because a subsequent email transmission fails.

## 3.6 Employment Application Processing

### FR-27: Employment Application Interface

**Priority:** High

The system shall provide an online employment application interface associated with the selected employment vacancy.

### FR-28: Applicant Information Capture

**Priority:** High

The system shall capture the applicant's full name, email address and telephone number.

The applicant's submitted name shall be retained for use in the application record and personalised correspondence.

### FR-29: Recruitment Document Submission

**Priority:** High

The system shall accept the supporting recruitment documents required by the application form:

1. Curriculum Vitae.
2. Identification document.
3. Academic certificates.

### FR-30: Recruitment Document Validation

**Priority:** High

The system shall validate uploaded recruitment documents against the supported file types.

The accepted file formats shall be defined by the actual application form and verified against its server-side validation logic.

### FR-31: Employment Application Persistence

**Priority:** High

The system shall store successfully submitted employment application information in the `job_applications` database table.

The identified attributes are:

- `fullname`
- `email`
- `phone`
- `position`
- `cv`
- `id_copy`
- `certificate`

The table also contains an `id` identifier and a `created_at` timestamp.

### FR-32: Employment Application Administrator Notification

**Priority:** High

Following successful application persistence, the system shall attempt to send an email notification to the configured administrative address.

Where configured, the notification shall include the applicant's information, selected position and supporting documents as attachments.

### FR-33: Personalised Employment Applicant Acknowledgement

**Priority:** High

The system shall generate an applicant acknowledgement using the full name submitted in the application form.

The acknowledgement shall identify the employment position selected by the applicant.

Where the institution's recruitment policy specifies the 21-day communication period, the email shall communicate that only shortlisted applicants will be contacted within 21 days after the relevant application deadline.

The acknowledgement must use the vacancy information associated with the submitted application rather than relying solely on an applicant-editable position description.

### FR-34: Employment Application Email Failure Handling

**Priority:** High

The system shall distinguish between successful database persistence and unsuccessful email transmission.

Where the application has been stored successfully but email delivery fails, the application record shall remain stored and the user shall receive appropriate feedback.

## 3.7 Administrator Authentication and Access Control

### FR-35: Administrator Login

**Priority:** High

The system shall provide an administrator login interface through which an authorised administrator can submit login credentials.

### FR-36: Authentication Validation

**Priority:** High

The system shall validate submitted administrator credentials against the configured authentication mechanism.

Invalid credentials shall not grant administrative access.

### FR-37: Session Establishment

**Priority:** High

Following successful authentication, the system shall establish an administrator session to maintain authenticated access across protected requests.

### FR-38: Protected Administrative Access

**Priority:** High

The system shall verify the administrator session before allowing access to protected administrative pages and operations.

### FR-39: Unauthorised Access Prevention

**Priority:** High

The system shall deny or redirect unauthenticated requests to protected administrative pages.

The application shall terminate processing of the restricted request after access has been denied.

### FR-40: Administrator Logout

**Priority:** High

The system shall provide a logout operation that terminates the active administrator session.

A terminated session shall not permit continued access to protected administrative functionality.

---

# 4. NON-FUNCTIONAL REQUIREMENTS

Non-functional requirements define the quality attributes, operational characteristics and technical conditions governing the system.

## 4.1 Performance Requirements

### NFR-01: Page Response Performance

The system should render ordinary public information pages within an acceptable response time under normal operating conditions.

A target of three seconds for ordinary page requests is proposed for controlled testing. This target excludes unusually large file transfers and delays caused by external email services.

### NFR-02: Database Query Efficiency

Database operations should use appropriate SQL queries and suitable indexes where necessary to minimise unnecessary processing.

### NFR-03: File Upload Processing

The system shall process supported document and image uploads without corrupting successfully transferred files.

### NFR-04: Concurrent Access

The system should support simultaneous requests from multiple website visitors, subject to the capacity of the configured hosting environment.

The actual concurrent-user capacity shall be established through load testing.

## 4.2 Security Requirements

### NFR-05: Authentication Enforcement

Administrative operations shall require successful authentication.

### NFR-06: Session-Based Access Control

The application shall verify administrator sessions before allowing access to protected administrative functionality.

### NFR-07: SQL Injection Protection

Database operations that process user-supplied values shall use parameterised queries or equivalent safe database mechanisms.

### NFR-08: Server-Side Input Validation

The application shall validate user-supplied values on the server before processing or storing them.

Client-side validation may improve usability but shall not replace server-side validation.

### NFR-09: Cross-Site Scripting Protection

User-supplied and database-retrieved text displayed in HTML contexts shall be appropriately escaped to prevent unintended script execution.

### NFR-10: File Upload Security

Uploaded files shall be checked against the accepted file types using appropriate server-side validation.

The application should use generated storage filenames rather than trusting user-supplied filenames.

### NFR-11: Credential Protection

SMTP authentication credentials and other sensitive configuration values shall not be embedded in publicly accessible source code.

Administrator passwords shall be stored using an appropriate password-hashing mechanism rather than plaintext storage.

### NFR-12: Error Information Protection

The application shall not expose database credentials, SMTP credentials, internal filesystem paths or detailed server errors to public users.

Technical errors should be recorded through an appropriate server-side logging mechanism.

### NFR-13: Secure Production Communication

Production deployment shall use HTTPS to protect information exchanged between users and the application server.

### NFR-14: Session Security

The production configuration should implement appropriate session cookie protections, session identifier regeneration after authentication and secure session termination.

### NFR-15: Sensitive Document Protection

Admission receipts and recruitment documents shall be protected against unrestricted public access.

Access to these documents should be limited to authorised personnel and controlled application operations.

## 4.3 Reliability and Availability

### NFR-16: Data Persistence

Successfully submitted application records shall remain stored in the database beyond the duration of the browser request.

### NFR-17: Database Failure Handling

The application shall detect database operation failures and provide appropriate feedback without falsely confirming successful persistence.

### NFR-18: Email Service Dependency

Email transmission failures shall be handled independently of successful database persistence.

### NFR-19: File Storage Integrity

The system shall verify successful file transfer before treating an upload as completed.

### NFR-20: Availability

The production system should remain accessible during the institution's intended service periods, subject to hosting and network availability.

A formal availability target shall be established after the production hosting environment has been selected.

## 4.4 Usability Requirements

### NFR-21: Interface Consistency

The public and administrative interfaces shall maintain consistent visual conventions, typography, colour usage and navigation patterns.

### NFR-22: Form Clarity

Application forms shall provide descriptive field labels, appropriate required-field indicators and clear submission feedback.

### NFR-23: Error Communication

Error messages shall explain user-correctable problems without exposing internal technical information.

### NFR-24: Responsive Design

The interface shall accommodate supported desktop, tablet and smartphone screen dimensions.

### NFR-25: Navigation Efficiency

Users shall be able to access principal website sections through clearly identified navigation elements.

## 4.5 Maintainability

### NFR-26: Modular Code Organisation

The application should maintain a structured organisation of configuration files, public pages, administrative pages, assets, dependencies and uploaded files.

### NFR-27: Database Configuration Separation

Database connection configuration shall be maintained separately from principal presentation logic.

### NFR-28: Code Readability

Application code should use meaningful variable names, consistent formatting and appropriate separation of responsibilities.

### NFR-29: Extensibility

The application structure should allow future functionality to be introduced without unnecessarily disrupting existing operations.

## 4.6 Compatibility and Portability

### NFR-30: Browser Compatibility

The system shall operate in modern browsers that support the web technologies used by the application.

### NFR-31: Server Compatibility

The application shall operate in hosting environments that support the required PHP version, MySQL connectivity, file uploads and email integration.

### NFR-32: Deployment Portability

The application should be transferable from the local XAMPP development environment to a compatible production hosting environment through appropriate configuration.

## 4.7 Data Integrity and Protection

### NFR-33: Record Accuracy

The application shall preserve submitted values associated with successfully stored application records.

### NFR-34: Database Consistency

Database modifications shall preserve the consistency of affected records.

### NFR-35: Data Validation

Required fields and applicable data types shall be validated before database insertion or modification.

### NFR-36: Backup and Recovery

Production deployment should incorporate appropriate database and file-storage backup procedures.

Backup restoration shall be tested to establish that stored information can be recovered.

---

# 5. EXTERNAL INTERFACE REQUIREMENTS

## 5.1 User Interface Requirements

The system provides the following principal interfaces.

**Homepage:** Presents institutional information and public navigation.

**About page:** Provides information about the preschool.

**Gallery page:** Displays school photographs.

**Calendar page:** Displays school events.

**Careers page:** Displays available employment opportunities.

**Admission application page:** Accepts admission application information and supporting payment documentation.

**Employment application page:** Accepts recruitment information and supporting documents.

**Administrator login:** Provides the authentication entry point.

**Administrator dashboard:** Provides navigation to available administrative functions.

**Gallery administration:** Supports gallery content management.

**Jobs administration:** Supports employment vacancy management.

**Calendar administration:** Supports school event management.

The interfaces shall use consistent institutional branding, clear information hierarchy and appropriately labelled controls.

## 5.2 Hardware Interface Requirements

The system does not require specialised peripheral hardware.

The client environment may consist of a desktop computer, laptop, tablet or smartphone with browser access.

The server environment must provide sufficient processing capacity, memory and storage for the PHP application, MySQL database and uploaded documents.

## 5.3 Software Interface Requirements

The application interfaces with the following software components:

**Apache Web Server:** Receives browser requests and serves the application.

**PHP Runtime:** Executes server-side scripts, processes submitted information and communicates with MySQL.

**MySQL Database:** Provides relational data storage and retrieval.

**PHPMailer:** Provides the application-level interface for composing and transmitting email messages.

**Gmail SMTP:** Provides the configured external email transmission service.

**Filesystem:** Stores gallery images, admission receipts and recruitment documents.

## 5.4 Communication Interface Requirements

The system shall use HTTP or HTTPS for browser-to-server communication.

Database communication shall be performed through the PHP MySQL interface.

Email messages shall be transmitted through the configured SMTP service.

The available SMTP configuration uses Gmail SMTP with TLS over port 587.

Production deployment shall use secure communication and protected authentication credentials.

---

# 6. DATA REQUIREMENTS AND INFORMATION MANAGEMENT

## 6.1 Data Management Overview

The system uses MySQL as its relational database management system.

The identified database is named `preschool`.

PHP application scripts perform database operations to create, retrieve and modify information.

Uploaded files are stored separately from the relational database. The database maintains the associated file references, while the actual files are maintained in designated filesystem directories.

## 6.2 Identified Database Tables

The available database export identifies seven tables:

1. `admin`
2. `applications`
3. `calendar`
4. `gallery`
5. `jobs`
6. `job_applications`
7. `pages`

The following descriptions are based on the available database schema.

### 6.2.1 Admin Table

The `admin` table stores administrator login information.

Identified attributes:

- `id`
- `username`
- `password`

The available database export defines `id` as the primary key.

The exported database contains a plaintext administrator password. This represents a security weakness that must be corrected before production deployment.

### 6.2.2 Applications Table

The `applications` table stores admission application records.

Identified attributes:

- `id`
- `parent_name`
- `parent_email`
- `parent_phone`
- `child_name`
- `child_age`
- `receipt`
- `created_at`

The `id` attribute is the primary key. The `created_at` attribute records the insertion timestamp.

### 6.2.3 Job Applications Table

The `job_applications` table stores employment application records.

Identified attributes:

- `id`
- `fullname`
- `email`
- `phone`
- `position`
- `cv`
- `id_copy`
- `certificate`
- `created_at`

The `id` attribute is the primary key. The document attributes contain the corresponding stored filenames or references.

### 6.2.4 Jobs Table

The `jobs` table stores employment vacancy information.

Identified attributes:

- `id`
- `title`
- `description`
- `status`
- `created_at`

The `id` attribute is the primary key.

The `status` attribute uses the values `open` and `closed`, with `open` defined as the default value in the exported schema.

### 6.2.5 Calendar Table

The `calendar` table stores school event information.

Identified attributes:

- `id`
- `event_title`
- `event_date`
- `description`

The `id` attribute is the primary key.

### 6.2.6 Gallery Table

The `gallery` table stores image metadata.

Identified attributes:

- `id`
- `image`
- `uploaded_at`
- `category`
- `description`
- `upload_date`

The `id` attribute is the primary key.

The `image` attribute stores the corresponding image filename or reference.

### 6.2.7 Pages Table

The `pages` table stores page-related information.

Identified attributes:

- `id`
- `title`
- `url`
- `content`

The `id` attribute is the primary key.

The operational use of this table must be confirmed against the application source code. Its presence in the database does not, by itself, establish that the public website currently uses it for dynamic page management.

## 6.3 Database Relationships and Constraints

The available database export identifies primary keys for the seven tables.

The reviewed schema does not establish foreign-key constraints between the employment application records and employment vacancies.

Although an application stores the selected position in the `position` field, the available schema does not demonstrate a relational foreign-key relationship to the `jobs` table.

The final database documentation should therefore distinguish between application-level associations and database-enforced relationships.

Additional constraints, indexes and relationships should only be documented after verification against the actual database schema.

## 6.4 File Storage Architecture

The application maintains uploaded files outside the MySQL database.

The identified storage directories include:

- `uploads/` for admission receipts and gallery-related files.
- `job_uploads/` for employment application documents.

The database stores references to the corresponding files.

This arrangement separates relational metadata from the physical file contents.

Because admission and recruitment documents may contain personal information, production deployment must protect these files against unrestricted public access.

## 6.5 Data Validation Requirements

The system shall validate:

1. Required application form fields.
2. Email address format.
3. Uploaded file presence.
4. Supported document and image types.
5. Database identifiers used to retrieve employment vacancies and calendar records.
6. Required values before database insertion or modification.
7. File transfer success before saving a corresponding file reference.

Validation shall take place on the server before sensitive processing operations.

## 6.6 Data Retention and Backup

The institution should establish a formal data retention policy for admission and recruitment records.

The policy should define:

- How long application records are retained.
- Who is authorised to access application information.
- How uploaded supporting documents are protected.
- When records may be archived or deleted.
- How database and file backups are performed.
- How data restoration is verified.

These policies require institutional approval and shall not be treated as established operational rules until approved.

---

# 7. BUSINESS RULES

Business rules define the operational conditions governing system processing.

**BR-01: Administrator Authentication**

Only an authenticated administrator may execute protected administrative operations.

**BR-02: Public Information Access**

Public website information shall be accessible without administrator authentication.

**BR-03: Vacancy Identification**

An employment application must be associated with a valid employment vacancy.

**BR-04: Position Consistency**

The employment position recorded for an application and displayed in the applicant acknowledgement shall correspond to the selected vacancy.

**BR-05: Applicant Identity**

Applicant acknowledgement correspondence shall use the full name submitted in the employment application form.

**BR-06: Recruitment Documentation**

An employment application shall include the supporting documents required by the application form.

**BR-07: Admission Documentation**

An admission application shall include the required proof-of-payment document.

**BR-08: Application Persistence**

A submission shall be considered successfully stored only when the corresponding database operation completes successfully.

**BR-09: Email Transmission Independence**

A failed email transmission shall not automatically invalidate an application record that has already been successfully stored.

**BR-10: Employment Vacancy Modification**

Changes made by the administrator to a vacancy shall be reflected in the corresponding database record.

**BR-11: Calendar Event Modification**

Changes made by the administrator to a calendar event shall be reflected in the corresponding database record.

**BR-12: Recruitment Communication Period**

Where the school's recruitment policy specifies a 21-day communication period, the applicant acknowledgement shall communicate that only shortlisted applicants will be contacted within 21 days after the relevant application deadline.

This period is measured from the application deadline rather than from the date on which the applicant submits the application.

Automatic calculation or enforcement of this period shall not be assumed unless the corresponding functionality is implemented.

**BR-13: Uploaded File Storage**

Successfully uploaded files shall be stored in their designated application directories, with corresponding references maintained in the database.

**BR-14: Vacancy Availability**

A vacancy marked as closed shall not be treated as an available opportunity for new applications.

---

# 8. SYSTEM WORKFLOWS AND PROCESS INTEGRATION

## 8.1 Admission Application Workflow

The admission application process follows this logical sequence:

```text
Parent / Guardian
       |
       v
Access Admission Application
       |
       v
Enter Parent / Guardian Information
       |
       v
Enter Prospective Learner Information
       |
       v
Upload Payment Receipt
       |
       v
Server-Side Validation
       |
       v
Receipt File Processing
       |
       v
Database Insertion
       |
       v
Administrative Email Notification
       |
       v
Submission Feedback
```

Applicant acknowledgement may follow successful submission if the corresponding email functionality is implemented and configured.

Database insertion represents the principal persistence operation. Email transmission is a separate communication process.

## 8.2 Employment Application Workflow

```text
Employment Applicant
       |
       v
Access Careers Page
       |
       v
Select Employment Vacancy
       |
       v
Retrieve Vacancy Information
       |
       v
Open Application Interface
       |
       v
Enter Applicant Information
       |
       v
Upload Supporting Documents
       |
       v
Server-Side Validation
       |
       v
Document Storage
       |
       v
Database Insertion
       |
       v
Administrative Email Notification
       |
       v
Applicant Acknowledgement
       |
       v
Submission Feedback
```

The selected vacancy must correspond to the employment position recorded for the application.

## 8.3 Employment Vacancy Management Workflow

```text
Administrator
     |
     v
Authenticate
     |
     v
Open Jobs Administration
     |
     v
Select Create / Edit / Delete
     |
     v
Submit Vacancy Information
     |
     v
Validate Input
     |
     v
Execute Database Operation
     |
     v
Retrieve Updated Vacancy Records
     |
     v
Update Public Careers Information
```

## 8.4 Calendar Management Workflow

```text
Administrator
     |
     v
Authenticate
     |
     v
Open Calendar Administration
     |
     v
Select Create / Edit / Delete
     |
     v
Submit Event Information
     |
     v
Validate Input
     |
     v
Execute Database Operation
     |
     v
Retrieve Calendar Records
     |
     v
Update Public Calendar Information
```

## 8.5 Gallery Management Workflow

```text
Administrator
     |
     v
Authenticate
     |
     v
Open Gallery Administration
     |
     v
Select Image
     |
     v
Enter Category and Description
     |
     v
Validate Image
     |
     v
Transfer Image to Storage
     |
     v
Save Image Metadata
     |
     v
Retrieve Gallery Records
     |
     v
Display Image on Public Gallery
```

---

# 9. ERROR HANDLING AND EXCEPTION MANAGEMENT

## 9.1 General Error Handling

The application shall handle operational failures in a controlled manner.

User-facing error messages shall explain problems in understandable language without disclosing sensitive internal application information.

Technical details required for troubleshooting should be recorded through appropriate server-side logging.

## 9.2 Database Errors

If a database connection or query operation fails, the application shall:

1. Detect the failure.
2. Prevent false confirmation of successful data storage.
3. Display appropriate feedback.
4. Record relevant technical information for troubleshooting where logging is configured.

## 9.3 File Upload Errors

If a required document is missing, invalid or cannot be transferred successfully, the application shall:

1. Reject the affected upload.
2. Prevent the submission from being reported as successful when required documents have not been accepted.
3. Provide appropriate feedback.
4. Avoid storing invalid file references as though they represented valid uploads.
5. Remove unnecessary uploaded files if the corresponding database operation fails.

## 9.4 Email Transmission Errors

If SMTP communication fails after successful database persistence, the application shall retain the application record.

The system shall distinguish successful application storage from unsuccessful email delivery.

Where appropriate, the application should record the email error and provide feedback that accurately describes the submission outcome.

## 9.5 Authentication Errors

If administrator credentials are invalid, the system shall deny access to protected administrative functionality and display an appropriate authentication message.

## 9.6 Invalid Record Requests

If a requested employment vacancy or calendar record does not exist, the application shall avoid executing operations against an invalid record and provide appropriate feedback.

## 9.7 File Storage Errors

If the server cannot write to the designated upload directory, the application shall not report the upload as successful.

The error should be recorded for troubleshooting without exposing internal server paths to public users.

---

# 10. SYSTEM SECURITY AND PRIVACY REQUIREMENTS

## 10.1 Access Control

Administrative functionality shall be protected through authentication and session verification.

Public users shall not be permitted to execute restricted content-management operations.

## 10.2 Administrator Credential Protection

Administrator credentials shall be stored using a secure password-hashing mechanism.

The available database export contains a plaintext administrator password. This is an identified security weakness and must be addressed before the system is deployed for public use.

The application should verify submitted passwords against stored password hashes rather than comparing plaintext passwords.

## 10.3 Personal Information Protection

The system processes personal information belonging to parents, guardians, prospective learners and employment applicants.

Access to this information shall be limited to authorised personnel and protected against unnecessary disclosure.

## 10.4 Document Protection

Uploaded admission and recruitment documents may contain confidential personal information.

Production deployment shall prevent unrestricted public access to sensitive application documents.

Access to such documents should be controlled through appropriate application-level authorisation.

## 10.5 Secure Database Operations

Database operations shall use parameterised queries or equivalent safe mechanisms to reduce the risk of SQL injection.

## 10.6 Credential Management

SMTP credentials and other sensitive configuration values shall be stored securely outside publicly accessible application files.

Environment variables or an appropriately protected configuration mechanism should be used.

## 10.7 Data Transmission

The production website shall use HTTPS to protect information exchanged between users and the application server.

## 10.8 Session Protection

The production configuration should use secure session cookie settings, session identifier regeneration after authentication and appropriate session termination.

## 10.9 File Upload Protection

The application shall validate uploaded files and use generated filenames.

The server shall prevent executable files from being processed as ordinary uploaded documents or images.

## 10.10 Privacy and Retention

The institution shall establish appropriate procedures governing the collection, use, retention, access and deletion of applicant information.

The production implementation should be reviewed against applicable data protection requirements before public deployment.

---

# 11. ACCEPTANCE CRITERIA AND REQUIREMENTS VERIFICATION

Acceptance testing shall determine whether the application satisfies its specified functional and non-functional requirements.

The following test cases establish the principal verification activities.

**AT-01: Public Website Access**

Open the website without administrator authentication.

Expected result: Public pages are accessible.

**AT-02: Website Navigation**

Follow the public navigation links.

Expected result: Each link opens its intended page.

**AT-03: Gallery Upload**

Upload a supported image through the administrative interface.

Expected result: The image and associated metadata are stored.

**AT-04: Gallery Display**

Open the public gallery.

Expected result: Stored gallery images are retrieved and displayed.

**AT-05: Calendar Creation**

Create a calendar event as an authenticated administrator.

Expected result: The event is stored in the database.

**AT-06: Calendar Modification**

Edit an existing event.

Expected result: The updated information is displayed.

**AT-07: Calendar Deletion**

Delete an event.

Expected result: The deleted event is no longer retrieved by the public calendar.

**AT-08: Vacancy Creation**

Create an employment vacancy.

Expected result: The vacancy is stored and displayed through the careers interface.

**AT-09: Vacancy Modification**

Edit an existing vacancy.

Expected result: The updated vacancy information is displayed.

**AT-10: Vacancy Deletion**

Delete an employment vacancy.

Expected result: The deleted vacancy is no longer displayed as an available opportunity.

**AT-11: Admission Application**

Submit a valid admission application.

Expected result: The application record and required document reference are stored.

**AT-12: Admission Validation**

Submit an application with a missing or invalid receipt.

Expected result: The application is rejected with appropriate feedback.

**AT-13: Employment Application**

Submit a valid employment application.

Expected result: The application record and supporting document references are stored.

**AT-14: Position Association**

Apply for a selected vacancy.

Expected result: The correct position is recorded for the application.

**AT-15: Applicant Acknowledgement**

Submit an employment application.

Expected result: Where acknowledgement functionality is enabled, the email uses the applicant's submitted name and selected position.

**AT-16: Recruitment Administrator Notification**

Submit an employment application.

Expected result: Where SMTP is operational, the administrator receives the configured notification and supporting attachments.

**AT-17: Administrator Authentication**

Submit valid administrator credentials.

Expected result: An authenticated administrator session is established.

**AT-18: Unauthorised Access**

Attempt to open a protected administrative page without authentication.

Expected result: Access is denied or the user is redirected to the login interface.

**AT-19: Administrator Logout**

Log out and attempt to revisit a protected page.

Expected result: The terminated session cannot access the protected page.

**AT-20: Email Failure Handling**

Simulate SMTP failure after successful database insertion.

Expected result: The application record remains stored and the email failure is reported appropriately.

**AT-21: Responsive Interface**

Inspect the public pages at desktop and mobile viewport dimensions.

Expected result: The interface remains usable.

**AT-22: Database Persistence**

Inspect the relevant records after successful application submission.

Expected result: Stored information remains available in the database.

**AT-23: Invalid Image Upload**

Submit an unsupported or invalid file through the gallery interface.

Expected result: The application rejects the file.

**AT-24: Vacancy Status**

Close an employment vacancy.

Expected result: The vacancy is no longer treated as available for new applications.

Acceptance testing shall be performed against the actual application and database. Test outcomes shall be recorded as pass, fail or not tested.

A requirement shall not be marked as verified solely because corresponding source code exists. The expected behaviour must be demonstrated through testing.

---

# 12. REQUIREMENTS TRACEABILITY

Requirements traceability establishes the relationship between project objectives, system modules, functional requirements and verification activities.

**Institutional information accessibility**

Subsystem: Public website.

Requirements: FR-01 to FR-04.

Verification: AT-01 and AT-02.

**Improved gallery management**

Subsystem: Gallery.

Requirements: FR-05 to FR-08.

Verification: AT-03, AT-04 and AT-23.

**Improved school event communication**

Subsystem: Calendar.

Requirements: FR-09 to FR-13.

Verification: AT-05 to AT-07.

**Employment opportunity publication**

Subsystem: Careers and jobs management.

Requirements: FR-14 to FR-19.

Verification: AT-08 to AT-10 and AT-14.

**Electronic admission submissions**

Subsystem: Admissions.

Requirements: FR-20 to FR-26.

Verification: AT-11 and AT-12.

**Electronic employment applications**

Subsystem: Recruitment.

Requirements: FR-27 to FR-34.

Verification: AT-13 to AT-16 and AT-20.

**Administrative access protection**

Subsystem: Administrator authentication.

Requirements: FR-35 to FR-40.

Verification: AT-17 to AT-19.

**System quality and security**

Subsystem: Entire application.

Requirements: NFR-01 to NFR-36.

Verification: Relevant functional, security, performance, compatibility and recovery tests.

This traceability structure provides a basis for checking whether each project objective is supported by corresponding application functionality and verification activities.

---

# 13. OUTSTANDING REQUIREMENTS AND STAKEHOLDER DECISIONS

The following matters require confirmation or improvement before the system can be considered ready for production deployment.

## 13.1 Administrator Password Security

The available database export contains a plaintext administrator password.

The administrator authentication mechanism must be reviewed and updated to use secure password hashing.

## 13.2 Complete Source-Code Verification

The complete application source code must be reviewed to confirm that each documented functional requirement corresponds to actual application behaviour.

This includes gallery validation, authentication, email delivery, file storage, database operations and vacancy status handling.

## 13.3 Database Relationships

The database schema should be reviewed to determine whether additional relational constraints are required.

In particular, the relationship between employment vacancies and employment applications should be considered for future database improvement.

## 13.4 Application Review Functionality

The institution should determine whether administrators require a dedicated interface for viewing and reviewing admission and employment application records.

Such functionality shall not be treated as implemented unless it is present in the application.

## 13.5 Application Retention

The institution must establish retention periods for admission and recruitment records and their supporting documents.

## 13.6 Recruitment Deadlines

The institution must confirm how application closing dates are maintained and whether the system should calculate the 21-day communication period automatically.

## 13.7 Document Access

The institution must determine which authorised administrators may access uploaded application documents and how such access should be controlled.

## 13.8 Production Hosting

The production hosting environment must be confirmed, including the PHP version, MySQL version, storage capacity, security configuration and backup arrangements.

## 13.9 Email Delivery

The production email account and procedures for identifying failed SMTP notifications must be established.

## 13.10 Performance Targets

Measurable response-time and concurrent-user targets should be approved after the production environment has been selected and performance testing has been conducted.

Until these matters are resolved, the affected requirements shall be treated as outstanding implementation or operational considerations rather than verified existing functionality.

---

# 14. CONCLUSION

This Software Requirements Specification defines the technical, functional and operational requirements of the Little Stars Preschool Digital Services System.

The application combines public institutional information delivery, database-driven content management, electronic application processing, document uploads, administrator authentication and configured email communication within a web-based application.

Its client-server architecture separates browser-based presentation, server-side request processing, relational database persistence, filesystem storage and external email communication.

The specification establishes functional requirements, non-functional requirements, business rules, data requirements, system workflows, exception-handling procedures, security requirements, acceptance tests and requirements traceability.

These elements provide a structured basis for subsequent system design, implementation verification, software testing and maintenance.

The specification also distinguishes the system's defined capabilities from security improvements and operational decisions that require further attention. This distinction is necessary to ensure that technical documentation accurately represents the application rather than describing unimplemented functionality as an existing feature.

The final requirements baseline shall be validated against the complete application source code, the actual database schema and the operational expectations of Little Stars Preschool before formal project acceptance.
