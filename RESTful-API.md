RESTful API
===========

Introduction
------------

User can use InFactory regardless of the development environment via RESTful API of InFactory. RESTful API is based on CRUD function on IndoorGML complex features. Users can create IndoorGML by writing their own indoor space information according to the predefined JSON(Javascript Object Notation) based form. And the JSON data is sent to InFactory's server via HTTP method requests-**PUT**/**GET**/**POST**/**DELETE**.

JSON format
-----------

All IndoorGML complex features can be represented by this JSON format. Those are described at the other page. [JSON-format](https://github.com/STEMLab/InFactory/wiki/RESTful-API)

How to use
----------

First of all, user need to implements their own client program which sends Http requests to the server. If there is no client program, I recommend to use [InSomnia](https://insomnia.rest/), which is the debug tool for RESTful API with sending Http request to the server program.

### URL

InFactory is executed at the local. So the base url is `http://localhost:(the port number used)/`. I will describe base url as (base url) at the below items. Follow Items are the urls which will be used for requests.

-	Document : `(base url)/documents/(Document Id)`
-	Indoorfeatures :`(base url)/documents/(document Id)/indoorfeatures/(id of Indoorfeatures)`
-	PrimalSpaceFeatures : `(base url)/(document Id)/primalspacefeatures/(id of PrimalSpaceFeatures)`
-	MultiLayeredGraph : `(base url)/(document Id)/multilayeredgraph/(id of MultiLayeredGraph)`
-	CellSpace : `(base url)/(document Id)/cellspace/(id of CellSpace)`
-	CellSpaceBoundary : `(base url)/(document Id)/cellspaceboundary/(id of CellSpaceBoundary)`
-	SpaceLayers : `(base url)/(document Id)/spacelayers/(id of SpaceLayers)`
-	SpaceLayer : `(base url)/(document Id)/spacelayer/(id of SpaceLayer)`
-	Nodes : `(base url)/(document Id)/nodes/(id of Nodes)`
-	Edges : `(base url)/(document Id)/edges/(id of Edges)`
-	State : `(base url)/(document Id)/state/(id of State)`
-	Transition : `(base url)/(document Id)/transition/(id of Transition)`

### Http method

##### PUT

##### GET

##### POST

##### DELETE
