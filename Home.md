# Elastic Objects


>... while you're programming, you are learning. It's often the case that it can take a year of programming on a project before you understand what the best design approach should have been ...
>
> -- <cite>Martin Fowler</cite>


## What you find here
The project Elastic Objects contains of two things
* The generic object wrapper [EO](ElasticObjects)
* Generic [Call](Calls)-classes with methods using [EO](ElasticObjects) as input

EO is to **store** and **access** things via path like in a file system. The value types are part of the name references
Model and Field [configurations](Configuration).

The Calls define what to **do**. The methods read or write data to [EO](ElasticObjects).
The properties of a call could reference via name to a [configurations](Configuration).

### Communication
EO with its JSON format is developed to allow a looseless dynamic communication between computers. Only one end point has to be defined to make communication work. 

When I implement the example-springboot module I received an error in my SpringRunner-Test with a template. This error shows directly the strength of the communication.

#### The Request
This request contains only one call, which will refer to the TemplateConfig-Entry with name "ConfigKeysCall_LinkListHtml" which reference to a file "ConfigKeysCall_LinkListHtml.tpl" on the server. 
```
{
  "(List)_calls": {
    "(TemplateResourceCall)0": {
      "configKey": "ConfigKeysCall_LinkListHtml",
      "overwrite": false
    }
  }
}
```

This template just creates a html page containing link list for the keys of a configuration. 

#### The Response

The result I've received showed me not only that I have an error on clientside, but also what was the error. 
```
{
  "(LogLevel)_logLevel": "WARN",
  "(List)_calls": {
    "(TemplateResourceCall)0": {
      "configKey": "ConfigKeysCall_LinkListHtml",
      "overwrite": false
    }
  },
  "(LogLevel)_errorLevel": "ERROR",
  "(List,String)_logs": {
    "0": "ERROR - 2020-08-21T10:27:17.918342 - Problem executing call for 0: Null matching file in classpath for 'input/calls/configs/ConfigKeysCall_LinkListHtml.tpl'."
  }
}
```

With this information it was easy to find the solution: I've defined the template and the template configuration in the test resources. But I start a SpringBoot webserver in the test who don't know the test resources. 

So to move configuration and template to main is enough to solve the error. 

### Generic Object Access

<img src="./eisenSmall.png" width="200" hspace="10" vspace="10" alt="Transforming objects ...." align="right">

The core of Elastic Objects is rather small
with 160 KB and no relevant dependencies. It
offers a lot of flexibility to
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
One can handle complex solution generating a core application instead of scrubbing code.

The [template mechanism](Templates) offers
some specialities.
Superficially it's just some text with
* placeholders ($&#91;some path]) and
* calls ($&#91;(TemplateResourceCall(templateKey)"/])

but
* results could be editable and
* data could be loaded data with calls.

The builder I use for ElasticObjects will be provides as separate module. 
<br clear="right" />


### Links
* http://alteseite.schiffshistorisches-archiv.de/uploads/media/Deckschrubben.pdf
* https://www.heise.de/developer/artikel/Low-Code-Low-Quality-4134288.html
* https://de.wikipedia.org/wiki/Modellgetriebene_Softwareentwicklung
* https://levelup.gitconnected.com/how-to-use-technical-debt-in-your-favor-98bae475ba68
* https://commons.wikimedia.org/w/index.php?search=Eisen+herstellung&title=Special%3ASearch&go=Go#/media/File:Fotothek_df_tg_0000590_Metallurgie_%5E_Probierkunst_%5E_Silber_%5E_Erz_%5E_Brennofen_%5E_Test_%5E_Blasebalg.jpg

----
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
