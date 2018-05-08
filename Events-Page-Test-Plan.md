**Note: Event registration is connected to production events. Before testing registration, ask a Web Services SignUp admin to create a test event. Once you've finished testing, make sure the test event is deactivated.**

- https://www.bcpl.info/events-and-programs/list.html#!/

## Functionality to Verify

### Events List
1. Verify a list of events is visible when you visit the page.
1. Verify the Load More button near the end of the page loads more events.
1. Verify the filters list collapses into a "Filter Events" expandable button on mobile.
1. Verify the **Keyword Search** filters events based on your input. * 
1. Verify the **Date Filter** filters events based on your selection. *
1. Verify selecting **Branches** filters events based on your selections. *
1. Verify selecting **Event Types** filters events based on your selections. *
1. Verify selecting **Age Groups** filters events based on your selections. *
1. Verify selecting and deselecting filters changes the URL query string in the browser address bar.
1. Verify that copying a query string and pasting it into a new browser window opens the events page with the appropriate filters pre-selected.
1. Verify selecting and deselecting filters triggers the "Events list updated" window shade.
1. Verify conditional messages display for some events: "Registration required" and "Children under 8 must be accompanied by adult."

*Note: You may use any combination of these together to ensure the filters are working properly.

### Event Details - No Registration
1. Verify that selecting an event without registration takes you to the event details screen.
1. Verify it shows details about the event including type and branch.
1. Verify you can email that event to a friend. (Note: just make sure it opens your email client with the right information, you don't actually have to send the email.)
1. Verify you can download that event to your calendar.
1. Verify you can return to the events list.

### Event Details - With Registration
1. Verify that selecting an event with registration required takes you to the event details screen.
1. Verify it shows details about the event including type and branch.
1. Verify you can email the event to a friend. (Note: just make sure it opens your email client with the right information, you don't actually have to send the email.)
1. Verify you can download the event to your calendar.
1. Verify you can return to the events list.

**Verify the following registration conditions:**
1. Events that require registration display "Registration required."
1. Events starting more than a week in the future should not display a Register button and instead indicate when registration opens.
1. Events starting less than a week in the future should display a register button.
1. Events that have reached their capacity should display a message indicating the event is full.
1. ~~Events starting within a half hour should display a message indicating registration has closed.~~ (**Beginning with 5/16 release:** Events with a start date in the past should display a message indicating registration has closed.)

### Event Registration Form
1. Verify when you select the Register button it navigates you to a registration form.
1. Verify that selecting the Submit button before completing all fields triggers inline validation and does not allow the form to be submitted.
1. Verify that entering valid text to a previously invalid field clears the message when you change focus.
1. Verify that the phone field accepts common phone variations, e.g., 123-456-7890 / 1233455678 / (123)456-7890
1. Verify you can register for a "test" event. You should see a confirmation message in a green callout box and receive an email.
1. Verify you cannot resubmit the form with the exact same information. You should receive a rejection message in a red callout box.