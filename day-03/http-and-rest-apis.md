# Day 3 – HTTP and REST APIs

## What I Learned

Today, I focused on understanding HTTP, REST APIs, and how applications communicate with each other.

### HTTP

HTTP (Hypertext Transfer Protocol) is a communication protocol that enables data exchange between a client and a server through requests and responses.

An HTTP request generally consists of a method, URL, headers, and an optional body. The server processes the request and returns a response containing a status code, headers, and, when applicable, data.

### HTTP Methods

- GET – Retrieve information.
- POST – Create or submit information.
- PUT – Replace an existing resource.
- PATCH – Partially update a resource.
- DELETE – Request removal of a resource.

### REST APIs

REST (Representational State Transfer) is an architectural style for designing APIs. It allows applications to interact with resources through standardized operations.

I also learned about REST principles such as client-server architecture, statelessness, cacheability.

Statelessness means that each request should contain the information required for the server to process it independently.

### Relevance to Healthcare

FHIR uses RESTful APIs to exchange healthcare information. Instead of always exchanging an entire clinical document, applications can request specific healthcare resources such as Patient, Observation, Condition, and MedicationRequest.

Example:

`GET /Patient/12345`

This request retrieves the Patient resource with the specified ID from a FHIR server, provided the resource exists and access is permitted.

## Articles

1. [Overview of HTTP – MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)

2. [HTTP Request Methods – MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)

3. [What is a REST API? – Google Cloud](https://cloud.google.com/discover/what-is-rest-api)

4. [Web API Design Best Practices – Microsoft](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

5. [FHIR R4 RESTful API – HL7](https://hl7.org/fhir/R4/http.html)

## Videos

1. [HTTP Crash Course – Hussein Nasser](https://www.youtube.com/watch?v=0OrmKCB0UrQ)

2. [What is a REST API? – IBM Technology](https://www.youtube.com/watch?v=lsMQRaeKNDk)

3. [RESTful APIs in 100 Seconds – Fireship](https://www.youtube.com/watch?v=-MTSQjw5DrM)

4. [HTTP Methods Explained – Automation Step by Step](https://www.youtube.com/watch?v=geGsavlMVDQ)

5. [FHIR REST API Beginner Tutorial – Sidharth Ramesh](https://www.youtube.com/watch?v=c_pnsJebsNs)

## My Understanding

My key takeaway is that HTTP defines how applications communicate, whereas REST provides architectural principles for organizing API interactions.

Understanding these concepts also helped me connect my previous learning about FHIR and C-CDA. While C-CDA focuses on clinical document exchange, FHIR REST APIs allow applications to access specific healthcare resources based on their requirements.
