# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

### **Overview**
The Coding Contest System uses a relational database to manage contests, teams, submissions, and judging. The schema is designed to enforce core contest rules using foreign keys, unique constraints, and explicit relationships. This ensures data consistency and prevents invalid states such as multiple submissions per team or unauthorized scoring.

--- 

### **Database models**

### **Table: users**
Stores information for all users in the system including admins, organizers, judges, and participants. Each user has a fixed role that determines their permissions throughout the platform.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each user|primary key, auto-generated||
|username|varchar(50)|not null, max 50 characters|user's login name|unique||
|email|varchar(50)|not null, max 50 characters|user's email address|unique||
|password_hash|varchar(255)|not null|hashed password for authentication|||
|role|enum|'admin', 'organizer', 'judge', 'participant'|system-level role determining user permissions|default: 'participant'||
|profile_pic|varchar(500)|max 500 characters|url to user's profile image stored in cloud|nullable||
|created_at|timestamp|not null|timestamp when user account was created|default: current timestamp||
|updated_at|timestamp||timestamp when user record was last modified|auto-updated on changes||

---

### **Table: contests**
Represents coding competitions or hackathons. Stores all contest details including schedules, team size limits, and organizer information. Contests can be marked as active or closed.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each contest|primary key, auto-generated||
|name|varchar(100)|not null, max 100 characters|contest title|||
|description|text||detailed information about the contest|nullable||
|reward|text||prize description for winners|nullable||
|max_team_size|int|not null|maximum members allowed per team|default: 5||
|max_teams|int|nullable|maximum teams allowed in contest|null means unlimited||
|start_date|timestamp|not null|when contest begins|||
|end_date|timestamp|not null|when contest ends|||
|submission_deadline|timestamp|not null|final deadline for project submissions|||
|is_active|boolean|not null|whether contest is currently active|default: false||
|organizer_id|uuid|not null|user who created and manages this contest||foreign key: users.id|
|created_at|timestamp|not null|timestamp when contest was created|default: current timestamp||
|updated_at|timestamp||timestamp when contest was last modified|auto-updated on changes||

**Indexes:** organizer_id, start_date

---

### **Table: judging_criteria**
Defines evaluation criteria for a specific contest. Judges score submissions based on these criteria. Each criterion has a maximum possible score.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each criterion|primary key, auto-generated||
|contest_id|uuid|not null|contest this criterion belongs to||foreign key: contests.id|
|name|varchar(100)|not null, max 100 characters|criterion name (e.g., "Innovation", "Code Quality")|||
|description|text||detailed explanation of what this criterion evaluates|nullable||
|max_score|int|not null|maximum points judges can award for this criterion|||

---

### **Table: teams**
Represents groups competing in contests. Each team belongs to exactly one contest. Users can be members of multiple teams across different contests.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each team|primary key, auto-generated||
|name|varchar(100)|not null, max 100 characters|team name|||
|contest_id|uuid|not null|contest this team is registered for||foreign key: contests.id|
|created_at|timestamp|not null|timestamp when team was created|default: current timestamp||

**Indexes:** contest_id

---

### **Table: team_members**
Junction table connecting users to teams. Manages many-to-many relationship between users and teams. A user can be on multiple teams (different contests), and a team has multiple members. It includes additional timestamp fields beyond the minimum foreign key requirements. These were kept intentionally as they serve a functional purpose in the application logic.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each membership record|primary key, auto-generated||
|team_id|uuid|not null|team the user belongs to||foreign key: teams.id|
|user_id|uuid|not null|user who is a team member||foreign key: users.id|
|joined_at|timestamp|not null|timestamp when user joined the team|default: current timestamp||

**Indexes:** (team_id, user_id) unique composite index

---

### **Table: submissions**
Stores project submissions from teams. Each team can submit one project per contest. Teams can update their submission before the deadline, and the system tracks when it was last modified.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each submission|primary key, auto-generated||
|team_id|uuid|not null|team that created this submission||foreign key: teams.id|
|contest_id|uuid|not null|contest this submission is for||foreign key: contests.id|
|title|varchar(200)|not null, max 200 characters|project title|||
|description|text||detailed project description|nullable||
|repository_url|varchar(500)|max 500 characters|link to code repository|nullable||
|demo_url|varchar(500)|max 500 characters|link to live demo|nullable||
|video_url|varchar(500)|max 500 characters|link to demo video|nullable||
|status|enum|'pending', 'evaluated'|evaluation status of submission|default: 'pending'||
|submitted_at|timestamp|not null|timestamp when submission was first created|default: current timestamp||
|updated_at|timestamp||timestamp when submission was last modified|tracks updates before deadline||

