# Goal
The objective of this iteration is to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.
Another objective is to externalize data for security and portability.
# Milestone 
Application has an end date for polls, and improves everything.
# Features
1. Question has an end date.
2. URLs always refer to local/polls.
3. Application has more security and portability.
# Acceptance Criteria
1. Application can pass all tests.
2. The voting for the question that end_date has been exceeded must be restricted. Any attempt to access the voting page must be redirected to the poll's index page