# Technical Note
Lesson learned from the project

- Time Zone of the site can be change based on [Database Time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) TZ identifier
- GitHub Action can access the environment secrets and variables using `${{secrets.<secrets_name>}}` and `${{vars.<variable_name>}}` and add `environment: <environment_name>` at 
``` yml
jobs:
    build:
       environment: <environment_name>
       // The rest of the jobs...
```
