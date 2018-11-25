[Home](Home)
<hr/>

Core of [Elastic Objects](ElasticObjects) is the
[configuration cache](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/EOConfigsCache.java). 
It contains the knowledge of an application about 
* **DATA**([Models](Models)) and 
* **DO** ([Calls](Calls)).  


The Configuration cache is read 
from json in the class path.

of objects 
and external sources to retrieve or store. 

When it's initated it read all json files in the classpath 
which have the same name as the configuration class. When intialize the [ModelConfig.class](Models) it reads
all ModelsConfig.json files provide as 
immutable map of configuration objects. 

Each entry of the json files is identical with the specification entries in the sheets of
the build process. Json is a propriate format for computers.
Sheets are a propriate format for humans.

![Alt text](./generate json configurations with the builder)
<img src="./generate.svg">

In an application the cache can be included as a singelton as
in the spring boot example or just static as in the
[tests](https://github.com/fluentcodes/elasticobjects/blob/master/test-resources/src/main/java/org/fluentcodes/projects/elasticobjects/test/TestObjectProvider.java#L23).

A certain configution class could be accessed via
[find](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/EOConfigsCache.java#L74)
```
Object config = configsCache.find(ModelConfig.class, "BasicTest");
```
in an application.

For configurations in the elastic-objects there are typed
methods like
[findModel](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/EOConfigsCache.java#L122)
```
ModelConfig config = configsCache.findModel(BasicTest.class);
```

## [Models](Models)
For the class mapping of data the cache automatically reads
all json files named
* [ModelConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/resources/ModelConfig.json):
[ModelConfig](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfig.java)
offers basic access to java objects depending of its type. 
* [FieldConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/resources/FieldConfig.json):
[FieldConfig](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/FieldConfig.java)
allows the models to share common valid fields configurations
like e.g. "description".

Both configurations has no related calls.

## Core [Calls](Calls)
The 
[core package](../blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config)
offers the following
config classes and corresponding configurations.

A [call](Calls) will usually be instantiated with the **key** of a configuration.
Not all classes have a json file in the main package. Not all configurations 
have a [call](Calls). 

* [HostConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/resources/HostConfig.json):
 [Host configuration](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/HostConfig.java) 
 with protocol, login and password. Base for extension of other configurations. 
* [FileConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/test-resources/src/main/resources/FileConfig.json):
[Configuratons](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/FileConfig.java) 
for the 
 [FileCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/FileCall.java) 
for text files with path extends HostConfig.
* [JsonConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/test-resources/src/main/resources/JsonConfig.json):
[Configurations](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/JsonConfig.java) 
for 
[JsonCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/JsonCall.java) 
extends FileConfig.
* [TemplateConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/TemplateConfig.json): 
[Configurations](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/TemplateConfig.java) 
for the 
[TemplateCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/TemplateCall.java) 
class is an extension of FileConfigs.
* [ScsConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/test-resources/src/main/resources/ScsConfig.json): 
[Configurations](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ScsConfig.java) 
for the 
[ScsCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/ScsCall.java) 
class is an extension of ListCall is for simple character separated files.
* [ValueConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/test/resources/ValueConfig.json): 
[Configurations](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes//projects/elasticobjects/config/ValueConfig.java)  
for 
[ValueCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes//projects/elasticobjects/calls/ValueCall.java) 
class. Just sets a value. Should demonstrate how to write specific call classes. 

## Csv Calls
The  [csv package](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv) contains the 
[Configuration](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/main/java/org/fluentcodes//projects/elasticobjects/config/CsvConfig.java)  
for 
[CsvCall](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/main/java/org/fluentcodes//projects/elasticobjects/calls/CsvCall.java) 
 class. It extends ListCall and is similar to ScsCall beside it uses the library [openCsv](https://mvnrepository.com/artifact/com.opencsv/opencsv). 
 
 It only contains some 
[test configurations](https://github.com/fluentcodes/elasticobjects/blob/master/actions-csv/src/test/resources/CsvConfig.json).
 
## Excel Calls
The [xlsx package](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx) contains the 
[Configuration](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/main/java/org/fluentcodes//projects/elasticobjects/config/XlsxConfig.java)  
for 
[XlsxCall](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/main/java/org/fluentcodes/projects/elasticobjects/calls/XlsxCall.java) 
 class. It extends ListCall and uses uses the library [poi](https://mvnrepository.com/artifact/org.apache.poi) . 
 
 It only contains some 
[test configurations](https://github.com/fluentcodes/elasticobjects/blob/master/actions-xlsx/src/test/resources/XlsxConfig.json)
 
 
 -----------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
