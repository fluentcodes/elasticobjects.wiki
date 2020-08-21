# Elastic Objects

>
>... while you're programming, you are learning. It's often the case that it can take a year of programming on a project before you understand what the best design approach should have been ...
>
> -- <cite>Martin Fowler</cite>


## What you find here
The project Elastic Objects contains of two things
* The generic object wrapper [EO](ElasticObjects)
* Generic [Call](Calls)-classes with methods using [EO](ElasticObjects) as input

EO is to **store** and **access** things via path like a kind of drive. The value type references
via named
by Model and Field [configurations](Configuration).

The Calls define what to **do**. The methods read or write data to [EO](ElasticObjects).
The properties of a call are referenced via name to a [configurations](Configuration).

Elastic Objects is a small application framework. This
means it has no dependencies to other framework
but could easily added to a solution or web framework.

### Generic Object Access
<img src="./eisenSmall.png" width="200" hspace="10" vspace="10" alt="Transforming objects ...." align="right">
The core of Elastic Objects is rather small
with 240 KB and no relevant dependencies. It
offers a lot of flexibility
navigate through objects via path.

So one can use [EO](ElasticObjects) for some object compare,
merge or transform.

<br clear="right" />

### Intentions


#### [Generate code](GenerateCode)

The original intention starting Elastic Objects
<img src="./scrubbing.jpg" width="200" hspace="10" vspace="10" alt="code scrubbing in an agile team ;-)" align="right">
was to generate code and documentation
from some
meaningful design specifications in Excel.
 One can handle
 complex solution generating
 a core application
 instead of scrubbing code.

The [template mechanism](Templates) offers
some specialities.
Superficially it's just some text with
* placeholders ($&#91;some path]) and
* calls (&lt;call execute="TemplateCall.execute(templateKey)"/&gt;)

but
* results could be editable and
* data could be loaded data with calls.

The builder I use for ElasticObjects will be provides as separate module soon. You will find one or other call comment tag within the code here e.g. 
[EO_STATIC.java](https://github.com/fluentcodes/elasticobjects/blob/65615353f611170b1525198f1807778164ce4105/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/EO_STATIC.java#L117)
. A builder for some SpringBoot sample application follows later. 

#### [Application Services](WebService)
<img src="./zeigertelegraphSmall.png" width="200" width="200" hspace="10" vspace="10" align="right" alt="Old style communication" /> With serialization and deserialization for EO and
to add a list of calls one can
implement application services.
With the configurations
in json format a client know, what can be called in a
request and what types are used in the response.

A rather simple example integrating elasticObjects to 
Spring boot are provided in a 
[separate repository](https://github.com/fluentcodes/eo-example-springboot). 
The EO endpoint is defined in 
[EOController.java](https://github.com/fluentcodes/eo-example-springboot/blob/master/src/main/java/org/fluentcodes/projects/elasticobjects/web/EOController.java),
the configuration endpoints in 
[ConfigController.java](https://github.com/fluentcodes/eo-example-springboot/blob/master/src/main/java/org/fluentcodes/projects/elasticobjects/web/ConfigController.java).

One can define different endpoints if needed. The functionality is testable without any web frameworks. 

<br clear="right" />


### Links
* http://alteseite.schiffshistorisches-archiv.de/uploads/media/Deckschrubben.pdf
* https://www.heise.de/developer/artikel/Low-Code-Low-Quality-4134288.html
* https://de.wikipedia.org/wiki/Modellgetriebene_Softwareentwicklung
* https://levelup.gitconnected.com/how-to-use-technical-debt-in-your-favor-98bae475ba68
* https://commons.wikimedia.org/w/index.php?search=Eisen+herstellung&title=Special%3ASearch&go=Go#/media/File:Fotothek_df_tg_0000590_Metallurgie_%5E_Probierkunst_%5E_Silber_%5E_Erz_%5E_Brennofen_%5E_Test_%5E_Blasebalg.jpg

----
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
