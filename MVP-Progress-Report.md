# SWE573 MVP(Minimum Viable Product) Project Report – FERİDUN BERK AKYOL

## Overview
Welcome to the project milestone report for Community Application. This report provides an overview of the project's progress, achievements, and reflections. 

### Links
- GitHub Repository: [Link](https://github.com/Stroggification/FeridunAkyl)
- Deployment Link: [Link](http://50.19.183.241:8080/login)
(use "test" for username and "test" for password to login the application. or you can always register!!)

### Instructions to Build the Application
- Ensure that Java Development Kit (JDK) 17 is installed on your system.
- Make sure Maven is installed on your system.
- Git should be installed (if you're cloning the repository from GitHub).
- Use an Integrated Development Environment (IDE) like IntelliJ IDEA, Eclipse, or any text editor for coding.
- Open CMD
- git clone "repository-url"
- cd "project-directory"
- mvn clean package
-java -jar target/"application-name".jar(you can change application name in application.properties)
- the application will be runnig on http://localhost:8080
### Instructions to Build the Application
- Alternatively, you can manually download the code from the GitHub Repository and open it in your IDE such as IntelliJ IDEA, which will automatically configure the project.
- Run the application locally using Intellije or any other IDE of your choice.
### Instructions to Create Database
- Our application is built using the mySQL database you can also use different relational databases such as PostgreSQL

- Default database configuration is as follows fill the fields based on your local db at application.properties

-spring.datasource.url= jdbc:mysql://localhost:3306/yourDBname

-spring.datasource.username= yourDBusername

-spring.datasource.password= yourDBPassword
## Dockerizing the application
 - Instead of running locally you can also run the application in containers 
 - Download docker desktop for windows
 - If you are on Linux Docker is already installed on Linux 
 - pull the repository 
 - Got to your directory where you store the source code cd /your app location
 - Build to application with maven to create the .jar file: mvn clean package
 - maven will create a jar file in /target
 - Go docker file location using cd/ docker file location its in the project file by default
 - Docker file and docker-compose are already present you just need to run docker-compose up --build command 
 - Docker will initialize your containers and your application will be running
  

 


## Milestone Progress

### What is Done and Status
Status of the requirements implementation and what's done on the current build:

- **User Registration:**
  - Users can register for the application using a registration form.
  - Registration details include username or email address, first name, last name, and password.
  - Registered users are saved to the database using JPA repository, and a unique ID is assigned to every user in the database during creation.

- **User Login:**
  - Users can log in using their credentials.

- **User Authentication:**
  - Users are authenticated using "Basic Authentication." mechanism.
  - After having difficulties with the "Basic Authentication" i went for the "Session-Based Authentication" which is easier to implement.
  - Spring Security 6 is used for implementing the necessary authentication mechanism. 
  - Spring Security 6 is the latest version of Spring Security, which can be seen in the `pom.xml` file in the project folders.

- **Community Creation:**
  - Authenticated users can create communities by providing a name and description using the "communityCreation" form.
  - Created communities are saved to the database.

- **List Communities:**
  - Created communities are listed on the home page, and users can access the desired community by clicking on its name.

- **Community Page:**
  - Every community has a dedicated view. We'll list the posts here after implementing the "Post" class and methods.

- **Community Owner:**
  - Owners are assigned to communities during the community creation process, ensuring each community is owned by its creator. We'll implement community ownership transition to change owners if needed in the final product.
- **Community Subscriptions/Join:**
  - Every community has a dedicated view. Users can join/subscribe or unsubscribe/leave the communities as they desired.
  - When a user joins a community user will be added to the list of users of the designated community in the database. 

### Reflections
#### Implementation
The biggest challenge so far has been getting familiar with the new development environment and technologies. Learning Spring Boot from the ground up while working on the project was a challenging but instructive process. Implementing design decisions and patterns was a crucial part of my experience so far. We have implemented SSR (Server Side Rendering) for our application so that the views are rendered on the server and sent to the client, eliminating the need for a separate front-end client. Thymeleaf, a template engine for Spring Boot, is used for rendering HTML files. Spring Boot security configurations for the authentication process were challenging due to rapid changes to the technology. Many dependencies changed, resulting in deprecated methods. Not every change was properly listed in the Spring Boot documentation made it difficult to implement and learn at the same time. We used the MVC architecture pattern for our application:
- Model: Data and business logic of our application
- View: Presentation layer of our application using Thymeleaf HTML
- Controller: Control layer between Model and View, transferring data from model to view and view to model.
- DTO: Data transfer Object classes are created for the entities in the system for data transfer between application layers

#### Management Decisions
I prioritized learning and development over implementing requirements. Once you are familiar with the system and tech stack, it's easier to implement the requirements. Which i believe will boost my development speed in the future works. 

#### Midcourse Interventions
Many UML diagrams, entities, attributes, and methods from the initial design phase changed along the way.Due to its my first full-stack web application design, that provided valuable experience that will be beneficial during the design phase of future projects.


## Conclusion and Future Work
We have managed to create a working MVC application using Spring Boot, JPA Hibernate for CRUD operations, Spring Security for user authentication, MySQL for the database, and Thymeleaf for views. We have implemented the backbone requirements of nearly every web application, such as registration and login with authenticated users. Then we started to build our specific requirements, such as creating and viewing communities. We will implement the remaining requirements until the final product. My guess is it will be less painful since I am already familiar with the technologies and API design. Only thing left is to try implementing the rest of the requirements specified in the design phase.

## UML Diagram of current project classes
![SWE-573](https://github.com/Stroggification/FeridunAkyl/assets/110213913/f7f40c13-09f2-4758-8d15-8b31f56fb0cd)

## Screen shots taken from the current appliaction
![login](https://github.com/Stroggification/FeridunAkyl/assets/110213913/c1b303cc-f58c-490e-be22-88c72adacceb)
![registration](https://github.com/Stroggification/FeridunAkyl/assets/110213913/3d127d3e-139f-490e-b223-349a8e9dd42b)
![home page](https://github.com/Stroggification/FeridunAkyl/assets/110213913/1e36cfd3-5805-43cc-bb67-63f6fe90e426)
![community create](https://github.com/Stroggification/FeridunAkyl/assets/110213913/7ab8846e-8966-45a6-adfe-46f929a4ffff)

## Deployment
## Dockerized application running on local docker engine
![container](https://github.com/Stroggification/FeridunAkyl/assets/110213913/33e96841-f883-47b9-a2fd-5d15c80038ea)
### Application running on an AWS EC2 instance 
![deployment](https://github.com/Stroggification/FeridunAkyl/assets/110213913/12a7fe21-89ed-4cdc-8141-0298b76e2bba)




