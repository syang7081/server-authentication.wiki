# Server authentication beyond certificate pinning
Two major options are proposed to perform server authentication without using a hardcoded server certificate inside a client.
## 1. Using Server authentication code
In the Readme.md, a method is described how to perform server authentication after a server certificate is updated or revoked, and how to prevent the client and server communication from man-in-the-middle (MITM) attack without using a hardcoded copy of the server certificate or the pin of the server certificate public key inside the client. The key idea is to create a secret server authentication code for a client and let the server sign it using the server private key and have the client to verify this signature using the server public key obtained in the TLS handshaking. This digital signature can be transferred using a custom TLS extension or through an application api. 

## 2. Using SSO token
Single-Sign-On (SSO) is commonly used to authenticate a user and to grant the user access privilege to multiple server systems after a user successfully logins to a single authentication/SSO server. The user access token obtained in the SSO process is a unique secret shared by the client and multiple servers. Like the server authentication code described in section 1, it can be used to authenticate other non-authentication (or resources) servers and prevent MITM attack by following steps (5a)-(5g) described in the Readme.md. In this case, one only needs to replace the application instance id with user ID, and replace the server authentication code with the user access token. 

It is important to point out that, because the user access token is generated in the SSO process and is distributed to other resources servers by the authentication server, a client can therefore completely get rid of the hardcoded server certificates to authenticate non-authentication servers. The client only uses the server certificate retrieved in the TLS handshaking process for digital signature verification.    

    
