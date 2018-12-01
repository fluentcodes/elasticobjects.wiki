[Home](Home.md)
<hr/>

[EO](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/EO.java)
is the core of the project ElasticObjects.

Similar to Optional
it wraps java objects, but add some additional features like a name map. 

It allows to add/read/remove element via path, add some sort features to objects and maps and and some [Type Information](Models).
<table><tr><td>
<i>[Test](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/wiki/eo/SetValue.java) </i>
</td></tr></table>

        EO child = eo.add("level0/level1/level2/key")
                .set("value");
        assertEquals("value", child.get());
        assertEquals("value", eo.get("level0/level1/level2/key"));

With its [JSON serialization](EOSerialization) and
and [ deserialization](EODeserialization) it offers
communications between .


Furthermore it stores additional information like log, a list of calls or debug level to the root element. 


This could be used to define communication between computers
via JSON Objects with 
* [typed data](Models.md)
* [method calls](Calls.md)
* log messages


-----------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
