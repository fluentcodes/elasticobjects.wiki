## Elastic Objects

It's build for
* [generating](GenerateCode) editable code from design specification in Excel
* implementing [webless application services](WebService)

It has two components
* a generic object container called **Elastic Objects** using **Models**
* methods using Elastic Objects as generic input parameter, called **Calls**.

Available Models and Calls are defined by configuration in 
JSON with the same name as the class in the classpath.
* [Models](Models) has ModelConfig.json and Field.json
* e.g. the XlsxCall uses XlsxConfig.json

With these configuration objects it's possible to transparently trigger complex operations only with one key 
and optional control parameter in templates and service, sharing the same calling mechanism. 

There is a 1-1 correlation between the Excel Design Specification and the JSON 
[configuration](Configurations) files. 

The ori
ginal intention starting this project was generating
source code from some Excelsheets containing model properties.
This is known as Modeldriven Architecture.

I always felt bored getting some specifications, implementing
it into some target technology. In a lot of projects
 I tried to
write some solutions to automate things.

On the other side when working on a project with no, really bad or
outdated specification, I always use Excel gathering informations to
get an better overview in a human readable format.

### Generate Code
The code is generated with a template mechanism.
A template should
* load necessary data via calls
* access data via path

The result should act as a template itself
to allow code modification
outside the generated code.

A template is just a some text with a simple markup to "DO" something
with focus on the resulting text.  

### Service
With the JSON serialization one can easily implement web services.

### Links
* https://www.heise.de/developer/artikel/Low-Code-Low-Quality-4134288.html
* https://de.wikipedia.org/wiki/Modellgetriebene_Softwareentwicklung

[fluentcodes](http://fluentcodes.com) - [elastic objects](http://elasticobjects.com) - [mvn repository](https://mvnrepository.com/artifact/org.fluentcodes.projects.elasticobjects)
