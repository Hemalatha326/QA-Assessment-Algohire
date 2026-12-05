
# Session 3 – API Testing Using Chrome DevTools

## Product
Shady Meadows B&B

## Testing Type
Exploratory Testing – API Testing

## Charter
Explore the website's API interactions using Chrome Developer Tools. Observe API requests and responses and compare the data returned by the API with the information displayed on the website.

## Heuristic Used
**SFDIPOT**
- Interfaces
- Data
- Function

## 1. Contact Form API Testing

**Request URL:** `/ui-api/message`

**Request Method:** POST

**Status Code:** 400 Bad Request

**Test Scenario:** Submitted the contact form with empty fields.

**Request Payload:**
```json
{
  "name": "",
  "email": "",
  "phone": "",
  "subject": "",
  "description": ""
}
```

**Actual Result:**

The API returned HTTP 400 Bad Request with validation messages.

**Observed Validation Rules:**
- Name may not be blank.
- Email may not be blank.
- Phone must be between 11 and 21 characters.
- Subject must be between 5 and 100 characters.
- Message must be between 20 and 2000 characters.

**Observation:** The backend validates required fields and input lengths.

## 2. Admin Login API Testing

**Request URL:** `/ui-api/auth/login`

**Request Method:** POST

**Status Code:** 401 Unauthorized

**Test Scenario:** Attempted admin login using test credentials.

**Actual Result:** The server returned 401 Unauthorized.

**Observation:** Authentication was not successful. Valid admin credentials were unavailable, so successful login could not be verified.

*Note: Sensitive credential values are intentionally omitted.*

## 3. Cloudflare RUM Request

**Request URL:** `/cdn-cgi/rum`

**Request Method:** POST

**Status Code:** 204 No Content

**Observation:** The request contained browser performance and page-loading information.

**Actual Result:** The server returned 204 No Content.

**Conclusion:** The telemetry request was processed successfully. No issue was identified from this response.

## 4. Room Image Loading

**Request URL:** `https://www.mwtestconsultancy.co.uk/img/room1.jpg`

**Request Method:** GET

**Status Code:** 404 Not Found

**Expected Result:** The image should load and display correctly.

**Actual Result:** The image was not displayed.

**Observation:** The requested image resource returned 404 Not Found.

**Status:** Potential Bug – requires confirmation that this resource belongs to the tested website.

## 5. What Surprised Me?

- The contact form API returned multiple validation messages for empty fields.
- The admin login request returned 401 Unauthorized.
- The Cloudflare RUM request returned 204 No Content.
- An image request returned 404 Not Found.

## 6. Questions and Potential Bugs

- Should the contact form display all backend validation messages clearly?
- Could the missing image resource affect the user experience?
- Valid admin login could not be verified because valid credentials were unavailable.

## 7. What I Covered

- Contact form API request and response.
- Empty form submission.
- Admin login API request.
- Cloudflare RUM request.
- Image loading error.
- HTTP status codes: 400, 401, 204 and 404.

## 8. What I Skipped

- Successful admin authentication.
- Valid contact form submission.
- Booking API request and response comparison.

## 9. Conclusion

During this exploratory session, I used Chrome Developer Tools to inspect network requests, request payloads, server responses and HTTP status codes. I identified validation behaviour and potential issues that require further investigation.

**Tools Used:** Google Chrome, Chrome Developer Tools (Network and Console).
