# HW5 - Campus Task Board API
This assignment introduces the fundamentals of building a backend with Spring Boot, including project structure, REST endpoints, validation, and separating logic into controller and service layers. This assignment helped me understand how Spring Boot organizes code and how a simple API handles requests, validation, and JSON responses.

## What I Learned
- how Spring Boot structures a backend application 
- how controllers map HTTP methods to Java methods 
- how the service layer keeps business logic separate 
- how Spring automatically converts JSON to Java objects 
- how validation works using annotations like @NotBlank and @Size 
- how to return proper HTTP status codes 
- how to test endpoints using Postman

## How to Run the Application
Requirements:
- Java 17 or 21 
- Maven
- IntelliJ IDE or VS Code 
- Postman

Running the App
**Using IntelliJ:** Right‑click CampusTaskboardApplication.java → Run

**Using Terminal:** 
Code
`./mvnw spring-boot:run`

**Windows:**
Code
`mvnw.cmd spring-boot:run`

The API will be available at: http://localhost:8080/api/tasks

## API Endpoints
- GET /api/tasks <br>Returns the full list of tasks. <br>If the list is empty, it still returns: <br>200 OK <br>[]

- GET /api/tasks/{id} <br>Looks up a task by ID. <br>Responses: <br>200 OK → task found <br>404 Not Found → task not found

- POST /api/tasks <br>Creates a new task. <br>The request body is validated using the annotations in Task.java. <br>Responses: <br>201 Created → valid request <br>400 Bad Request → validation fails <br>Validation errors are returned as a JSON map. <br>Example body:
`{
"title": "Complete Homework 5",
"description": "Finish Spring Boot API assignment",
"completed": false,
"priority": "HIGH"
}`

- PUT /api/tasks/{id} <br>Updates an existing task. <br>Responses: <br>200 OK → task exists + valid update <br>400 Bad Request → task exists but update fails validation <br>404 Not Found → task doesn’t exist 

- DELETE /api/tasks/{id} <br>Deletes a task by ID. <br> Responses: <br>204 No Content → deleted <br>404 Not Found → no task with that ID

## Validation Rules
The Task model uses:
- @NotBlank → title cannot be empty 
- @Size(min = 3, max = 100) → title length 
- @Size(max = 500) → description length

Example of invalid request:
`{
"title": "AB",
"description": "..."
}`

## Screenshots

1. Application Startup - Spring Boot application starting successfully in the console.  
<img width="1767" height="747" alt="HW5 Console Output" src="https://github.com/user-attachments/assets/f541a0b1-ebda-44f1-adbf-ef16097fb708" />

2. GET /api/tasks - GET request returning an empty array.  
<img width="1086" height="677" alt="HW5 Postman GET Request 1" src="https://github.com/user-attachments/assets/0636a610-c269-4109-81cd-61e59b43b9df" />

3. POST /api/tasks - the request body and the 201 Created response.  
<img width="1433" height="782" alt="HW5 Postman POST Request 2" src="https://github.com/user-attachments/assets/61d2814e-89b9-43b3-a359-164222c9e3c8" />

4. GET /api/tasks/{id} - a successful lookup of a task by ID.  
<img width="1436" height="788" alt="HW5 Postman GET Request 3" src="https://github.com/user-attachments/assets/4586c7eb-c26c-40ab-b866-6376f6bc4b30" />

5. PUT /api/tasks/{id} - updated task and the 200 OK response.  
<img width="1433" height="808" alt="HW5 Postman PUT Request 4" src="https://github.com/user-attachments/assets/ca2d4a80-2240-49d2-be66-e8b0ecff6d69" />

6. DELETE /api/tasks/{id} - 204 No Content response after deletion.  
<img width="1435" height="701" alt="HW5 Postman DELETE Request 5" src="https://github.com/user-attachments/assets/f4250f1f-0b60-4988-b7f6-4250907d6d33" />

7. Validation Error Example - a 400 Bad Request with validation messages.  
<img width="1433" height="901" alt="HW5 Postman Test Validation 5" src="https://github.com/user-attachments/assets/d2851bc3-74c7-47fb-8f44-8264adbea1bc" />

## Final Thoughts
This assignment was a great introduction to Spring Boot. It helped me understand how a backend API is structured and how different layers work together.
