## Steps to plug log4j into your code
Typically, the steps to use log4j in your Java application are as follows:
1. Download latest log4j distribution.
1. Add log4j’s jar library into your program’s classpath.
1. Create log4j’s configuration.
1. Initialize log4j with the configuration.
1. Create a logger.
1. Put logging statements into your code.  

* [Download log4j]( http://logging.apache.org/log4j/1.2/download.html)
* Add log4j’s jar library into your program’s classpath
Add the log4j-x.x.xx.jar into compilation classpath and runtime classpath of your project in order to have your code can be compiled and executed with log4j.
OR
* Use Maven to download log4j jar and add it to your program's classpath
add following dependency to your pom.xml to add log4j

`     <dependency>`<br/>
           `<groupId>log4j</groupId>`<br/>
`<artifactId>log4j</artifactId>`<br/>
`<version>1.2.17</version>`<br/>
`</dependency>`

