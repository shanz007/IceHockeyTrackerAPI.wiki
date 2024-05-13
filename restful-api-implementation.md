# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|RoleCollection       |    /api/roles/    |          To retrieve & add role to the system            |    GET, POST                  |     Yes        |
|RoleItem    |       /api/roles/{role_id}/       |        To access role item, update and delete upon providing role_id	              |       GET, PUT, DELETE               | Yes            |
|UserCollection       |    /api/roles/{role_id}/users/    |          To retrieve & add user to the system upon  role_id	          |    GET, POST                  |     Yes        |
|UserItem    |       /api/roles/{role_id}/users/{user_id}/       |        To access user item, update and delete upon providing role_id and user_id	              |       GET, PUT, DELETE               | Yes            |
|TeamCollection       |    /api/teams/    |          To retrieve & add team to the system            |    GET, POST                  |     Yes        |
|TeamItem    |       /api/teams/{team_id}/       |        To access team item, update and delete upon providing team_id	              |       GET, PUT, DELETE               | Yes            |
|TeamUserCollection       |    /api/teams/{team_id}/users/    |          To retrieve team users in the system upon  team_id        |    GET, POST                  |     Yes        |
|TeamUserItem    |       /api/teams/{team_id}/users/{user_id}       |        To access team user item to teams , update and delete upon providing team_id and user_id	              |       GET, PUT, DELETE               | Yes            |
|MatchCollection       |    /api/matches/    |          To retrieve & add match to the system            |    GET, POST                  |     Yes        |
|MatchItem    |       /api/matches/{match_id}/       |        To access match item, update and delete upon providing match_id	              |       GET, PUT, DELETE               | Yes            |
|MatchfeedbackCollection       |    /api/matchfeedbacks/    |          To retrieve & add matchfeedback to the system            |    GET, POST                  |     Yes        |
|MatchfeedbackItem    |       /api/matches/{match_id}/matchfeedbacks/{id}/       |        To access matchfeedback item, update and delete upon providing matchfeedback id	              |       GET, PUT, DELETE               | Yes            |
|RankbasesCollection       |    /api/rankbases/    |          To retrieve & add rankbase to the system            |    GET, POST                  |     Yes        |
|RankbasesItem    |       /api/rankbases/{rank_base_id}/       |        To access rankbase item, update and delete upon providing rank_base_id	              |       GET, PUT, DELETE               | Yes            |
|UserranksCollection       |    /api/userranks/    |          To retrieve & add Userranks to the system            |    GET, POST                  |     Yes        |
|UserranksItem    |       /api/userranks/{rank_base_id}/       |        To access userranks item, update and delete upon providing rank_base_id	              |       GET, PUT, DELETE               | Yes            |







---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2:


The IceHockeyTrackerAPI System has taken due care to conform with the REST principles, ensuring that each API endpoint is accessed in accordance with the following REST conformance principles:

**Addressability**:

For instance, the User resource has necessary endpoints to retrieve user details by providing the user ID, such as http://127.0.0.1:5000/api/users/1 and http://127.0.0.1:5000/api/users/2, which yield different results.

Similarly, users are provided the ability to edit, delete, and view user details based on unique codes:

Example:

Role API Resource is uniquely identified/addressed by Role ID, and the API provides facilities to delete, edit, and view role data with it.
/api/roles/1/ - for Players
/api/roles/2/ - for Coaches
/api/roles/3/ - for Managers
/api/roles/4/ - for Administrators
Similarly, below are the rest of the resource APIs of the system:

Users

/api/users/1/ - for player user ID: 1
/api/roles/1/users/1/ - for player user ID: 1
/api/roles/2/users/10/ - for coach user ID: 10
Teams

/api/teams/1/ - Team A
/api/teams/2/ - Team B
Matches

/api/matches/1/ - Match 1
/api/matches/2/ - Match 2
Match Feedback

/api/matchfeedback/1/ - Match Feedback 1
/api/matchfeedback/2/ - Match Feedback 2
Rank Bases

