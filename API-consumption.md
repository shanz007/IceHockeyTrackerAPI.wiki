# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

The client application serves as a robust platform designed to streamline the management of ice hockey teams and facilitate efficient decision-making processes for sports administrators, coaches, managers, and players. With a user-friendly interface and comprehensive functionality, this application aims to optimize team strategies, enhance player performance, and improve overall sports administration efficiency. Also by leveraging the RESTful API provided by the IceHockeyTracker system, this client empowers users to effectively manage premier league data and make informed decisions to drive success on and off the ice.

This application is for ice hockey teams and managers. It helps them with tasks like managing teams, scheduling matches, and tracking player performance. Users can sign up, log in, and manage their accounts with different roles like player, coach, manager, or admin. The application provides access to tournament stats, match results, and player rankings. It also has a dashboard with graphs and reports for analyzing data and making decisions. Also, the application implements robust authentication and authorization mechanisms to ensure secure access to sensitive data, with each user assigned a unique API key during onboarding and access to specific functionalities based on user roles and permissions.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: *Draw your diagram here including a discussion of use cases*

![Use case diagram (1)](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/ea763357-1ac9-490d-8195-096941680dbe)


The use case diagram shows the interactions between actors and the system in the IceHockeyTrackerAPI environment. The primary actors identified include "Administrator," "Player," "Coach," and "Manager," each representing distinct user roles within the system. The diagram illustrates various use cases that these actors can perform. 

For instance, the "Administrator" can manage roles, users. 

Players, on the other hand, have limited functionalities such as authenticating. 

Coaches and Managers share similar capabilities with the Administrator extending to managing teams, match schedules, match feedback, tournament statistics, rank bases, and user ranks but with restricted access to certain functionalities like managing roles.

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

Login Page:

![IMG_1308 2](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/b7074726-3b18-48f3-adb5-d8696f717856)


Dashboard Page:

![IMG_1308 3](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/a9722ca9-cfc3-41ba-b4ff-07deeb96ac4a)


List Page:

![IMG_1308 5](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/e80f4e7f-7a40-4f12-ab17-34192efe97a3)


Details Page:

![IMG_1308 4](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/33fb5fd1-1ce7-4b5c-a21a-18517db2981a)


---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*


When logged in as an Administrator:

![IMG_1311](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/dc8812ec-b82e-4ad0-830d-0483c3bceff6)



When logged in as a Manager:

![IMG_1309](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/f4dac73c-90de-4ac6-bf9c-81b3b5d16618)


When logged in as a Player:

![IMG_1312](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/53351450-a446-45cc-8d7d-0697b1fc8ea7)




## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *Write your description here*

The Auxiliary Service is an important component of the IceHockeyTracker ecosystem, designed to handle automated tasks that complement the functionalities of the IceHockeyTrackerAPI. This service acts as an autonomous entity responsible for performing various backend tasks, such as data cleaning, calculations of composite metrics, and other computational operations.

One of the key functionalities of the Auxiliary Service is data cleaning, where it processes incoming data from various sources to ensure consistency, accuracy, and integrity. This includes tasks such as removing duplicate entries, correcting formatting errors, and validating data against predefined schemas. By performing these operations independently, the Auxiliary Service helps maintain the quality of data stored in the system, thus enhancing the reliability of the overall platform.

Additionally, the Auxiliary Service is responsible for calculating composite metrics or derived statistics based on the raw data available through the IceHockeyTrackerAPI. These metrics may include advanced performance indicators, predictive analytics, or recommendation algorithms tailored to the specific needs of ice hockey teams and sports administrators. 

In terms of interaction with the IceHockeyTrackerAPI and the client interface, the Auxiliary Service operates as a backend component that communicates with the API server through well-defined interfaces or endpoints. Clients may trigger certain tasks or request specific computations through the client interface, which are then routed to the Auxiliary Service for processing. The results generated by the Auxiliary Service can be seamlessly integrated into the client interface or accessed through the IceHockeyTrackerAPI, providing users with valuable insights and actionable information derived from the underlying data.


---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*


![hPF1ReCm38RlF8NLUr-WXwcLfcWzH9fQ-W1Uy5RKaR34LDhRpuawb43HTkWX0i9dy_cFs0P6pqFtMQ5Xv-4Ko5UzRBMcxT4ohE8EQBJuGHt9nf7yjJMq0WnmqiSItXjwSUP2txL7kVZTwxueaEUoe2RibhhNq-uQsPoNQ3sb5L7p9XPB1KeAgZJT-YbEie7Tm6UXMeDCCO_sAZTfI5c94bemOoY8dhkGhHhAmAoXJBg10tqD](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/6de09e82-c53a-46e9-8d05-1fbd20068d2b)





---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|8h| 
|API Consumption,implementation,Documentation|Shanaka Badde Liyanage Don|22h| 
|API Consumption,implementation,Documentation|Emmanuel Ikwunna	|14h| 
|API Consumption,implementation,Documentation|Md Mobusshar Islam|15h| 