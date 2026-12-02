# Reconnaissance and Application Mapping Report

**Client:** Ezitech  
**Intern:** Alyan Ahsan  
**Task:** 2 — Reconnaissance and Application Mapping with Burp Suite  
**Assessment date:** 2 December 2026

## 1. Objective and scope

The objective was to map the local web application, identify its endpoints and functions, and record potential injection points for the next testing phase. The target was DVWA at `http://127.0.0.1:4280`, running inside the Docker lab created in Task 1. DVWA is a training substitute for the simulated microfinance platform, not a real lending application. No external systems or real borrower data were tested.

## 2. Lab environment

- Ubuntu 22.04.5 LTS on VirtualBox (existing hardened Falcons VM)
- Docker Compose: DVWA and MariaDB containers
- Burp Suite Community Edition v2026.11.3
- Burp's built-in Chromium browser; proxy listener port 8080
- DVWA security level: Impossible, as shown in the captured requests

## 3. Methodology

1. Started the existing Docker containers and verified localhost binding.
2. Started Burp Suite using a temporary project and default proxy configuration.
3. Opened the built-in browser, logged into DVWA and added the local target to scope. Out-of-scope proxy logging was disabled.
4. Kept interception off while manually navigating the application modules. Reviewed Target > Site map and Proxy > HTTP history.
5. Submitted ordinary inputs in the SQL Injection, Command Injection and Reflected XSS modules, and inspected their request parameters and response codes.
6. Captured screenshots and removed session identifiers and token values from the public evidence.

## 4. Application endpoint inventory

The following inventory covers the identifiable application routes and module paths in the saved Site Map and HTTP History. GET/POST methods are recorded where visible in the evidence; a dash means the method was not individually verified in the retained screenshots. Module paths are listed separately from exact observed request methods.

| Endpoint or module path | Observed method(s) | Function |
|---|---|---|
| `/` | GET | Application home |
| `/index.php` | — | Homepage |
| `/login.php` | GET | Login page |
| `/logout.php` | — | Logout/session termination |
| `/instructions.php` | — | Application usage instructions |
| `/setup.php` | — | Database setup/reset |
| `/security.php` | GET | Security level configuration |
| `/phpinfo.php` | GET | PHP environment information |
| `/about.php` | GET | Application information |
| `/vulnerabilities/api/` | GET | API security module |
| `/vulnerabilities/authbypass/` | GET | Authorization bypass module |
| `/vulnerabilities/bac/` | — | Broken access control module |
| `/vulnerabilities/brute/` | GET | Brute force/login module |
| `/vulnerabilities/captcha/` | GET | CAPTCHA module |
| `/vulnerabilities/cryptography/` | GET | Cryptography module |
| `/vulnerabilities/csp/` | GET | Content Security Policy module |
| `/vulnerabilities/csrf/` | GET | CSRF/password change module |
| `/vulnerabilities/exec/` | GET, POST | Command input module |
| `/vulnerabilities/fi/` | GET | File inclusion module; `page` query parameter visible |
| `/vulnerabilities/javascript/` | — | JavaScript security module |
| `/vulnerabilities/open_redirect/` | GET | Redirect module |
| `/vulnerabilities/sqli/` | GET | User ID/database query module |
| `/vulnerabilities/sqli_blind/` | — | Blind SQL injection module |
| `/vulnerabilities/upload/` | — | File upload module |
| `/vulnerabilities/view_help.php` | — | Module help page |
| `/vulnerabilities/view_source.php` | — | Module source viewer |
| `/vulnerabilities/weak_id/` | — | Weak session ID module |
| `/vulnerabilities/xss_d/` | — | DOM-based XSS module |
| `/vulnerabilities/xss_r/` | GET | Reflected XSS module |
| `/vulnerabilities/xss_s/` | — | Stored XSS module |

The Site Map also displayed resource directories `/hackable/`, `/usr/` and `/var/`, and subsidiary JavaScript/JSON requests under the authorization bypass and CSP modules. These subsidiary filenames are truncated in the screenshot, so their exact paths and individual functions are not asserted. This is a manual inventory of the retained evidence, not an exhaustive crawl.

## 5. Potential injection points

| ID | Endpoint | Method | Input location | Parameter | Normal input | Response |
|---|---|---|---|---|---|---|
| P-01 | `/vulnerabilities/sqli/` | GET | Query string | `id` | `1` | 200 OK |
| P-02 | `/vulnerabilities/exec/` | POST | Form body | `ip` | `127.0.0.1` | 200 OK |
| P-03 | `/vulnerabilities/xss_r/` | GET | Query string | `name` | `TestUser` | 200 OK |

**P-01 — SQL injection candidate:** The user-controlled `id` is submitted to the database query module. Further testing should examine whether database queries safely handle the input. The captured request also contained `Submit` and `user_token`.

**P-02 — Command injection candidate:** The `ip` parameter is submitted to the command input module using a POST form. Further testing should assess input validation and whether the input reaches an operating system command safely. The request also contained `Submit` and `user_token`.

**P-03 — Reflected XSS candidate:** The `name` parameter is submitted in the URL query string. Further testing should examine output encoding and how the application handles user-controlled text. The request also contained `user_token`.

The above are candidate input points, not confirmed vulnerabilities. HTTP 200 only establishes that the server responded successfully to the ordinary requests; it does not demonstrate exploitation. No attack payloads or CVSS scores are included in this phase.

## 6. Evidence

### Figure 1 — Burp Suite Site Map

Shows discovered application modules and local target requests.

![Burp Suite Site Map](evidence/01-site-map.png)

### Figure 2 — HTTP History

Shows captured GET and POST requests, local host and HTTP response status codes.

![HTTP History](evidence/02-http-history.png)

### Figure 3 — SQL query input

Shows the GET request containing `id=1` and the HTTP 200 response.

![SQL input parameter](evidence/03-sqli-parameters.png)

### Figure 4 — Command input

Shows the POST request and `ip=127.0.0.1` in the request body.

![Command input parameter](evidence/04-command-parameters.png)

### Figure 5 — Reflected XSS input

Shows the GET request containing `name=TestUser` and the HTTP 200 response.

![Reflected XSS input parameter](evidence/05-xss-parameters.png)

## 7. Conclusion and limitations

The local DVWA application was manually mapped using Burp Suite, and three potential injection points were identified from actual requests. The Ubuntu graphical interface froze during the assessment and the VM was restarted, which cleared the original temporary Burp project. The initial Site Map and HTTP History screenshots were retained, and the three input requests were captured again after restart. Some resource URLs and request methods were not fully visible in the retained screenshots. DVWA does not implement real borrower/profile workflows. Vulnerability confirmation, risk scoring and remediation are outside Task 2 and will be addressed in subsequent tasks.
