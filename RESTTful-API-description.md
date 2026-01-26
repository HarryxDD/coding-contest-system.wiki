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

A related API is the Eventbrite API (https://www.eventbrite.com/platform/docs/introduction), which manages events, ticket sales, and attendee registrations. The API allows users to create and publish events, manage ticket types and pricing, track attendee registrations, and retrieve analytics about event performance. Similar to Coding Contest System API, organizations use Eventbrite API to integrate event management into their own platforms without building ticketing infrastructure from scratch.

The Eventbrite API can be classified as a CRUD-style REST API. It organizes functionality around resources like events, organizations, users, and orders, each accessible through predictable URL patterns. For example, retrieving an event uses:
```http
GET /v3/events/{event_id}/
```
Creating a new event uses:
```http
POST /v3/organizations/{organization_id}/events/
```
And updating event details uses:
```http
POST /v3/events/{event_id}/
```
The API uses standard HTTP methods (GET, POST, PATCH, DELETE) and returns JSON responses. Authentication is stateless, requiring an OAuth token with each request. The API follows RESTful principles with resource-based URLs and standard HTTP methods. Like most modern REST APIs, it focuses on clear resource structures and CRUD operations rather than implementing hypermedia controls. This matches the approach planned for the Coding Contest System API, which will expose contests, teams, and submissions as resources with similar CRUD operations.

An example client using the Eventbrite API is Zapier, an automation platform that connects different web services. Zapier's Eventbrite integration lets users create automated workflows, such as adding new Eventbrite attendees to a Google Sheets spreadsheet or sending a Slack notification when someone registers for an event. When a user sets up such an automation, Zapier authenticates with both the Eventbrite API and the target service API, then monitors the Eventbrite API for new registrations using GET requests to the attendees endpoint. When it detects a new attendee, it retrieves their information from the API and forwards it to the other service. This shows how the Coding Contest System API could enable similar integrations, allowing developers to build automation tools that react to new contest registrations, submissions, or score updates without building custom monitoring systems.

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