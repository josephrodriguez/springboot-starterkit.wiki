> ## **IntelliJ IDEA 2021.2.2:**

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

> ## **Docker**

Download and run with Docker image from [Docker Hub](https://hub.docker.com/repository/docker/josephrodriguez/learning-spring-boot):

```
docker run -p 8080:8080 josephrodriguez/learning-spring-boot
```

> ## **Docker compose**

```
docker-compose up
```