# Microfinance Security Lab — Task 2

Manual reconnaissance and application mapping for Ezitech's simulated security assessment using Burp Suite Community Edition and the local DVWA lab from Task 1.

## Repository contents

- [Reconnaissance report](reconnaissance-report.md): scope, methodology, endpoint inventory, three potential injection points and embedded evidence.
- `evidence/`: five screenshots of the Site Map, HTTP History and captured input parameters, with session identifiers and tokens redacted.

## Reproduce the assessment

1. Start the Task 1 Docker lab from its existing Compose directory with `sudo docker compose up -d`.
2. Confirm both containers are running with `sudo docker compose ps`.
3. Open Burp Suite Community Edition with a temporary project and default settings.
4. Go to Proxy > Intercept, turn interception off and open Burp's built-in browser.
5. Visit `http://127.0.0.1:4280`, log into DVWA and add only the local target to scope.
6. Browse the application modules and review Target > Site map and Proxy > HTTP history.
7. Submit ordinary inputs to the SQL, command and reflected XSS modules and inspect the captured parameters.

## Scope and outcome

All testing was performed locally in the authorized Docker environment; no real systems or borrower data were involved. Three candidate injection points (`id`, `ip`, `name`) were documented. Actual vulnerability testing and CVSS scoring are reserved for later tasks.
