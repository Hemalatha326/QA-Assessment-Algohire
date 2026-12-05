
# SESSION 1 – GUEST BOOKING AND CONTACT FORM EXPLORATION

## 1. Session Details

- **Application:** Shady Meadows B&B
- **Website:** https://automationintesting.online/
- **Area:** Public Website – Guest Booking and Contact Form
- **Date:** 05 December 2026
- **Duration:** 60 Minutes
- **Browser:** Google Chrome
- **Operating System:** Windows (Enter version)
- **Device:** Desktop
- **Heuristics:** SFDIPOT, Boundary Testing and State-based Testing

## 2. Charter

Explore the guest booking and contact form functionalities to understand how the application handles valid and invalid user inputs.

Focus on date validation, guest contact details, mobile number validation, booking price calculation and contact form input validation.

## 3. What I Tried

1. Opened the Shady Meadows B&B website.
2. Explored the room booking functionality.
3. Selected past check-in and check-out dates.
4. Entered guest details and completed a booking using past dates.
5. Entered alphabetic characters in the mobile number field.
6. Submitted the booking using alphabetic mobile number data.
7. Checked mobile number length validation using shorter and longer values.
8. Checked the booking price summary and manually verified the total amount.
9. Opened the contact form.
10. Entered commas in the Name field.
11. Entered special characters in the Name field.
12. Entered an invalid-looking email address.
13. Entered random characters in the Message field.
14. Submitted the contact form and observed the confirmation message.

## 4. What I Saw

### Finding 1 – Past Date Booking

- Check-in date: 2026-09-27
- Check-out date: 2026-10-02
- **Actual Result:** The application successfully confirmed the booking using past dates.

### Finding 2 – Alphabetic Mobile Number Accepted

- Entered mobile number: `wertyhusdqwert`
- **Actual Result:** The application successfully confirmed the booking even though the mobile number contained alphabets.

### Finding 3 – Mobile Number Length Validation

- Entered value: `12365`
- **Actual Result:** Displayed the message: "size must be between 11 and 21".
- Values between 11 and 21 characters were accepted.
- Values exceeding 21 characters were rejected.

### Finding 4 – Price Summary Verification

- Room price: £99 × 5 nights = £495
- Cleaning fee: £25
- Service fee: £15
- Displayed total: £535
- **Actual Result:** The displayed total matched the calculated amount.

### Finding 5 – Contact Form Accepts Special Characters in Name

- Entered Name: `,,,,,,,`
- **Actual Result:** The application displayed a successful confirmation message:

  "Thanks for getting in touch ,,,,,,,!"

### Finding 6 – Contact Form Accepts Special Characters in Name and Invalid-Looking Email

- Entered Name: `$$$$$$$$$`
- Entered Email: `$$$$$$@g.com`
- Entered Message: `,a,eljiawovjuoidfjoihtudp`
- **Actual Result:** The application displayed a successful confirmation message.

## 5. What Surprised Me

- The application allowed bookings with past dates.
- The application accepted alphabetic characters in the mobile number field.
- Mobile number length validation worked, but character-type validation appeared to be missing.
- The contact form accepted a name containing only special characters.
- The contact form displayed successful submission confirmation for an invalid-looking email address.

## 6. Questions and Bugs Raised

### Bug 1: Application Allows Booking with Past Dates

- **Expected:** The application should prevent bookings with past check-in dates.
- **Actual:** The application successfully confirmed a booking for past dates.
- **Severity:** Major
- **Priority:** P1

### Bug 2: Application Accepts Alphabetic Characters in Mobile Number

- **Expected:** The application should reject alphabetic characters and validate the phone number format.
- **Actual:** The application successfully confirmed a booking with alphabetic characters in the mobile number field.
- **Severity:** Major
- **Priority:** P1

### Bug 3: Contact Form Accepts Special Characters in Name

- **Expected:** The application should validate the name field and reject input containing only special characters.
- **Actual:** The application accepted commas as the name and displayed a successful submission confirmation.
- **Severity:** To be assessed
- **Priority:** To be assessed

### Bug 4: Contact Form Accepts Invalid-Looking Email Input

- **Expected:** The application should validate the email address format.
- **Actual:** The application displayed a successful submission confirmation for the entered email value.
- **Severity:** To be assessed
- **Priority:** To be assessed

### Questions Raised

- Should the application prevent all past-date reservations?
- Should the mobile number field enforce a valid phone number format?
- Should the contact form reject names containing only special characters?
- Should the application validate email addresses before accepting contact form submissions?
- Should the application display specific validation messages for invalid inputs?

## 7. What I Covered

- Guest booking workflow.
- Past-date selection and booking confirmation.
- Mobile number validation.
- Booking price calculation.
- Contact form functionality.
- Name field input validation.
- Email field input validation.
- Contact form submission confirmation.

## 8. What I Consciously Skipped

- Admin room and booking management.
- API request and response verification.
- Responsive layout testing on mobile devices.
- Accessibility testing.
- Payment processing and refund scenarios.

These areas were outside the focus of this session and are planned for other sessions or assessment parts.

## 9. Evidence

- Screen recording: `evidence/Session-01-Guest-Booking.mp4`
- Booking confirmation screenshot for past-date booking.
- Booking confirmation screenshot for alphabetic mobile number.
- Contact form screenshot for special characters in Name.
- Contact form screenshot for invalid-looking email input.
- Contact form screen recording: `evidence/Contact-Form-Invalid-Input.mp4`

## 10. Summary

During this exploratory session, I explored the guest booking and contact form functionalities. I observed unexpected behaviour related to past-date bookings, mobile number validation and contact form input validation.

The booking price calculation and mobile number length validation behaved as observed. The findings and supporting evidence were documented for further investigation.
