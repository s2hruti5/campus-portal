# 🎓 Campus Portal & RESTful Web Service

### A Smart Campus Application Using REST API Principles

**Institution:** K. K. Wagh Institute of Engineering Education & Research, Nashik

---

## 📌 Project Overview

The Campus Portal & RESTful Web Service is a web-based application designed to demonstrate how modern campus services can be organized and managed using REST API principles.

The application provides a centralized campus portal where users can explore institutional information, campus activities, events, auditorium facilities, and library services.

It demonstrates RESTful API operations such as GET, POST, PUT, and DELETE, along with JSON-based data exchange between the client and server.

The project also demonstrates the importance of Git-based version control and deployment planning in systematic web application development.

## 🎯 Problem Statement

Managing campus events, facility information, and institutional activities through separate platforms can make information difficult to access and maintain.

The proposed solution provides a centralized campus portal with a REST API-based approach to demonstrate how campus information can be retrieved, created, updated, and deleted efficiently.

## ✨ Key Features

- **Home Page:** Displays institutional information and campus introduction.
- **Smart Campus Services:** Provides information about campus events and activities.
- **Campus Portal:** Dedicated interface for REST API operations.
- **GET Operation:** Retrieves all campus events or a specific event using its ID.
- **POST Operation:** Creates and registers new campus events.
- **PUT Operation:** Defines the endpoint for updating existing event information.
- **DELETE Operation:** Removes or cancels an existing campus event.
- **JSON Data Exchange:** Displays structured JSON request and response data.
- **Interactive API Simulator:** Allows users to test basic API operations directly through the browser.
- **Responsive Design:** Uses modern CSS styling for a clean interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the web application |
| CSS3 | Styling, layout and responsive design |
| JavaScript | Dynamic functionality and API simulation |
| REST API Principles | Standardized resource-based communication |
| JSON | Data exchange format |
| Git | Version control |
| GitHub | Source code hosting and collaboration |

## 🏗️ Project Architecture

The application follows a simplified client-server architecture.

1. **Client Layer:** The user interacts with the campus portal through the browser.
2. **Presentation Layer:** HTML and CSS display the campus information and interactive interface.
3. **Application Logic:** JavaScript processes user actions and performs CRUD operations.
4. **Data Layer:** JavaScript maintains campus event records in an in-memory array.
5. **Communication Format:** JSON represents structured API responses.

**Note:** The current implementation simulates REST API operations within the browser using JavaScript. It does not currently connect to a separate backend server or permanent database.

## 🔗 REST API Endpoints

The application demonstrates the following REST API endpoint design.

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/campus-events` | Retrieve all campus events |
| GET | `/api/campus-events/{id}` | Retrieve a specific event |
| POST | `/api/campus-events` | Create a new campus event |
| PUT | `/api/campus-events/{id}` | Update an existing event |
| DELETE | `/api/campus-events/{id}` | Delete a campus event |

### HTTP Status Codes

- `200 OK` – Request completed successfully.
- `201 Created` – New campus event created.
- `400 Bad Request` – Required information is missing or invalid.
- `404 Not Found` – Requested campus event does not exist.

## 📦 JSON Data Format

The application uses JSON (JavaScript Object Notation) to represent campus event information.

### Sample JSON Request – POST

```json
{
  "title": "Annual Technical Symposium",
  "venue": "Main Auditorium",
  "date": "2027-01-15"
}
```

### Sample JSON Response – GET

```json
{
  "status": "success",
  "count": 2,
  "data": [
    {
      "id": 101,
      "campus": "K. K. Wagh Institute of Engineering Education & Research, Nashik",
      "title": "Annual National Technical Symposium",
      "venue": "Main Auditorium",
      "date": "2026-12-26"
    }
  ]
}
```

### Sample JSON Response – POST

```json
{
  "status": "success",
  "message": "Campus event created successfully",
  "data": {
    "id": 103,
    "title": "Annual Technical Symposium",
    "venue": "Main Auditorium",
    "date": "2027-01-15"
  }
}
```

## 🔄 CRUD Operations

The application demonstrates four fundamental data management operations:

- **Create:** Add new campus events using POST.
- **Read:** Retrieve campus event details using GET.
- **Update:** Modify existing event details using PUT (endpoint specification).
- **Delete:** Remove campus events using DELETE.

## 🔀 Git-Based Version Control Workflow

Git and GitHub provide a systematic approach to source code management.

### Step 1: Initialize Git

```bash
git init
```

### Step 2: Add Project Files

```bash
git add .
```

### Step 3: Commit Changes

```bash
git commit -m "Initial campus portal project"
```

### Step 4: Connect GitHub Repository

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

### Step 5: Push Code to GitHub

```bash
git branch -M main
git push -u origin main
```

### Step 6: Maintain Future Updates

```bash
git add .
git commit -m "Update campus portal features"
git push origin main
```

### Git Workflow

1. Create a repository on GitHub.
2. Maintain the main branch for stable code.
3. Create feature branches for new functionalities.
4. Test changes before merging.
5. Commit changes with meaningful messages.
6. Push updates to GitHub.
7. Merge approved changes into the main branch.

## 🚀 Deployment Plan

The application can be deployed using the following process:

1. Complete the HTML, CSS, and JavaScript development.
2. Test all interactive features and API simulations locally.
3. Upload the source code to a GitHub repository.
4. Configure GitHub Pages or another static hosting platform.
5. Deploy the project using the repository's main branch.
6. Test the deployed website across different browsers and devices.

**Suggested Hosting Platform:** GitHub Pages.

**Deployment Type:** Static website hosting.

**Important:** GitHub Pages can host the current browser-based application. A future version using a real backend REST API will require a backend hosting service and a database.

## 📈 Benefits of REST API and Git Practices

### REST API Benefits

- Provides a standardized communication structure.
- Supports organized resource management.
- Makes application functionality easier to extend.
- Uses lightweight JSON data exchange.
- Separates client-side presentation from backend service design.

### Git and GitHub Benefits

- Maintains a history of project changes.
- Supports collaboration among developers.
- Helps track and manage different versions.
- Allows developers to experiment using branches.
- Simplifies code sharing and deployment.

## 🔮 Future Enhancements

- Develop a separate backend using Node.js and Express.js.
- Integrate MongoDB or MySQL for permanent data storage.
- Implement student and administrator authentication.
- Add real-time campus announcements.
- Introduce online auditorium booking.
- Add digital library management.
- Implement role-based access control.
- Connect frontend operations to actual REST API endpoints.

## 🎓 Learning Outcomes

Through this project, we understand:

- How to design a campus-based web application.
- Fundamental REST API principles.
- HTTP methods and CRUD operations.
- JSON request and response structures.
- Client-server architecture.
- Git and GitHub version-control workflow.
- Basic web application deployment practices.

## 👩‍💻 Project Information

**Project Title:** Campus Portal & RESTful Web Service

**Institution:** K. K. Wagh Institute of Engineering Education & Research, Nashik

**Project Domain:** Web Development and REST API

**Project Type:** Academic Mini Project

---

## 📜 Conclusion

The Campus Portal & RESTful Web Service demonstrates how REST API principles can be applied to organize campus information and services through a centralized web interface.

The project provides practical exposure to HTTP methods, CRUD operations, JSON data exchange, and interactive JavaScript-based API simulation.

Furthermore, Git-based version control and a structured deployment plan highlight the importance of maintaining, managing, and delivering modern web applications systematically.

**⭐ If you find this project useful, consider giving the repository a star!**
