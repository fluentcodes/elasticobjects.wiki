[Home](Home) - [Calls](Calls)
<hr/>


## Summary

A template is a text containing 
* [calls](Calls) with &lt;call&gt; tags.
* variables from EO with $[path].

These active elements will be processed by 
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

#### Direct Usage
In 
[TemplateCallSimpleTest.executeDirectContent](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCallSimpleTest.java#L24)
there is a template call with a String. 
+ create a new TemplateCall with configsCache
+ add a String as template via setContent
+ execute with an [EO](ElasticObjects).

```
       final TemplateCall action = new TemplateCall(TestObjectProvider.EO_CONFIGS_CACHE);
        action.setContent("key='$[key]'<call path=\"level0/level1\">level0/level1/key='$[key]'</call>");

        final EO root = TestObjectProvider.create();
        root.add("key").set("value");
        root.add("level0/level1/key").set("value with path");

        final String result = action.execute(root);
        Assert.assertEquals(INFO_COMPARE_FAILS, "key='value'level0/level1/key='value with path'",result);
```
<i>[Test](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/wiki/templates/DirectCall.java) </i>


#### Template Loading Data
The test
[TemplateCallSimpleTest](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCallSimpleTest.java#L50)
show a more complex scenario: 
The associated template 
[SimpleInsertWithPathAndJson.tpl](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/templates/SimpleInsertWithPathAndJson.tpl)
contain a call reading a json file with key [SimpleInsertWithPath](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/JsonConfig.json#L11).

So it loads at first the json data from
[SimpleInsertWithPath.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/data/SimpleInsertWithPath.json).

#### Calls With Key
Despite of simple direct java call example,
calls are usually predefined
by configruation files referenced by a key.
This accomplish serializing of
the calls e.g. for loading data.

```
final String result = TestCallsProvider.executeTemplateCall("SimpleInsertWithPathAndJson");
Assert.assertEquals("
key0='test'
Start call: path='level0' --> key0='testOther'  :End call
level0/key0='testOther'",result)
```
<i>[Test](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/wiki/templates/SimpleInsertWithPathAndJson.java) </i>

##### The Template
Here we reference the template
'[SimpleInsertWithPath.tpl](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/templates/SimpleInsertWithPathAndJson.tpl)'
by key defined in
[TemplateConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/TemplateConfig.json#L10):
```
<call execute="JsonCall.read(SimpleInsertWithPath)" />
key0='$[key0]'
Start call: <call path="level0">path='level0' --> key0='$[key0]' </call> :End call
level0/key0='$[level0/key0]'
```

##### The Data
The template contains the JsonCall to read
[SimpleInsertWithPath.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/data/SimpleInsertWithPath.json)
by key defined in
[JsonConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/JsonConfig.json#L11).
```
{
  "key0": "test",
  "level0": {
    "key0": "testOther"
  }
}
```

--------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
