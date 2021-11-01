[https://www.youtube.com/watch?v=TZxR1jeEJ9g](https://www.youtube.com/watch?v=TZxR1jeEJ9g)

Get into the next link if you want to know how to do that with JUnit5
[https://docs.qameta.io/allure/#_junit_5](https://docs.qameta.io/allure/#_junit_5)

1. Add the next definitions to the project (maven) pom.xml:

`<properties>`
    `<aspectj.version>1.8.10</aspectj.version>`
    `<allure-junit4.version>2.15.0</allure-junit4.version>`
    `...`
`</properties>`

`<dependencies>`
        `<dependency>`
            `<groupId>io.qameta.allure</groupId>`
            `<artifactId>allure-junit4</artifactId>`
            `<version>${allure-junit4.version}</version>`
        `</dependency>`
        `...`
`</dependencies>`

`<build>`
    `<plugins>`
            `<plugin>`
                `<groupId>org.apache.maven.plugins</groupId>`
                `<artifactId>maven-surefire-plugin</artifactId>`
                `<version>3.0.0-M5</version>`
                `<configuration>`
                    `<testFailureIgnore>false</testFailureIgnore>`
                    `<argLine>`
                        `-javaagent:"${settings.localRepository}/org/aspectj/aspectjweaver/${aspectj.version}/aspectjweaver-${aspectj.version}.jar"`
                    `</argLine>`
                    `<properties>`
                        `<property>`
                            `<name>listener</name>`
                            `<value>io.qameta.allure.junit4.AllureJunit4</value>`
                        `</property>`
                    `</properties>`
                    `<systemProperties>`
                        `<property>`
                            `<name>allure.results.directory</name>`
                            `<value>${project.build.directory}/allure-results</value>`
                        `</property>`
                    `</systemProperties>`
                `</configuration>`
                `<dependencies>`
                    `<dependency>`
                        `<groupId>org.aspectj</groupId>`
                        `<artifactId>aspectjweaver</artifactId>`
                        `<version>${aspectj.version}</version>`
                    `</dependency>`
                `</dependencies>`
            `</plugin>`
   `</plugins>`
`</build>`

2. Generate the report in Jenkins by following the next steps:

2.1. Open the project you want to add Allure reports to and click on “Configure” on the left menu

2.2. Scroll down to “Post-build Actions” section, click on “Add post build action” button and choose “Allure report”. Set the path for the results as “target/allure-results” as defined in the pom.xml above (this plugin will use the files in this path to generate the report).

To config the plugin in Jenkins - follow the instructions in the next link:<br>
[https://docs.qameta.io/allure-report/reporting/jenkins](https://docs.qameta.io/allure-report/reporting/jenkins)

3. To generate the report when running the tests on local machine using IDE:<br>
3.1. Install Allure on your machine as described in the 4 first minutes on [this video](https://www.youtube.com/watch?v=kP-PnWBJPqA). (After installing allure validate the installation by running "allure --version" command line in a new command prompt window)<br>
3.2. Execute the next command line from the allure-results folder with the data files in the command prompt to generate & open the report (index.html):<br>
allure generate allure-results --clean -o allure-report && allure open