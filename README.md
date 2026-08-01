# FSD Backend Course 14 Sprints

Coursework/practice repo for the Full Stack Developer (FSD) training program, part of the backend "Course 14" module covering Spring Boot, MongoDB, and layered testing.

> Note: the entries below are checked in as empty git submodule references (no `.gitmodules`, objects not fetched), so file contents aren't available in this clone — descriptions are inferred from folder names.

## Contents

- `Project/User-Authentication/` — capstone project: a user authentication service
- `Sprint_1/BEJ_C14_NoSQL_MongoDB_PC_1/` — practice challenge: intro to NoSQL with MongoDB
- `Sprint_2/BEJ_C2_S2_REST_API_MONGODB_PC_1/SpringbootRestAPIMongoDB/` — practice challenge: a REST API backed by MongoDB (Spring Boot)
- `Sprint_3/BEJ_C14_S3_Testing_Repository_Layer_PC_1/` — practice challenge: unit testing the repository/DAO layer
- `Sprint_4/BEJ_C14_S4_Testing_Controller_Layer_PC_1/SpringbootRestAPIMongoDB/` — practice challenge: testing the REST controller layer (Spring Boot)
- `Sprint_5/pc-1-customer-authentication/` and `pc-1-customer-authentications/` — practice challenge: a customer authentication exercise (two attempts/variants)
- `fsd-assessments` — placeholder note file, no content

## Tech Stack

- Java
- Spring Boot
- MongoDB

## Running the exercises

Each subfolder is a standalone exercise. For the Spring Boot ones:

```
cd <folder> && ./mvnw spring-boot:run
```

(or `mvn spring-boot:run` if there's no Maven wrapper present).
