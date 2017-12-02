# Project Description

## Purpose: 
The goal of this project is to develop a cloud-based, mobile and tablet friendly web application for soccer fans. The main purpose of this website would be to provide an online solution to the information needs of the soccer fans and followers across the world and enhance user experience by providing highly interactive GUI. This website would provide live scores of ongoing soccer games in Europe. It would also provide detailed information about the game, leagues, national teams, clubs and the players. It would also keep the users updated by providing timely news about their favorite clubs and players. 

## Proposed System: 
This website would provide a robust web based solution with flexibility of customization to satisfy the specific information needs of soccer fans. This system would efficiently manage the favorite leagues, clubs or players of the registered user and provide instant access to the any related information they need. This system would therefore reduce the time spent by fans, since all the necessary information would be available at a single place. 

## Features: 
* To allow users, critics and admin to login using username and password. 
* To allow users and critics to create and maintain their personal profile.
* To search for leagues, clubs, national team, players and friends.
* To allow users to follow other users, critics, favorite leagues, clubs and players.
* To message friends.
* To allows user to update and delete their favorite leagues, clubs and players.
* To view tops new, tweets, match analysis and related videos of their favorite teams and players on their wall.
* To view live scores, match facts, line-up, stats of ongoing matches in Europe.
* To view team standings in different leagues.
* To view club profile and statistics.
* To view player profile and statistics.
* To chat with other fans while watching live scores.
* To create events. They can also invite friends. A person can invite only his friends. A person cannot join without invitation.
* To allows critics to submit match highlights, match summary or match analysis videos. Normal user cannot do that.
* A user must issue a request to admin if he/she wants to a match critic.
* Admin can create, update and delete critics and users.
* Admin can add, update and delete leagues, team and players.
 
## The potential domain objects are as follows:
* National teams
* Soccer Leagues
* Clubs
* Players
* Managers

## The potential human users are as follows:
* Anonymous users or guests
* Registered users
* Critics
* Admin

## The goals the user could accomplish using this Website are as follows:

### 1.	Anonymous users or guests:
* Search for leagues, clubs, national team, players
* View live scores, match facts, line-up, stats of ongoing matches in Europe.
* View league table or team standings in different leagues. 
* View club profile and statistics. 
* View player profile and statistics.

### 2.	Registered Users:
* Search for leagues, clubs, national team, players
* View live scores, match facts, line-up, stats of ongoing matches in Europe.
* View league table or team standings in different leagues. 
* View club profile and statistics. 
* View player profile and statistics.
* To allow users to follow other users, critics, favorite leagues, clubs and players.
* To message friends.
* To allows user to update and delete their favorite leagues, clubs and players.
* To view tops new, tweets, match analysis and related videos of their favorite teams and players on their wall.
* To chat with other fans while watching live scores.
* To create events. They can also invite friends. A person can invite only his friends. A person cannot join without invitation.

### 3.	Critics:
* (a-k) Same as registered user.
* Additional functionality:  Issue a request to admin if he/she wants to a match critic, 
* Submit match highlights, match summary or match analysis videos which would be displayed on teams or players profile.	

### 4.	Admin:
* CRUD users: List/create/update/delete registered users and critics.
* CRUD leagues, clubs, national teams, players, managers.
* CRUD user events.
* CRUD news, tweets, status updates, match analysis.

## Users relationship with other Users:
* A user can follow other user.
* A user can follow a critic.
* A user can message other user.
* A user can message a critic.
* A user can block/unfollow other user.
* A critic can block/unfollow any user.
* A user can invite other users to join a event.

## User relationship with domain objects:
### 1.	Registered User:
* User can follow/unfollow leagues.
* User can follow/unfollow national team.
* User can follow/unfollow clubs.
* User can follow/unfollow players.
* User can follow/unfollow managers.

### 2.	Critics:
* Same as registered user.
* Additional relationship: Critic can post tweet or match analysis and tag leagues, national teams, clubs or managers.

### 3.	Admin:
* Admin can list, update, delete leagues.
* Admin can list, update, delete games.
* Admin can list, update, delete clubs.
* Admin can list, update, delete national teams.
* Admin can list, update, delete players.
* Admin can list, update, delete managers.
* Admin can list, update, delete events.

## Domain object relations with other domain objects:
* a.	League has clubs.
* b.	Club has players.
* c.	Club has a manager.
* d.	Player plays for a club.
* e.	Player plays for National teams.
* f.	National team has players.
* g.	National team has a manager.
* h.	Manager manages the club.
* i.	Manager manages the national teams.
* j.	Manager manages the players.