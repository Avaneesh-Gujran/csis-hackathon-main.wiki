### The document describes the structure and performance of the Invited Guests Form webpage in the IKAC Web Portal. The form is intended for information collection about guests who are invited to various events, although the primary target is talks. The form enables data input about the campus, division, annum of study, address of the conference, and broadcast method. The style was implemented through an external CSS file, i.e., "Invited Guests.css", while interactivity was coded through the JavaScript file named "InvitedGuests.js".

### File Structure

### HTML File: Contains the structure for the Invited Guests Form.
### CSS File: "Invited Guests.css" is dedicated to form styling as a whole, including the layout, presentation, and responsiveness. It is not covered in detail in this document due to the file content complexity.
### JavaScript File: "InvitedGuests.js" includes functionalities for data export and form submission.
### HTML Document Structure
### Head Section

### Character set & viewport: Ensures proper viewing and touch responsiveness.
### Title: “Invited Guests Form”.
### CSS Link: Links an external CSS file for styling capabilities.
### Body Section

### Form Container (div.form-container): Encapsulates all content related to the invited guests form.
### Header: Includes an h1 element with the text "IKAC Web Portal" and a placeholder div for a settings icon.
### Form Title: An h2 element titled "Invited Guests" introduces the form.
### Invited Guests Form (form#guestsForm): A structured form for entering detailed information about invited guests.
### Input Groups: Each group contains input fields for entering the name of the campus, department, academic year, and the title of the guest’s talk. A label and select dropdown ask whether the talk was broadcasted online with options “Yes” and “No”.

### Button Group: Consists of two buttons, an “Export” button with a type="button" attribute designed to invoke an export function using JavaScript, and a “Save” button with a type="submit" attribute for form submission.

### JavaScript Functionalities
### The linked JavaScript file, "InvitedGuests.js", is expected to handle the “Export” button functionality and form submission, including form data validation and sending the entered data to a server or local storage.

### Integration Points

### Data Handling: The form is designed to interact with backend services for data storage and management.
### User Feedback: Feedback mechanisms should indicate to the user the success or failure of data export and form submission actions.
### Additional Notes

### Accessibility: Adherence to best practices for web accessibility is critical, ensuring all form elements are appropriately labeled and accessible to all users, including those with disabilities.
### Responsiveness: The form's design should be responsive, making it usable on devices of varying screen sizes, from mobile phones to desktop monitors.
### Conclusion
### The Invited Guests Form is a crucial component of the IKAC Web Portal, designed to facilitate efficient data collection and management of guests invited to events and talks.