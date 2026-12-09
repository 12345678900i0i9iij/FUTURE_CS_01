# API Security Risk Identification

## 1. Broken Authentication
**Description:** Weak authentication controls may allow unauthorized users to access protected resources.

**Potential Impact:** Unauthorized account access and data exposure.

**Severity:** High (potential risk).

**Recommendation:** Use secure authentication, short-lived access tokens, and MFA where appropriate.

## 2. Broken Authorization
**Description:** An API may fail to verify whether a user is allowed to access a particular resource.

**Potential Impact:** Users may access information outside their permissions.

**Severity:** High (potential risk).

**Recommendation:** Enforce server-side authorization checks for every protected resource.

## 3. Excessive Data Exposure
**Description:** An API may return more information than the client needs.

**Potential Impact:** Unnecessary disclosure of sensitive information.

**Severity:** Medium to High (depending on data).

**Recommendation:** Return only the fields required by the application.

## 4. Missing Rate Limiting
**Description:** An API may not adequately limit repeated requests.

**Potential Impact:** Service disruption or resource exhaustion.

**Severity:** Medium to High (depending on exposure).

**Recommendation:** Apply rate limits, monitoring, and appropriate request quotas.

## 5. Insufficient Input Validation
**Description:** An API may accept unexpected or invalid input.

**Potential Impact:** Application errors, data integrity issues, or security weaknesses.

**Severity:** Medium to High (depending on the issue).

**Recommendation:** Validate input on the server side and use strict schemas.

## Assessment Note
These are common API security risks for educational analysis. They have not been confirmed as vulnerabilities in JSONPlaceholder.
