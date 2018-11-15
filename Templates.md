[Home](Home) - [Calls](Calls)
<hr/>


## Summary

A template is a text containing 
* [Calls](Calls) with a &lt;call&gt; tag.
* Variables from EO
which will be interpreted when processed by 
[TemplateCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCall.java).

|Description|value|
| --- | --- |
|super class| [CallIO.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/CallIO.java) |
|configuration| [TemplateConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/TemplateConfig.java) extends [FileConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/FileConfig.java)  |
|json configuration| [TemplateConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/TemplateConfig.json) |
|methods|execute|
|config key | templateKey |
|fixed keys |
|variable keys | content, loopPath, keep, if, path, mapPath |


## Test Examples
In the 
[test](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/) 
section there are several examples showing the usage.  

### Direct Usage
In 
[TemplateCallSimpleTest.executeDirectContent](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCallSimpleTest.java#L24)
there is a template call with a String. 
+ create a new TemplateCall with configsCache
+ add a String as template via setContent
+ execute with an [Elastic Object](ElasticObjects).

### With a Configuration Key
The test
[TemplateCallSimpleTest](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCallSimpleTest.java#L50)
show a more complex scenario: 
The associated template 
[SimpleInsertWithPathAndJson.tpl](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/templates/SimpleInsertWithPathAndJson.tpl)
contain a call reading a json file with key [SimpleInsertWithPath](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/JsonConfig.json#L11).

So it loads at first the json data from
[SimpleInsertWithPath.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/data/SimpleInsertWithPath.json).

### Template Loading Data
The test
[TemplateCallSimpleTest](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCallSimpleTest.java#L50)
show a more complex scenario: 
The associated template 
[SimpleInsertWithPathAndJson.tpl](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/templates/SimpleInsertWithPathAndJson.tpl)
contain a call reading a json file with key [SimpleInsertWithPath](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/JsonConfig.json#L11).

So it loads at first the json data from
[SimpleInsertWithPath.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/data/SimpleInsertWithPath.json).

--------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
