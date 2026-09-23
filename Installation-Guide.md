# Installation Guide

## Repository
Ensure Maven Central is used as the repository
### Maven
Add this to `pom.xml`
```xml
    <repositories>
        <repository>
            <id>central</id>
            <url>https://repo.maven.apache.org/maven2</url>
        </repository>
    </repositories>
```

### Gradle
Add this to `build.gradle`
```groovy
repositories {
    mavenCentral()
}
```

## Dependency
Add librelauncherlib as a dependency
### Maven
```xml
    <dependencies>
        <dependency>
            <groupId>net.consler</groupId>
            <artifactId>librelauncherlib</artifactId>
            <version>1.2.0</version>
        </dependency>
    <dependencies>
```

### Gradle
```groovy
dependencies {
    implementation 'net.consler:librelauncherlib:1.2.0'
}
```