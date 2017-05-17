**To Build from Source**
```
mvn clean
mvn install
```
The output of the build process is the DeepViolet API JAR file in your Maven project target directory.  This is the project binary you include with your programs.<p/>
**To Build JavaDocs**
```
     mvn javadoc:javadoc
```
Unless you change the default location the output of the JavaDoc build process is located in
```
     project target/sites/apidocs/
```