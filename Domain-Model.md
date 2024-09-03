## Iteration 1
![iteration_1_domain](https://github.com/OmegaOoh/ku-polls/blob/master/images/iteration_1_domain.png)


## Iteration 3
![Iteration_3_domain](https://github.com/OmegaOoh/ku-polls/blob/master/images/iteration_3_domain.png)
``` 
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return choice.vote_set.count()
```
To count the votes for a choice, count the number to the Votes model that is a response for a choice, as a Vote contains user information and the choice they responded to.