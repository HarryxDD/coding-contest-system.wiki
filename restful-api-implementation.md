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
A list of all resources. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

| Resource name | Resource url | Resource description | Supported Methods | Implemented | Class |
|:-------------------:|:------------:|:--------------------:|:--------------------:|:-----------:|:-----:|
| Auth | `/auth/login`, `/auth/register` | User authentication and token generation | POST | Yes | AuthController |
| Users | `/users`, `/users/:id` | Managing user accounts, profiles, and roles | GET, POST, PATCH, DELETE | Yes | UsersController |
| Personal Access Tokens | `/pat`, `/pat/:id` | Creating and revoking personal access tokens | GET, POST, DELETE | Yes | PersonalAccessTokensController |
| Contests | `/contests`, `/contests/:id` | Creating and managing hackathon contests | GET, POST, PATCH, DELETE | Yes | ContestsController |
| Contest Teams | `/contests/:id/teams` | Listing teams registered in a contest | GET | Yes | ContestsController |
| Teams | `/teams`, `/teams/:id` | Creating and managing teams | GET, POST, PATCH, DELETE | Yes | TeamsController |
| Team Members | `/teams/:id/members`, `/teams/:id/members/:memberId` | Managing team membership | GET, POST, DELETE | Yes | TeamMembersController |
| Judging Criteria | `/contests/:id/criteria`, `/contests/:id/criteria/:criteriaId` | Defining and managing scoring criteria for a contest | GET, POST, PATCH, DELETE | Yes | JudgingCriteriaController |
| Judge Assignments | `/contests/:id/judge-assignments`, `/contests/:id/judge-assignments/:assignmentId`, `/contests/:id/judge-assignments/judge/:judgeId` | Assigning judges to contests and listing assignments | GET, POST, DELETE | Yes | JudgeAssignmentsController |
| Submissions | `/contests/:id/submissions`, `/contests/:id/submissions/:submissionId` | Submitting and managing contest projects | GET, POST, PATCH, DELETE | Yes | SubmissionsController |
| Scores | `/submissions/:id/scores`, `/submissions/:id/scores/:scoreId` | Judges scoring submissions per criterion | GET, POST, PATCH, DELETE | Yes | ScoresController |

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

The testing effort revealed a few real issues that we would not have caught otherwise. The most significant issues were related to authentication, authorization, and input validation. Early on, certain protected routes were returning `200 OK` even when no JWT was attached, because the guard was not applied at the right level. The E2E tests caught these issues immediately. We fixed them by applying NestJS JWT authentication guards and role checks more consistently across the affected controllers. We also caught a case where a `PARTICIPANT` could create a contest (which is an `ORGANIZER`-only action) because the `RolesGuard` compared role names in a case-sensitive way that did not match our enum values. This would have been a security issue in production.

Tests also helped us validate that invalid inputs are handled properly. On routes where `ParseUUIDPipe` is applied, malformed UUID path parameters return `400 Bad Request`. Incomplete JSON bodies also correctly return `400` with descriptive validation error messages from `class-validator`.

Similar validation and authorization checks were applied across other modules. For teams, tests confirmed that attempting to join a full team returns `400 Bad Request`, and that a user cannot join the same team twice. For submissions, the unique constraint of one submission per team per contest was verified by attempting a second submission from the same team, which correctly returned `409 Conflict`. For scores, tests confirmed that a judge cannot submit a score exceeding the criterion's `max_score`, and that an unassigned judge attempting to score a submission receives `403 Forbidden`.

---

### Test Coverage Strategy

Our test suite covers all service and controller files which contain the actual API business logic. The overall statement coverage across these files is above 85%.

The following file categories are intentionally excluded from coverage targets:

**Repository abstract classes** (`user.repository.ts`, `contest.repository.ts`, etc.) — these are abstract classes that define the repository interface. They contain no implementation, only method signatures. The actual implementations are TypeORM relational repositories which are thin query wrappers around the ORM. Testing these would mean testing TypeORM itself rather than our application logic.

