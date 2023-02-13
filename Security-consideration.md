This page is based on the OWASP TOP10 recommendation. 
It has to be completed to check if Oxomium apply correctly the recommendation. 

## A01:2021-Broken Access Control

[OWASP](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

- All access control are based on Django Framwork, all View and Form must inherited from LoginRequiredMixin to ensure effective control. 
- For now, we don't have any role-based access control or any domaine segmentation (by Organization in the future ?)
- To Check: Log access control failures, alert admins when appropriate (e.g., repeated failures).
- TODO: Provide nginx/Apache config model to corectly implement web server sercurity (HTTPS, CORS, listing,...).
- TODO: Developers and QA staff should include functional access control unit and integration tests.

## A02:2021-Cryptographic Failures 

[OWASP](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

Do the following, at a minimum, and consult the references:
- No cryptographic implementation in Oxomium outside of user password. 
- Password storage is based on Django (PBKDF2).
- TODO: Default configuration exemple should be provide for proper HTTPS configuration. 

## A03:2021-Injection Preventing 

[OWASP](https://owasp.org/Top10/A03_2021-Injection/)

- For database injection we only use Django ORM.
- For client side injection, forms are cleaned up by Django. Additional validation bay be added in the future. 

## A04:2021-Insecure Design 

[OWASP](https://owasp.org/Top10/A04_2021-Insecure_Design/)

- Oxomium use as much as possible the standard Django design to avoid any bad design. 
- GitHub Actions allow an permanent control of the code. 
- TODO: Code coverage should be improved in the future
- TODO: have a better analyze and inclusion of the library

## A05:2021-Security Misconfiguration 

[OWASP](https://owasp.org/Top10/A04_2021-Insecure_Design/)

- TODO: more configuration template has to be provide.

## A06:2021-Vulnerable and Outdated Components 

[OWASP](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)

- all components used for Oxomium are maintained
- TODO: components list 
- TODO: components tracking (dependency bot ?)


## A07:2021-Identification and Authentication Failures 

[OWASP](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

- Identification and Authentification topic are fully managed by Django.
- Django include basic password complexity check.
- TODO: check for plugin to improve it and include failToBan.
- TODO: implement LDAP, SSO, MFA for enterprise grade authentication. 


## A08:2021-Software and Data Integrity Failures 

[OWASP](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/)

- JS included in the software are verify via "integrity" parameter (event if on the same server)
- all resources are embedded in the project. 
- No CI process are in place to check code integrity
- PR has to be reviewed and approved. 

## A09:2021-Security Logging and Monitoring Failures 

[OWASP](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/)

Developers should implement some or all the following controls, depending on the risk of the application:
- Ensure all login, access control, and server-side input validation failures can be logged with sufficient user context to identify suspicious or malicious accounts and held for enough time to allow delayed forensic analysis.
- Ensure that logs are generated in a format that log management solutions can easily consume.
- Ensure log data is encoded correctly to prevent injections or attacks on the logging or monitoring systems.
- Ensure high-value transactions have an audit trail with integrity controls to prevent tampering or deletion, such as append-only database tables or similar.
- DevSecOps teams should establish effective monitoring and alerting such that suspicious activities are detected and responded to quickly.
- Establish or adopt an incident response and recovery plan, such as National Institute of Standards and Technology (NIST) 800-61r2 or later.

There are commercial and open-source application protection frameworks such as the OWASP ModSecurity Core Rule Set, and open-source log correlation software, such as the Elasticsearch, Logstash, Kibana (ELK) stack, that feature custom dashboards and alerting.

## A10:2021-Server-Side Request Forgery 

[OWASP](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/)

Developers can prevent SSRF by implementing some or all the following defense in depth controls:

### From Network layer
- Segment remote resource access functionality in separate networks to reduce the impact of SSRF
- Enforce “deny by default” firewall policies or network access control rules to block all but essential intranet traffic. Hints:
	~ Establish an ownership and a lifecycle for firewall rules based on applications.
	~ Log all accepted and blocked network flows on firewalls (see A09:2021-Security Logging and Monitoring Failures).

### From Application layer:
- Sanitize and validate all client-supplied input data
- Enforce the URL schema, port, and destination with a positive allow list
- Do not send raw responses to clients
- Disable HTTP redirections
- Be aware of the URL consistency to avoid attacks such as DNS rebinding and “time of check, time of use” (TOCTOU) race conditions

Do not mitigate SSRF via the use of a deny list or regular expression. Attackers have payload lists, tools, and skills to bypass deny lists.

### Additional Measures to consider:
- Don't deploy other security relevant services on front systems (e.g. OpenID). Control local traffic on these systems (e.g. localhost)
- For frontends with dedicated and manageable user groups use network encryption (e.g. VPNs) on independent systems to consider very high protection needs