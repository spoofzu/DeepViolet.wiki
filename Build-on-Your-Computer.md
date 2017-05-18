**To Build DeepViolet Project from Source Using Maven**
```
mvn clean 
mvn compile assembly:assembly -DdescriptorId=jar-with-dependencies
```
The output of the build process are two DeepViolet API JAR files.  DeepViolet-\*-SNAPSHOT.jar is a binary containing the DeepViolet project code only.  DeepViolet-\*-dependencies.jar also includes the DeepViolet project dependencies.  Choose the best jar for your project or the last if you are not sure where to begin.<p/>
**To Build DeepViolet JavaDocs from Source**
```
     mvn javadoc:javadoc
```
Unless you change the default location the output of the JavaDoc build process is located within your project folder, `<project target>/sites/apidocs/`