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
Main function of the API is to allow users to input game results. 
The main concept used is a "Match". 

Every match has _at least_ a date, game, one or more players, and the finishing order of players. 

Main motivation for our API is boardgame "Terraforming Mars", and for that we need more fields.
To allow this API to be used with other games too, these names should be as general as possible.
Board
Corporation
Expansions
Victory points
Generations
(Length)
(Starting player)

However, as we aim to make the API flexible, these names should be more general so the fit to other games as well.



User are able check the statistics for matches, and find answers to questions like:
When have I last won?
Which corporation has the highest win%?
How many generations on average does the game last with 3 players?

General:
XML -link Drawio [Drawio xml-link](https://github.com/oja89/BoardGameTracker/blob/master/Diagrams/Resource-diagram.drawio)

URL -link Drawio [Dravio url](https://app.diagrams.net/#Hoja89%2FBoardGameTracker%2Fmaster%2FDiagrams%2FResource-diagram.drawio)

Boxes:
XML -link Drawio [Drawio xml-link](https://github.com/oja89/BoardGameTracker/blob/master/Diagrams/BaseDesign.drawio)

URL -link Drawio [Dravio url](https://app.diagrams.net/#Hoja89%2FBoardGameTracker%2Fmaster%2FDiagrams%2FBaseDesign.drawio)




^^ save that as png too and link here

---------------

Resources:
Main resource:
**Match** - a match has a date, players, their placing (1st, 2nd...) and their points (should be shown in case of a tie in points)

Stuff needed:
Game* - Which game is played (selection of the game has effect on extra questions: expansions, corporations, generations)

Players - list of players whose stats have been saved. Nick should be unique.

Points - Results of the games (how many points has the player at the end of game)

"Corporation" *change name - in TM the player uses different corporations, these should be tracked too so end user can see if some corporation is op. In chess white or black?

Expansions - Carcassonne and Terraforming Mars have different expansions. There should be possibility to select multiple choices, in case of TM: Corporate Era, Prelude, Venus Next, Colonies, Turmoil

"Board" - Terraforming Mars has (officially) Tharsis, Hellas and Elysium (+unofficial)

Date - At least the date of the game, maybe time too?

"Generations" - Turns? How long was the game (not time, but the rounds)

Length - Duration of the game (time)

Starting player - player who started the game?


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

A bot that can be used for inputting data from games. Select game, add players, select additional options.

### Website for stats

Web interface where users can check through the data and look at statistics and previous matches.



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

Similar:
https://www.bgstatsapp.com/



Stuff done already on PWP:

Kyykkä https://github.com/hyvonhan/Kyykka-Data-API 

A similar score tracking Restful API is for example https://github.com/hyvonhan/Kyykka-Data-API which is used to collect game statistics from kyykkä matches. It was created for the programmable web project course in 2019. It is used to track player scores by themselves and their fans.
The API has six different resources and all of them have unique URIs so same query gives same result every time. As a communication method it uses HTTP and GET, PUT, POIST and DELETE and the resources are in json.  this API, the client is web-based, where one is able to see all the games in database and add new games and their statistics. 


GameScores (squash) https://github.com/jolammi/GameScoresAPI/wiki/RESTTful-API-description

Not for boardgames, but some onlinestuff:

https://docs.gamescorekeeper.com/

Amazon leaderboard stuff: https://developer.amazon.com/docs/leaderboardsandtournaments/game-api-ref.html

Google Play leaderboard: https://developers.google.com/games/services/web/api/scores/get

More related to boardgames, but not directly on this purpose:

 api for listing games from BoardGameGeek: https://github.com/crustymonkey/py-bgg



---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Clone the repo and wiki, setup gh cli and git bash on own PC|Markus|2h| 
|Write down concept of the project for other members|Markus|1h| 
|Find related works|Markus|1h| 
|||| 
|||| 