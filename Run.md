> ## **IntelliJ IDEA 2021.2.2**

The setup configuration file can be found on `.run\LearningSpringBootApplication.run.xml`:

```
<component name="ProjectRunConfigurationManager">
  <configuration default="false" name="LearningSpringBootApplication" type="Application" factoryName="Application">
    <option name="ALTERNATIVE_JRE_PATH" value="BUNDLED" />
    <option name="ALTERNATIVE_JRE_PATH_ENABLED" value="true" />
    <option name="MAIN_CLASS_NAME" value="com.josephrodriguez.learning.springboot.LearningSpringBootApplication" />
    <module name="Learning.SpringBoot" />
    <method v="2">
      <option name="Make" enabled="true" />
    </method>
  </configuration>
</component>
```

> ## **Maven**
You can download [Maven](https://maven.apache.org/) and install it according the installation guide steps [here](https://maven.apache.org/install.html). This is the information of Maven version used:

```
C:\> mvn --version

Apache Maven 3.8.3 (ff8e977a158738155dc465c6a97ffaf31982d739)
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```

To run the application execute the command at root of the repository folder:
```
mvn spring-boot:run
```

In the same way you can use the Maven Wrapper plugin on the repository source code:

```
mvnw spring-boot:run
```

> ## **Docker**

Download and run with Docker image from [Docker Hub](https://hub.docker.com/repository/docker/josephrodriguez/learning-spring-boot):

```
docker run -p 8080:8080 josephrodriguez/learning-spring-boot
```

> ## **Docker compose**

```
docker-compose up
```