# Day 4 – HTTP Response Codes, XML, HTML, URI and Encryption

## What I Learned

Today, I continued exploring web communication fundamentals and how they relate to healthcare interoperability and secure data exchange.

### HTTP Response Codes

HTTP response codes indicate the outcome of a request sent by a client to a server.

- 1xx – Informational responses.
- 2xx – Successful responses.
- 3xx – Redirection.
- 4xx – Client errors.
- 5xx – Server errors.

Some important response codes I learned are 200 (OK), 201 (Created), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 429 (Too Many Requests), and 500 (Internal Server Error).

Understanding these codes helps identify and troubleshoot API integration issues.

### XML and HTML

XML (Extensible Markup Language) is used to structure, store, and exchange data, whereas HTML (Hypertext Markup Language) defines the structure of content displayed in web browsers.

I was able to connect this topic with my previous learning about C-CDA, which uses XML to represent clinical information. XML documents can also be transformed into HTML using XSLT for readable clinical reports.

### URI, URL and Query Parameters

- URI (Uniform Resource Identifier) identifies a resource.
- URL (Uniform Resource Locator) identifies a resource through its location or access mechanism.
- URN (Uniform Resource Name) identifies a resource by name within a namespace.
- Query parameters are used to provide additional information, search, or filter API results.

Example:

`GET /Observation?patient=12345&category=laboratory`

This FHIR request searches for laboratory observations associated with a particular patient.

### HTTPS and Encryption

HTTPS uses TLS to protect communication between a client and a server. TLS provides confidentiality, integrity, and server authentication.

I also learned the differences between two types of encryption:

- Symmetric encryption uses the same secret key for encryption and decryption. AES is a common example.
- Asymmetric encryption uses a public and private key pair. RSA is a common example.

RSA can be used for public-key encryption and digital signatures. Modern TLS uses symmetric encryption to protect application traffic after secure key establishment.

I also understood the difference between encryption at rest, which protects stored information, and encryption in transit, which protects information exchanged between systems.

## Articles

1. [HTTP Response Status Codes – MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
2. [XML vs. HTML – AWS](https://aws.amazon.com/compare/the-difference-between-html-and-xml/)
3. [Understanding URIs – MDN](https://developer.mozilla.org/en-US/docs/Web/URI)
4. [Asymmetric vs. Symmetric Encryption – Cloudflare](https://www.cloudflare.com/learning/ssl/what-is-asymmetric-encryption/)
5. [What Happens in a TLS Handshake? – Cloudflare](https://www.cloudflare.com/en-au/learning/ssl/what-happens-in-a-tls-handshake/)

## Videos

1. [Learn HTTP Status Codes in 10 Minutes – Web Dev Simplified](https://www.youtube.com/watch?v=wJa5CTIFj7U)
2. [What Is XML? XML Beginner Tutorial – Automation Step by Step](https://www.youtube.com/watch?v=1JblVElt5K0)
3. [URL, URI, URN: What's the Difference? – Auth0](https://www.youtube.com/watch?v=5mMyvi8LifE)
4. [SSL, TLS, HTTPS Explained – ByteByteGo](https://www.youtube.com/watch?v=j9QmMEWmcfo)
5. [Symmetric and Asymmetric Encryption and Digital Signatures – Texas Instruments](https://www.youtube.com/watch?v=-ndsdNPOAuA)

## My Understanding

My key takeaway today is that healthcare interoperability is not only about exchanging information but also about exchanging it securely and accurately.

HTTP response codes help troubleshoot communication issues, XML helps structure clinical information, URIs and URLs help identify and access resources, and HTTPS and encryption help protect sensitive patient data during communication.
