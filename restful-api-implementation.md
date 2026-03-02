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

| Resource name | Resource url | Resource description | Supported Methods | Implemented |
|:-------------------:|:------------:|:--------------------:|:--------------------:|:-----------:|
| Auth | `/auth/login`, `/auth/register` | User authentication and JWT token generation | POST | Yes |
| Users | `/users`, `/users/:id` | Managing user profiles and roles | GET, PATCH, DELETE | Yes |
| Contests | `/contests`, `/contests/:id` | Creating and managing hackathon contests | GET, POST, PATCH, DELETE | Yes |
| Teams | `/teams`, `/teams/:id` | Forming and managing teams within a contest | GET, POST, PATCH, DELETE | Yes |
| Team Members | `/teams/:id/members`, `/teams/:id/members/:userId` | Adding and removing members from a team | GET, POST, DELETE | Yes |
| Submissions | `/submissions`, `/submissions/:id` | Submitting a project to a contest | GET, POST, PATCH, DELETE | Yes |
| Judge Assignments | `/judge-assignments`, `/judge-assignments/:id` | Assigning judges to specific contests | GET, POST, DELETE | Yes |
| Judging Criteria | `/contests/:id/criteria`, `/contests/:id/criteria/:criteriaId` | Defining scoring criteria for a contest | GET, POST, PATCH, DELETE | Yes |
| Scores | `/scores`, `/scores/:id` | Judges scoring submissions per criterion | GET, POST, PATCH, DELETE | Yes |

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

We implemented functional and end-to-end testing using Jest and Supertest. Each test suite (`*.spec.ts`) boots a full NestJS application instance and sends real HTTP requests against the running server, then checks both the HTTP status codes and the JSON response bodies.

The testing effort revealed a few real issues that we would not have caught otherwise. The most significant issues were related to authentication, authorization, and input validation. Early on, certain protected routes were returning `200 OK` even when no JWT was attached, because the guard was not applied at the right level. The E2E tests caught this immediately. We fixed it by enforcing `JwtAuthGuard` consistently at the controller level. We also caught a case where a `PARTICIPANT` could create a contest (which is an `ORGANIZER`-only action) because the `RolesGuard` compared role names in a case-sensitive way that did not match our enum values. This would have been a security issue in production.

Tests also helped us validate that invalid inputs are handled properly. Sending a malformed UUID as a path parameter (e.g., `/contests/not-a-uuid`) returns `400 Bad Request` thanks to `ParseUUIDPipe`, and submitting incomplete JSON bodies (missing required fields) correctly returns `400` with descriptive validation error messages from `class-validator`.

Similar validation and authorization checks were applied across other modules. For teams, tests confirmed that attempting to join a full team returns `400 Bad Request`, and that a user cannot join the same team twice. For submissions, the unique constraint of one submission per team per contest was verified by attempting a second submission from the same team, which correctly returned `409 Conflict`. For scores, tests confirmed that a judge cannot submit a score exceeding the criterion's `max_score`, and that an unassigned judge attempting to score a submission receives `403 Forbidden`.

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

The API follows REST constraints in its routing and method design. The three principles apply as follows:

**Addressability:** Every resource in the system has its own unique URI. Contest collections sit at `/contests`, and a single contest is always reachable at `/contests/:id`. The same pattern applies across all modules. For example, `/teams/:id/members` gives you the member list of a specific team, and `/submissions/:id` points to one specific submission. There are no ambiguous or overloaded endpoints.

**Uniform Interface:** HTTP methods are used strictly by their intended semantics. `GET` is always read-only and never causes side effects. `POST` creates new resources (e.g., `POST /teams` registers a new team). `PATCH` applies partial updates (e.g., `PATCH /contests/:id` lets an organizer change the deadline without touching other fields). `DELETE` removes the resource entirely. All responses come back as JSON, and list endpoints always return a consistent paginated shape using `InfinityPaginationResponseDto`.

**Statelessness:** The server holds zero session state. Every request must carry all the information needed to process it. Authentication is handled through a self-contained JWT sent in the `Authorization: Bearer <token>` header. The server does not track sessions or store login state anywhere. If the token is missing or expired, the request fails immediately with `401 Unauthorized`.

**Connectedness:** Related resources reference each other through IDs that map to real endpoints. A submission payload includes a `contestId` and `teamId`, so a client can follow up with `GET /contests/{contestId}` or `GET /teams/{teamId}` to fetch the parent resources. This makes it possible for clients to navigate related resources naturally.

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

