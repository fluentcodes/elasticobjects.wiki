[Home](Home.md)
<hr/>

[JSONToEO.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/JSONToEO.java)
offers JSON deserialization. With it's counterpart, the
[JSON Serialization](EOSerialization), it supports three different
[serialization types](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/eo/JSONSerializationType.java) :
* STANDARD
* SCALAR
* EO


It interpretes the following keys when mapping the JSON string to EO:
* data_
* (type)key: [typed data](Models.md)
* calls_: [method calls](Calls.md)
* log_: log messages

The deserialization with EO is not as fast as other frameworks, since each object is wrapped by an
EO object.

### EO Type Example

Here a simple example for a "typesafe json".

```
        final String jsnString = "{\"(BasicTest)_data\":{\"testFloat\":1.1}}";
        eo
                .add()
                .map(jsnString);

        assertEquals(BasicTest.class, eo.getModelClass());
        assertEquals(1.1F, eo.get("testFloat"));
```
<i>[Test](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/wiki/deserialization/Jsn.java) </i>





-----------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
