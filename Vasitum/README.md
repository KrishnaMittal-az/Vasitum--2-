## Interview Scheduler

Spring Boot + MySQL service for automatic interview scheduling using Clean Architecture.

## Quick Start

### Prerequisites
- Java 17+
- Maven
- MySQL 8.0+

### Steps to Run

1. **Create MySQL Database**
   ```sql
   CREATE DATABASE interview_scheduler;
   ```

2. **Configure Database** (if needed)
   Edit `src/main/resources/application.yml` with your MySQL credentials:
   ```yaml
   spring:
     datasource:
       username: your_username
       password: your_password
   ```

3. **Run the Application**

   **Option A: Using Maven (Recommended)**
   ```bash
   mvn spring-boot:run
   ```

   **Option B: Using Batch Script (Windows)**
   ```bash
   run.bat
   ```

   **Option C: Using PowerShell Script**
   ```powershell
   .\run.ps1
   ```

4. **Access the Application**
   - Swagger UI: http://localhost:8080/swagger-ui.html
   - Basic UI: http://localhost:8080/

### Detailed Instructions
See [RUN.md](RUN.md) for complete step-by-step guide with troubleshooting.

---

### APIs (v1)
- `POST /api/v1/interviewers` create interviewer.
- `PUT /api/v1/interviewers/{id}/availability` set weekly availability.
- `PUT /api/v1/interviewers/{id}/capacity/{capacity}` update weekly capacity.
- `POST /api/v1/interviewers/{id}/slots/generate?days=14` generate slots.
- `GET /api/v1/slots?from&to&cursor&limit&interviewerId` list open slots (cursor pagination).
- `POST /api/v1/bookings/slot/{slotId}` `{candidateId}` book.
- `PATCH /api/v1/bookings/{bookingId}/reschedule` `{newSlotId}` reschedule.
- `POST /api/v1/candidates` register candidate.

OpenAPI UI at `/swagger-ui.html`.

Basic UI at `/` for slot browse/book with debounced search.

