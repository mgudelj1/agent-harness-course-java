# Before you begin

Create an empty folder called `my-agent-harness` on your computer. It will hold the project you build as you study. Keep a terminal open in that folder. Paths in the workbook are relative to it.

## 1. Check your tools

```shell
java -version
javac -version
mvn -version
```

Use JDK 21 and Maven 3.9 or later in the 3.x line. Check that Maven reports the same JDK. If Maven works on Windows but PowerShell cannot find `java`, add your JDK's `bin` directory to your session:

```powershell
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

## 2. Create the workshop build

Save the following as `pom.xml` in your empty folder. Maven compiles your classes and packages a runnable JAR whose entry point is `dev.harness.Workshop`. You will change that class's main method as you progress.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>dev.harness</groupId>
  <artifactId>my-agent-harness</artifactId>
  <version>1.0.0</version>
  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>com.fasterxml.jackson.core</groupId>
      <artifactId>jackson-databind</artifactId>
      <version>2.21.4</version>
    </dependency>

  </dependencies>
  <build>
    <finalName>workshop</finalName>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.5.5</version>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.6.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
              <createDependencyReducedPom>false</createDependencyReducedPom>
              <transformers>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                  <mainClass>dev.harness.Workshop</mainClass>
                </transformer>
              </transformers>
              <filters>
                <filter>
                  <artifact>*:*</artifact>
                  <excludes>
                    <exclude>META-INF/*.SF</exclude>
                    <exclude>META-INF/*.DSA</exclude>
                    <exclude>META-INF/*.RSA</exclude>
                    <exclude>module-info.class</exclude>
                  </excludes>
                </filter>
              </filters>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

## 3. Add the starter classes

Open the [starter listing](starter.md) and create the four small files at their indicated paths. They supply JSON handling, a chat interface, an HTTP implementation and a deterministic test double. The exercise code you write in the lessons controls the harness. You can read the HTTP implementation again after the first checkpoint.

Create `src/main/java/dev/harness/Workshop.java` with the following content.

```java
package dev.harness;

import dev.harness.core.*;
import java.util.*;
import java.nio.file.*;
import java.io.*;
import static dev.harness.core.Json.*;
import static dev.harness.core.ScriptedModel.*;

public class Workshop {
    public static void main(String[] args) throws Exception {
        var model = new ScriptedModel(say("Hello from the fixture"));
        var reply = model.complete(List.of(message("user", "hello")), List.of());
        check(reply.text().equals("Hello from the fixture"), "starter is wired");
    }
}
```

## 4. Run the starter checkpoint

```shell
mvn package
java -jar target/workshop.jar
```

You should see `PASS: starter is wired`. This check sends no network request to a model. From lesson 00 onward, add `import dev.harness.lessons.*;` to `Workshop.java` after creating your first lesson class. Keep the existing imports. For each checkpoint or live experiment, replace only the body of `main` with that chapter's snippet, then repeat both commands above.

Use `src/main/java/dev/harness/core` for shared protocol code and `src/main/java/dev/harness/lessons` for the individual exercises. A public class belongs in a matching filename. Imports needed by your exercise classes can be found with your IDE or the chapter's worked example.

**Continue to [00 · One request](../lessons/00-baseline.md).**
