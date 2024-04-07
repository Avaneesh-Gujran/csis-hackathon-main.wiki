## Introduction
### This document specifies the Dashboard page of the IKAC Web Portal. The Web Portal is a central platform for users that allows them to record their data, access their profile, register an event host, sign up for events, and service experiences, and report service experiences. The dashboard is implemented through HTML and, if implemented, is to be styled using CSS and made interactive using JavaScript.

## Directory:
### HTML File: The file containing the structure for the dashboard page.
### CSS File:

### File Name: dashboard.css
### Description: This file contains the implementation for the styling of the dashboard page, including design, color, typography, and responsiveness. The contents of this file will not be discussed in this document. However, the HTML implementation will reference this file, which will need to be included for full implementation.
### JavaScript file:
### File Name: dashboard.js
### Description: The file containing the implementation for the service side of the dashboard, e.g., functions for export, update, add new, view data, and generate reports. This file will be linked at the end of the HTML.
### HTML document structure

### Head: Character Set & Viewport to ensure that the page is visually consumed in more than one type.
### Title: Dashboard
### CSS Link: to link the dashboard.css for CSS that mentioned files but not explained here.
### Body: <div class = “dashboard-container”>.
### Profile card section

### Header: <h1> IKAC Web Portal
### <div class = “settings-icon”> Profile card section <section class “profile-card”> <div class = “profile-image”> <div class = “profile-info”> Content Area </div> embraces different areas of the dashboard vignettes <section class = content> <div class = “events-attended”>.
### Faculty Development: This section focuses on the activities of the faculty. It includes buttons to add new entries, see existing data, and create reports.

### Invited Guests: All guests that have been invited to give presentations or any other form of talks are listed here. It is similar to the Events Attended, and it offers opportunities to export and update data concerning these guests.

### Student Participation: Lastly, this section shows the student involvement in the activities, and it also allows one to export and also update any participation-related data.

### JavaScript Functionalists
### The dashboard.js file, which is called at the end of the HTML document, functions as follows:

### Integration Points
### Data Management: The logging into a back-end system or database, which is the system for data management for the export, update, addition, and viewing of event-related, faculty development-related, invited guests-related, and student participation-related data.

### User Profile: It also integrates with the user management system or database so that the user can see the system based on their login credentials.

### Accessibility and Responsiveness
### Security
### The design must comply with the best practice for accessibility so that even people with disabilities can use the dashboard without a problem and the responsiveness to make sure that the dashboard looks good and well-displayed irrespective of the device.

### Conclusion
### In conclusion, the Dashboard Page in the IKAC Web Portal is a critical location where the user can access all the essential information relevant to their connection with the portal. The structured design and interactive formats of the page seek to provide users with a user-friendly and quick way to access their information. Details on the styles in dashboard.css and functionalities in a dashboard.js make the page more detailed.