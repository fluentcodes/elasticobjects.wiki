[Home](Home) - [Calls](Calls)
<hr/>


## Summary
[ScsCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/ScsCall.java)
 read or write files with a **S**imple **C**haracter **S**eparation.
It use a simple split for lines and fields and no
specialized library like [CsvCall](CsvCall).

| Description | value |
| --- | --- |
|super class| [ListCall.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/ListCall.java)|
|configuration| [ScsConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ScsConfig.java) extends [ListConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ListConfig.java)  |
|json configuration| [ScsConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/ScsConfig.json) |
|methods|read, write|
|Config Values | scsKey, fieldDelimiter, rowDelimiter, fileKey |
|Fixed Values | fieldDelimiter, rowDelimiter, fileKey |
|Variable Values | colKeys, ignoreHeader, pathPattern, modelKey, doMap, rowHead, rowStart, rowEnd, length, filter, path, mapPath |

## Test Examples
In the 
[ScsCallTest.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/java/org/fluentcodes/projects/elasticobjects/calls/ScsCallTest.java)
there are few examples showing the usage mainly about permissions.

--------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
