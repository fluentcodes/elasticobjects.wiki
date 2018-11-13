[Home](Home.md)
# Configurations
Core of [Elastic Objects](ElasticObjects.md) is the configuration cache
for the **configuration classes**.

It read all json files in the classpath 
which have the same name as a configuration class. It initialize and create 
a map of objects of the configuration classes. 

Those json files correspond with the specification Sheets. 

## [Models](Models)
For the class mapping of data it automatically reads all json files named
* [ModelConfig.json](../blob/master/elastic-objects/src/main/resources/ModelConfig.json): [ModelConfig](../blob/master/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfig.java)

* [FieldConfig.json](../blob/master/elastic-objects/src/main/resources/FieldConfig.json): [FieldConfig](../blob/master/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/FieldConfig.java)


## [Calls](Calls)

The core package offers the following config classes and corresponding configurations. 
A [call](Calls.md) will usually be instantiated with the **key** of a configuration.
Not all classes have a json file in the main package. Not all configurations 
have a [call](Calls.md). 

* HostConfig.json: Host configuration with protocol, login and password
* FileConfig.json: Text file specification with path extends HostConfig
* JsonConfig.json: Populate JsonConfigs as extensin of FileConfig with a map 
* TemplateConfig.json: Populate TemplatesConfigs as an extension of FileConfigs.
* SCSConfig.json: Simple character separated files
* ValueConfig.json: Just sets a value. 

[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
