> ## Dockerfile

As we analyze in this articule [Docker multi-stage build for Spring Boot application](https://josephrodriguezg.wordpress.com/2021/11/01/10/) this is the best solution that I found for this image building. Please let me know of any improvements!!!!!

_Dockerfile_:

```
FROM openjdk:8-jdk-alpine as build
COPY . /usr/app
WORKDIR /usr/app
RUN chmod +x mvnw && ./mvnw clean package

FROM openjdk:8-jre-alpine
COPY --from=build /usr/app/target/*.jar app.jar
EXPOSE 8080

ENTRYPOINT ["java","-jar","app.jar"]
```
We can build the application image with the command:

`$ docker build -t josephrodriguez/learning-spring-boot -f ./Dockerfile .`

Lets run the image on a Docker container, with the port mapping to access the application:

`$ docker run -p 8080:8080 josephrodriguez/learning-spring-boot`



> ## Docker compose

_docker-compose.yml_:
```
version: "3.8"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
```
Execute the project application with Docker compose command:

`$ docker-compose up --build`