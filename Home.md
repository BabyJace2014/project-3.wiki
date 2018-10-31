# Bookwormz App

## General Overview
The purpose of this app is to be a Book Club management tool, for people who are part of a book croup that meets in person to discuss their reading selections. Members of a Book Club created in this app can set schedules for upcoming meetings and invite other members to attend. They can see the reading history of the group and use the app to pull rating information from Goodreads.com to help them select a book for the meeting's discussion.

User accounts are authenticated via email address & password.

## Functional Overview

A complete functional overview is provided below, with enumeration of items to still be completed for each area under a **"To Do:"** label below which:
- **MVP items are in bold**
- *nice to have/next version features are in italics.*

---
## **VERSION 1.0**

The app starts on a Landing Page, where the user can either Sign Up for a new account on the app, or Sign In with an existing account's credentials.

### **Sign Up**

The user is prompted with a form where their first name, last name, email address and a password are required to establish an account. Once the user submits the form, the email address and password are passed to the app server to be encrypted & stored in the database. Once the new user is stored, the app sets the new user as the currently authenticated user and takes the user to their Profile Page.

**To Do:**
1. **flesh out the greeting at the top of the form**
1. **apply app colors to form**
1. *eliminate dependency on 'validator' and write our own email validation check (validator is bloated) - this should be in /src/utils*
1. *find another method of sending password to app server, so that password is secured during transmission*
1. *add 'forgot password' functionality to allow a user to reset their password*

### **Sign In**

The user is prompted with a form requiring them to input their email address and password. Once the user submits the form, the email address and password are passed to the app server for validation against the user credentials in the database. Once the user is validated against the credentials in the database, the app sets this user as the currently authenticated user and takes the user to their Profile Page.

**To Do:**
1. **apply app colors to form**
1. *eliminate dependency on 'validator' and write our own email validation check (validator is bloated) - this should be in /src/utils*
1. *find another method of sending password to app server, so that password is secured during transmission*
1. *revisit OAuth user authentication through Goodreads*

### **Profile Page**

The side bar on the Profile Page should show the user's Profile Information and have a button to allow them to edit that information. In the main section of the Profile page the user can see the clubs they currently are members of and they have the option of creating a new club. If the user chooses to create a new club, they are prompted with a form which requires them to enter a name for the club. Once the user submits this form, the user is assigned as both the administrator and a member of this new club and the club is stored to the database. Where the list of clubs is displayed, the user can click on a club to access the Club Page for that club.

**To Do:**
1. **Move page title 'Profile Page' out of side bar and to either the navbar or the main section**
1. **apply app styling to the text displayed in the side bar to fill it out**
1. **apply app colors and styling to the Profile Edit form**
1. *On the Profile Edit form, add the ability for the user to set a photo or avatar to be associated with their account, and display it in the side bar*
1. *On the Profile Edit form, add the ability for the user to change their password*
1. *On the Profile Edit form, add the ability to select preferred genres, and display those in the side bar, if they exist*
1. **move list of clubs that a user belongs to & the 'create club' button out of the side bar and to the bottom of the main section of the page**
1. **find a larger, more creative way to display the clubs**
1. **apply app colors and styling to the Create Club form**
1. **display any upcoming events for any of the clubs a user is the member of, in the main section of the page - possibly in a table?**
1. *find a better button style or image for Edit Profile button and Create Club button (use less text & more visual cues)*
1. *On the Create Club form, add the definition of a basic schedule for meetings (like every other Thursday, last Wednesday of the month, etc. - see discussion at [bmoeskau/Extensible](https://github.com/bmoeskau/Extensible/blob/master/recurrence-overview.md)) - is there a prebuilt solution for this functionality?*
1. **split up the club data model, so that books and events are separate documents, rather than arrays in club & build out the supporting APIs**

### **Club Page**

When a user clicks on the name of a club on their Profile Page, they are taken to the club's Club Page.

Information about the club, including a list of the current members is displayed in the side bar. If the currently authenticated user is the administrator of this club, they should see a 'send invitation' button.

**DIFFERENT THAN ORIGINAL DESIGN:**
I've been rethinking the Club Page. Originally we had discussed having a main section for events and a bottom section for a shelf of books. I think this page should just be one section, where the event history is shown as book covers. **MVP** could be as simple as cards, that have the book cover as an image and the meeting date below. The user can click on (or hover?) over the card to see more information about that meeting and book (who hosted? book synopsis/rating info from Goodreads). *Nice to have - this section could evolve into a bookcase (multiple shelves of books; covers only w/ overlay of date; same hover/click functionality)*.

At the top, would be a way to add a meeting. **MVP** would be the current 'Create Meeting' button. *Nice to have - the app would generate 5 upcoming meetings based on the default schedule defined for this club and show those as default book covers on the shelf with the 5 future dates shown. The user could select to host one of the upcoming meetings by clicking on the default book cover and filling in the details on a form. The 'Create Meeting' button should still exist though, to allow for free form scheduling.*

**MVP** The host of an upcoming event should have the ability to click on that event and edit the details. I.E. only the host should be able to edit an event's details, and then only for future dated meetings, not a meeting that has already passed.

The Create Meeting form knows the host (current logged in user) but needs to capture the meeting date, time and location as well as give the host the ability to define the book selected for this meeting and send out a meeting notification to all members of the club.

**To Do:**

1. **Move page title 'Club Page' out of side bar and to either the navbar or the main section**
1. **apply app styling to the text displayed in the side bar to fill it out**
1. **add a 'send invitation' button to the top of the list of members, which is only shown if the user logged in is the club's administrator**
1. **add a form & APIs to support the administrator generating an email to send to those they want to invite to join this club**
1. **DETAILS NEED TO BE FLESHED OUT:  add supporting functionality for someone coming into the app from an invitation**
1. **add the club events/history section to the main section of the page, with historical information & an add event button; first pass - cards of book covers w/ dates**
1. *generate 5 upcoming events based on the default schedule defined for this club.*
1. **apply app colors & styling to the Create Meeting Form**
1. *On the Create Meeting form, use a date picker add-on to select the date (some reviewed options: [click here](https://ourcodeworld.com/articles/read/535/top-10-best-open-source-reactjs-datepicker-components); material-ui-pickers: [click here](https://material-ui.com/demos/pickers/), includes date & time pickers; this has a really nice clock picker: [click here](https://react-md.mlaursen.com/components/pickers/time))
1.**On the Create Meeting form, implement the auto-fill functionality to bring up a list of books based on title user is typing (using Goodreads API)**
1. *On the Create Meeting form, once the user picks a book title from the drop down list bring up a 2nd modal showing the book's details (number of ratings, average rating, synopsis) and give the user the ability to select that book or return to search ... or have the book selection area of the Create Meeting form separated from the definition of date/time/location and display the details directly on the Create Meeting form*

## **VERSION 2.0**
- revisit OAuth user authentication through Goodreads
- add the ability for each user to save their rating of the club's book selection before or after a meeting - this should tie back to their Goodreads account (i.e. should store on Goodreads)
- add the ability to show each club member's ratings of a book selection (should be retrieved from Goodreads)