/api/rankbases/1/ - Rank Base 1
/api/rankbases/2/ - Rank Base 2
User Rankings

/api/userrankings/1/ - User Rankings 1
/api/userrankings/2/ - User Rankings 2
Addressability is also ensured by the fact that we are using URL converters for several resources such as Roles, Users, Teams, Rank Bases, Matches, Match Feedback, User Rankings, etc., which handle the conversion between URL and database object. For instance, Roles are identified by their role_id, Users by their user_id, Teams by their team_id, and Matches by match_id. Team User pairs are identified by (team_id, user_id)


**Uniform interface** 

The system consistently utilizes the HTTP methods, including GET, POST, PUT, and DELETE, across all API endpoints to execute their respective functionalities.

GET is employed to retrieve the resource (or a collection of resources when applied to a collection). DELETE, as expected, removes the specified resource. PUT replaces the existing resource, while POST adds a new resource to the collection it targets. This standardized approach enables any developer to interact with the API seamlessly, without needing to learn new method semantics.

For instance, the UserItem resource's /api/users/<user_id> endpoint encompasses all operations: GET, PUT, POST, and DELETE, based on the validations of authorized user access rights.

The RoleItem resource's /api/roles/<role_id> endpoint features implementations for GET, PUT, and DELETE methods to retrieve, edit, and delete single role data respectively.

GET is utilized to retrieve the resource representation.

RoleCollection has a GET method that returns a list of roles in the database.
RoleItem has a GET method that specifically returns the role specified in the URI.
This functionality is similarly implemented across all resources.
PUT is employed to modify the resource state.

RoleItem resource includes a PUT method to edit the role specified in the URI parameter.
This functionality is replicated across all other resources.
POST is utilized for resource creation.

RoleCollection resource incorporates a POST method to add a new role.
This functionality mirrors the Role POST functionality across all other resources.
DELETE removes a resource from the server.

RoleItem resource possesses a DELETE method to delete the role specified in the URI parameter.
This functionality is consistent with the Role DELETE functionality across all other resources.


**Statelessness**

The IceHockeyTrackerAPI system adheres to RESTful API principles, client session data is not retained on the server-side. Instead, API keys are utilized in the API headers, alongside additional authentication checks, to identify the relevant user and authorize actions accordingly.

In line with RESTful API standards, client session data is not stored server-side. To manage user logins, authentication tokens in the form of API keys are generated and stored in the database. These keys enable users to access the server at any time.

Authentication details are not maintained on the client side. Each request is accompanied by an authentication token provided in the headers. This approach ensures that each request remains independent and unaffected by previous interactions from the same client.

For example, the IceHockeyTrackerAPI system is administered by an Administrator, who possesses all critical privileges. With the admin key, the Administrator can retrieve the entire user list, add or delete users, roles, and edit user and team data. To ensure security, the admin token is included in the header of each API call. Other users, such as players, coaches, and managers, have their own authentication tokens. These tokens allow them to access their own data. Users with player privileges, for instance, are restricted from viewing the entire user list or performing actions such as creating or deleting users.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: 

URL Converters are also used when retrieving details to eliminate overheads on the system. For example, the RoleConverter is used to identify role objects, TeamConverter for team objects, and UserConverter for user objects, and so forth. Appropriately, when fetching details, appropriate primary keys and foreign keys are used throughout the system

URL converters comes very useful, particularly in the IceHockeyTracker system, serve several purposes hence they provide

-  Dynamic routing of URLs based on parameters provided in the URL. hence URLs can be structured in a more flexible manner, allowing for easier management and expansion of the application.

-  Can extract parameters from the URL and pass them to the corresponding view functions or controllers. This makes it easier to access and process data related to specific resources or actions.

-  Helps in creating cleaner and more readable URLs by incorporating parameters directly into the URL path rather than as query parameters. This enhances the user experience and improves the SEO of the application.

- Type Conversion and Validation: URL converters can perform type conversion and validation on parameters extracted from the URL, ensuring that the data passed to the application is of the correct type and format.

