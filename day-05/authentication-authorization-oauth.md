# Day 5 – Authentication, Authorization and OAuth 2.0

## What I Learned

Today, I explored authentication, authorization, OAuth 2.0, and how these concepts support secure healthcare data exchange.

### Authentication and Authorization

Authentication is the process of verifying a user's identity, whereas authorization determines what information or operations the user is permitted to access.

For example, a healthcare employee may successfully log into an EHR application but can only access information based on their assigned roles and permissions.

I also understood the difference between HTTP response codes 401 (Unauthorized) and 403 (Forbidden).

### OAuth 2.0

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources without requiring users to share their passwords with third-party applications.

The four main roles in OAuth are:

- Resource Owner
- Client
- Authorization Server
- Resource Server

I explored the Authorization Code Flow and Client Credentials Flow, including how applications request authorization, obtain access tokens, and access protected APIs.

### Tokens and Scopes

- Access Token: Used to access protected API resources.
- Refresh Token: Used to obtain a new access token when the existing one expires.
- ID Token: Used by OpenID Connect to communicate authenticated user identity.
- Scopes: Define the permissions granted to an application.


### OAuth in Healthcare – SMART on FHIR

SMART on FHIR uses OAuth 2.0 to enable healthcare applications to securely access FHIR resources.

For example, an application with read-only observation permissions can retrieve laboratory results but cannot modify them based on those permissions alone.

This helped me connect OAuth with my previous learning about HTTP, REST APIs, HTTPS, encryption, and FHIR.

## Articles

1. [What is OAuth 2.0? – Auth0](https://auth0.com/intro-to-iam/what-is-oauth-2)
2. [Authorization Code Grant – OAuth 2.0 Simplified](https://www.oauth.com/oauth2-servers/server-side-apps/authorization-code/)
3. [Refresh Tokens – OAuth 2.0 Simplified](https://www.oauth.com/oauth2-servers/making-authenticated-requests/refreshing-an-access-token)
4. [Protecting Apps with PKCE – OAuth 2.0 Simplified](https://www.oauth.com/oauth2-servers/pkce/)
5. [SMART App Launch: Launch and Authorization – HL7](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Videos

1. [OAuth in 5 Minutes – Aaron Parecki](https://www.youtube.com/watch?v=z1B_mAlFVcE)
2. [OAuth and OpenID Connect in Plain English – Nate Barbettini](https://www.youtube.com/watch?v=sSy5-3IkXHE)
3. [OAuth 2.0 Access Tokens Explained](https://www.youtube.com/watch?v=BNEoKexlmA4)
4. [OAuth Sketch Notes Q&A – PKCE, Scopes and Security](https://www.youtube.com/watch?v=td00HpMI3Q8)

## My Understanding

My key takeaway is that authentication verifies identity, while authorization controls access to information. OAuth provides a standardized approach for applications to obtain limited access to protected resources.

In healthcare, OAuth and SMART on FHIR play an important role in protecting patient information while enabling secure communication between different applications and healthcare systems.
