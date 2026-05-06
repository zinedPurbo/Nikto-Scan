# Vulnerability Findings

## Finding 1: Missing Content Security Policy Header

*Risk:* Medium  

**Description:**  
The application does not include a Content Security Policy (CSP) header,
 which increases the risk of cross-site scripting attacks.

**Evidence:**  
Nikto reported the CSP header is missing.

**Recommendation:**  
Add a Content Security Policy to restrict unsafe scripts.

---

## Finding 2: Cookie Without HttpOnly Flag

**Risk:** Medium  

**Description:**  
Cookies can be accessed via JavaScript, which increases the risk of 
session theft.

**Evidence:**  
Nikto identified cookies without the HttpOnly attribute.

**Recommendation:**  
Set the HttpOnly flag on cookies.
