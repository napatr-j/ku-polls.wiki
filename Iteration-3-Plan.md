# Goal
The objective of this iteration is to add a login/logout system to the polls, improve user quality of life, and make the vote function better.
# Milestone 
Application has a "Vote" model and the vote function cares about login/logout of users. Users can login/logout to the application.
# Features
1. A visitor must authenticate (login) in order to submit a vote or change his vote(s).
2. An authenticated user gets only 1 vote per poll.
3. A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
4. If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected.
5. When a user submits a vote there is visual confirmation of his vote, such as a message on the results page.
6. A visitor can login and logout.
7. A link for “Login” or “Logout” is shown on all web pages.
# Acceptance Criteria
1. Application can pass all tests.
2. Users can login and have to login before vote any polls.