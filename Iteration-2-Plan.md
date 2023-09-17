# Objective
Enhance navigation and page layout, introduce end dates for polls, and implement helpful methods for querying poll views rather than directly accessing attributes.

## Features
1. Polls now have an end date, preventing voting after this date.
2. Questions come with methods like `is_published` and `can_vote`, complete with unit tests.
3. Improved navigation: Visitors can easily return to the polls list or view results from any page.
4. Enhanced navigation: Direct access to poll results from the polls index page.
5. If a visitor attempts to access an unpublished poll's URL, they will be redirected to the polls list page.
6. Encourage separation of sensitive configuration data from code.
7. Revamped formatting for poll detail and results pages, organized into columns.

## Milestones
1. Enforcement of poll end dates.
2. Simplified user navigation to return to the polls list from any page, eliminating the need for the browser's "Back" button.
3. Automatic redirection to the polls list page when attempting to access an unpublished poll's URL.

## Tasks
All tasks have been documented on the [Project Board for Iteration 2](https://github.com/users/PhumrapeeC/projects/1/views/4?filterQuery=iteration%3AIteration2).

## Retrospective Summary
### What Worked Well
The polls app now runs smoothly, offering additional features to enhance the visitor experience.

### Challenges Faced
During development, I encountered delays while implementing certain features, as I needed to reacquaint myself with Django-related concepts.

### Key Takeaways
This experience provided valuable insights into UI design (HTML & CSS) and error handling.
