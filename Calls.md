[Home](Home.md)
<hr />

Calls contain methods with the same signature 
```
public Object <methodName>(final EO eo, final Map attributes) {
   ...
}
```

Example: [FileCall.read](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/FileCall.java#L186) 

The constructor of a call consists always 
from the 
[EOConfigsCache](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/config/EOConfigsCache.java) 
and a key. 

```
public <Type>Call (final EOConfigCache eoCache, final <TypeKey> key) {
   super(eoCache, <Type>Config.class, key);
}
```

Example: [FileCall](https://github.com/fluentcodes/elasticobjects/blob/master/elastic-objects/src/main/java/org/fluentcodes/projects/elasticobjects/calls/FileCall.java) 

-------------
[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