**Domain classes** (`user.ts`, `contest.ts`, `team.ts`, etc.) — plain data container classes with no methods or business logic. They exist only to define the shape of domain objects.

**DTO classes** — class definitions decorated with `class-validator` annotations. The validation behavior is provided entirely by the library and does not require separate tests.

**Module files** — NestJS module definitions that wire together dependencies. They contain no logic.

**`lower-case.transformer.ts`** — a single line utility function that calls `.toLowerCase().trim()` on a string. There are no branches or error paths to test.

**`data-source.ts`** — database connection configuration that requires a live database to execute. It is covered implicitly by every E2E test that boots the application.

The files that matter for testing an API — the services that implement business rules and the controllers that handle HTTP requests — are all covered and tested. Services are tested with unit tests using mocked repositories, and controllers are tested with E2E tests using Supertest against a real running application instance.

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

The API follows the main REST principles in a consistent way.

**Addressability:** Resources are organized in a clear hierarchy that reflects how they relate to each other. Contests sit at `/contests/:id`. Everything that belongs to a contest lives under it: criteria at `/contests/:id/criteria`, judge assignments at `/contests/:id/judge-assignments`, and submissions at `/contests/:id/submissions`. Scores belong to a submission, so they sit at `/submissions/:id/scores`. Teams are independent entities at `/teams/:id`, but their members live under them at `/teams/:id/members`. There are no ambiguous or overloaded endpoints.

**Uniform Interface:** The API uses HTTP methods according to their intended purpose. `GET` is used to retrieve resources, `POST` to create them, `PATCH` to partially update them, and `DELETE` to remove them. For example, `POST /teams` creates a new team, `PATCH /contests/:id` updates contest details, and `DELETE /submissions/:submissionId/scores/:scoreId` removes a score. Responses are returned as JSON, and list endpoints use a consistent paginated response structure.

**Statelessness:** The server does not store session state between requests. Authentication is handled with JWT Bearer tokens or Personal Access Tokens, so each protected request must include its own `Authorization: Bearer <token>` header. If the token is missing or invalid, the request is rejected immediately.

**Connectedness:** Resources are linked through identifiers returned in every response payload. A concrete example of this chain: a client starts at `GET /contests` and receives a list of contests, each with an `id`. Following one contest to `GET /contests/{contestId}/submissions` returns all submissions for that contest, each carrying a `teamId` and its own `id`. The client can then fetch scores for a specific submission at `GET /submissions/{submissionId}/scores`, where each score includes a `criteriaId` pointing to `GET /contests/{contestId}/criteria/{criteriaId}` and a `judgeId` pointing to `GET /users/{judgeId}`. This means a client receiving any resource in the system has enough information in the response payload to navigate to every related resource, purely by following the IDs through the documented URL hierarchy.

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

We use NestJS pipes and DTO validation to validate route and query parameters before they reach the service layer. In several controllers, UUID path parameters are validated with `ParseUUIDPipe`, for example in routes such as `/teams/:id`, `/team-members/:id`, and `/scores/:id`. This ensures malformed identifiers are rejected early with `400 Bad Request`. All primary keys in the system are UUIDs, and the intended design is that resource identifiers follow that format throughout the API.

Query parameters such as `page`, `limit`, `filters`, and `sort` are handled through DTOs with `class-transformer` and `class-validator`. This is more suitable than using a pipe for each optional query field, because it allows default values and structured query parsing in one place.

`ParseUUIDPipe` is built into NestJS and requires no additional libraries. It is part of the `@nestjs/common` package and is supported by default in any NestJS project.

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

Key decisions: `@IsEmail()` is used on registration to catch obviously invalid email formats early. `@IsUUID()` is applied to any field that references another resource (e.g., `contestId` in a team creation request), which follows the same pattern as our URL converters. Enums like `SubmissionStatusEnum` and `RoleEnum` are validated with `@IsEnum()` so clients cannot pass arbitrary strings into those fields. Numeric fields like `score` use `@Min(0)` and the max is checked at the service layer against the criterion's `max_score`. Any payload that fails validation returns a `400 Bad Request` with a `message` array listing which fields failed.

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

