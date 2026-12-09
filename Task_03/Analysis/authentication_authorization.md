# Authentication and Authorization Analysis

## 1. Authentication

Authentication verifies the identity of a user or application.

Common methods include:
- API Keys
- Bearer Tokens
- OAuth 2.0
- JWT (JSON Web Tokens)

### Security Recommendations
- Store API keys securely.
- Never expose secret tokens in public repositories.
- Use HTTPS for API communication.
- Set token expiration and rotation policies.

## 2. Authorization

Authorization determines what an authenticated user is allowed to access.

### Common Risks
- Broken Object Level Authorization (BOLA)
- Excessive permissions
- Missing server-side access checks

### Security Recommendations
- Verify permissions on every protected request.
- Apply role-based access control where appropriate.
- Follow the principle of least privilege.

## 3. Practical Observation

**Demo API:** JSONPlaceholder  
**Endpoint:** GET /posts/1  
**Authentication:** Not required for this public demo endpoint.  
**Authorization:** Not assessed in this exercise.


## 4. Conclusion

Authentication and authorization are important API security controls. The JSONPlaceholder endpoint was used only for basic educational GET-request observation. No authentication or authorization vulnerability was tested or confirmed.

Only authorized educational testing was performed.
