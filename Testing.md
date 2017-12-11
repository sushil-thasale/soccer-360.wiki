# Testing
## Tests for User (username/password - alice/alice):
* ### A user related to another user
1. Login using the sample username and password.
2. Navigate to user home.
3. In the sidebar, click "Add Friends" button.
4. Search for the friends using a keyword (eg: 'charlie')
5. The system would list all the users related to the keyword.
6. From the displayed list, select the appropriate user and navigate to his/her profile page.
7. On the friends profile page, click on 'Follow +' to follow them.
8. If the selected user is already a friend, then you can click on 'Unfollow X' to unfollow that user.

* ### A user searches for list of domain objects that match a criteria
1. From User's home page, click on 'Add Favorties'. It would navigate to 'Update Favorites' page.
2. On that page, you can update the list of followed soccer leagues, teams and players.
3. To add a favorite player, select '+' button, which would navigate you to 'Search' page.
4. On search page, from the dropdown menu, select the type of object you are looking for. Select 'player' if you are looking for a player.
5. Type the player name and select 'Go'.
6. This would provide a list all the matching players.
7. Check the boxes againt the player names, in order to follow them.
8. Similar steps can be followed for adding leagues and teams to favorites list.

* ### A user views details of a particular domain object listed in the search results
1. On the User's home page, you can find a search button on the page header.
2. On clicking on that button, the app would navigate to 'Search' page.
3. On that page you can search for soccer leagues, team and players.
4. Select any item of interest to view the details about that item.

* ### A user views all domain objects related to the user
1. On the User's home page, you can find few dropdown lists on the side-bar.
2. Select 'leagues' button to get a list of leagues followed by that user.
3. Select 'teams' button to get a list of teams followed by that user.
4. Select 'players' button to get a list of players followed by that user.

* ### A user views all other users related to the user
1. On the User's home page, you can find few dropdown lists on the side-bar.
2. Select 'following' button to get a list of users followed by that user.
3. Select 'followers' button to get a list of followers of that user.

* ### A user related to a domain object
1. From User's home page, click on 'Add Favorties'. It would navigate to 'Update Favorites' page.
2. On that page, you can update the list of followed soccer leagues, teams and players.
3. To add a favorite player, select '+' button, which would navigate you to 'Search' page.
4. On search page, from the dropdown menu, select the type of object you are looking for. Select 'player' if you are looking for a player.
5. Type the player name and select 'Go'.
6. This would provide a list all the matching players.
7. Check the boxes againt the player names, in order to follow them.
8. Similar steps can be followed for adding leagues and teams to favorites list.

* ### A domain object related to another domain object
1. Search for you favorite league and navigate to the league profile.
2. Select 'Standings' tab to get the latest standings of that league.
3. Standings tab, list all the teams playing in that league.
4. Similariy, you can navigate to team details page and clic on 'Squad' tab.
5. The Squad tab would all the players playing for that team.

## Tests for Critic (username/password - bob/bob):
* ### Applying for critic
1. If you are a registered user, then you can apply for a critic role by send a request to the admin.
2. Request can be sent by clicking the 'Apply for Critic!' button on the user home page.
3. A user can become a critic only if his/her request is approved by the admin.

* ### Writing News/Analysis/Reviews
1. Navigate to league/team/player profile page.
2. Select 'News' tab.
3. On the News tab, select 'Post New Reviews' button to create a new post about that item.
4. Now you would be navigated to 'Create Post' page.
5. On that page you can provide a title, images url, youtube url and detailed analysis.
6. Select 'Post' to create the post.
7. Select 'Cancel' to cancel the post.
8. Clicking on 'Post' or 'Cancel' would navigate you to that item's profile page.
9. Now navigate to 'News' tab to view a list of reviews on that item.
10. Click on news link, to see a details news.

* ### Editing or Deleting News/Analysis/Reviews
1. Navigate to league/team/player profile page and select 'News' tab.
2. If the news were created by you, then the system would give you the option to edit/delete the post.
3. Select the 'cog' againt the news title to edit the post.
4. This would navigate you to 'Review Edit' page.
5. After making the changes, select 'Update' to update the changes.
6. Select 'Cancel' to cancel editing.

## Tests for Admin (username/password - admin/admin):
* ### List all users (not critics!)
1. Login as admin using the given username and password.
2. Once you login, you would be navigated to Admin home page.
3. On the left side bar, select 'User' button, to list all the users in the system.

* ### Delete a user
1. Navigate to users list.
2. Select 'X' button to remove the user from the system.

* ### List all critics
1. Login as admin using the given username and password.
2. Once you login, you would be navigated to Admin home page.
3. On the left side bar, select 'Critics' button, to list all the users in the system.

* ### Demote/Delete a critic
1. Navigate to critics list.
2. Select 'Remove' button to remove the critic from the system.
3. Select 'Demote' button to demote the critic to a normal user.

* ### List all pending requests
1. Login as admin using the given username and password.
2. Once you login, you would be navigated to Admin home page.
3. On the left side bar, select 'Pending Requests' button, to list all the requests from users to become a critic.

* ### Promote a user to critic
1. Navigate to 'Pending Requests' page.
2. Select to 'Accept' to promote the user to critic.

* ### Delete request
1. Navigate to 'Pending Requests' page.
2. Select to 'Reject' to delete the request.