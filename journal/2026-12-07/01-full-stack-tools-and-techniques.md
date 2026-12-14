# Study Experiment: Full Stack Development – Tools and Techniques

**Date:** 07 December 2026

## 1. Aim

To study the tools and techniques used in full stack web development.

## 2. Introduction

Full stack development involves developing both the front end (client side) and back end (server side) of a web application, along with database management and deployment.

## 3. Full Stack Architecture

A full stack application consists of three major layers:

- **Front End:** User interface and user interaction.
- **Back End:** Server-side processing and business logic.
- **Database:** Stores and manages application data.

### Diagram 1: Full Stack Architecture

```mermaid
flowchart TB
    A["CLIENT - FRONT END<br/>HTML, CSS, JavaScript<br/>React / Angular"]
    B["SERVER - BACK END<br/>Node.js, Express.js<br/>Business Logic"]
    C["DATABASE<br/>MongoDB / MySQL"]
    A <-->|"HTTP Request / Response<br/>REST API, JSON"| B
    B <-->|"Database Queries"| C
```

## 4. Tools Used in Full Stack Development

### 4.1 Front-End Tools

- **HTML:** Defines the structure of web pages.
- **CSS / Bootstrap:** Provides styling and responsive design.
- **JavaScript:** Adds interactivity.
- **React.js / Angular:** Used for building user interfaces.

### 4.2 Back-End Tools

- **Node.js:** JavaScript runtime environment.
- **Express.js:** Framework for server-side routing and APIs.
- **Spring Boot / Django:** Alternative back-end frameworks.

### 4.3 Database Tools

- **MongoDB:** NoSQL database.
- **MySQL / PostgreSQL:** Relational SQL databases.

### 4.4 Development Tools

- **VS Code / IntelliJ IDEA:** Code editors and IDEs.
- **Git and GitHub:** Version control and collaboration.
- **Postman:** API testing.
- **npm:** Package manager.

### 4.5 Deployment Tools

- **Docker:** Application containerization.
- **Heroku / Netlify / AWS:** Application hosting and deployment platforms.

## 5. Popular Full Stack Development Stacks

### 5.1 MERN Stack

- **M:** MongoDB – Database
- **E:** Express.js – Back-end framework
- **R:** React.js – Front-end library
- **N:** Node.js – Runtime environment

### 5.2 MEAN Stack

- **M:** MongoDB – Database
- **E:** Express.js – Back-end framework
- **A:** Angular – Front-end framework
- **N:** Node.js – Runtime environment

### Diagram 2: MERN and MEAN Stacks

```mermaid
flowchart TB
    subgraph MERN["MERN STACK"]
        R["React.js<br/>Front End"] <--> E1["Express.js on Node.js<br/>Back End"] <--> M1["MongoDB<br/>Database"]
    end
    subgraph MEAN["MEAN STACK"]
        A["Angular<br/>Front End"] <--> E2["Express.js on Node.js<br/>Back End"] <--> M2["MongoDB<br/>Database"]
    end
```

**Difference:** MERN uses React.js, whereas MEAN uses Angular. Both share MongoDB, Express.js and Node.js.

## 6. Techniques Used in Full Stack Development

1. **Client–Server Communication:** Uses HTTP methods such as GET, POST, PUT and DELETE.
2. **RESTful API Design:** Enables communication between front end and back end, commonly using JSON.
3. **MVC Architecture:** Separates an application into Model, View and Controller.
4. **Authentication and Authorization:** Uses JWT or sessions for secure access.
5. **Responsive Design:** Makes applications suitable for different screen sizes.
6. **Version Control:** Uses Git operations such as commit, push, pull and branch.
7. **Testing and Debugging:** Uses unit testing, Postman and browser developer tools.

## 7. Full Stack Development Workflow

The development process follows a sequence from requirement analysis to deployment.

### Diagram 3: Development Workflow

```mermaid
flowchart TD
    A["Requirement Analysis"] --> B["Design"]
    B --> C["Front-End Development"]
    C --> D["Back-End Development"]
    D --> E["Database Integration"]
    E --> F["Testing"]
    F --> G["Deployment"]
```

## 8. Result

The tools and techniques used in full stack development were studied. The roles of front-end, back-end, database and deployment tools were identified. The MERN and MEAN stack architectures and the full stack development workflow were understood.