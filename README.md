# API Security Risk Analysis

**Future Interns – Cyber Security Internship | Task 3**

A practical API security assessment focused on identifying potential security risks, reviewing API behaviour, and documenting security observations using Postman.

## Project Overview

This project evaluates the security behaviour of the JSONPlaceholder public REST API through controlled manual testing.

The assessment examines API endpoint accessibility, HTTP methods, authentication behaviour, data exposure, input handling, security headers, rate-limit indicators, CORS configuration, and transport security.

The objective is to understand common API security weaknesses and develop practical skills in API security analysis and risk documentation.

## Assessment Target

| Parameter | Details |
|---|---|
| Target | JSONPlaceholder REST API |
| Base URL | https://jsonplaceholder.typicode.com/ |
| API Resource | /posts |
| Testing Tool | Postman 12.41.2 |
| Assessment Type | Manual API Security Testing |
| Testing Environment | Public demonstration API |
| Assessment Date | 17 December 2026 |

## Tools Used

- **Postman:** API requests, response inspection, HTTP methods, and security testing.
- **Web Browser:** Accessing public API information.
- **Canva:** Preparation of the final PDF assessment report.

## Testing Scope

The following security areas were examined:

1. API endpoint accessibility and response handling.
2. GET, POST, PUT, PATCH, and DELETE methods.
3. Authentication behaviour using no authentication and an invalid Bearer token.
4. Sample response data exposure.
5. Invalid resource identifier handling.
6. HTTP security response headers.
7. Rate-limit response indicators.
8. CORS preflight configuration.
9. HTTP and HTTPS transport behaviour.
10. HTTP OPTIONS method response.

## Key Findings

A total of **8 findings** were documented.

| Finding ID | Finding | Severity |
|---|---|---|
| F-01 | HTTP Access Without HTTPS Redirection | Medium |
| F-02 | Security Header Hardening Opportunities | Low |
| F-03 | CORS Origin Validation Review | Informational |
| F-04 | Rate-Limit Enforcement Not Verified | Informational |
| F-05 | Authentication and Access Control Not Verifiable | Informational |
| F-06 | No Sensitive Data Observed in Sample Response | Informational |
| F-07 | Invalid Resource Identifier Handled | Informational |
| F-08 | HTTP OPTIONS Method Response Review | Informational |

### Primary Security Observation

The tested API endpoint responded successfully over HTTP without redirecting requests to HTTPS.

This represents a transport-security concern because unencrypted HTTP can expose transmitted information to interception or modification when used with sensitive data.

Additional observations included missing selected security headers and areas requiring further verification, particularly CORS origin validation and rate-limit enforcement.

## Evidence and Deliverables

The repository includes:

- PDF API Security Risk Analysis Report.
- Postman testing evidence screenshots.
- Consolidated findings register.
- Project documentation.

## Assessment Limitations

- Testing was limited to the public JSONPlaceholder demonstration API.
- No production application or real user accounts were assessed.
- Authentication and authorization enforcement could not be evaluated in a protected application.
- Only a limited number of endpoints and test cases were examined.
- Rate-limit enforcement was not verified under sustained traffic.
- CORS validation was examined using one test origin.
- No exploitation, penetration testing, or load testing was performed.
- Write operations were simulated and did not permanently modify API data.

The findings should therefore be interpreted as observations from a demonstration environment, not as confirmed vulnerabilities in a production system.

## Recommendations

- Enforce HTTPS across all API endpoints.
- Configure appropriate HTTP security headers.
- Implement and verify authentication and authorization controls.
- Apply suitable rate limiting and request monitoring.
- Restrict CORS to trusted origins.
- Validate API inputs and resource identifiers.
- Review permitted HTTP methods and access controls.

## References

- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- [Postman Documentation](https://learning.postman.com/docs/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

**Project:** Future Interns – Cyber Security Internship  
**Task:** Task 3 – API Security Risk Analysis  
**Prepared by:** Anson Cardoza

*Identify. Analyse. Assess. Secure.*