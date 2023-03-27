# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

## RESOURCES TO BE MODIFIED IN DL4:
Rulesets and maps no longer their own resource, but a part of game.
(Game -> add ruleset, Game -> edit ruleset etc...)
PlayerResults and TeamResults no longer their own resource, now a part of match.
(MatchCollection -> add match should add result rows, Match -> edit results edits them)

|  Resource name       | Resource url                        | Resource description         | Supported Methods    | Implemented |
|:-------------------: |:-----------------------------------:|:----------------------------:|:--------------------:|:-----------:|
|PlayerCollection      |`/api/player/`                       |show all players              |GET, POST             |YES          |
|PlayerItem            |`/api/player/<player>/`              |player info, number of matches|GET, PUT, DELETE      |YES          |
|TeamCollection        |`/api/team/`                         |all teams                     |GET, POST             |YES          |
|TeamItem              |`/api/team/<team>/`                  |team info, number of matches  |GET, PUT, DELETE      |YES          |
|GameCollection        |`/api/game/`                         |all games                     |GET, POST             |YES          |
|GameItem              |`/api/game/<game>/`                  |game info, show match dates   |GET, PUT, DELETE      |YES          |
|MapCollection         |`/api/map/`                          |all maps, show info           |GET                   |YES          |
|MapCollection         |`/api/game/<game>/map/`              |maps of a specific game       |GET, POST             |YES          |
|MapItem               |`/api/map/<map>/`                    |map info, number of matches   |GET, PUT, DELETE      |YES          |
|MapItem               |`/api/game/<game>/map/<map>/`        |map info, number of matches   |GET, PUT, DELETE      |YES          |
|RulesetCollection     |`/api/ruleset/`                      |all rulesets                  |GET                   |YES          |
|RulesetCollection     |`/api/game/<game>/ruleset/`          |rulesets of a game            |GET, POST             |YES          |
|RulesetItem           |`/api/game/<game>/ruleset/<ruleset>/`|ruleset info,number of matches|GET, PUT, DELETE      |YES          |
|RulesetItem           |`/api/ruleset/<ruleset>/`            |ruleset info,number of matches|GET, PUT, DELETE      |YES          |
|MatchCollection       |`/api/match/`                        |all matches                   |GET, POST             |YES          |
|MatchItem             |`/api/match/<match_id>/`             |match info, show results      |GET, PUT, DELETE      |YES          |
|PlayerResultCollection|`/api/player/<player>/result/`       |all results of a player       |GET                   |YES          |
|PlayerResultCollection|`/api/match/<match>/playerresult/`   |all playerresults of a match  |GET                   |YES          |
|PlayerResultItem      |`/api/match/<match>/playerresult/<p_res>/`|way to edit result            |GET, PUT, DELETE      |NO           |
|TeamResultCollection  |`/api/team/<team>/result/`           |all results of a team         |GET                   |YES          |
|TeamResultCollection  |`/api/match/<match>/teamresult/`     |all teamresults of a match    |GET                   |YES          |
|TeamResultItem        |`/api/match/<match>/teamresult/<t_res>/`                                   |way to edit result            |GET, PUT, DELETE      |NO           |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: 
Testing was very helpful on finding problems while fixing the files with Pylint.
We also noticed that our PUT errors had no rollback thanks to failing lots of tests.'
We found a small problem from the code given in exercises, `if not request.json` raises error 400 instead of 415.
After a bit of testing we found that `if not request.mimetype == "application/json"` works correctly and gives 415.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: 
Addressability: 

There are URIs for each of the resources, and the routes are logical.
* For example, 
* `/api/game/` gives list of games.
* `/api/game/CS:GO/` gives information of game named CS:GO.
* `/api/game/CS:GO/map/` gives maps of CS:GO
* `/api/game/CS:GO/map/1/` gives information of a map in CS:GO (name is not used, because it is not defined unique)
* `/api/game/CS:GO/ruleset/` gives rulesets of CS:GO
* `/api/game/CS:GO/ruleset/1/` gives information of a ruleset in CS:GO
* `/api/map/` can also be used to see all maps for all games 
* `/api/ruleset/` can be used to see all rulesets for all games

Uniform interface: 

Standard GET, POST, PUT and DELETE are used, no custom controls:
* If you would like to check what games exists, using GET on `/api/game/` gives you all games.
* If you like to add a game, using POST on `/api/game/` with a game name in json `{"name":"Chess"}` adds a new game to database.
* If you want to change the name of the game, using PUT on `/api/game/Chess/` with json `{"name":"Checkers"}` changes the name to "Checkers".
* If you want to delete the game, using DELETE on `/api/game/Checkers/ `deletes it.

Statelessness: 

No "next" or "previous" commands. It doesn't matter where the URL is called, the result is always the same regardless of the client if the database itself has not been changed.



---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: 
We have converters for almost all resources:
* PlayerConverter; "player", uses player name
* MatchConverter; "match", uses match id
* GameConverter; "game", uses game name
* TeamConverter; "team", uses team name
* RulesetConverter; "ruleset", uses ruleset id
* MapConverter; "map_", uses map id (not name, because we changed name to be not unique so that different games can have same name), also "map_" instead of "map" because "map" is already used in python.

Results have no converter, but mainly because they are not fully implemented yet.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: 
Our project has quite simple datastructures, and the schemas are loose.
We only check that values are numbers or text, not their length.
Only schema using format is on "Match" where date is checked with date-time.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *To access data with less bandwidth usage all big data queries are cached for 30 seconds. These are gets from: GameCollection, RulesetCollection, MapCollection, MatchCollection, PlayerCollection, PlayerResultCollection, TeamCollection

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:----------------------------------------: |:----------:|:----------------:|
|Project layout update|Markus|2h| 
|Player resource to work with GET|Markus|2h|
|Adding and then removing MASON builders|Markus|1h|
|Other methods for Player|Markus|1h|
|Add first pytest module|Markus|1h| 
|Check caching and authentication|Riina|1h|
|Add serializations and schemas for all|Riina|1h| 
|Implement Match-resource and methods|Riina|2h|
|Implement first version of maps and rulesets for games|Riina|2h|
|Reworked the ruleset and map searching|Markus|2h|
|Add results to API|Markus|2h|
|Rework player and team pages|Markus|1h|
|Tests, debugging, error handling|Riina|8h|
|Fixing issues with routing|Markus|2h|
|Results routings, wiki update|Markus|2h|
|Pylint testing, cleaning and documenting|Markus|4h|
|Final test updates, pylint for tests|Riina|5h|
