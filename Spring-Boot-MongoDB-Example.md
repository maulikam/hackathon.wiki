Sure! Here's a basic example of a Spring Boot application that connects to a MongoDB database.

### Step 1: Set up your Spring Boot project

You can create a Spring Boot project using Spring Initializr (https://start.spring.io/). Choose the following dependencies:

- Spring Web
- Spring Data MongoDB

### Step 2: Define your project structure

Your project structure should look like this:

```
src
|-- main
    |-- java
        |-- com.example.demo
            |-- DemoApplication.java
            |-- controller
                |-- UserController.java
            |-- model
                |-- User.java
            |-- repository
                |-- UserRepository.java
    |-- resources
        |-- application.properties
```

### Step 3: Create the application properties

In `src/main/resources/application.properties`, add the following configuration for MongoDB:

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/mydatabase
```

### Step 4: Define the User model

In `src/main/java/com/example/demo/model/User.java`:

```java
package com.example.demo.model;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document(collection = "users")
public class User {

    @Id
    private String id;
    private String name;
    private String email;

    // Constructors, getters, and setters
    public User() {}

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

### Step 5: Create the UserRepository interface

In `src/main/java/com/example/demo/repository/UserRepository.java`:

```java
package com.example.demo.repository;

import com.example.demo.model.User;
import org.springframework.data.mongodb.repository.MongoRepository;

public interface UserRepository extends MongoRepository<User, String> {
}
```

### Step 6: Create the UserController class

In `src/main/java/com/example/demo/controller/UserController.java`:

```java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/users")
public class UserController {

    @Autowired
    private UserRepository userRepository;

    @GetMapping
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }

    @PostMapping
    public User createUser(@RequestBody User user) {
        return userRepository.save(user);
    }

    @GetMapping("/{id}")
    public User getUserById(@PathVariable String id) {
        return userRepository.findById(id).orElse(null);
    }

    @PutMapping("/{id}")
    public User updateUser(@PathVariable String id, @RequestBody User user) {
        user.setId(id);
        return userRepository.save(user);
    }

    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable String id) {
        userRepository.deleteById(id);
    }
}
```

### Step 7: Main Application Class

In `src/main/java/com/example/demo/DemoApplication.java`:

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### Running the application

To run the application, you can use the following command in your terminal:

```sh
./mvnw spring-boot:run
```

This will start your Spring Boot application and connect to the MongoDB instance specified in your `application.properties` file. You can then use tools like Postman or cURL to test the endpoints defined in `UserController`.

**Note**: Ensure MongoDB is running locally on your machine or update the MongoDB URI in `application.properties` to point to your MongoDB instance.

That's it! You've now created a basic Spring Boot application that interacts with a MongoDB database.