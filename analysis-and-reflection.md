# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed


</bloquote>

</details>

---



:pencil2: *Write here your text*

we have taken assumption that the API system put into use after completion of testing and sub modules as per the requirements.


We could consider putting the IceHockeyTracker Web API into pilot use for a pilot run, accompanied by some load testing. During this phase, we could aim to make the following improvements, targeting non-functional requirements such as performance, scalability, security, and user experience.

**API Endpoints Optimization:**

Analyze API usage patterns to identify frequently accessed endpoints, thereby optimizing performance.
Implement caching mechanisms for heavily used API endpoints to reduce database load and response times, particularly for read-heavy endpoints.

**Versioning:**

Implement versioning in the API to allow for backward compatibility and smooth upgrades. This ensures that changes to the API won't break existing client applications.
Versioning can be achieved through URL versioning (e.g., /v1/resource) or using custom headers.

**Security Enhancements:**

Enforce HTTPS for all API requests to encrypt data in transit and prevent eavesdropping.
Implement OAuth 2.0 or JWT (JSON Web Tokens) for authentication and authorization to ensure secure access to API resources.
Apply rate limiting and throttling to prevent abuse and protect against denial-of-service attacks.
Regularly audit and update security protocols to mitigate emerging threats.
Error Handling and Logging:

Enhance error handling to provide descriptive error messages and proper HTTP status codes for easier debugging on the client side.
Implement comprehensive logging mechanisms in the API to track requests, responses, and errors for troubleshooting and auditing purposes.
Documentation:

Maintain up-to-date and comprehensive documentation for the API endpoints, request/response formats, authentication methods, and usage examples.
Use tools like Swagger or OpenAPI to generate interactive API documentation for a better developer experience.
Client Application Improvements:

Implement client-side caching mechanisms to store frequently accessed data locally, reducing the number of API requests 
and improving responsiveness.

Implement lazy loading and pagination for large datasets to enhance performance and minimize initial load times.
Optimize images, scripts, and other static assets to reduce page load times and improve overall user experience.
Implement client-side validation to reduce unnecessary requests to the server and provide immediate feedback to users on input errors.
Introduce offline support using service workers and IndexedDB to allow users to access certain features even when they are offline.

**Monitoring and Analytics:**

Implement monitoring tools to track API performance metrics such as response times, error rates, and throughput.
Utilize analytics to gain insights into user behavior, popular endpoints, and potential performance bottlenecks, allowing for proactive optimization.
Each of these improvements is essential for enhancing the overall reliability, security, and performance of both the RESTful API and its client application. By continuously iterating and refining these aspects, we can ensure a robust and seamless experience for users while adapting to evolving requirements and challenges.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: *Write here your text*
---

If we were to start the project after this course ends, we  would implement several changes to enhance the project's efficiency and productivity:

To enhance project efficiency and productivity:

**Embrace Agile:** 
     Break tasks into manageable chunks, prioritize based on feedback, and deliver incremental updates.

**Prioritize Customers:** 
     Engage stakeholders, gather feedback, and align features with their needs for maximum value.

**Iterate Regularly:** 
     Release small updates, validate assumptions, and refine based on real-world feedback.

**Optimize Resources:** 
     Assess and allocate resources wisely, focusing on high-impact tasks to maximize productivity.

**Foster Learning:** 
      Cultivate a culture of continuous improvement, encouraging knowledge sharing and experimentation for innovation and growth.

Overall, by taking a more agile, customer-centric, and iterative approach to project management and development, we can increase the project's efficiency, responsiveness, and overall success.









## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: *Write here your text*


Our project encountered time limitations, impacting the completion of key tasks. Despite achieving a solid database design and establishing a good set of API identifications, building the API from scratch posed challenges, particularly with Flask integration and database management. Creating endpoints and implementing hypermedia functionality proved to be especially difficult due to our limited experience. Additionally, configuring routes and presenting data from the auxiliary service posed complexities. However all the efforts taken into completion of each tasks gradually.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: *Write here your text*

The course offered  very good course content, exercises on Python-based RESTful API development, aligning well with modern industry practices. However, improvements could be made by reducing verbosity in certain exercises and providing extra guidance on expected outputs.  Extending the course credit would also beneficial as per the current duration and the time and effort required to understand the content, especially with external dependencies.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|1h| 
|Project review, discussion, documentation |Shanaka Badde Liyanage Don|2| 
|Project review, discussion, documentation |Emmanuel Ikwunna	|1| 
|Project review, discussion, documentation |Md Mobusshar Islam|1| 