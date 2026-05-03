# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must modify their API to use hypermedia following REST principles and document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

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

# Hypermedia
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

![Application State Diagram](uploads/state_diagram.png)

*Figure 1: Application state diagram showing all resource states and HTTP transitions*

---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing using hypermedia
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

We implemented functional and end-to-end testing using Jest and Supertest. Each test suite boots a full NestJS application instance and sends real HTTP requests against the running server, checking both HTTP status codes and JSON response bodies.

The most significant issues caught during testing were related to authentication guards not being applied consistently, a case-sensitive role comparison bug in `RolesGuard`, and missing validation on UUID path parameters. Adding hypermedia links to submission responses was also verified through tests to confirm the `links` object is present and correctly structured in every submission response.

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

Our API uses `application/json` as the media type for all responses. We chose standard JSON over a dedicated hypermedia format like HAL or JSON:API because the project scope and course requirements did not require a full hypermedia type, and plain JSON with embedded links is sufficient to demonstrate connectedness at this level.

Hypermedia links are currently implemented in the submission resource. Every submission response includes a `links` object with the following relations:

- `self`: points to the submission itself at `/contests/{contestId}/submissions/{id}`
- `team`: points to the team that made the submission at `/teams/{teamId}`
- `contest`: points to the parent contest at `/contests/{contestId}`
- `scores`: points to the scores for this submission at `/submissions/{id}/scores`

We used custom link relation names (`self`, `team`, `contest`, `scores`) because the IANA standard link relations do not cover domain-specific relations like navigating from a submission to its associated contest or scores endpoint. The `self` relation is IANA standard. The others (`team`, `contest`, `scores`) are custom relations defined within our API's namespace since no suitable IANA equivalent exists for these specific resource navigations.

Connectedness is achieved through the hierarchical URL structure combined with the `links` object in submission responses. A client starting at `GET /contests` can navigate to a single contest, then to its submissions, and from each submission follow the `scores` link to retrieve all scores, or follow the `team` link to retrieve team details. The full navigation chain is possible purely by following IDs and links returned in response payloads.

---

# RESTful API documentation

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

The API is documented using Swagger UI, available at the following URL:

[Coding Contest System API Documentation](http://86.50.21.210/docs)

All endpoints are listed with supported HTTP methods, request body schemas, response body examples, and error codes. Authentication can be tested directly from the Swagger UI using a JWT token from `POST /auth/login` or a Personal Access Token from `POST /pat`.

---


## Deployment Tools

**Docker** : used to package the API, web server, and database into separate containers, ensuring the application runs consistently across different environments.

**Docker Compose** : orchestrates all containers and links them together. The `restart: always` policy on each service acts as the monitoring and control mechanism, automatically restarting any container that crashes without requiring a separate supervisor tool.

**Monitor and Control System** : Docker Engine serves as the process monitor. The `restart: always` flag is applied to the API, NGINX, and PostgreSQL containers in `docker-compose.yaml`. If any service crashes or the VM reboots, Docker automatically brings it back up without manual intervention.

**NGINX** : acts as the web server and reverse proxy. It receives all public HTTP traffic on port 80 and forwards requests to the NestJS application container running internally on port 3000.

**NestJS and Node.js** : Node.js is the application server runtime. NestJS is the framework used to build the API endpoints, handle routing, and implement business logic.

**PostgreSQL** : relational database used to store all application data including users, contests, teams, submissions, and scores.

**CSC cPouta** : the cloud infrastructure provider. A virtual machine running Ubuntu was provisioned through CSC's cPouta service, giving the API a public IP address accessible at `http://86.50.21.210`.

---

## Architecture Diagram

![Architecture Diagram](uploads/architecture_diagram.png)

The diagram shows the deployment architecture on CSC cPouta. Public HTTP requests enter through NGINX on port 80, which forwards them to the NestJS API container on port 3000. The API connects to the PostgreSQL container on port 5432. All three services run inside Docker containers managed by Docker Compose on a single Ubuntu VM.

---
## Use of AI Tools

- Used AI to help understand framework-related concepts such as how to structure a proper state diagram and what link relations mean in a REST context
- Used AI for language refinement and formatting when writing documentation
- Used AI to detect grammar and phrasing issues in English content
- All implementation decisions, business logic, and architectural choices were made by the team

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Cloud deployment, NGINX setup, Docker configuration | Vu Truong | 3h |
| Docker Compose production config, state diagram, deployment documentation | Mubeen Khan | 4h |
| Swagger documentation, response examples and error codes | Eshmam Rayed | 4h |
| Wiki documentation, tools description | Muhammad Abdur Rehman | 3h |