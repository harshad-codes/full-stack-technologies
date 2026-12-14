
# Study Experiment: Frameworks of Full Stack Development

**Ex. No:** 02  
**Date:** 14 December 2026

## Aim

To study the features, architecture and applications of Node.js, Express.js, Angular, React and MongoDB.

## 1. Node.js

### Introduction
Node.js is an open-source, cross-platform JavaScript runtime environment used to execute JavaScript outside the browser. It is built on Chrome's V8 JavaScript engine.

### Features
- Asynchronous and non-blocking I/O.
- Event-driven architecture.
- Uses an event loop to handle multiple requests.
- Supports packages through npm.

### Applications
- Web servers and REST APIs.
- Real-time chat applications.
- Streaming applications.

### Diagram 1: Node.js Event Loop

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Event Loop"]
    B --> C["Execute JavaScript Callbacks"]
    B --> D["Offload I/O Operations"]
    D --> E["OS / Worker Pool"]
    E --> F["Completed Operation"]
    F --> B
    C --> G["Send Response"]
```

## 2. Express.js

### Introduction
Express.js is a minimal and flexible web application framework for Node.js. It is used to develop web applications and REST APIs.

### Features
- Routing using GET, POST, PUT and DELETE.
- Middleware support.
- Request and response handling.
- Supports static files and API development.

### Applications
- REST API development.
- Back-end services.
- Web application development.

### Diagram 2: Express.js Request–Response Cycle

```mermaid
flowchart LR
    A["Client Request"] --> B["Middleware"]
    B --> C["Router"]
    C --> D["Route Handler"]
    D <--> E["Database"]
    D --> F["Response"]
    F --> A
```

## 3. Angular

### Introduction
Angular is an open-source, TypeScript-based front-end framework maintained by Google. It is used to develop dynamic single-page applications (SPAs).

### Features
- Component-based architecture.
- Data binding.
- Dependency injection.
- Built-in routing and form handling.

### Applications
- Enterprise web applications.
- Single-page applications.
- Interactive dashboards.

### Diagram 3: Angular Component Architecture

```mermaid
flowchart TD
    A["Component"] --> B["Template - HTML"]
    A --> C["TypeScript Logic"]
    C <--> D["Service"]
    D <--> E["Server / API"]
    B <--> C
```

## 4. React

### Introduction
React is an open-source JavaScript library developed by Meta for building interactive user interfaces using reusable components.

### Features
- Component-based architecture.
- JSX syntax.
- Virtual DOM.
- Props and state management.
- Hooks such as useState and useEffect.

### Applications
- Single-page applications.
- E-commerce websites.
- Social media interfaces.

### Diagram 4: React Rendering Process

```mermaid
flowchart TD
    A["Component"] --> B["Render UI"]
    B --> C["State Changes"]
    C --> D["Re-render Component"]
    D --> E["Update Required DOM Changes"]
```

## 5. MongoDB

### Introduction
MongoDB is an open-source, document-oriented NoSQL database. It stores data in flexible, JSON-like BSON documents.

### Features
- Flexible schema.
- Document-based storage.
- Indexing for efficient queries.
- Replication for high availability.
- Sharding for horizontal scalability.

### Applications
- Content management systems.
- Real-time applications.
- Data analytics and IoT applications.

### Diagram 5: MongoDB Data Structure

```mermaid
flowchart TD
    A["Database"] --> B["Collection"]
    B --> C["Document"]
    C --> D["Field : Value"]
```

## 6. Full Stack Integration

Node.js, Express.js, Angular or React, and MongoDB can work together to develop full stack applications.

### Diagram 6: Full Stack Integration

```mermaid
flowchart LR
    A["Angular / React<br/>Front End"] <-->|"HTTP / JSON"| B["Express.js<br/>Back End"]
    B --- C["Node.js<br/>Runtime Environment"]
    B <-->|"Database Operations"| D["MongoDB<br/>Database"]
```

### Popular Stacks

- **MERN:** MongoDB, Express.js, React and Node.js.
- **MEAN:** MongoDB, Express.js, Angular and Node.js.

## Result

Thus, the features, architecture and applications of Node.js, Express.js, Angular, React and MongoDB were studied. Their individual roles and integration in full stack development were understood.