For example, in the IceHockeyTracker system, URL converters could be used to handle routes for accessing different resources such as users, roles, teams, matches, etc. Parameters like user IDs, role IDs, team IDs, etc., could be extracted from the URL using converters and passed to the corresponding functions for processing. This would allow for a more organized and efficient handling of requests related to different resources in the system.

Following table lists the usage of them in the system basically for mappings  and retrieving values

   E.g
    to_python takes a role_id and returns a Role object.
    to_url takes a Role object and returns the corresponding role_id

|  URL Converter name  | parameter    | description          | Example              |
|:-------------------: |:------------:|:--------------------:|:--------------------:|
| RoleConverter | {role_id} | Extracts and converts the role_id to a Role object and vice versa returns a 404 error if the Role is not found | /api/roles/{role_id} |
| UserConverter | {user_id} | Extracts and converts the user_id to a User object and vice versa returns a 404 error if the User is not found | /api/users/{user_id} |
| TeamConverter | {team_id} | Extracts and converts the team_id to a Team object and vice versa returns a 404 error if the Team is not found | /api/users/{team_id} |
| MatchConverter | {match_id} | Extracts and converts the match_id to a Match object and vice versa;returns a 404 error if the Match is not found | /api/users/{match_id} |




---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: 

The IceHockeyTracker system taken into consideration, as constraints and non-nullable fields are used throughout the system. As per the requirements, JSON Schemas are used to identify and retrieve entries.

**User JSON**  Schema is validated when performing POST & UPDATE operations:

full_name: String
nick_name: String
email: String, uses regular expression and uniqueness from the database as well
date_of_birth: Checked for ISO format datetime strings are provided
ssn: Validates using regular expression and against date_of_birth


**Role JSON** Schema is validated when performing POST & UPDATE operations:

role_type: String, not null and uniqueness from the database
role_name: String, not null and uniqueness from the database
role_description: String, not null


**RankBase JSON** Schema is validated when performing POST & UPDATE operations:

role_id: Integer and foreign key relationships checked
rank_base_description: String, not null
rank_score: Integer value between 0 to 10

similar type of validations and constraints are checked in rest of the entities as well

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2:

In the **IceHockeyTrackerAPI** system, the following resources are cached: User, Team, Match, and RankBase based on their frequency of access. Furthermore, they have mapping relationships with each other when performing related UPDATE and POST operations for rankings and feedback.
Other minimally accessed resource endpoints are not considered at the moment.

Currently following API endpoints have been cached

|  Cachec API Endpoints   | 
|:-------------------: |
|  /api/teams/{team_id}/teamusers/ |
|  /api/userranks/|
|  /api/users/{user_id}/userrankings/|
|  /api/matchfeedbacks/|
|  /api/matches/|


---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: 

In the  **IceHockeyTrackerAPI**,  there are four types of users: players, coaches, managers, and administrators.

The IceHockeyTracker Web API System facilitates decision-making for management. The most privileged user is the administrator, given sole authority to perform GET, PUT, POST, and DELETE operations on behalf of management.

The player user is given permission to perform GET and PUT functionalities on their own information, including personal details. They can also perform GET operations on their ranking scores, contract details, team details, tournament match results, and feedback given by coaches and managers.

Coach and Manager users are permitted to perform GET and PUT functionalities on their own information, including personal details. Additionally, they can perform GET operations on all user's contract details, team details, and tournament matches. They are also allowed to perform GET, POST, and UPDATE operations on player rankings and match feedback.

Coaches can perform GET, POST, and UPDATE operations on players Rankings, regardless of whether they belong to their team or others. Similarly, Managers can perform the same set of operations on all Coaches.Each client is assigned an API key during user onboarding. Based on the API key provided in the header and the pre-generated password for each user, respective details will be accessible.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|8h| 
|Wiki content write up & API|Shanaka Badde Liyanage Don|12| 
|Wiki content write up & API|Emmanuel Ikwunna       	|4h| 
|Wiki content write up & API|Md Mobusshar Islam|4h| 

