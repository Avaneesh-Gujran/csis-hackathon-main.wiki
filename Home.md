# IKAC Web Portal Documentation

## Login Page

### Intended Purpose of the Login Page
### The purpose of the login page is to provide users with the simplest interface to create a new account by using their Google account. The page is based on HTML and is accompanied by expected CSS for styling and JavaScript for functionality, particularly interaction with Google’s Sign-In service. There are three files that are used to create the login page:

### HTML File – The HTML file actually makes up the structure of this page.
### CSS File: “Login Page.css” which is called in the given HTML file in a link tag for styling the page as per requirements including structure, color combinations, and typography. It should be noted that CSS files are not provided with the document.
### Embedded JavaScript in the HTML code, responsible for the click event of the Google Sign-In button.
### Information regarding these files is provided below:
### Head File: In this file, the following elements are described:
### a. Character set & Viewport
### b. Title – “Login Page”
### c. CSS Links: “Login Page.css” for styling.

### Body File: In this file, the following elements are described:

## Login Container: div with a class login-container.
## a. Header: header with a class headingOfPortal which contains an h1 that displays “IKAC Web Portal”.
## b. Authentication logo section: section with a class auth-logo which contains img with a src with an alt “CSIS ASCII Logo” and “Institute Logo”.
## c. Authentication Methods Section: section with a class auth-methods which contains a button with ID googleSignIn for starting the process of Google sign-in.
## d. Footer: which contains an Anchor element for already account have user with a link to the login page for him.
## JavaScript File: In this file, the JavaScript is described with below code for jQuery.

## Integration: Integration for Google sign-in is in the format of a Google Sign-In button id which named as googleSignIn and the code should integrate with Google’s Provided code of the login page.

## Additional Note:
## As we are aware, the following things are also taken care of in making a web page for login.

## Accessibility: For the image, an alt text is assigned to make the screen reader application run.
## Responsiveness: For the response of the page, CSS is used to make the page render in different devices.
## Security: Ensure secure mechanism, safe token handling, and privacy of the personal database on OAuth token and also follow all regulation fully compliant with GDPR.
## Conclusion:
## As from the document, it can be concluded the whole implementation of the login page of the intended user for the IKAC web portal with using the Google account. But the actual implementation of Google sign and the CSS are a major part of the front end not provided.
