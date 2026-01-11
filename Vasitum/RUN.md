# How to Run the Interview Scheduler Project

## Prerequisites

1. **Java 17 or higher**
   - Check: Open terminal/command prompt and run `java -version`
   - Download from: https://adoptium.net/ or https://www.oracle.com/java/

2. **Maven**
   - Check: Run `mvn -v` in terminal
   - Download from: https://maven.apache.org/download.cgi
   - Or use Maven wrapper if available

3. **MySQL Database**
   - Install MySQL Server (version 8.0+ recommended)
   - Make sure MySQL service is running
   - Default port: 3306

## Step-by-Step Instructions

### Step 1: Create MySQL Database

1. Open MySQL Command Line Client or MySQL Workbench
2. Connect to your MySQL server
3. Run this command:
   ```sql
   CREATE DATABASE interview_scheduler;
   ```
4. Verify it was created:
   ```sql
   SHOW DATABASES;
   ```

### Step 2: Configure Database Connection (if needed)

The project already has database configuration in `src/main/resources/application.yml`:
- Database: `interview_scheduler`
- Username: `root`
- Password: `Tanisha_21`
- Host: `localhost:3306`

**If your MySQL credentials are different**, edit `src/main/resources/application.yml`:
```yaml
spring:
  datasource:
    username: your_username
    password: your_password
```

### Step 3: Open Project in VS Code

1. Open VS Code
2. Click `File → Open Folder`
3. Navigate to the project folder: `C:\Users\tanis\OneDrive\Documents\Vasitum`
4. Click "Select Folder"

### Step 4: Install VS Code Extensions (Recommended)

1. Open Extensions panel (Ctrl+Shift+X)
2. Install:
   - **Extension Pack for Java** (by Microsoft)
   - **Maven for Java** (by Microsoft)

### Step 5: Build the Project

1. Open integrated terminal in VS Code:
   - Press `` Ctrl+` `` (backtick) or
   - Go to `Terminal → New Terminal`

2. Run Maven build:
   ```bash
   mvn clean install
   ```
   
   This will:
   - Download dependencies
   - Compile the code
   - Run tests
   - Package the application

### Step 6: Run the Application

In the same terminal, run:
```bash
mvn spring-boot:run
```

**Expected Output:**
```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.3.4)

...
Started SchedulerApplication in X.XXX seconds
```

### Step 7: Verify Application is Running

1. **Check Swagger UI (API Documentation)**
   - Open browser: http://localhost:8080/swagger-ui.html
   - You should see all available APIs

2. **Check Basic UI**
   - Open browser: http://localhost:8080/
   - You should see the interview scheduling interface

3. **Health Check**
   - Try: http://localhost:8080/api/v1/slots?from=2025-01-01T00:00:00&to=2025-01-14T23:59:00
   - Should return empty array `[]` (no slots yet)

## Quick Test Flow

### 1. Create an Interviewer
```bash
POST http://localhost:8080/api/v1/interviewers
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "maxInterviewsPerWeek": 5
}
```

### 2. Set Weekly Availability
```bash
PUT http://localhost:8080/api/v1/interviewers/1/availability
Content-Type: application/json

{
  "windows": [
    {
      "dayOfWeek": "MONDAY",
      "startTime": "09:00",
      "endTime": "17:00"
    },
    {
      "dayOfWeek": "TUESDAY",
      "startTime": "09:00",
      "endTime": "17:00"
    }
  ]
}
```

### 3. Generate Slots
```bash
POST http://localhost:8080/api/v1/interviewers/1/slots/generate?days=14
```

### 4. Create a Candidate
```bash
POST http://localhost:8080/api/v1/candidates
Content-Type: application/json

{
  "name": "Jane Smith",
  "email": "jane@example.com"
}
```

### 5. View Available Slots
```bash
GET http://localhost:8080/api/v1/slots?from=2025-01-01T00:00:00&to=2025-01-14T23:59:00
```

### 6. Book a Slot
```bash
POST http://localhost:8080/api/v1/bookings/slot/1
Content-Type: application/json

{
  "candidateId": 1
}
```

## Running Tests

To run all tests:
```bash
mvn test
```

To run specific test class:
```bash
mvn test -Dtest=BookingServiceTest
```

## Troubleshooting

### Issue: "Cannot connect to MySQL"
- **Solution**: Make sure MySQL service is running
- Check MySQL is on port 3306
- Verify database `interview_scheduler` exists
- Check username/password in `application.yml`

### Issue: "Port 8080 already in use"
- **Solution**: Change port in `application.yml`:
  ```yaml
  server:
    port: 8081
  ```

### Issue: "Java version not found"
- **Solution**: Install Java 17+ and set JAVA_HOME environment variable
- Verify: `java -version` shows version 17 or higher

### Issue: "Maven not found"
- **Solution**: Install Maven and add to PATH
- Or use Maven wrapper: `./mvnw spring-boot:run` (if available)

### Issue: "Flyway migration failed"
- **Solution**: Drop and recreate database:
  ```sql
  DROP DATABASE interview_scheduler;
  CREATE DATABASE interview_scheduler;
  ```

## Using VS Code Debugger

1. Create `.vscode/launch.json`:
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "java",
         "name": "Spring Boot",
         "request": "launch",
         "mainClass": "com.example.scheduler.SchedulerApplication",
         "projectName": "interview-scheduler"
       }
     ]
   }
   ```

2. Press F5 or go to Run → Start Debugging

## Stop the Application

Press `Ctrl+C` in the terminal where the application is running.

