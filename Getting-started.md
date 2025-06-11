### Adding the library

How to add the library to your project. Its available for both maven and gradle
#### Gradle implementation
```gradle
repositories {
    maven { url "https://repo.ceymikey.dev/releases" }
}

dependencies {
    implementation "dev.ceymikey:injectionlib:{VERSION}"
}
```
#### Maven implementation
```xml
<project>
    
    <repositories>
        <repository>
            <id>ceymikey-releases</id>
            <url>https://repo.ceymikey.dev/releases</url>
        </repository>
    </repositories>
    
    <dependencies>
        <dependency>
            <groupId>dev.ceymikey</groupId>
            <artifactId>injectionlib</artifactId>
            <version>1.0.3</version>
        </dependency>
    </dependencies>

</project>
```