## Iteration 2
### Goal
* Question end date can be set, and both publish and end date have a default value
* Improvement in Navigation

### Milestone
* Have an end date for the question
* Change of database schema to store more attributes

### Feature
1. In the Question class, add an end_date attribute that is the ending date for voting.
2. Add a default for the pub_date. The default is the current date and time.
3. Redirection and error message when the user navigates to polls that do not exist.
4. Improved Appearance
5. Externalize configuration data