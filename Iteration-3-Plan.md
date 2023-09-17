# Objective
Enhance the polls app with visitor authentication, allowing each visitor only one vote per poll. Visitors can log in and log out, and only authenticated (logged-in) users can submit a vote.

## Features
1. Voting requires visitor authentication through logging in.
2. Unauthenticated visitors cannot vote, and the poll detail page includes a link to the login page.
3. Viewing the list of polls and poll results remains accessible to anyone, as before.
4. Each visitor is limited to one vote per poll question.
5. Visitors can change their vote on a poll during the voting period, with the new vote replacing the old one.
6. When a user selects a poll they've already voted on, the list of choices indicates their previous selection.
7. "Login" and "Logout" links are added to the polls index page.

## Milestones
1. Implementation of user login and logout functionality.
2. Authenticated users can vote, with a limit of one vote per poll. Users can also change their vote on a poll.

## Tasks
All tasks have been documented on the [Project Board for Iteration 3](https://github.com/users/PhumrapeeC/projects/1/views/7?filterQuery=iteration%3AIteration3).

## Retrospective Summary
### What Worked Well
The polls app now runs smoothly and offers additional features, including visitor login/logout and the ability to create user accounts (signup).

### Challenges Faced
During development, I encountered delays while implementing certain features due to the need to refresh my understanding of Django concepts.

### Key Takeaways
This experience provided valuable insights into UI design (HTML & CSS) and error handling.
