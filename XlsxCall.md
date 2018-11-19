[Home](Home) - [Calls](Calls)
<hr/>


## Summary
[XlsxCall](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/main/java/org/fluentcodes/projects/elasticobjects/calls/XlsxCall.java)
read or write excel sheets and map it to Elastic Objects with the help
 [poi](https://mvnrepository.com/artifact/org.apache.poi/poi).
 Since it has this external dependency it's in a separate
package.

It's available in the
[maven repository eo-xlsx](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects/eo-xlsx)
dependent on
[Elastic Objects](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects/elastic-objects).

| Description | Values |
| --- | --- |
|Class| [ListCall.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/ListCall.java)|
|configuration| [XlsxConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/main/java/org/fluentcodes/projects/elasticobjects/config/XlsxConfig.java) extends [ListConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ListConfig.java)  |
|json configuration| [XlsxConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/test/resources/XlsxConfig.json) |
|methods|read,write|
|Config Values | xlsxKey, fileKey, sheetName |
|Fixed Values | xlsxKey, fileKey, sheetName|
|Variable Values | colKeys, ignoreHeader, pathPattern, modelKey, doMap, rowHead, rowStart, rowEnd, length, filter, path, mapPath |

## Test Examples
In the 
[XlsxCallTest.java](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/test/java/org/fluentcodes/projects/elasticobjects/calls/XlsxCallTest.java)
there are some examples showing the usage.

--------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