We use NestJS's built-in `ParseUUIDPipe` on every route that accepts an `:id` parameter. This includes `/users/:id`, `/contests/:id`, `/teams/:id`, `/submissions/:id`, `/scores/:id`, and `/judge-assignments/:id`. Since all primary keys are UUID v4 values, validating them at the pipe level ensures malformed IDs (like `/contests/abc123`) never reach the service or database layer. The pipe intercepts it and returns a `400 Bad Request` immediately.

UUID validation is inexpensive and provides immediate feedback to the client. The only case where we chose not to apply a converter is on query string parameters like `?page=1&limit=10`. These parameters are handled by the DTO's `class-transformer` decorators (`@Type(() => Number)`) rather than a pipe, since they are optional and default values need to apply first.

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

All incoming request bodies are validated through DTOs decorated with `class-validator` annotations. We enabled a global `ValidationPipe` with `{ whitelist: true }` so any extra fields in the request body are silently stripped before the data reaches the controller. This prevents clients from injecting unexpected fields that could affect business logic.

Key decisions: `@IsEmail()` is used on registration to catch obviously invalid email formats early. `@IsUUID()` is applied to any field that references another resource (e.g., `contestId` in a team creation request), which ties into the same UUID-first approach as our URL converters. Enums like `SubmissionStatusEnum` and `RoleEnum` are validated with `@IsEnum()` so clients cannot pass arbitrary strings into those fields. Numeric fields like `score` use `@Min(0)` and the max is checked at the service layer against the criterion's `max_score`. Any payload that fails validation gets back a `400 Bad Request` with a `message` array that tells the client exactly which fields are wrong.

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

Caching was not implemented in this version of the API. All `GET` requests query the database directly. For the current scope of the course project, the dataset size and expected traffic volume do not justify introducing caching complexity.

If the system were extended to a production environment, caching would be a natural optimization step. The most suitable candidates would be `GET /contests` and `GET /contests/:id`, since these endpoints are read-heavy and change infrequently. A short time-to-live cache of 30 to 60 seconds using NestJS’s built-in `CacheInterceptor` with a Redis store would reduce database load under higher traffic conditions.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
We implemented JWT (JSON Web Token) Bearer authentication using the `@nestjs/passport` and `@nestjs/jwt` modules. Unauthenticated users are intentionally restricted and can only access the `POST /auth/login` and `POST /auth/register` endpoints to obtain a token.

To enforce strict security, we require authentication for retrieving and mutating resources. For example, `POST /submissions` requires not only a valid JWT (enforced by `AuthGuard`), but utilizes a Role-Based Access Control list (enforced by `RolesGuard`) to ensure only users with `PARTICIPANT` role can submit code, and only users with `ORGANIZER` role can create Contests.
</bloquote>
</details>

---

We implemented JWT Bearer authentication using `@nestjs/passport` and `@nestjs/jwt`. The only publicly accessible endpoints are `POST /auth/login` and `POST /auth/register`. Every other route requires a valid JWT in the `Authorization: Bearer <token>` header.

Beyond authentication, we layered Role-Based Access Control using a custom `@Roles()` decorator and `RolesGuard`. The guard reads `req.user.role` from the decoded token and checks it against the roles allowed for that endpoint. For example, `POST /contests` is restricted to `ORGANIZER` and `ADMIN` roles. A `PARTICIPANT` hitting that endpoint receives `403 Forbidden` even with a valid token. Similarly, only an assigned judge (verified by checking `judge_assignments`) can submit scores for a submission.

This two-layer approach keeps authentication and authorization responsibilities clearly separated.

---

### Use of AI-tools

We utilized AI tools primarily to help us understand framework-related errors encountered during module implementation, as well as for language refinement and formatting when drafting our documentation. Additionally, to handle repetitive boilerplate code, we asked AI to generate the initial file structures for our hexagonal architecture, such as the mapper and repository files. Our team manually implemented all of the core business logic, including the services and controllers.

---
## Resources allocation

| **Task** | **Student** | **Estimated time** |
|:------:|:----------:|:----------------:|
| Authentication and Contests modules implementation with corresponding E2E tests | Vu Truong | 8h |
| Teams module, Team Members module, and corresponding E2E tests | Mubeen Khan | 8h |
| Submissions module, Scores module, and corresponding E2E tests | Eshmam Rayed | 8h |
| Judge Assignments module, Judging Criteria module, and corresponding E2E tests | Muhammad Abdur Rehman | 8h |
| Implementation documentation writing | All members | 6h |
| Final documentation review and proofreading | Vu Truong, Mubeen Khan, Eshmam Rayed | 1h |