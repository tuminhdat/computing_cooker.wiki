**Use case:** Recipe management

**Primary actor:** User
**Goal in context:** to let users create recipe details.
Preconditions: user has to login to use all features and it will allow the user to create the menus
Trigger: in the profile page, the user can see a section that belongs to the recipe. Users can click to view, edit, or delete recipes.
Scenario:
User goes to profile page
User can click the create recipe button, which will direct them to a create form. From there, user can create the new recipe
User input the recipe details then click submit. This time, the page will redirect the user to the user info page, which contains the new recipe user had added
In the profile, user can click on the recipe name to view the recipe details.
User can click the edit button, which directs to the edit form. User can then edit the details of recipe
When a user finishes inputting the new information, he/she can click the submit button, which will direct him/her back to the profile page. The updated recipe will appear here
When the user clicks the delete button, the recipe will be deleted.
Exceptions:
User does not need to input a description.
Priority: must be implemented
When available: Second iteration
Frequency of use: Many times per day
Channel to actor: Through web page interface
Secondary actors: currently don’t have
Channels to secondary actors: currently don’t have
Open issues:
It should display the message when the user creates, edits or deletes the recipe.


Use case: Menu management
Primary actor: User
Goal in context: to let users create their new menu and add their recipes or other people recipes into the menu
Preconditions: user has to login to use all features and it will allow the user to create the menus
Trigger: in the profile page, the user can see a section that belongs to the menu. Users can click to view, edit, or delete menu.
Scenario:
User goes to profile page
User clicks create menu and it will redirect user to create form 
User inputs info of menu and click “next”
User can add or delete recipes into or out of the menu and click finish. It will redirect user to profile page
In profile page, user can click edit and it will redirect user to edit form
User inputs info of menu and click “next”
User can add or delete recipes into or out of the menu and click finish. It will redirect user to profile page
In profile page, user can click delete which will delete the menu
Exceptions:
User does not need to input Description for menu
When creating menu, user does not need to add recipe
Priority: must be implemented
When available: Second iteration
Frequency of use: Many times per day
Channel to actor: through web page interface
Secondary actors: currently don’t have
Channels to secondary actors: currently don’t have
Open issues:
What if the user does not login and still wants to view the menu?
After creating or deleting successfully, it should return a message to user
Display error if user does something inappropriate. 
