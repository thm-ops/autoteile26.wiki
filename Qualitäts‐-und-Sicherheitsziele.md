# Quality
## Checklist for reviews
- Does the code do what it is supposed to do?
- Input validation & error handling
- Code readability
  - Meaningful variable-, function- and classnames
  - Is the code well commented (where necessary) and self-explanatory?
- No sensitive data (passwords, API keys) in the code
- Are permissions and access controls checked correctly?
- Is sensitive data (e.g. passwords, tokens) stored and transmitted securely?

***

# Security Objectives
## IT-Grundschutz
- Is the web server run by an account with minimal privileges?
- Are upload functions restricted as far as possible?
- Is the web server configured so that only files located within the WWW root directory are served?
- Are limits set for failed login attempts on web servers/web applications?
- Are patches and changes tested in advance?

## PSD2
1. Use of verified/reputable payment providers and secure payment methods, such as certified payment providers like PayPal, Stripe or banks that comply with PSD2.
2. Confidentiality: Secure storage of sensitive data. Passwords must only be stored hashed and salted (hash + salt), encryption of sensitive customer data, and no storage of unnecessary payment data.
3. Availability: Protection against overload and attacks. Rate limiting for API calls to payment service providers, protection against DDoS attacks, redundant systems and monitoring.
4. Strong Customer Authentication (SCA) / Two-factor authentication. Implementation of the PSD2 requirement for strong customer authentication for online payments, e.g. password + TAN or biometrics.
5. Secure and documented API communication (XS2A/Open Banking) Use of secure APIs with TLS/HTTPS, access only with customer consent, secure token management and logging of accesses.

## PCI-DSS
- **No storage of credit card data**  
    Card details should be processed directly via an external payment provider to ensure that sensitive data does not end up on your own server.
- **Secure encryption (HTTPS/TLS)**  
    The entire online shop, particularly the checkout, must be encrypted to protect data from interception or manipulation.
- **Access protection & MFA**  
    Administrator accounts should be secured with multi-factor authentication (MFA) and individual user accounts.
- **Regular updates & security checks**  
    Shop software, plugins and servers must be kept up to date and regularly checked for vulnerabilities.
- **Logging & monitoring**  
    Security-related activities should be logged and monitored so that attacks or unusual access attempts can be detected early.
