# 🔌 API Testing PortSwigger Web Security Academy

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security)  
**Path:** API Testing  
**Difficulty:** Easy–Advanced  
**Challenges:** 5 Levels  
**Target:** Web API  
**Status:** In Progress

---
<details>
<summary>Lab 1 — Exploiting an API</summary>

## 🔎 Description / Context

**Challenge Statement:**

> To solve the lab, find the exposed API documentation and delete carlos. You can log in to your own account using the following credentials: wiener:peter.

**Application Context:**

The application exposes a REST API responsible for handling user-related operations, including account information retrieval and email address updates.

The API documentation is unintentionally accessible through the application, potentially exposing undocumented functionality, available endpoints, supported HTTP methods, and request parameters.

The challenge provides authenticated access through a standard user account (wiener) to investigate the API's behavior and identify potentially sensitive operations.

## 🎯 Objective

The objective is to identify and exploit an exposed API documentation resource to discover an undocumented or otherwise non-obvious API operation.

The investigation aims to:

- Discover the API documentation through endpoint enumeration.
- Identify available API endpoints and their supported HTTP methods.
- Understand the functionality exposed by the API documentation.
- Identify the endpoint responsible for user deletion.
- Execute the appropriate API request to delete the user carlos.

## ⚙️ Prerequisites

- Basic understanding of HTTP and REST APIs.
- Familiarity with HTTP methods, particularly GET, PATCH, and DELETE.
- Understanding of HTTP request/response structures and status codes.
- Basic knowledge of JSON and API documentation formats.
- Familiarity with Burp Suite, particularly Proxy and Repeater.
- Understanding of API endpoint discovery and enumeration.

## 🧪 Testing Methodology

The assessment follows a structured API reconnaissance and testing approach, focusing on identifying exposed documentation and investigating the functionality available through the API.

**Endpoint Discovery:** Investigate API-related paths and exposed documentation.  
**HTTP Method Testing:** Identify supported HTTP methods and manipulate API requests using Burp Suite Repeater.  
**Documentation Analysis:** Examine available endpoints, parameters, and documented operations.  
**Response Analysis:** Analyze HTTP status codes, response bodies, and error messages.  
**Access Control Testing:** Investigate restrictions on sensitive API operations and verify whether unauthorized actions can be performed.  

## 🐾 Step by Step

<details>
<summary>Click to reveal the exploitation process</summary>

**Burp Suite:** Open Burp Suite and go to proxy, the interceptor has to be on and then open de browser with the challenge in it. We have to enter the username and password: wiener:peter.Forward all the requests via the intercept

![alt text](image.png)




**Proxy:** We go now to the HTTP history of the proxy and right-click the PATCH method. Sendit to the repeater.

![alt text](image-1.png)

![alt text](image-2.png)

**Repeater:** We send the request in the repeater and it will give us a response. We can see that it gives us the credentials for the user wiener.

![alt text](image-3.png)

![alt text](image-4.png)

**Modify Repeater:** We will remove /wiener from the path of request and then remove /user from the path to see what it will return.

![alt text](image-5.png)

It returned a error because there is no user identifier.

![alt text](image-6.png)

It retrieves the API documentation

**Browser:** To view the response we will right-click it and open it in a browser.

![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)

**Delete Username:** To delete the user Carlos we click on the DELETE row and enter Carlos then click send request.

![alt text](image-10.png)

![alt text](image-11.png)

</details>


## 📊 Security Analysis

**Vulnerability**

Exposure of API Documentation.

The application exposes API documentation that reveals available endpoints and their supported HTTP methods. This information enables attackers to discover API functionality that is not necessarily exposed through the user interface.

**Attack Vector**

An attacker accesses the exposed API documentation, identifies the available endpoints and discovers a user management operation that allows the deletion of user accounts.

**Security Implications**

Exposed documentation can facilitate reconnaissance and reveal sensitive application functionality. If discovered operations are not properly protected by authorization controls, attackers may be able to perform unauthorized actions.

**CWE Classification**

- **CWE-200 – Exposure of Sensitive Information to an Unauthorized Actor.**

**OWASP API Security Top 10**

- **API9:2023 – Improper Inventory Management:** Relevant to inadequate management and exposure of API documentation and endpoints.

## 🛡️ Mitigation

- Restrict access to API documentation in production environments.
- Avoid exposing unnecessary internal API endpoints.
- Implement server-side authorization checks for every sensitive operation.
- Apply the principle of least privilege.
- Maintain an updated inventory of API endpoints.
- Monitor and log sensitive API operations.

## ❌ Common Mistakes

- Only inspecting API requests generated by the frontend.
- Assuming that API endpoints are limited to those visible in the application.
- Overlooking common API documentation paths.
- Ignoring HTTP methods supported by discovered endpoints.
- Assuming that authenticated users are automatically authorized to perform every API operation.

## ✅ What I Learned

- How to discover exposed API documentation.
- How to enumerate API endpoints and supported HTTP methods.
- How to investigate API functionality using Burp Suite.
- How API documentation can reveal functionality not exposed through the frontend.
- The importance of authorization checks on sensitive API operations.
- How API reconnaissance contributes to identifying potential security weaknesses.

</details>

---
