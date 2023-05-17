# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The application is done using PyScript.
It is a Web client where user can browse the RESTful API more easily by clicking buttons.
It works for browsing the data, and deleting them (but editing or posting is still not implemented while writing).

There is very little hardcoded stuff, basically it shows all the controls that the response sends. 
(Except profile, which led to dead end).

It shows all items, and links to them too.
(At the time of writing it does not use schemas, so no empty fields...)

The Client is included in the repo.
It is running also online (like the whole project) in [http://oja89.pythonanywhere.com/pyscript/](http://oja89.pythonanywhere.com/pyscript/)


---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

The client SHOULD use all the resources, however POST and PUT are not currently implemented completely.
Authorization of the client is also not still implemented, but luckily there are still resources that don't need authing.

![use-cases](https://github.com/oja89/BoardGameTracker/wiki/uploads/use-case-diagram.drawio.png)

Recap from DL3:
|  Resource name       | Resource url                        | Resource description         | Supported Methods    | Client implementation |
|:-------------------: |:-----------------------------------:|:----------------------------:|:--------------------:|:-----------:|
|PlayerCollection      |`/api/player/`                       |show all players              |GET, POST             |GET         |
|PlayerItem            |`/api/player/<player>/`              |player info, number of matches|GET, PUT, DELETE      |GET, DELETE         |
|TeamCollection        |`/api/team/`                         |all teams                     |GET, POST             |GET         |
|TeamItem              |`/api/team/<team>/`                  |team info, number of matches  |GET, PUT, DELETE      |GET, DELETE         |
|GameCollection        |`/api/game/`                         |all games                     |GET, POST             |GET         |
|GameItem              |`/api/game/<game>/`                  |game info, show match dates   |GET, PUT, DELETE      |GET, (auth, so no delete)         |
|MapCollection         |`/api/game/<game>/map/`              |maps of a specific game       |GET, POST             |GET         |
|MapItem               |`/api/game/<game>/map/<map>/`        |map info, number of matches   |GET, PUT, DELETE      |GET, DELETE         |
|RulesetCollection     |`/api/game/<game>/ruleset/`          |rulesets of a game            |GET, POST             |GET         |
|RulesetItem           |`/api/game/<game>/ruleset/<ruleset>/`|ruleset info,number of matches|GET, PUT, DELETE      |GET, DELETE         |
|MatchCollection       |`/api/match/`                        |all matches                   |GET, POST             |GET         |
|MatchItem             |`/api/match/<match_id>/`             |match info, show results      |GET, PUT, DELETE      |GET, DELETE         |
|PlayerResultCollection|`/api/match/<match>/playerresult/`   |all playerresults of a match  |GET                   |GET         |
|PlayerResultItem      |`/api/match/<match>/playerresult/<p_res>/`|way to edit result            |GET, PUT, DELETE      |GET         |
|TeamResultCollection  |`/api/match/<match>/teamresult/`     |all teamresults of a match    |GET                   |GET         |
|TeamResultItem        |`/api/match/<match>/teamresult/<t_res>/`|way to edit result            |GET, PUT, DELETE      |GET         |


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

We did not do any designing for GUI beforehand.

We decided to place the main controls on top and use buttons inside the contents for travelling to items.
When looking at a collection, the texts are "normal" but when inside a single item they are in input boxes to allow editing.

We are using PyScript basic buttons for controls and items.
Here is couple of screenshots of the view:

Entry to site:

![Entry](https://github.com/oja89/BoardGameTracker/wiki/uploads/screenshots/entry.png)

Showing all matches:

![all-matches](https://github.com/oja89/BoardGameTracker/wiki/uploads/screenshots/all-matches.png)

Showing one match:

![first-match](https://github.com/oja89/BoardGameTracker/wiki/uploads/screenshots/first-match.png)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

Screen transitions follow the hyperlinks on the API, so they match the diagram shown in earlier deadline (hope I can fix that before meeting)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---
Code documentation of client (pyscript) is lacking.
Everything that exists there now is done by ourselves (lots of trial and error).
Most of the code snippets that we tested at some part were not working for our use.

Code in the main parts are mainly commented...

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

We don't have auxiliary stuff.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Deploy to PythonAnywhere|Markus|3h|
|API authing added|Markus|6h| 
|Telegram Bot starting|Riina|10h| 
|Telegram Bot - API functions|Markus|6h| 
|Admin (html + javascript)|Markus|2h| 
|Pyscript|Markus|6h|
|Pyscript base stuff|Markus|8h|
|Pyscript buttons and adding missing "self"s etc to API|Markus|8h|
|Wiki stuff|Markus|2h|