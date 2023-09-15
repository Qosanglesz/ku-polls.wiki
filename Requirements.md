# Project Requirements:

## Poll Functionality:
1. The application should allow the creation of polls.
2. Each poll should consist of multiple-choice questions.
3. Users can select a poll question and vote for one choice.
4. The application should display the total votes for each choice in a poll.
5. Polls should have a start date for when they become visible.
6. Polls should have an optional end date for when voting closes.
7. There should be an admin interface for managing polls.
8. Admins can add, edit, or delete poll questions and choices.
9. End date support for polls, allowing time-based voting restrictions.
10. Methods for checking poll publication status and voting eligibility.
11. Error handling and redirection for unauthorized poll access.
12. Improved navigation with redirects and result-viewing links.
13. Enhanced layout for voting results presentation.
14. Externalized configuration data for security and portability.

## User Authentication:
1. Users must authenticate (log in) to vote.
2. Users should have a secure and straightforward login process.
3. Users can log out securely.
4. Each authenticated user can cast only one vote per poll.
5. Authenticated users can change their vote until the poll's end date.
6. Users should receive visual confirmation of successful login and logout.
7. Users who've already voted should see their previous choice indicated.
