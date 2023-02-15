This page is based on the OWASP TOP10 recommendation. 
The purpose is to have a critical regard on the development quality. 

_**TL;DR**: No major flow but several opportunity for improvement._

Resources:
- [Django Security](https://docs.djangoproject.com/en/4.1/topics/security/)

## A01:2021-Broken Access Control

[OWASP](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

- All access control are based on Django Framwork, all View and Form must inherited from [LoginRequiredMixin](https://docs.djangoproject.com/en/4.1/topics/auth/default/) to ensure effective control. 
- For now, we don't have any role-based access control or any scope limit. This may be introduce in the future with a segmentation by Organization.
- a unit test verify if all view are using LoginRequiredMixin
- :warning: the list of function is manual, we need to populate it automatically !

## A02:2021-Cryptographic Failures 

[OWASP](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

- No cryptographic function implementation in Oxomium. 
- Password storage is based on Django [PBKDF2 with SHA256](https://docs.djangoproject.com/en/4.1/topics/auth/passwords/).

## A03:2021-Injection Preventing 

[OWASP](https://owasp.org/Top10/A03_2021-Injection/)

For database injection: 
- we only use [Django ORM](https://docs.djangoproject.com/en/4.1/topics/security/#sql-injection-protection).

For client side injection: 
- data are display by Django template with [XSS protection](https://docs.djangoproject.com/en/4.1/topics/security/#cross-site-scripting-xss-protection).
- Forms are validated by Django type and Validator.
- :warning: **TODO**: Add additional validation on form. 

## A04:2021-Insecure Design 

[OWASP](https://owasp.org/Top10/A04_2021-Insecure_Design/)

- Oxomium use as much as possible the standard Django design to avoid any bad design. 
- GitHub Actions allow an permanent control of the code. 
- :question: Go further on OWASP reco analyses

## A05:2021-Security Misconfiguration 

[OWASP](https://owasp.org/Top10/A04_2021-Insecure_Design/)

- :warning: **TODO**: Oxomium config should be safe by default (versus some manual actions today).
- :warning: **TODO**: Provide Nginx/Apache config model to correctly implement web server security (HTTPS, CORS, listing, *.py not accessible, ...).

## A06:2021-Vulnerable and Outdated Components 

[OWASP](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)

- All components used for Oxomium are maintained.
- :warning: **TODO**: list 3rd party components correctly
- :warning: **TODO**: ensure 3rd party components tracking (GitHub Dependency Bot ?)


## A07:2021-Identification and Authentication Failures 

[OWASP](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

- Identification and Authentication topics are fully managed by Django.
- Django include basic password complexity check.
- :warning: **TODO**: log for "fail_to_ban" like solution.
- :warning: **TODO**: implement LDAP, SSO, MFA for enterprise grade authentication. 


## A08:2021-Software and Data Integrity Failures 

[OWASP](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/)

- Oxomium has no external resources, all 3rd party libraries are on packaged in Oxomium.
- JS loaded in the the web page are verify via "integrity" parameter (event if served by the same server)
- PR has to be reviewed and approved. 

## A09:2021-Security Logging and Monitoring Failures 

[OWASP](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/)

- Audit log of all users action is in place (Oxomium v3.0)
- :warning: **TODO** Login of success or failed login
- :grey_question: : Export of the user actions login ? 

## A10:2021-Server-Side Request Forgery 

[OWASP](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)

No specific actions has been done on this topic. All recommendation has to be evaluated : 
- :warning: **TODO**: Sanitize and validate all client-supplied input data
- :warning: **TODO**: Enforce the URL schema, port, and destination with a positive allow list
- :grey_question: : Implement a time to click protection ? 
