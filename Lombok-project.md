The project <b>[Lombok](https://projectlombok.org/)</b> is a popular and widely used Java library that is used to minimize or remove the boilerplate code. It saves time and effort. Just by using the annotations, we can save space and readability of the source code. It is automatically plugging into IDEs and build tools to spice up our Java application.

### POM.XML
```xml
    <properties>
	<java-version>15</java-version>
        <maven.compiler.version>3.8.1</maven.compiler.version>
        <lombok.version>1.18.16</lombok.version>
    </properties>
	
    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
		
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>${maven.compiler.version}</version>
                    <configuration>
                        <release>${java-version}</release>
                        <source>${java-version}</source>
                        <target>${java-version}</target>
                        <annotationProcessorPaths>
                            <path>
                                <groupId>org.projectlombok</groupId>
                                <artifactId>lombok</artifactId>
                                <version>${lombok.version}</version>
                            </path>
                        </annotationProcessorPaths>
                    </configuration>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
```

### JAVA
```Java
package com.examples.model;

import com.anyclip.tools.Configurator;
import lombok.Builder;
import lombok.Data;

@Data
@Builder
public class User {

    private String id;
    private String email;
    private String firstName;
    private String lastName;

    public static User buildByIndexFromConfiguration(int userIndexInConfigurator) {
        return User.builder()
                .id(Configurator.stringValue("get.users.api.user"+userIndexInConfigurator+".id", (String)null))
                .email(Configurator.stringValue("get.users.api.user"+userIndexInConfigurator+".email", (String)null))
                .firstName(Configurator.stringValue("get.users.api.user"+userIndexInConfigurator+".firstName", (String)null))
                .lastName(Configurator.stringValue("get.users.api.user"+userIndexInConfigurator+".lastName", (String)null))
                .build();
    }
}
```