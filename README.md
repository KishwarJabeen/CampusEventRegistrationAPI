
# Campus Event Registration System API

## Project Overview

Enhance the existing Campus Event Registration System by developing a separate ASP.NET Core Web API project.

The objective is to separate database operations from the MVC application and allow the MVC application to communicate with the database through RESTful APIs.

This is an ongoing development project. New tasks, functionalities, and technical requirements will be added to this README on a day-by-day basis.

---

## Technologies

- ASP.NET Core MVC
- ASP.NET Core Web API
- Entity Framework Core 9.0.0
- Microsoft SQL Server
- C#
- RESTful APIs
- HttpClient and IHttpClientFactory
- JSON

---

# Day 01 - Web API Project Setup

## Task 1: Create a Separate Web API Project

Create a new ASP.NET Core Web API project named:

`CampusEventRegistrationAPI`

### Requirements

- Configure the existing database connection.
- Configure Entity Framework Core.
- Reuse the existing database and entities.
- Configure appropriate API routing.
- Keep the existing MVC project separate.
- Configure Swagger for API testing.

### Required NuGet Packages

Open the Package Manager Console in Visual Studio.

Select `CampusEventRegistrationAPI` as the default project and execute the following commands:

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 9.0.0

Install-Package Microsoft.EntityFrameworkCore.Tools -Version 9.0.0

Install-Package Microsoft.EntityFrameworkCore.Design -Version 9.0.0

Install-Package Swashbuckle.AspNetCore

Install-Package Swashbuckle.AspNetCore.SwaggerUI -Version 6.6.2

Install-Package Swashbuckle.AspNetCore -Version 6.6.2 -ProjectName CampusEventRegistrationAPI


```

### Completion Checklist

- [ ] Web API project created.
- [ ] Required NuGet packages installed.
- [ ] Database connection configured.
- [ ] DbContext configured.
- [ ] Existing entities configured.
- [ ] API routing configured.
- [ ] API project running successfully.

---

# Day 02 - RESTful API Development

## Task 2: Develop Events APIs

Implement RESTful APIs for the following operations:

| HTTP Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/events | Get all events |
| GET | /api/events/{id} | Get event details |
| POST | /api/events | Create a new event |
| PUT | /api/events/{id} | Update an entire event |
| PATCH | /api/events/{id} | Partially update an event |
| DELETE | /api/events/{id} | Delete an event |

## Task 3: Develop Event Registration APIs

Implement RESTful APIs for managing event registrations.

| HTTP Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/registrations | Get all registrations |
| GET | /api/registrations/{id} | Get registration details |
| POST | /api/registrations | Create a registration |
| PUT | /api/registrations/{id} | Update a registration |
| PATCH | /api/registrations/{id} | Partially update a registration |
| DELETE | /api/registrations/{id} | Delete a registration |

### Requirements

- Use appropriate HTTP methods.
- Implement request validation.
- Handle invalid IDs.
- Handle database exceptions.
- Return appropriate HTTP status codes.
- Test all endpoints using Swagger or Postman.

### Expected HTTP Status Codes

| Status Code | Description |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |

### Completion Checklist

- [ ] Events GET APIs implemented.
- [ ] Events POST API implemented.
- [ ] Events PUT API implemented.
- [ ] Events PATCH API implemented.
- [ ] Events DELETE API implemented.
- [ ] Registration APIs implemented.
- [ ] Input validations implemented.
- [ ] APIs tested successfully.

---

# Day 03 - MVC and Web API Integration

## Task 4: Integrate MVC Application with Web API

Modify the existing MVC application to communicate with the newly developed Web API.

### Requirements

- Configure IHttpClientFactory in Program.cs.
- Configure the API base URL in appsettings.json.
- Create a repository or service for API communication.
- Use HttpClient to call the Web API.
- Implement GET requests.
- Implement POST requests.
- Implement PUT requests.
- Implement PATCH requests.
- Implement DELETE requests.
- Handle JSON serialization and deserialization.
- Handle unsuccessful API responses.
- Display appropriate success and error messages to users.

### Mandatory Condition

The MVC application must no longer perform direct database operations for Events and Registrations.

All Events and Registrations database operations must be performed through the Web API.

### Expected Architecture

```text
User
  |
ASP.NET Core MVC Application
  |
MVC Controller
  |
Repository / API Service
  |
HttpClient
  |
ASP.NET Core Web API
  |
Entity Framework Core
  |
SQL Server Database
```

### Completion Checklist

- [ ] IHttpClientFactory configured.
- [ ] API service/repository created.
- [ ] Events integrated with API.
- [ ] Registrations integrated with API.
- [ ] JSON handling implemented.
- [ ] Success and error messages implemented.
- [ ] Direct database operations removed from MVC for Events and Registrations.
- [ ] End-to-end testing completed.

---

# Day 04 - Server-Side Pagination

## Task 5: Implement Pagination

Enhance the Events and Registrations listing APIs to support server-side pagination.

### Example API Requests

```http
GET /api/events?pageNumber=1&pageSize=10

GET /api/registrations?pageNumber=1&pageSize=10
```

### API Requirements

- Pagination must happen at the database level.
- Use Entity Framework Core Skip() and Take().
- Apply a consistent OrderBy before pagination.
- Return only the records for the requested page.
- Return total record count.
- Return total number of pages.
- Return current page number.
- Return page size.
- Handle invalid page numbers.
- Handle invalid page sizes.
- Define a maximum allowed page size.

### Expected API Response

```json
{
    "pageNumber": 1,
    "pageSize": 10,
    "totalRecords": 50,
    "totalPages": 5,
    "data": []
}
```

### MVC Requirements

- Display paginated records.
- Provide Previous and Next buttons.
- Display page numbers.
- Display total record count.
- Allow users to select page size.
- Disable Previous on the first page.
- Disable Next on the last page.
- Handle empty records appropriately.

### Completion Checklist

- [ ] Events API pagination implemented.
- [ ] Registrations API pagination implemented.
- [ ] Pagination response model created.
- [ ] Pagination validation implemented.
- [ ] MVC pagination controls implemented.
- [ ] Pagination tested successfully.

---

# Development Progress Tracker

| Day | Task | Status |
| --- | --- | --- |
| Day 01 | Web API Project Setup | Pending |
| Day 02 | RESTful API Development | Pending |
| Day 03 | MVC and Web API Integration | Pending |
| Day 04 | Server-Side Pagination | Pending |
| Day 05 | To Be Announced | Upcoming |
| Day 06 | To Be Announced | Upcoming |

---

# General Development Guidelines

- Follow clean coding practices.
- Follow RESTful API conventions.
- Use meaningful naming conventions.
- Avoid hardcoded database connection strings.
- Do not expose database credentials.
- Use asynchronous programming where applicable.
- Implement proper exception handling.
- Avoid unnecessary code duplication.
- Test each functionality before proceeding to the next task.
- Commit completed tasks to the Git repository on a daily basis.
- Keep this README updated with development progress.

---

# Upcoming Requirements

Additional tasks and functionalities will be introduced on a daily basis.

Students are required to complete all previously assigned tasks before proceeding with newly assigned requirements.

This README will serve as the central reference for project requirements, development progress, and task completion.