We implemented server-side caching on the contest list endpoint using NestJS's built-in `CacheModule` with an in-memory store.

`GET /contests` is cached for 5 minutes. This endpoint is the most read-heavy in the system since participants, judges, and organizers all browse contests frequently. The TTL of 5 minutes keeps the data reasonably fresh while reducing repeated database queries during peak usage.

`GET /contests/:id` is not cached. A specific contest may have its deadline, status, or details updated by the organizer at any point, and returning stale data to a participant (for example, a wrong submission deadline) is a real problem. The query cost of fetching a single row by primary key is low enough that caching is not justified here.

All other `GET` endpoints are not cached. Resources like team members, submissions, and scores change frequently enough that the consistency risk outweighs any performance benefit at this scale.

Cache invalidation is implemented manually. When a contest is created, updated, or deleted, the cache key `contests_list` is deleted immediately so the next request fetches fresh data from the database.

If a contest is updated within the 5-minute window and cache invalidation has not triggered, clients may receive slightly stale data until the TTL expires naturally.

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

We implemented a two-layer authentication system supporting both JWT Bearer tokens and Personal Access Tokens (PATs).

The public endpoints are `POST /auth/login` and `POST /auth/register`. Login returns a short-lived JWT containing the user's `id`, `role`, and `permissions`. Every protected endpoint validates this token using `JwtOrPatAuthGuard`, which accepts either a JWT or a PAT in the `Authorization: Bearer <token>` header.

Personal Access Tokens are a separate authentication mechanism available at `POST /pat`. A user can create a PAT with a specific set of permissions scoped to their role. For example, an ORGANIZER can create a token with only `contest:read` and `team:read` permissions and share it with a third-party tool. Whoever holds that token gets exactly those permissions, regardless of who makes the request. This is the key difference from JWT: the token carries the access, not the identity. PATs can be listed at `GET /pat` and revoked at `DELETE /pat/:id`.

Authorization is enforced at two levels. At the controller level, `RolesGuard` checks the role from the token against the allowed roles for that route. At the service level, additional business rules apply — for example, only an assigned judge can submit scores, and only a team member can create a submission for their team.

This project does not use API keys. Access is granted through JWT tokens or PATs issued through the login and PAT endpoints, so no separate API key distribution mechanism is needed.

---

### NestJS Project Structure and Best Practices

This project follows the hexagonal architecture pattern recommended for NestJS applications. The structure separates domain logic, application services, and infrastructure concerns into distinct layers.

Useful references:
- [NestJS Official Documentation](https://docs.nestjs.com/)
- [NestJS Pipes and Validation](https://docs.nestjs.com/pipes)
- [NestJS Guards and Authorization](https://docs.nestjs.com/guards)
- [Hexagonal Architecture in NestJS](https://medium.com/@sagarsishir51/mastering-hexagonal-architecture-in-nestjs-a-practical-guide-ccc10ed155bf)
- [NestJS Boilerplate Reference](https://github.com/brocoders/nestjs-boilerplate)

---

### Use of AI

We utilized AI tools primarily to help us understand framework-related errors encountered during module implementation, as well as for language refinement and formatting when drafting our documentation. Additionally, to handle repetitive boilerplate code, we asked AI to generate the initial file structures for our hexagonal architecture, such as the mapper and repository files. Our team manually implemented all of the core business logic, including the services and controllers.

---
## Resources allocation

| **Task** | **Student** | **Estimated time** |
|:------:|:----------:|:----------------:|
| Authentication, PAT system, and Contests modules with E2E tests | Vu Truong | 16h |
| Teams module, Team Members module, URL hierarchy refactor, and E2E tests | Mubeen Khan | 14h |
| Submissions module, Scores module, and E2E tests | Eshmam Rayed | 10h |
| Judge Assignments module, Judging Criteria module, and E2E tests | Muhammad Abdur Rehman | 12h |
| Code documentation (JSDoc) across all modules | Mubeen Khan | 3h |
| Implementation documentation writing | All members | 6h |
| Final documentation review and proofreading | Vu Truong, Mubeen Khan, Eshmam Rayed | 2h |