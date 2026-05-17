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

The Coding Contest System API manages coding competitions from start to finish. Organizers create contests and define judging criteria. Teams register for contests and submit their projects with code repositories and demo links. Judges evaluate submissions and provide scores based on the criteria. The API calculates rankings and provides results.

The API fits into a larger event management environment where other components handle different tasks like public websites, payment processing, or email notifications. For example, a university might run a separate student portal for logins and fee payments, a marketing website for promoting contests, and a notification service for sending deadline reminders or announcements. The Coding Contest System API serves as the backbone where all these components come to store and retrieve structured information about contests, teams, submissions, and judging results.

Different applications can use the API simultaneously. Organizers might manage contests through a web dashboard. Participants could register and submit via a mobile app. Judges might evaluate projects on tablets. A display screen could show live leaderboards at the event venue. All these interfaces connect to the same endpoints, ensuring everyone works with consistent data under the same competition rules.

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

The API is built around five main concepts that represent the core entities in a coding contest workflow.

A User represents any person interacting with the system. Users can take on different roles such as organizer, participant, or judge. The same user can participate in multiple contests with different roles in each one.

A Contest represents a single coding competition or hackathon event. Each contest has a name, description, start date, end date, submission deadline, and a defined set of judging criteria. Contests serve as the organizing structure that connects teams, submissions, and evaluations.

A Team represents a group of participants competing together in a specific contest. Each team has a name and consists of one or more members. Solo participants are treated as single-member teams. A team is always linked to exactly one contest.

A Submission represents a project that a team uploads for evaluation. It includes a title, description, repository link, and optional demo or video links. Each submission belongs to one team and one contest. The system tracks when submissions are created and stores version history if teams update their work.

A Score represents the evaluation given by a judge for a specific submission. Each score contains numerical ratings based on the contest judging criteria and optional written feedback. Judges evaluate submissions only for contests they are assigned to.

The diagram below shows the relationships among these five concepts.

<img src="uploads/ccs_diagram.png"></img>

The diagram illustrates how these concepts connect. Users join teams as members. Teams register for contests. Teams create submissions for their contest. Judges (who are also users) evaluate submissions by assigning scores. A contest can have multiple teams, each team can have one submission, and each submission can receive scores from multiple judges.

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

A client that could use this API is a web-based dashboard for organizers, participants, and judges. Developers building such a dashboard would use the API to authenticate users and manage their sessions. For organizers, the dashboard would call API endpoints to create contests, define judging criteria, and retrieve lists of registered teams and submissions. Participants would interact with features that call the API to browse open contests, create or join teams, and submit projects with repository links. Judges would use interfaces that fetch assigned submissions from the API, submit numerical scores based on contest criteria, and provide written feedback. The dashboard would retrieve calculated rankings from the API to display final results.

A service that could consume this API is a Discord bot for managing community hackathons. Bot developers would integrate API calls to register Discord users as team members when they join hackathon channels. The bot would periodically query the API for active contests and submission statuses, then send reminders to teams that have not submitted. During judging, the bot would fetch leaderboard data at regular intervals and post updates to Discord channels. The bot would rely entirely on the API for contest data rather than maintaining its own database.

---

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

A related API is the Asana REST API (https://developers.asana.com/reference/rest-api-reference), which manages project and task workflows for team collaboration. The API allows users to create and manage projects, assign tasks to team members, track progress through custom fields and status updates, and provide feedback through comments. Organizations use the Asana API to integrate task management into their existing workflows and automate project tracking without building collaboration infrastructure from scratch. Similar to the Coding Contest System API, Asana manages structured workflows where organizers create projects, assign work to team members, track deliverables, and evaluate progress through feedback mechanisms.

The Asana API can be classified as a CRUD-style REST API. It organizes functionality around resources like tasks, projects, users, teams, and custom fields, each accessible through predictable URL patterns. It uses all standard HTTP methods correctly. For example:

Retrieving a task:
```http
GET /tasks/{task_gid}
```
Creating a new task:
```http
POST /tasks
```
Updating a task:
```http
PUT /tasks/{task_gid}
```
Deleting a task:
```http
DELETE /tasks/{task_gid}
```

The same pattern applies to project resources. For example, retrieving all projects in a workspace uses `GET /projects`, creating a project uses `POST /projects`, and removing one uses `DELETE /projects/{project_gid}`. Authentication is stateless, requiring a personal access token or OAuth token with each request. The API follows RESTful principles with resource-based URLs and correct HTTP method usage across all resources.

An example client using the Asana API is the Slack integration for Asana. This integration authenticates with the Asana API using OAuth, then allows users to create tasks directly from Slack messages, convert Slack threads into trackable tasks, receive notifications when task statuses change, and view task details without leaving Slack. By consuming the Asana API, the integration provides seamless task management within the chat platform without maintaining separate tracking systems. This demonstrates how the Coding Contest System API could similarly support integrations with communication platforms, allowing organizers to manage contests, teams to submit projects, and judges to provide scores through various interfaces while relying on the same backend for data consistency.

---

## Use of AI Tools

AI tools were used in a limited supporting role during this deliverable. Specifically, AI was used to help understand how to structure a concept relationship diagram and what elements are typically included in one. AI was also used for language refinement when writing sections to ensure the text reads clearly and professionally. All core decisions including the API description, concept definitions, relationships, and the choice of related work were made by the team. The written content reflects our own understanding of the system we are designing.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API Overview section        | Muhammad Abdur Rehman     | 2h      |
| Main concepts and relations | Vu Truong                 | 2h      |
| Relation Diagram creation   | Vu Truong, Mubeen Khan    | 2h, 2h  |
| API consumers section       | Muhammad Abdur Rehman     | 2h      |
| Related work research       | Mubeen Khan, Eshmam Rayed | 2h, 2h  |
| Document review and editing | All members               | 2h each |
| Final proofreading          | Eshmam Rayed              | 2h      |