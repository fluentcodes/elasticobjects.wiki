[Home](Home.md)
<hr/>

[Elastic Objects](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/EO.java) is the core of this project. Similar to Optional 
it wraps java objects, but add some additional features like a name map. 

It allows to add/read/remove element via path, add some sort features to objects and maps and and some [Type Information](Models). With its JSON Serialization class 
[EOToJSON.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/EOToJSON.java) 
and its counterpart, the JSON DeSerialization class 
[JSONToEO.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/JSONToEO.java) its possible 
* looseless serialization/deserialization
* to compare serialized JSON results on String level

Furthermore it stores additional information like log, a list of calls or debug level to the root element. 


This could be used to define communication between computers
via JSON Objects with 
* [typed data](Models.md)
* [method calls](Calls.md)
* log messages

Since the [configurations](Configurations) could be serialized to JSON, 
the source computer could offer all information necessary 
* create queries
* looseless deserialize the response. 

The implementation is a generic/generated application framework. The 
first version is in Java and defined classes are genereted. 

-----------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
