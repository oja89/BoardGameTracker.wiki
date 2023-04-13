# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*
## NOTE: getting matches from game, players, teams ... not implemented yet
![State-machine](https://github.com/oja89/BoardGameTracker/wiki/uploads/state-machine.png)


---

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>
Deployed on PythonAnywhere:
[http://oja89.pythonanywhere.com/apidocs/](http://oja89.pythonanywhere.com/apidocs/)

Backup-link: runs on Swagger locally:
[http://127.0.0.1:5000/apidocs/](http://127.0.0.1:5000/apidocs/)

---

## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: 
The mediatype we chose is Mason because it seemed like a good fit for our project.

Standard links:
* self
* profile (pages not done)
* edit
* collection

Custom links:
* delete : deletes the object using DELETE -method
* all-matches : link to MatchCollection, GET (gets all matches)
* add-match : link to MatchCollection, POST (use JSON to add new match)
* all-players: link to PlayerCollection, GET (gets all players)
* add-player: link to PlayerCollection, POST (use JSON to add new player)
* all-games: link to GameCollection, GET (gets all games)
* add-game: link to GameCollection, POST (use JSON to add new game)
* all-maps: link to MapCollection, GET (gets all maps for a game)
* add-map: link to MapCollection, POST (use JSON to add new map)
* all-rulesets: link to RulesetCollection, GET (gets all rulesets for a game)
* add-ruleset: link to RulesetCollection, POST (use JSON to add new ruleset)
* all-teams: link to TeamCollection, GET (gets all teams)
* add-team: link to TeamCollection, POST (use JSON to add new team)
* get-match: link to MatchItem, GET (gets the match, used to get there from match's results)
* get-game: link to GameItem, GET (gets the game, used to get there from game's map/ruleset)
* get-player: link to PlayerItem, GET (gets the player, used to get there from player_results)
* get-team: link to TeamItem, GET (gets the team, used to get there from team_results)

* Hotfixed: added BGT:rulesets, BGT:maps for games

Connectedness is achieved because from every state it is possible to get to any other state. This can be seen from the diagram.
Many of the custom links are used for that purpose.



---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Adding MasonBuilder for first item and solving problems|Markus|4h| 
|Match.py MasonBuilder stuff|Markus|4h|
|First draft of diagram|Markus|1h|
|Started OpenApi for functions|Markus|4h| 
|Game and Match OpenApi and Yaml|Markus|4h| 
|Started Ruleset and Map|Riina|4h|
|Finish Ruleset, Map and Team|Riina|6h|
|Add result resources (which we were meaning to drop)|Markus|3h|
|Add Mason and YAML where missing|Markus|3h|
|Diagram update, add connectedness|Markus|3h|
|Test and update readme|Markus|1h|
|Wiki update|Markus|1h|
|Match and other Mason and YAML stuff|Riina|5h|
|Fix tests|Riina|1h|
|Deploy online|Markus|1h|