# Spring Webflux

Spring boot | Spring Webflux | Java | NoSQL

### Start application

run:

docker compose up -d

environment:

* application yml: spring.profiles.active=dev
* program arguments: --spring.profiles.active=dev
* VM options: -Dspring.profiles.active=dev

Database connection:

* mongoDB: mongodb://local:25db9a45b152@localhost:27017

Documentation:

* Swagger: http://localhost:8080/swagger-ui.html

Lint:

mvn spotless:apply
