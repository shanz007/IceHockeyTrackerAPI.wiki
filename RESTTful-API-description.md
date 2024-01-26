# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 
The motivation behind developing the **IceHockeyTracker Web API** stems from the need for premier league sports administrators to monitor and  manage league statistics , improve team management, and gain valuable insights from tournament statistics from a set of benficial APIs. By offering a centralized platform for managing player and coach data, tracking team performance, and analyzing tournament outcomes with coach feedbacks, the API aims to elevate the standard of sports administration within the premier league to make informed decisons in subsequent tournments.


The IceHockeyTracker API can be  seamlessly integrated into GUI-based Sport League Administration systems, providing each user to access with a user-friendly interface to access their own data and especially administrators to manage premier league data efficiently. By embedding the API into existing platforms, sports administrators can leverage its functionalities to enhance their workflow, optimize team strategies, and elevate the overall quality of sports administration.

The main fucntionalities are provided as of 

**User Management:**
Endpoint for creating premier league users with specific roles (player, coach, premier league manager). and providing each user a specific access levels to view,update their details;
All access will be based on proper authentication and authorization mechanisms for secure access to API resources.

**League Management:**
API endpoints for storing and retrieving recent tournament statistics.
Includes team details and player performance details in a cohesive manner.

**Manager** :
API endpoints providing access to comprehensive data for managers.
Allows listing of players, coaches, and tournament results from a super admin point of view.
Provides insights and analytics to facilitate informed decision-making in premier league sports administration.


**Coach :**
API endpoints providing access to update feedback for players and tournament matches .
Provides insights and analytics to facilitate informed decision-making in premier league sports administration.


**Platform Usage Statistics:**
Endpoints for tracking and reporting each user login frequency.
API methods for calculating the total time spent by users on the site.
Real-time monitoring endpoints to check which users are currently logged in.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: User Management:

Provides API endpoints for creating premier league users with specific roles (player, coach, premier league manager).
Allows users to view and update their details through dedicated endpoints.
Access levels are assigned to each user based on proper authentication and authorization mechanisms.
Ensures secure access to API resources.

League Management:

Provides API endpoints for storing and retrieving recent tournament statistics.
Includes team details and player performance details in a cohesive manner.
Enables access to comprehensive tournament data for analysis and decision-making.

Manager:

Offers API endpoints for managers to access comprehensive data.
Allows listing of players, coaches, and tournament results from a super admin point of view.
Provides insights and analytics to facilitate informed decision-making in premier league sports administration.

Coach:

Provides API endpoints for coaches to update feedback for players and tournament matches.
Offers insights and analytics to facilitate informed decision-making in premier league sports administration.

Platform Usage Statistics:

Provides endpoints for tracking and reporting each user's login frequency.
Offers API methods for calculating the total time spent by users on the site.
Includes real-time monitoring endpoints to check which users are currently logged in.
These functionalities collectively contribute to the efficient management and analysis of premier league sports data, ensuring that users, managers, coaches, and administrators have access to relevant information for informed decision-making and efficient sports administration.


![image](https://github.com/shanz007/IceHockeyTrackerAPI/assets/4506554/9476ae65-5bf5-4f90-979f-7c71a45c6e73)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2:**Client**: GUI-Based Sport League Administration System

Functionality:
The GUI-Based Sport League Administration System provides sports administrators with a user-friendly interface to manage premier league data efficiently. It allows administrators to create premier league users with specific roles (player, coach, premier league manager) and assign them specific access levels to view and update their details. The system also facilitates authentication and authorization mechanisms for secure access to API resources.

**How it Uses the Web API:**

User Management: The system interacts with the User Management endpoints of the IceHockeyTracker API to create and manage premier league users. It utilizes the API to assign specific access levels to users and ensures proper authentication and authorization mechanisms are in place.

League Management: The system utilizes the League Management endpoints of the IceHockeyTracker API to store and retrieve recent tournament statistics. It accesses team details and player performance details in a cohesive manner to provide administrators with comprehensive insights into premier league data.

Manager Access: The system leverages the Manager API endpoints to provide managers with access to comprehensive premier league data. It enables listing of players, coaches, and tournament results from a super admin point of view, offering insights and analytics to facilitate informed decision-making in sports administration.

**Service**: Premier League Analytics Dashboard

Functionality:
The Premier League Analytics Dashboard offers administrators and managers insights and analytics into premier league tournament data. It provides visualizations, charts, and reports on team performance, player statistics, match outcomes, and user engagement metrics.

**How it Uses the Web API:**

Data Retrieval: The Premier League Analytics Dashboard retrieves premier league tournament data from the IceHockeyTracker API. It accesses recent tournament statistics, team details, and player performance details to generate visualizations and reports.

Manager Insights: The dashboard utilizes the Manager API endpoints to offer managers access to comprehensive premier league data. It provides insights and analytics to facilitate informed decision-making, enabling managers to optimize team strategies and improve sports administration efficiency.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: The API that resembles the functionality provided by the IceHockeyTracker Web API is the Sports Open Data API (SODA). 
ref :https://rapidapi.com/sportsop/api/soccer-sports-open-data 

The Sports Open Data API provides access to a wide range of sports-related data, including team details, player statistics, match results, and tournament information. It covers various sports, including soccer, basketball, tennis, and ice hockey, making it relevant to the context of premier league sports administration.

Functionality Provided by the Sports Open Data API:

Team Management:

The API allows users to retrieve details about sports teams, including team name, logo, players, and coach information.
Player Statistics:

Users can access player statistics such as goals scored, assists, yellow/red cards, and other performance metrics.
Match Results:

Provides access to match results, including scores, match dates, venues, and detailed statistics for each match.
Tournament Information:

Users can retrieve data about tournaments, leagues, and competitions, including schedules, standings, and historical data.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|2h| 
|Repository and Wiki setup|Shanaka Badde Liyanage Don|0.5h| 
|Wiki content write up & API|Shanaka Badde Liyanage Don|4h| 
|Wiki content write up & API|Emmanuel Ikwunna	|3h| 
|Wiki content write up & API|Md Mobusshar Islam|3h| 