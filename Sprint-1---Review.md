## Summary
The objective of the first sprint was to get the core functionality in place so we could begin testing the tool inside the learning environment (Learning Central).
### Sprint goal
The tool, by the end of the first sprint, will be a basic, working version of the polling tool that can be deployed in Learning Central and shared with the Learning Technology community for the purposes of testing and feedback. This will allow the full process of question creation, student input, results storage and results display, albeit with limited flexibility and little additional functionality. 
## Sprint backlog
The sprint backlog consisted of [user stories](https://github.com/SOCSIELEARNING/EasyPoll/projects/2) for 4 [PRL](https://github.com/SOCSIELEARNING/EasyPoll/projects/1) epics:
> **E**: Users can respond to a 5-star rating poll

> **C**: Poll creators can select poll options from a list and input text into given fields rather than edit code.  Title, Description, Properties

> **I**: Store the answer to the question client-side, Store whether the question has been answered client-side, Store the number of responses to each answer server-side

> **A**: Results by number, Results by percentage, Results by graph

## Sprint progress
Early in the sprint we made the decision to de-scope all user stories for epic C as the functionality for entering a title and description is already available inside the learning environment, when removing the need for a title and description this removed the need for a form altogether in the current sprint.  The additional time allowed us to begin developing the underlying code to support poll customisation inherent to epics F and G.
### Completed user stories
> As an end user, I want to be able to give a rating of 1-5 stars for a Learning Central content item so that I can indicate value for the content item, to other people, inline with the context of the poll. PRL ID=E

> As an end-user, I want to see my response from any previous attempt so that I can reflect on the response I have previously given.  PRL ID=I

> As a poll creator, I want the response for every attempt of a poll to be stored server-side and used in all poll result calculations so I can see the overall poll response. PRL ID=I

> As an end user or poll creator, I want to see poll results displayed as the total % of responses for each possible answer, so I can quickly compare the cumulative value of responses across all available answers. PRL ID=A

> As an end user or poll creator, I want to see poll results displayed as the total number of responses for each possible answer, so I can quickly see the overall response level and cumulative value of responses across all available answers.  PRL ID=A

> As an end user or poll creator, I want to see poll results displayed as the total % of responses for each possible answer in a bar chart, so I can quickly compare the cumulative value of responses across all available answers.  PRL ID=A
### De-scoped stories

> As a poll creator, I want to be able to enter a title and description for my poll so that I can provide context for the poll objective.  PRL ID=C

> As a poll creator, I want to be able to choose from any available poll options using a drop-down menu so that I can configure the poll easily. PRL ID=C
## Follow-on actions
Follow-on actions include demonstrating to the tool to the Cardiff University Learning Technology community and identifying a number of early adopters to begin testing and feedback to influence sprint 2.