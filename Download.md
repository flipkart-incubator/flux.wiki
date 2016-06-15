To begin, include the maven dependency in your code (currently available in Flipkart's internal artifactory)
```
<dependency>
    <groupId>com.flipkart.flux</groupId>
    <artifactId>client</artifactId>
    <version>1.0-SNAPSHOT</version>
<dependency>

<repository>
    <snapshots/>
    <id>snapshots</id>
    <name>libs-snapshots</name>
    <url>http://artifactory.nm.flipkart.com:8081/artifactory/libs-snapshots-local</url>
</repository>

```