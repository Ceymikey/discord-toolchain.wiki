### Adding the library

> :information_source: **Note:** All integrations (Kotlin/Groovy DSL, SBT) can be found on the official [repo](https://repo.ceymikey.dev/#/releases/dev/ceymikey/injectionlib)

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
            <version>{VERSION}</version>
        </dependency>
    </dependencies>

</project>
```