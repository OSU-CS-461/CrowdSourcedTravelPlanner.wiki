<h2>Technical Debt Management Table</h2>
<table role="table">
<thead>
<tr>
<th>ID</th>
<th>Issue Description</th>
<th>Potential Problem</th>
<th>Priority</th>
<th>Action Plan for Fixing</th>
</tr>
</thead>
<tbody>
<tr>
<td>TD-01</td>
<td>Secondary Research Only</td>
<td>Document analyses have much more power to demonstrate   software capability as opposed to direct user testing.</td>
<td>High</td>
<td>Implement Alpha-systemized user testing where simulated   users will find the app visually appealing as well as proper-level   moderations</td>
</tr>
<tr>
<td>TD-02</td>
<td>Unspecified File Constraints</td>
<td>Up to now, we have not determined what will be the maximum   number of file upload sizes as well as their file types.</td>
<td>Medium</td>
<td>Set up a powerful rules toward authenticating file uploads   to Cloudflare R2 within Sprint 2 dateline</td>
</tr>
<tr>
<td>TD-03</td>
<td>"MVP-Ready" Interaction Log</td>
<td>"Optional" is used to determine the need to   personally optimize features as modeled in User_Interaction</td>
<td>Low</td>
<td>The app must be able to track signal, such as</td>
</tr>
<tr>
<td>TD-04</td>
<td>Stateless Auth Lookup</td>
<td>There are needs for sharing secret so that every node can   independently authenticate, which can be done by using JWTs.</td>
<td>Low</td>
<td>Check whether tokens have been leaked or not, so token   rotation needs to be updated, compliant with security requirements</td>
</tr>
</tbody>
</table>

<h2>Technical Debt Management Strategy</h2>
<p>We will update this ongoing document within our project wiki every time Sprint Planning has its meeting. We prioritized important tasks, like missing requirements that are too important to ignore. Meanwhile, "stretch goals" are not-so-important, so they are relegated to secondary priority. Scrum roles have been rotated every time a new sprint comes, so we make sure the core MVP will work as best as possible. If we eagerly continue to look on various problems and find how to solve them, we will be able to keep the project on track before it spins into chaotic spirals.</p>
