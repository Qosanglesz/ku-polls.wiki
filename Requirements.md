## Process
The application will be implemented in 4 iterations. Each iteration has a duration of one week.

At the start of each iteration, the project pland and project requirements are reviewed and updated as necessary, and an iteration plan is created. A task board and issues are used to record and track work and defects.
## Timeline
<table role="table">
<thead>
<tr>
<th align="center">Iteration</th>
<th>Features</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">1</td>
<td>Display a list of poll questions.</td>
</tr>
<tr>
<td align="center"></td>
<td>Each poll question is linked to a page that displays the question and a list of choices.</td>
</tr>
<tr>
<td align="center"></td>
<td>Visitor can choose a poll question and vote on it. His/her vote is counted toward the total.</td>
</tr>
<tr>
<td align="center"></td>
<td>Visitor can see the total votes for each choice on a poll question after voting.</td>
</tr>
<tr>
<td align="center"></td>
<td>Every poll has a publication date (start date) and is only visible on or after that date.</td>
</tr>
<tr>
<td align="center"></td>
<td>The poll questions and responses are saved in a database.</td>
</tr>
<tr>
<td align="center"></td>
<td>Polls can be added or changed using the admin interface.</td>
</tr>
<tr>
<td align="center">2</td>
<td>A poll has an end date. No voting is allowed after the end date.</td>
</tr>
<tr>
<td align="center"></td>
<td>Question has methods for <code>is_published</code> and <code>can_vote</code> with unit tests.</td>
</tr>
<tr>
<td align="center"></td>
<td>Improved Navigation: from any page a visitor can return to the polls list screen or view the results without voting.</td>
</tr>
<tr>
<td align="center"></td>
<td>The polls index allows visitors to navigate directly to the poll results page.</td>
</tr>
<tr>
<td align="center"></td>
<td>Improve formatting of the poll detail page and poll results page.</td>
</tr>
<tr>
<td align="center"></td>
<td>If a visitor enters the URL of an unpublished poll, they are redirected to the polls list page.</td>
</tr>
<tr>
<td align="center"></td>
<td>Sensitive configuration data is separated from code.</td>
</tr>
<tr>
<td align="center"></td>
<td>Automatic running of unit tests.</td>
</tr>
<tr>
<td align="center"></td>
<td>Automatic code coverage to measure how well unit tests cover the code.</td>
</tr>
<tr>
<td align="center">3</td>
<td>Add authentication in order to vote. A visitor must first authenticate (log in).</td>
</tr>
<tr>
<td align="center"></td>
<td>Unauthenticated visitors cannot vote. In this case, a poll's detail page has a link to login.</td>
</tr>
<tr>
<td align="center"></td>
<td>Each visitor is allowed only one vote per poll question.</td>
</tr>
<tr>
<td align="center"></td>
<td>A visitor can change his/her vote on a poll during the voting period, and his/her new vote replaces old vote.</td>
</tr>
<tr>
<td align="center"></td>
<td>If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected.</td>
</tr>
<tr>
<td align="center"></td>
<td>Add a link to “Login” or “Logout” to the polls index page.</td>
</tr>
<tr>
<td align="center">4</td>
<td>Create data fixtures for initial users and polls data.</td>
</tr>
<tr>
<td align="center"></td>
<td>Write installation instructions for the application.</td>
</tr>
<tr>
<td align="center"></td>
<td>Add “How to Run” instructions that include using the virtual env.</td>
</tr>
<tr>
<td align="center"></td>
<td>Review and cleanup all code.</td>
</tr>
</tbody>
</table>

## Milestone

<table role="table">
<thead>
<tr>
<th align="center">Iteration</th>
<th>Milestone</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">1</td>
<td>Application displays a list of active polls and allows voting on each poll.</td>
</tr>
<tr>
<td align="center"></td>
<td>Application shows total "votes" for each choice in a poll. The results are persistent across restarts.</td>
</tr>
</tbody>
</table>

## Technology and Tools
* Python programming language to implement the application.
* Django web framework.
* Github for source code repository, issue tracking, and automatic testing.
* Github Wiki for project documents.
* Github Project for backlog, task planning, and task boards iteration work management.
* vim for coding.