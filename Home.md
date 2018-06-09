## JAXB Compile

* Generate Java Class from XML schema (XSD file)

1) install "Dali Java Persistence Tools - JAXB Support". 

![search_jaxb](https://user-images.githubusercontent.com/529196/41080301-b568d42a-69da-11e8-8359-ea5c724a43f1.PNG)

2) Follow the procedure as shown in the following figure: right click the XSD file->Generate->JAXB classes
![generate_jaxb](https://user-images.githubusercontent.com/529196/41080308-bd259c48-69da-11e8-97ac-9699d3083b93.png)


**NOTE:** If you had the following error, you need to change your JRE to JDK version, instead of the JRE version. Or add JDK tools.jar to the project's Java Build Path.

_Error: Could not find or load main class com.sun.tools.internal.xjc.XJCFacade_

## JSON Schema

* Edit JSON doc

To edit json schema, installing Eclipse Web Developer Tools is recommended.  

* Compile JSON schema to Java 

We can use [JSONSchema2POJO](http://www.jsonschema2pojo.org/) to compile json schema to a set Java classes.