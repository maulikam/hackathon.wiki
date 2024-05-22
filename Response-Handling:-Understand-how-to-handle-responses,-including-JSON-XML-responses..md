To handle responses, including JSON and XML responses, in your Spring Boot application, you can use the `ResponseEntity` class along with the appropriate annotations to specify the content type. Below is an updated version of your `CitizenController` with examples of handling both JSON and XML responses.

### Updated CitizenController

```java
package com.pdeu.hackathon.citizen.controller;

import com.pdeu.hackathon.citizen.entity.Citizen;
import com.pdeu.hackathon.citizen.service.CitizenService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/citizens")
public class CitizenController {

    @Autowired
    CitizenService citizenService;

    @PostMapping
    public ResponseEntity<Citizen> createCitizen(@RequestParam String name, @RequestParam String mobileNumber, @RequestParam String emailId) {
        return ResponseEntity.ok(citizenService.createCitizen(name, mobileNumber, emailId));
    }

    @GetMapping(produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<List<Citizen>> getAllCitizensJson() {
        return ResponseEntity.ok(citizenService.getCitizens());
    }

    @GetMapping(value = "/xml", produces = MediaType.APPLICATION_XML_VALUE)
    public ResponseEntity<List<Citizen>> getAllCitizensXml() {
        return ResponseEntity.ok(citizenService.getCitizens());
    }
}
```

### Explanation

1. **Produce JSON Responses:**
   - The `@GetMapping` annotation for the `getAllCitizensJson` method specifies that the response should be in JSON format by setting the `produces` attribute to `MediaType.APPLICATION_JSON_VALUE`.
   - When this endpoint is accessed, it will return the list of citizens in JSON format.

2. **Produce XML Responses:**
   - The `@GetMapping` annotation for the `getAllCitizensXml` method specifies that the response should be in XML format by setting the `produces` attribute to `MediaType.APPLICATION_XML_VALUE`.
   - When this endpoint is accessed, it will return the list of citizens in XML format.

### Additional Configuration

To support XML responses, you need to ensure that your application has the necessary dependencies and configurations:

1. **Add Jackson Dataformat XML Dependency:**
   - Add the following dependency in your `pom.xml` to enable XML support using Jackson:

   ```xml
   <dependency>
       <groupId>com.fasterxml.jackson.dataformat</groupId>
       <artifactId>jackson-dataformat-xml</artifactId>
   </dependency>
   ```

2. **Entity Class Configuration:**
   - Ensure your `Citizen` entity is properly annotated to support XML serialization. Here is an example:

   ```java
   package com.pdeu.hackathon.citizen.entity;

   import com.fasterxml.jackson.dataformat.xml.annotation.JacksonXmlRootElement;
   import javax.persistence.Entity;
   import javax.persistence.GeneratedValue;
   import javax.persistence.GenerationType;
   import javax.persistence.Id;

   @Entity
   @JacksonXmlRootElement(localName = "Citizen")
   public class Citizen {

       @Id
       @GeneratedValue(strategy = GenerationType.IDENTITY)
       private Long id;
       private String name;
       private String mobileNumber;
       private String emailId;

       // Getters and setters
   }
   ```

This setup will allow your Spring Boot application to handle responses in both JSON and XML formats as needed.