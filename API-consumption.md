![alt](url)# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>![alt](url)
![alt](url)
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
## Application Overview

**Contest Results Watcher** is a real-time terminal-based monitoring client for the Coding Contest System API. It enables contest organizers and participants to watch live leaderboard updates as submissions are judged.

### Key Purpose
- Monitor contest progress in real-time with automatic polling (every N seconds)
- View team rankings and score changes as they happen
- Drill down into individual team submissions to review details and scores
- Interactive team selection with **keyboard navigation**

### Why This Client
The terminal UI approach provides:
- **Accessibility**: Works over SSH/remote connections, no browser needed
- **Developer-friendly**: Natural for DevOps/scoring administrators (Vim-style keybindings)
- **Educational value**: Demonstrates state management, API pagination patterns, TUI frameworks

### API Resources Used

| Resource | Method | Endpoint | Purpose |
|---|---|---|---|
| Submissions | GET | `/contests/{contestId}/submissions` | Fetch all submissions in a contest (paginated) |
| Submission Detail | GET | `/contests/{contestId}/submissions/{id}` | Get single submission with metadata |
| Scores | GET | `/submissions/{submissionId}/scores` | Get all scores (test case judgings) for a submission |
| Teams | GET | `/teams/{teamId}` | Resolve team name from ID |
| Contests | GET | `/contests` | List available contests |
| Auth (login) | POST | `/auth/login` | Obtain JWT for authenticated requests (email/password)
| PATs | GET | `/pat` | List personal access tokens for the authenticated user |
| PATs | POST | `/pat` | Create a new personal access token |
| PATs | DELETE | `/pat/{id}` | Revoke / delete a personal access token |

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
## Use Case Diagram & API Resource Mapping
 
![Use Case Diagram](uploads/client-cli-usecase-diagram.png)
 
### Use Case Details
 
| Use Case | Actor | API Resources | Description |
|----------|-------|---------------|-------------|
| **UC1: Authenticate** | User | `POST /auth/login` | User enters email and password to authenticate and obtain a JWT for subsequent API calls |
| **UC2: Select contest** | User | `GET /contests` | Fetches the list of available contests so the user can choose one to monitor |
| **UC3: Monitor live leaderboard** | User | `GET /contests/{id}/submissions`, `GET /teams/{id}` | Application auto-polls submissions every N seconds, aggregates scores by team, displays a ranked leaderboard, and highlights rank/score changes with visual indicators |
| **UC4: Review team submissions** | User | `GET /contests/{id}/submissions/{id}` | User navigates the leaderboard with j/k keys and presses Enter to drill into a selected team's individual submissions |
| **UC5: View submission scores** *(«include» of UC4)* | User | `GET /submissions/{id}/scores` | Automatically triggered when reviewing a submission, it fetches per-test-case pass/fail detail for the selected submission |
| **UC6: Manage PATs** | User | `GET /pat`, `POST /pat`, `DELETE /pat/{id}` | User views existing PATs, creates a new PAT, and revokes a PAT when it is no longer needed |
 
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
## Terminal Screen Layouts

### **Screen 1: Login**

![Main Menu](uploads/cli-screenshots/auth.png)

Initial entry screen where the users have to login using their pre-created accounts.

---
### **Screen 2: Main Menu**

![Main Menu](uploads/cli-screenshots/mainmenu.png)

The screen where the user chose their prefer action (browsing the contest, manage their personal access token, logout, or quit the client cli).

---

### **Screen 3: Contest List**

![Contest List](uploads/cli-screenshots/contestlist.png)

Displays available contests retrieved from the API; user selects a contest to monitor.

---

### **Screen 4: Contest Detail**

![Contest Detail](uploads/cli-screenshots/contestdetail.png)

Shows contest metadata (name, id, description, status, etc) and an option for watch the live leaderboard of the contest.

---

### **Screen 5: Live Leaderboard**

![Live Leaderboard](uploads/cli-screenshots/liveleaderboard.png)

Main monitoring screen that auto-polls submissions, aggregates scores by team and displays ranked teams with visual indicators for rank/score changes; navigate with `j/k`, drill with `Enter`.

---

### **Screen 6: Submissions List**

![Submissions](uploads/cli-screenshots/submissions.png)

Lists all submissions for the selected team (or contest view) and an option to drill into the detail of the submission.

---

### **Screen 7: Submission Detail**

![Submission Detail](uploads/cli-screenshots/submissiondetails.png)

Detailed view of a single submission including status, descriotion, total score and judgers' comments.

---

### **Screen 8: PAT Management**

![PAT Management](uploads/cli-screenshots/patmanagement.png)

Manage Personal Access Tokens.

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
## Screen Navigation Workflow

