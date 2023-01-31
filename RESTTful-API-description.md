# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 

We decided to create BoardGameTracker to fulfill our needs of tracking statistics of board game matches.

Combined with surrounding infrastructure, BoardGameTracker aims for creating a convenient way to save, compare and visualize statistics and results for their offline or online games. The scores can be added via different methods (Web, Telegram-bot) and statistics can be viewed through web service. 

The API is built to be flexible, so that it can be used for different types of games, for example CS:GO, Kyykkä, Terraforming Mars and Carcassonne.
The API supports adding of different games, with options for different rulesets and maps. Users will be able to input match results, and add players to those matches and look for other users match histories.

By combining the API with a database, and visualization tools the users can see their statistics and create nice graphs from their recent matches.
Also matchmaking and ELO-system can be added by adding components to the system.



---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2:

Main function of the API is to allow users to input game results. As the motivation for our API is boardgame "Terraforming Mars", we need to get concepts for saving the important data. To allow this API to be used with other games too, these names should be as general as possible. We have selected Kyykkä and CS:GO as other examples for this API to be compatible with.

The main concept is a _MATCH_. 

Every match has a _DATE_, number of _TURNS_ the game lasted and the _GAME_ that was played.
_GAMEs_ have different _MAPs_ and _RULESETs_.
One or more _TEAMs_ participate in matches, and they have finishing _ORDER_ and the _TEAM_POINTS_ of a team.
Every _TEAM_ has one or more _PLAYERs_ that can also score _PLAYER_POINTS_ individually.
Users are able to add matches and edit matches they have added.

In Terraforming Mars the corporation of player can indicated with _TEAM_, so that it is also compatible with CS:GO. 
In CS:GO there should be many players in the same team. 
Both _PLAYERs_ and _TEAMs_ can score points. 
In Terraforming Mars the player has same number of points as the team but in CS:GO and Kyykkä the teams' points and the players scores are not directly connected.

_TEAM_POINTS_ tracks the final score of the match while _PLAYER_POINTS_ has the individual scores for each player. 
These values are added to API while adding the results of a match (if the game has points) and editable for the user who added the match.

Different _GAMEs_ have their own needs for additional fields. Users are able to add new games to the API.  

Terraforming Mars has different "expansions", those could be tracked with _RULESET_ to keep the name compatible with CS:GO as well. These rulesets should be selectable in the client, however it might be easier to start with having only the names of rulesets in the API. Each game has their own selection of rulesets. The ruleset is selected or added by the user adding the match, and the selection is also editable for the user who added the match.

_MAPs_ works similarly to _RULESETs_; every game has one or more maps. These can be selected or added by the user adding the match results.

_TURNS_ will be used to track the length of the game, in case of Terraforming Mars this is the number of Generations that the match lasted.
This value is also added by the user adding the results of a match, and modifiable for the user.

![Relationmodel](https://github.com/oja89/BoardGameTracker/wiki/uploads/relationmodel.png)

---------------



---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 

### Telegram-bot for inputting data

A bot that can simplify recording of matches. User selects to add a match. The client provides the user list of possible games and the possibility to create a new game. User adds the players (possibly from a list of recent players) and their order, points and teams (or which fields are needed for that game). The client sends the information to the API and it is saved to the database.

### Web interface where users can check through the data and look at statistics and previous matches.

User can look through the match histories of theirselves or of other players. The user can select a user and the client fetches the match history for that player from the database. 

Another service could be used to create graphs from that data to visualize the data, or to create lists of top scores.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: 

### BoardGameStats
We found an app that works similarly to our API, https://www.bgstatsapp.com/ but there is no documentations for its API.
The app also costs a few euros, so we did not test it.

### Kyykka-Data-API
Other a fairly similar score tracking Restful API is for example https://github.com/hyvonhan/Kyykka-Data-API which is used to collect game statistics from kyykkä matches. It was created for the programmable web project course in 2019. It is used to track player scores.

The API has six different resources and all of them have unique URIs so same query gives same result every time. As a communication method it uses HTTP and GET, PUT, POST and DELETE and the resources are in json.  The API also uses hypermedia to deliver the available actions of the resource to users. The client is web-based, where one is able to see all the games in database and add new games and their statistics. 

As described earlier, this API was done for this course, so it may not be live. Nevertheless, it could be much of use for players of kyykkä and for the fans who want to keep track of their favourite players’ scores.

 
### GameScorekeeper
GameScorekeeper API https://docs.gamescorekeeper.com/ saves data from Esports matches and it has two different APIs available. First API is the REST API, which gives all data from the past and starting times for upcoming matches. One needs an unique token to access the data. The second API is the Live Data API, where user is able to establish a websocket connection and retrieve statistics in real time. To access live data in this API one needs to access URI such as wss://host/v1/liveapi/<fixtureId> and an unique token is also needed to access the data. It has many clients such as: grid, transient, betway, pinnacle and draftkings.





---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Clone the repo and wiki, setup gh cli and git bash on own PC|Markus|2h| 
|Write down concept of the project for other members|Markus|1h| 
|Find related works|Markus|1h| 
|Write API overview|Markus & Riina|2h|
|Write Main concepts|Markus & Riina|2h|
|Write API uses|Markus|1h|
|Write related works|Riina|1h|
|Revisit after starting designing the database|Markus|1h|