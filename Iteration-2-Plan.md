# Iteration 2
## Goal
* Question end date can be set, and both publish and end date have a default value
* Improvement in Navigation

## Milestone
* Navigation links allow access to any page without using browser "back" button.
* A visitor can view poll results without voting.
* Sensitive configuration parameters and secret can be modified without changing the source code.

## Feature
1. In the Question class, add an end_date attribute that is the ending date for voting.
2. Add a default for the pub_date. The default is the current date and time.
3. Redirection and error message when the user navigates to polls that do not exist.
4. Improved Appearance
5. Externalize configuration data

## Acceptance Criteria
* Improved Navigation
* Improved Appearance
* Configuration are externalize
* Each question can have the end date
* User can't vote after the end date is past