Start → **Login** (email/password) → **Main Menu** → choose action:

- Option A: Browse contests → Contest List → Contest Detail → Live Leaderboard → Submission Detail
- Option B: Personal Access Token (PAT) Management

![PAT Management](uploads/navigation-flow.png)

```
Notes:
- Login is required on start; successful login returns to Main Menu (session saved optionally).
- From Main Menu you can select Browse Contests (follow contest flow) or PAT Management.
```

### Action keys by screen

1) **Login screen**
- `Tab` = switch fields, `Enter` = submit

2) **Main Menu**
- `j`/`k` = navigate menu items, `Enter` = select, `q` = quit

3) **Contest List / Contest Detail**
- `j`/`k` = navigate, `Enter` = view/select, `r` = refresh, `n`/`p` = next/previous page, `b` = back, `q` = quit

4) **Live Leaderboard**
- `Enter` / `w` = start/stop live watch (toggle), `b` / `Esc` = back, `q` = quit

5) **Submissions List**
- `j`/`k` = select team/row, `Enter` / `d` = drill-down into submission, `r` = refresh, `b` = back, `q` = quit

6) **Submission Detail**
- `j`/`k` = navigate test-case rows, `Enter` = view details, `b` = back, `q` = quit

7) **PAT Management**
- `j`/`k` = navigate tokens, `r` = refresh, `n` = create new PAT, `d` = delete a token, `b` = back, `q` = quit

### Legend
- `q` : quit from any screen
- `j`/`k` : move cursor up/down
- `Enter` : primary select / drill-down
- `b` or `Esc` : back to previous screen
- `r` : refresh current view
- `n` / `p` : pagination controls (next/previous)

---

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
## Implementation Summary

### **Project Structure**

```
coding-contest-client-cli/
├── README.md                 # Installation & usage guide
├── Makefile                  # Build automation (lint, test, build, fmt)
├── go.mod / go.sum          # Go dependency management
├── .env.example             # Configuration template
│
├── cmd/
│   └── ccwatch/
│       └── main.go          # CLI parsing & initialization
│
└── internal/
	 ├── api/                 # HTTP API client
	 │   ├── client.go        # Contest System API calls (GetSubmissions, GetScores, etc)
	 │   └── client_test.go   # Unit tests (pagination, auth, error handling)
	 │
	 ├── auth/                # Authentication & session
	 │   ├── auth.go          # Login, PAT, session persistence
	 │   └── auth_test.go     # Session save/load tests
	 │
	 ├── config/              # CLI configuration
	 │   ├── config.go        # Config struct + validation (CCS_* env vars)
	 │   └── config_test.go   # Config validation tests
	 │
	 ├── leaderboard/         # Business logic
	 │   ├── leaderboard.go   # Build() & Diff() functions
	 │   └── leaderboard_test.go  # Ranking & delta detection tests
	 │
	 ├── model/              # Data structs (shared)
	 │   ├── submission.go
	 │   ├── team.go
	 │   ├── score.go
	 │   └── snapshot.go
	 │
	 ├── tui/                # Terminal UI (Bubble Tea)
	 │   ├── app.go          # Main state machine & Update/View
	 │   ├── ui.go           # Screen renderers
	 │   └── messages.go     # Message types
	 │
	 ├── ui/                 # Styling
	 │   └── styles.go       # Lipgloss color/layout helpers
	 │
	 └── watch/              # Polling
		  └── watch.go        # Timer-based polling loop
```

### **Dependencies**

```go
require (
	 github.com/charmbracelet/bubbletea v0.26.6  // TUI framework
	 github.com/charmbracelet/lipgloss  v0.10.0  // Terminal styling
)
```

**Installation:**
```bash
cd coding-contest-client-cli
go mod tidy
```

### **Configuration & Running**

**Environment Variables** (CCS_*):
- `CCS_BASE_URL` : API server URL (required)
- `CCS_API_PREFIX` : API path prefix (default: /api)
- `CCS_INTERVAL` : Poll frequency (default: 8s)
- `CCS_TIMEOUT` : Timeout (default: 20s)
- `CCS_TOP_N` : Leaderboard size (default: 10)

**Run Command:**
```bash
go run ./cmd/ccwatch \
  --base-url http://localhost:3000 \
  --api-prefix /api \
  --interval 8s \
  --top 10
```

### **Quality Assurance**

**Makefile Targets:**
```bash
make lint    # gofmt check + go vet
make test    # go test ./... (all packages)
make build   # Compile to binary
make fmt     # Auto-format code
```

