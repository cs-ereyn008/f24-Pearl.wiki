# Lab 3 – Traffic Tamer Prototype Test Plan

**Antonio Qerozi, Anthony Akintunde, Joshua Pablo, Emily Reyna, Gavin Clendenin, Caitlyn Edwards, Aaron Edwards, Alexis Jones**  
**CS411W**  
**Professor Thomas J. Kennedy**  
**November 15, 2024**  
**Lab 3 Version 1**

---

## Table of Contents
1. [Objective](#objective)
2. [References](#references)
3. [Glossary and Definitions](#glossary-and-definitions)
4. [Process](#process)
    - 4.1 [Getting Started](#getting-started)
    - 4.2 [Law Navigation](#law-navigation)
    - 4.3 [Managing Searches](#managing-searches)
    - 4.4 [User Dashboard](#user-dashboard)
    - 4.5 [Administration (For Admin Users)](#administration-for-admin-users)
5. [Interface](#interface)
    - 5.1 [Getting Started](#getting-started-1)
    - 5.2 [Law Navigation](#law-navigation-1)
    - 5.3 [Managing Searches](#managing-searches-1)
    - 5.4 [User Dashboard](#user-dashboard-1)
    - 5.5 [Administration (For Admin Users)](#administration-for-admin-users-1)
6. [Tasks](#tasks)
    - 6.1 [Getting Started](#getting-started-2)
    - 6.2 [Law Navigation](#law-navigation-2)
    - 6.3 [Managing Searches](#managing-searches-2)
    - 6.4 [User Dashboard](#user-dashboard-2)
    - 6.5 [Administration (For Admin Users)](#administration-for-admin-users-2)

---

## Objective

Traffic Tamer is a web application designed to streamline access to traffic laws across different U.S. jurisdictions. It serves users such as drivers, traffic violators, law students, and participants in driver improvement programs by providing up-to-date, localized information on traffic regulations. Many individuals face challenges in understanding traffic laws due to complex legal terminology and the variations in rules across states and counties. The high volume of traffic violation cases in state courts underscores this issue.

Traffic Tamer addresses these challenges by enabling users to search for traffic laws specific to their locations. Key features include a real-time law lookup tool supported by AI and machine learning, which converts complex legal terms into plain language, categorizes laws by jurisdiction, and updates automatically to reflect the latest legislative changes. Through these capabilities, Traffic Tamer acts as a comprehensive legal resource that helps users remain informed and compliant with traffic regulations.

---

## References

- Aghayari, H., Kalankesh, L. R., Sadeghi-Bazargani, H., & Feizi-Derakhshi, M.-R. (2021, August 2). *Mobile applications for Road Traffic Health and safety in the mirror of the Haddon’s Matrix - BMC Medical Informatics and decision making*. BioMed Central. Retrieved June 11, 2024, from [https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01578-8](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-021-01578-8)

- *Online legal services and legal advice.* LegalShield. (2024, June 6). Retrieved June 11, 2024, from [https://www.legalshield.com/](https://www.legalshield.com/)

- *Traffic attorneys in North Carolina.* iTicket.law - Powered by Hatley Law Office. (n.d.). Retrieved June 11, 2024, from [https://www.iticket.law/](https://www.iticket.law/)

- *Traffic Caseload Highlights.* (2024, April). National Center for State Courts. Retrieved June 11, 2024, from [https://www.courtstatistics.org/__data/assets/pdf_file/0029/99920/Traffic-CLHL.pdf](https://www.courtstatistics.org/__data/assets/pdf_file/0029/99920/Traffic-CLHL.pdf)

- *Web Application Security: Risks, Technologies & Best Practices.* CyCognito. Retrieved June 26, 2024, from [https://www.cycognito.com/learn/application-security/web-application-security.php](https://www.cycognito.com/learn/application-security/web-application-security.php)

- Odnoletkov, Pavel. *Top 8 Web Application Security Threats and How to Mitigate Them.* MBC Managed IT Services, 9 Aug. 2023. Retrieved June 26, 2024, from [https://www.mbccs.com/web-application-security-threats/](https://www.mbccs.com/web-application-security-threats/)

- *7 Common Web Security Threats for an Enterprise.* Fortinet. Retrieved June 26, 2024, from [https://www.fortinet.com/resources/cyberglossary/web-security-threats](https://www.fortinet.com/resources/cyberglossary/web-security-threats)

- Team Pearl. (2024, October 7). Lab 1 – Traffic Tamer Description. Retreived November 8, 2024 from (https://cs-ereyn008.github.io/CS410-411-
Pearl/Labs.html)

---

## Glossary and Definitions

- **Apache**: An open-source web server software commonly used to serve web content across the internet.
- **API (Application Programming Interface):A set of rules & protocols allowing applications to communicate with one another, enabling the ability to gather traffic law data from government websites.
- **Artificial Intelligence (AI)**: The simulation of human intelligence processes by machines, especially computer systems, which enables them to learn from data, recognize patterns, and make decisions.
- **Bookmark**: A feature that allows users to save specific traffic laws or pages for quick access in the future.
- **CSS (Cascading Style Sheets)**: A stylesheet language used for describing the presentation of a document written in HTML or XML, defining the look and layout of a webpage.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **Driver Improvement Class**: A class designed to educate drivers on safe driving practices and traffic laws, often as a requirement after certain traffic violations.
- **HTML (HyperText Markup Language)**: The standard markup language used to create webpages.
- **JavaScript**: A programming language that enables interactive web features and is essential for building dynamic webpages.
- **Jurisdiction**: The official power or authority within a specific geographic area under which certain traffic laws are enforced.
- **Law Lookup Tool**: A feature of Traffic Tamer that enables users to search for specific traffic laws based on location.
- **Linux**: An open-source operating system widely used for servers, desktops, and mobile devices.
- **Machine Learning**: A branch of AI that allows systems to learn and improve from experience without explicit programming.
- **MySQL**: An open-source relational database management system.
- **Node.js**: A JavaScript runtime that allows server-side code execution.
- **Prototype**: An initial model built to test and validate functionality.
- **React**: A JavaScript library used for building user interfaces.
- **SQLite**: A lightweight SQL database engine.
- **State Court**: A court with authority over cases within a specific U.S. state.
- **Traffic Law**: Rules governing vehicle operations on roads.
- **Traffic Violation**: An offense committed while operating a vehicle against traffic laws.
- **User Interface (UI)**: The part of Traffic Tamer that users interact with directly.
- **Web Application**: Software accessed via a web browser.

---

## Process

### Getting Started
- **Account Creation Process**: Step-by-step overview for new users to register, covering required information and verification steps accessible from the Login Page.
- **Account Recovery Process**: Instructions for recovering lost credentials, with separate processes for username and password recovery.
- **Personalization and Settings Process**: Guide on updating personal data and adjusting preferences in account settings.

### Law Navigation
- **Traffic Law Lookup Process**: Guide on using the primary search function, detailing how to select a state, enter keywords, and review results.
- **Simplification Process**: Overview on simplifying complex legal jargon in search results via a “Simplify” button.
- **Bookmarking Process**: Instructions on saving specific laws for future reference.

### Data Flow
- **API Integration**: Web scraping APIs collect data from various government websites and integrate with Traffic Tamer's database to keep the application up to date.

### Managing Searches
- **Search History Process**: Guide for accessing, viewing, and clearing past searches, available from the user’s dashboard.
- **Feedback Submission Process**: Steps for submitting feedback on law accuracy and clarity, with options for rating and commenting on search results.

### User Dashboard
- **Dashboard Overview Process**: Description of the dashboard layout, including recent searches, bookmarks, and access to user settings.
- **Notification and Data Management Process**: Steps for managing notifications, including alerts for updates on bookmarked laws or relevant legal changes.

### Administration (For Admin Users)
- **User Management Process**: Guide for administrators to add, modify, and deactivate user accounts, with role-based access permissions.
- **Feedback and Analytics Process**: Overview of reviewing user feedback and monitoring usage analytics for system improvements.
### Content Management
- **Updating Legal Database**: Admins can add, update, or remove outdated traffic law data to ensure the system reflects the latest legislation.
- **Curating FAQs**: Admins can edit or add frequently asked questions to improve user assistance.
- **Managing Resources**: Admins can upload and manage educational resources, such as driver improvement guides or law references.
### System Maintenance
- **Performing Data Backups**: Admins can initiate manual backups and verify the integrity of automated backups.
- **Server Monitoring**: Admins oversee server health metrics (e.g., uptime, CPU usage) and manage scheduled maintenance.
- **Error Resolution**: Admins can address flagged issues in the system, such as broken API integrations or missing data.
### Analytics and Reporting
- **Usage Reporting**: Generate reports on user activity, including the most searched laws, bookmarked items, and user demographics.
- **Feedback Trends**: Analyze trends in user feedback to identify areas for system improvements.
- **Traffic Analysis**: Monitor site traffic and user behavior to optimize performance and usability.
### User Interaction
- **Resolving User Queries**: Admins can respond to user-submitted tickets or inquiries about technical issues or law-related questions.
- **User Suspension/Deletion**: Admins can temporarily suspend or permanently delete accounts for violating terms of service.
- **Communication Management**: Admins can send system-wide announcements or notifications to all users regarding updates or outages.
### Role and Permission Management
- **Custom Role Creation**: Create custom roles with tailored permissions based on organizational needs.
- **Auditing Role Assignments**: Review and update user roles periodically to ensure appropriate access.
### Security Oversight
- **Reviewing Security Logs**: Admins can analyze security logs for unauthorized access attempts or potential vulnerabilities.
- **Implementing Password Resets**: Reset passwords for users experiencing issues or security breaches.
- **Configuring Access Policies**: Set restrictions based on IP addresses, time of access, or geographic location to enhance security.
### Feature Management
- **Enabling/Disabling Features**: Admins can activate or deactivate specific features (e.g., simplified legal explanations or bookmarking) based on user feedback or system needs.
- **Testing New Features**: Admins test new or experimental features before they are rolled out to all users.
- **Beta User Management**: Assign users to beta test groups for new updates.
### Compliance Management
- **Auditing Data Practices**: Ensure that the platform adheres to data protection laws like GDPR, CCPA, or HIPAA (if applicable).
- **Maintaining Records**: Keep logs and records of legal updates, user feedback, and administrative actions for compliance purposes.
- **Handling Legal Requests**: Admins process and respond to legal data requests, such as subpoenas for user data.
### Workflow Automation
- **Creating Automation Rules**: Admins can define workflows, such as automated responses to common feedback or escalating flagged errors.
- **Managing Scheduled Tasks**: Admins schedule periodic tasks, such as database updates or system cleanups.


---

## Interface

### Getting Started
- **Account Setup Interface**: Screens available on the Login Page, including fields for username, email, and password with form validation.
- **Account Recovery Interface**: Password recovery page layout with input field for the user’s email and options for either username or password recovery.
- **Settings Interface**: Screens for managing personal information, data privacy, and notification preferences.

### Law Navigation
- **Search Interface**: Layout of the search bar on the Home Page, with drop-down menus for selecting a state and options to filter results.
- **Simplify Feature Interface**: A “Simplify” button adjacent to each search result that provides simplified language options for legal jargon.
- **Bookmark Interface**: Bookmark icons next to each law in the search results, with a dedicated list accessible from the user’s dashboard.

### Managing Searches
- **Search History Interface**: Design of the search history page, including options to filter by date, view individual searches, and delete history entries.
- **Feedback Interface**: Feedback form layout with options for users to rate explanations, provide comments, and submit feedback on individual law details pages.

### User Dashboard
- **Dashboard Interface**: Overview of the main dashboard page where users can access bookmarks, recent searches, and account settings.
- **Notification Settings Interface**: Layout for managing notifications, including toggling alerts for legal updates on bookmarked laws.

### Administration (For Admin Users)
- **Admin Dashboard Interface**: Layout for the administrative dashboard, featuring tools for user management, feedback review, and system monitoring.
- **Feedback Analytics Interface**: Interface for reviewing feedback ratings and comments, with options to filter feedback and view trends over time.

---

## Tasks

### Getting Started
- **Creating an Account**: Detailed steps for entering information, submitting, and confirming setup, accessible from the Login Page.
- **Recovering Account Access**: Step-by-step for username and password recovery, including prompts and expected responses for incorrect information entries.
- **Updating Personal Information**: Steps for updating email, password, and notification preferences within account settings.

### Law Navigation
- **Using the Law Lookup Tool**: Instructions to select a state, enter keywords, and access relevant laws using the search bar on the Home Page.
- **Applying the Simplify Feature**: Step-by-step for clicking the “Simplify” button to view simplified language for complex legal terms.
- **Saving a Bookmark**: Instructions for bookmarking a law directly from the search results, with access to view and manage bookmarks from the dashboard.

### Managing Searches
- **Viewing and Clearing Search History**: Guide on accessing search history, filtering results, and clearing specific entries or the full history.
- **Submitting Feedback**: Instructions on rating, leaving comments, and submitting feedback on law explanations through the feedback form on individual law details pages.

### User Dashboard
- **Navigating the Dashboard**: Instructions for accessing recent searches, bookmarks, and account settings directly from the dashboard.
- **Updating Notifications**: Step-by-step on adjusting notification preferences and enabling alerts for updates on bookmarked laws.

### Administration (For Admin Users)
- **Managing User Access**: Task breakdown for creating, modifying, or deactivating user accounts, with role assignments.
- **Reviewing User Feedback**: Steps to filter feedback by category, rating, or date, with insights into recurring issues.
- **Monitoring System Logs**: Instructions for accessing and exporting data for performance reviews through system logs.

## System Attributes

### Security
- User data is encrypted using AES-256 to ensure privacy and integrity.
- Passwords are hashed with a secure algorithm.

### Performance
- Traffic law searches and account-related actions are optimized for a response time under 5 seconds.
- **Caching**: Frequently accessed data is cached to reduce load times for repeat searches.
- **Load Balancing**: Ensures even distribution of traffic across servers to maintain consistent performance during high usage.
- **Database Optimization**: Indexing and query optimization ensure efficient database operations.
- **Resource Monitoring**: Continuous monitoring of CPU, memory, and network usage prevents performance bottlenecks.

### Scalability
- The system uses Docker containers to scale dynamically with increased user traffic.

### Maintainability
- Monthly performance reviews and code refactoring ensure long-term maintainability.
- Comprehensive documentation supports consistent updates and troubleshooting.
- **Modular Architecture**: Features are built as independent modules, making them easy to update or replace without affecting the entire system.
- **Codebase Versioning**: Source control and versioning ensure smooth collaboration and rollback capabilities.
- **Automated Testing**: Continuous integration (CI) pipelines include unit, integration, and regression tests to maintain code quality.
- **Error Reporting**: Detailed error messages and logs help developers quickly identify and resolve issues.

---

This format is tailored for readability and ease of navigation within a GitHub wiki. If you need further adjustments or additional sections, feel free to ask!


