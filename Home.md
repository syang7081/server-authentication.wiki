# Server authentication beyond certificate pinning
Certificate pinning is commonly used to authenticate servers and to prevent man-in-the-middle (MiTM) attacks in the client-server communications. Given its maintenance complexity, other security measures, such as Certificate Transparency ([CT](https://certificate.transparency.dev/)) and Online Certificate Status Protocol (OCSP) Stapling, are actively studied by researchers and engineers. But CT and OCSP also have security and performance issues, see one of the discussions of CT [here](https://eitca.org/cybersecurity/eitc-is-wasf-web-applications-security-fundamentals/https-in-the-real-world/https-in-the-real-world-https-in-the-real-world/examination-review-https-in-the-real-world-https-in-the-real-world/discuss-the-challenges-and-concerns-related-to-the-honesty-and-trustworthiness-of-certificate-transparency-ct-logs-in-the-context-of-web-application-security/#:~:text=While%20the%20design%20of%20CT,certificates%20issued%20by%20that%20log.). This project proposes a digital signature method to authenticate servers, another way to verify server certificate with reduced maintenance complexity and little performance impact.

Two options are proposed to perform server authentication and prevent MiTM attack without using a hardcoded server certificate inside a client. Instead of verifying the public key (or pin) of a certificate directly during TLS handshaking, the proposed method requires a server to sign a shared secret between a client and a server, and lets the client verify the digital signature using the server public key.
    
## 1. Using Server authentication code
In the Readme.md, a method is described how to perform server authentication after a server certificate is updated or revoked, and how to prevent the client and server communication from MiTM attack. The key idea is that a client creates a unique secret server authentication code for a server, sends it to the server after the first-round certificate pinning finishes successfully. For subsequent client-server communications, the server signs the server authentication code, and the client verifies this signature using the server public key obtained in the TLS handshaking. The signature is transferred using a custom TLS extension or through an application api. 

## 2. Using SSO token
This method is being studied.  

    