**Test Coverage** (4 packages with tests):
- `internal/api` : HTTP client, pagination, auth headers
- `internal/auth` : Session save/load, login flow, PAT operations  
- `internal/config` : Config validation (empty BaseURL, negative TopN)
- `internal/leaderboard` : Build aggregation, Diff detection, ranking logic

**Run Tests:**
```bash
make test  # Expected: ok for 4 packages, "?" for packages without tests
```

### **Key Implementation Patterns**

1. **API Client** (`internal/api/client.go`):
	- Pagination helper: automatically fetches all pages (50 items/page default)
	- Error handling: wraps HTTP errors with helpful context
	- Contest-scoped routes: `/contests/{id}/submissions` (not just `/submissions`)
	- Example: `GetSubmissions(contestID string) ([]Submission, error)`

2. **Leaderboard Logic** (`internal/leaderboard/leaderboard.go`):
	- `Build()`: Aggregates submissions by team, calculates totals, sorts by score
	- `Diff()`: Compares old/new snapshots, detects rank changes & new teams
	- Pure functions: no side effects, fully testable

3. **Terminal UI** (`internal/tui/app.go`):
	- Bubble Tea state machine: Update() processes messages, View() renders
	- Cursor management: bounds cursor to displayed rows, preserves on refresh
	- Command pattern: async API calls return messages with data
	- Message types: contestsLoadedMsg, leaderboardLoadedMsg, submissionsLoadedMsg

4. **Configuration** (`internal/config/config.go`):
	- 12-factor app: CLI flags override env vars override defaults
	- Validation: ensures required fields, positive intervals
	- Example: `go run ./cmd/ccwatch --interval 5s` overrides `CCS_INTERVAL=8s`

5. **Authentication** (`internal/auth/auth.go`):
	- Session persistence: saves JWT to `~/.coding-contest-cli/session.json`
	- Login support: POST /auth/login with email/password
	- PAT support: Uses existing token or create new Personal Access Token

### **Source Attribution**

- **Bubble Tea** (github.com/charmbracelet/bubbletea) - MIT License - TUI framework
- **Lipgloss** (github.com/charmbracelet/lipgloss) - MIT License - Terminal styling
- **All other code** written from scratch (no borrowed code)

### **Features Beyond Basic API Mapping**

1. **Auto-polling** - Not one-shot, but continuous with interval
2. **Live diff detection** - Shows rank/score changes with visual feedback
3. **Stateful UI** - Cursor management, screen transitions
4. **Pagination abstraction** - Transparent multi-page fetching
5. **Error context** - Helpful error messages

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

:pencil2: The **Coding Contest Notification Service** is a separate background service that watches for changes in the main Contest API and sends email notifications to subscribed users.

**What it does:**

- Polls the main API every 15 seconds to check for contest changes
- Detects four types of events: contest activated, new submission, leaderboard change, results updated
- Sends emails to subscribers who opted in for those events
- Retries failed emails up to 3 times and never sends the same notification twice

**How it works with the main API:**

The service only reads data from the main API using HTTP GET requests with a Bearer token. It compares the current state with the previous one to detect changes. The main API does not know this service exists,no webhooks or special setup needed. Both services run independently.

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
#### Ecosystem Diagram

:pencil2: ┌──────────────────┐
                    │  External Client  │
                    │ (Postman/Browser) │
                    └────────┬─────────┘
                             │ REST (HTTP)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│              Notification Service (port 4001)                │
│                                                             │
│  ┌──────────────┐  ┌───────────────┐  ┌──────────────────┐ │
│  │   REST API    │  │   Polling     │  │     Mailer       │ │
│  │ Subs +        │  │   Worker      │─▶│  Nodemailer      │ │
│  │ Deliveries    │  │  (every 15s)  │  │  + retry (x3)    │ │
│  └──────┬────────┘  └──────┬────────┘  └────────┬─────────┘ │
│         └──────┐    ┌──────┘                     │           │
│                ▼    ▼                            │           │
│         ┌─────────────────┐                      │           │
│         │service-data.json│                      │           │
│         └─────────────────┘                      │           │
└─────────────────────────────────────────────────────────────┘
                      │                            │
            HTTP GET + token                  SMTP send
                      │                            │
                      ▼                            ▼
           ┌──────────────────┐        ┌──────────────────┐
           │ Main Contest API │        │   SMTP Server    │
           │  (port 3000)     │        │ (Ethereal/real)  │
           └──────────────────┘        └──────────────────┘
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

### Use of AI-tools

We used AI tools mainly for language refinement and formatting when drafting the documentation. We also used AI to help with repetitive UI-related code, especially for boilerplate screen rendering and layout helpers. In addition, we provided a detailed description to the AI so it could draft the diagram structure for us. All core implementation work was done manually by our team.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 