**Indexes:** (team_id, contest_id) unique composite index, contest_id, submitted_at

---

### **Table: judge_assignments**
Junction table assigning judges to contests. Only assigned judges can score submissions for a contest. Prevents unauthorized judging and manages judge workload distribution. It includes additional timestamp fields beyond the minimum foreign key requirements. These were kept intentionally as they serve a functional purpose in the application logic.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each assignment|primary key, auto-generated||
|contest_id|uuid|not null|contest the judge is assigned to||foreign key: contests.id|
|judge_id|uuid|not null|user assigned as judge||foreign key: users.id|
|assigned_at|timestamp|not null|timestamp when judge was assigned|default: current timestamp||

**Indexes:** (contest_id, judge_id) unique composite index

---

### **Table: scores**
Stores individual scores from judges for each judging criterion. One judge can give one score per criterion per submission. Includes optional written feedback from judges.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|uuid|not null|unique identifier for each score|primary key, auto-generated||
|submission_id|uuid|not null|submission being scored||foreign key: submissions.id|
|judge_id|uuid|not null|judge who gave this score||foreign key: users.id|
|criteria_id|uuid|not null|criterion being evaluated||foreign key: judging_criteria.id|
|score|int|not null|numerical score awarded, validated in application logic against criterion max_score|||
|feedback|text||written comments from judge|nullable||
|created_at|timestamp|not null|timestamp when score was submitted|default: current timestamp||
|updated_at|timestamp||timestamp when score was last modified|allows judges to update scores||

**Indexes:** (submission_id, judge_id, criteria_id) unique composite index

---

### **Database Diagram**

![Database Schema Diagram](uploads/database-schema.png)

*The diagram shows all eight tables with their relationships. Primary keys are marked, and foreign key relationships are indicated with arrows showing one-to-many and many-to-many connections through junction tables.*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

The database implementation is fully completed in the project repository.

The following items are provided as required:

- **ORM models and relations**  
  All database tables are implemented using TypeORM entities. The models define column types, constraints, primary keys, foreign keys, and relationships exactly as described in the database design section. Here we implemented Hexagonal Architecture which helps us to achieve loose coupling between the application and database and also makes it easier to test the application. In the future, if we decide to switch to another database system, we can do it with minimal changes to the application code.

- **Database schema generation**  
  The database schema is created automatically by TypeORM using the `synchronize` option, which generates all tables and constraints directly from the entity definitions when the application starts.

- **Populated database**  
  Seed scripts are implemented using the ORM models to populate the database with example data. The seed data includes users, contests, teams, submissions, judge assignments, and scores, allowing the database to be tested immediately.

- **Database scripts**  
  Scripts for running migrations and seeds are provided via npm commands:
  - `npm run seed:run`

- **README documentation**  
  A `README.md` file is included in the repository and contains:
  - a list of all project dependencies and how to install them
  - the database system used (PostgreSQL)
  - instructions for configuring environment variables
  - step-by-step instructions to create, migrate, and populate the database

The database schema is created automatically when the application starts. Seed data is applied by running the provided seed script, as described in the README.

---

## Use of AI Tools

AI tools were used to help understand TypeORM entity relationships and how to configure foreign keys and cascade delete rules correctly. AI was also used for language refinement when writing the database model descriptions in the wiki. All database design decisions, schema structure, entity implementations, and seed scripts were written and verified by the team.

---

## Resources allocation 
|**Task** 																									| **Student**														|**Estimated time**	|
|:------: 																									|:----------:														|:----------------:	|
| Initial project setup and configuration 									| Vu Truong 														| 				5h				|
| User entity and authentication seed 											| Vu Truong 														| 				1h			 	|
| Database schema diagram 																	| Eshmam Rayed 													| 				4h			 	|
| All Entity seeds (contest, team, submission, score, etc.) | Mubeen Khan 													| 				4h				|
| Project configuration fixes (TypeScript and ESLint) 			| Mubeen Khan 													| 				1h				|
| README and setup documentation 														| Mubeen Khan 													| 				1h				|
| Database overview documentation 													| Vu Truong 														| 				1h				|
| Database models documentation 														| Muhammad Abdur Rehman 								| 				6h				|
| Database implementation documentation 										| Eshmam Rayed 													| 				1h				|
| Seed testing and verification 														| Eshmam Rayed 													| 				2h				|
| Final review and consistency check 												| Mubeen Khan, Eshmam Rayed, Vu Truong 	| 		2h, 1h, 1h		|
