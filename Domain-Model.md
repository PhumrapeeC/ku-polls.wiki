## KU Polls Domain Model
![KU Polls Domain Model](https://github.com/PhumrapeeC/ku-polls/assets/96933716/d16cb930-e0bf-460a-af9d-91a8ff336c3c)
## Components
*    **User** : a user in the system.
*    **Question** : Represents a poll question.
*    **Choice** : the available choices for a poll question.
*    **Vote** : a user's vote for a specific choice.

## Relations
*    **Choice - Question Relationship** : Choices are elements within Questions. A Question can encompass multiple choices, 
but a Choice exclusively belongs to one Question.
*    **Vote - Choice Relationship** : Votes are determined based on choices. Each Vote includes the selection made by a specific user for a particular question, to which the chosen option belongs.
*    **Vote - User Relationship** : Votes include information about the User, identifying the user who made the choice. Each Vote contains the choice made by a specific user for a particular question, and this association is preserved.