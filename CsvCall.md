[Home](Home) - [Calls](Calls)
<hr/>


## Summary
[CsvCall](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/main/java/org/fluentcodes/projects/elasticobjects/calls/CsvCall.java)
read or write csv files with the help
[openCsv](https://mvnrepository.com/artifact/com.opencsv/opencsv).
 Since it has this external dependency it's in a separate
package.

It's available in the
[maven repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects/eo-csv)
dependent on
[Elastic Objects](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects/elastic-objects).

| Description | Values |
| --- | --- |
|super class| [ListCall.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/ListCall.java)|
|configuration| [CsvConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/main/java/org/fluentcodes/projects/elasticobjects/config/CsvConfig.java) extends [ListConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ListConfig.java)  |
|json configuration| [CsvConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/test/resources/CsvConfig.json) |
|methods|read,write|
|Config Values | csvKey, fieldDelimiter, rowDelimiter, fileKey |
|Fixed Values | csvKey, fieldDelimiter, rowDelimiter, fileKey |
|Variable Values | colKeys, ignoreHeader, pathPattern, modelKey, doMap, rowHead, rowStart, rowEnd, length, filter, path, mapPath |

## Test Examples
In the 
[CsvCallTest.java](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/test/java/org/fluentcodes/projects/elasticobjects/calls/CsvCallTest.java)
there are some examples showing the usage.

--------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
