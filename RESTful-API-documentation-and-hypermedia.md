# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>


</details>

---

:pencil2: *Draw here your state machine diagram*

![Blank diagram](https://github.com/shanz007/IceHockeyTrackerAPI/assets/41119987/3bb3b385-1108-4dcb-9b62-30973a21c27e)


---

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>

All the relevant API documentation files for different resources/methods can be found inside the "docs" and "resources" folders. Additionally, the documentation can be accessed through the following link when it is run locally:
http://127.0.0.1:5000/apidocs/

---

## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <em>
We have utilized hypermedia as per the requirements of the course submissions, and they were referenced throughout the assignment submissions as well.

Hypermedia implementation in APIs is akin to providing a set of signposts and instructions with each response. These signposts (links) inform the client where they can proceed next and what actions they can take there. It's comparable to having a map that guides you through a city, indicating where to turn and what attractions are nearby.

In general, they provide distinctive benefits such as:

Straightforward Navigation: Hypermedia enables the inclusion of links within API responses, allowing clients to navigate the API more easily. This simplifies the discovery of resources and actions, improving the overall user experience.

Dynamic Interaction: APIs can evolve over time without breaking client implementations. By providing links to related resources and actions, clients can dynamically adapt to changes in the API structure without requiring updates to their codebase.

Reduced Coupling: Hypermedia-driven APIs promote loose coupling between clients and servers. Clients interact with the API based on the links provided in responses, rather than relying on fixed endpoint URLs.

Standard Compliance: Hypermedia formats such as HAL (Hypertext Application Language) and JSON-LD (JSON Linked Data) adhere to established standards, promoting interoperability and compatibility with existing web technologies. This facilitates integration with other systems and services.

Overall, Hypermedia implementation helps make APIs more user-friendly, adaptable to change, and compatible with other systems. It's like giving clients a helpful guidebook to navigate through the API landscape.

In the IceHockeyTrackerAPI, we have used it in the following way. </em>

**Mediatype**: application/vnd.icehoctrac+json

Reasoning: I chose this mediatype to clearly identify the content as specific to the IceHockeyTrackerAPI namespace. By including "icehoctrac" in the mediatype, it ensures that the content is recognized as belonging to this particular API.



**Custom Link Relations and Reasoning:**



**users-all** 

   This custom link relation provides a way to retrieve all users in the system. While there are standard link relations such as "collection" in the IANA standard, "users-all" is needed to specifically indicate a collection of users within the IceHockeyTrackerAPI namespace.

** roles-all **
    Similar to "users-all", this custom link relation allows retrieval of all roles in the system, specifying a collection of roles within the 
    IceHockeyTrackerAPI namespace.

**teams-all**

   This custom link relation facilitates retrieving all teams in the system, indicating a collection of teams within the IceHockeyTrackerAPI namespace.

**delete-role** 

  Unlike standard link relations like "delete", "delete-role" is specific to the IceHockeyTrackerAPI namespace, 
  indicating the action of deleting a role.

**add-role**
    Similarly, "add-role" specifies the action of adding a new role in the IceHockeyTrackerAPI namespace.

**delete-team**
    This custom link relation represents the action of deleting a team, specifically within the IceHockeyTrackerAPI namespace.

**add-team**
    Similar to "add-role", "add-team" specifies the action of adding a new team within the IceHockeyTrackerAPI namespace.

**add-user**
    This custom link relation indicates the action of adding a new user within the IceHockeyTrackerAPI namespace.

**delete-user** 
   Similar to "delete-role" and "delete-team", "delete-user" specifies the action of deleting a user within the IceHockeyTrackerAPI namespace.

**match**   
    This link relation allows accessing a specific match resource within the IceHockeyTrackerAPI namespace.

**matches-all**  
   This custom link relation facilitates retrieving all matches in the system, indicating a collection of matches within the
   IceHockeyTrackerAPI  namespace.

## ## **Connectedness in the API**

Connectedness in the IceHockeyTrackerAPI is achieved through the use of hypermedia controls, such as custom link relations, which provide navigational guidance and enable clients to interact with various resources within the API. By including these custom link relations and ensuring their consistency throughout the API, clients can seamlessly navigate between different endpoints and perform actions such as retrieving, adding, or deleting resources. This ensures that the API remains well-connected and facilitates smooth interactions between clients and the server.


---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meetings|All|6h| 
|API Consumption,implementation,Documentation|Shanaka Badde Liyanage Don|18h| 
|API Consumption,implementation,Documentation|Emmanuel Ikwunna	|11h| 
|API Consumption,implementation,Documentation|Md Mobusshar Islam|13h| 
