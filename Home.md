<h1>What This Project Is</h1>

<p>
The goal of the Crowd-Sourced Travel Planner application is to promote authentic, local travel experiences created by the community. Many travel platforms promote commercial or sponsored destinations, which hides smaller local places. This platform allows users to share real experiences and build trips based on authentic recommendations from other travelers.
</p>


<h1>What Success Looks Like (Demo Checklist)</h1>

<ul>
<li>User will be able to sign up and login securely</li>
<li>User will be able to opt for specific interests and receive personalized travel inspiration</li>
<li>User will be able to post a new Experience with tags and media</li>
<li>Other users can rate and review experiences</li>
<li>Ratings, reviews, and personalization update dynamically</li>
</ul>


<h1>Project Overview & Goals</h1>

<h2>Problem Statement</h2>

<p>
Many existing travel applications promote popular or sponsored destinations. This often hides smaller local places and authentic experiences. Travelers looking for real local recommendations may struggle to find them. Our goal is to create a platform where users can share and discover authentic travel experiences that are not driven by advertising or popularity alone.
</p>

<h2>Goals</h2>

<ul>
<li>Empower local destinations with authentic travel experiences</li>
<li>Change the ranking system from popularity to authenticity</li>
<li>Provide flexible infrastructure for trip planning and organization</li>
<li>Maintain scalability, modularity, and security</li>
</ul>


<h2>Target Users</h2>

<ul>
<li>Travelers seeking local, non-commercial experiences</li>
<li>Users who want to contribute their own travel experiences</li>
</ul>


<h1>Team Standards for Development</h1>

<h2>Team Communication Standards</h2>

<ul>
<li>Main asynchronous communication using Microsoft Teams</li>
<li>Weekly planning check-ins</li>
<li>Decisions summarized in the Decision Log</li>
<li>Course policies followed for professionalism and response time</li>
</ul>


<h2>Coding Standards</h2>

<ul>
<li>Frontend: React modules that allow users to create and explore trips</li>
<li>Backend: RESTful routes with controller and service separation</li>
<li>Prettier used to maintain formatting</li>
<li>Zod used to validate user inputs</li>
<li>Follow the team coding style guidelines</li>
</ul>


<h1>Testing Plan & How to Run Tests</h1>

<ul>
<li>Important algorithms will have unit tests</li>
<li>API endpoints will have integration tests</li>
<li>Continuous Integration through GitHub Actions</li>
</ul>


<h1>Branching & Release</h1>

<ul>
<li>Main branch is the production branch</li>
<li>Feature branches used for development tasks</li>
<li>Pull requests required for all merges</li>
<li>Small and frequent merges preferred</li>
</ul>


<h1>Code Review</h1>

<ul>
<li>GitHub Pull Requests required</li>
<li>At least one reviewer required before merging</li>
<li>Focus on correctness, security, and clarity</li>
</ul>


<h1>CI/CD</h1>

<ul>
<li>CI uses GitHub Actions</li>
<li>CD uses Render auto-deploy on main</li>
<li>Build and tests must pass before deployment</li>
</ul>


<h1>Requirements & Scope</h1>

<h2>Core Features</h2>

<ul>
<li>User authentication (JWT)</li>
<li>Experience CRUD with tags and media</li>
<li>Reviews and aggregated ratings</li>
<li>Personalized home feed</li>
<li>Trip creation and management</li>
</ul>


<h2>Risks</h2>

<ul>
<li>Many-to-many database relationships</li>
<li>Media upload reliability</li>
</ul>


<h1>System Design</h1>

<h2>High-Level Architecture</h2>

<ul>
<li>Frontend: React</li>
<li>Backend: Node.js + Express</li>
<li>Database: PostgreSQL using Prisma ORM</li>
<li>Storage: Cloudflare R2</li>
<li>Hosting: Render</li>
</ul>


<h2>Key Modules</h2>

<ul>
<li>Authentication & Security</li>
<li>Home Page & Personalization</li>
<li>Experience Management</li>
<li>Trip Management</li>
<li>Reviews</li>
</ul>


<h2>Design Principles</h2>

<ul>
<li>Separation of concerns</li>
<li>Stateless backend using JWT authentication</li>
<li>Precomputed aggregates for performance</li>
</ul>


<h1>Developer Setup & Project Conventions</h1>

<h2>Setup</h2>

<ol>
<li>Clone repository</li>
<li>Install dependencies (npm install)</li>
<li>Configure .env variables</li>
<li>Run Prisma migrations: <code>npx prisma migrate dev</code></li>
</ol>

<h3>Start Backend</h3>

<ol>
<li>npx prisma dev</li>
<li>npm run start:dev</li>
</ol>

<h3>Start Frontend</h3>

<ol>
<li>npm install</li>
<li>npm run dev</li>
</ol>


<h1>Repository Structure</h1>

<ul>
<li>/frontend – React application</li>
<li>/backend – Express API</li>
<li>/prisma – Database schema and migrations</li>
</ul>


<h1>Decision Log</h1>

<table>
<tr>
<th>Date</th>
<th>Decision</th>
<th>Rationale</th>
<th>Owner</th>
</tr>

<tr>
<td>Nov 2025</td>
<td>Use JWT authentication</td>
<td>Stateless and scalable</td>
<td>Travis</td>
</tr>

<tr>
<td>Nov 2025</td>
<td>Use Cloudflare R2</td>
<td>Avoid backend media load</td>
<td>Helena</td>
</tr>

<tr>
<td>Dec 2025</td>
<td>Rule-based personalization</td>
<td>Simpler MVP</td>
<td>Drew</td>
</tr>
</table>


<h1>Release Plan & Notes</h1>

<h2>Milestone 1 – Core CRUD</h2>
<p>Authentication, Experiences, Reviews</p>

<h2>Milestone 2 – Personalization</h2>
<p>Interests and home feed ranking</p>

<h2>Milestone 3 – Trips</h2>
<p>Trip creation and privacy settings</p>


<h2>Known Issues</h2>

<ul>
<li>Limited test coverage</li>
<li>Single production environment</li>
</ul>


<h1>Handoff, Reflection, & Future Work</h1>

<h2>Current Limitations</h2>

<ul>
<li>No staging environment</li>
<li>Limited moderation tools</li>
</ul>


<h2>If We Had Two More Weeks</h2>

<ul>
<li>Improve feed exploration logic</li>
<li>Add map-based discovery</li>
</ul>


<h2>Tips for Next Team</h2>

<ul>
<li>Index tag and junction tables early</li>
<li>Monitor personalization query performance</li>
<li>Configure trip and experience privacy</li>
</ul>


<h1>Distribution</h1>

<p>
The application is deployed online using Render so users can access the platform through a web browser. The deployment automatically updates when changes are pushed to the main branch through the CI/CD pipeline. This allows the team to continuously deliver improvements and fixes while maintaining a working production version of the application.
</p>

<p>
<a href="https://crowdsourcedtravelplanner.onrender.com/">
https://crowdsourcedtravelplanner.onrender.com/
</a>
</p>