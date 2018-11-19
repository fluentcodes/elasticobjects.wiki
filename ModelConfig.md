[Home](Home.md) - [Models](Models)
<hr/> 

A model in different implementents the methods defined in
[ModelInterface.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelInterface.java) 
. 

From the abstract implementation 
[ModelConfig.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfig.java) 
there are the following implementations available: 
* [ModelConfigScalar.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfigScalar.java)
* [ModelConfigMap.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfigMap.java) 
* [ModelConfigList.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfigList.java)
* [ModelConfigObject.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfigObject.java)

The [ModelConfigObject.java](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/ModelConfigObject.java)
has the most complex inner structure using the list fields for adding [FiedlConfig](FieldConfig). 

As any configuration entry it's initialiazed within the [Configurations](Configurations) via json files in
the class path e.g. [ModelConfig.json](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/resources/ModelConfig.json). Depending on the 
type it instantiate a different implemtentation. 


---------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
