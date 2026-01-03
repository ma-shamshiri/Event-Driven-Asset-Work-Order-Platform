# Event-Driven Asset & Work Order Platform

A backend-focused, event-driven system for managing assets and work orders, designed to support reliable state transitions, notifications, and integrations across distributed services.

This project demonstrates how to build scalable, production-style backend systems using event-driven architecture, strong data modeling, and robust API design.

---

## 📚 Table of Contents
<details open>
<summary>Click to collapse</summary>

- [Overview](#toc-overview)
- [Key Features](#toc-key-features)
- [Architecture](#toc-architecture)
- [Technology Stack](#toc-technology-stack)
- [Data Model](#toc-data-model)
- [Event Processing & Reliability](#toc-event-processing)
- [Example Workflow](#toc-example-workflow)
- [Local Development](#toc-local-development)
- [Contact](#toc-contact)

</details>

---

<a id="toc-overview"></a>
## 🧠 Overview

Asset and work order management systems often need to coordinate multiple state changes, notifications, and downstream processes while maintaining consistency under concurrent usage.

This project implements a modular, event-driven platform that:
- Exposes REST APIs for asset and work order management
- Emits and consumes domain events for lifecycle transitions
- Ensures idempotent processing and data consistency
- Supports extensible workflows such as notifications and integrations

The system is designed with real-world backend constraints in mind, including concurrency, fault tolerance, and clear separation of responsibilities.

---

<a id="toc-key-features"></a>
## ⚙️ Key Features

- Asset and work order lifecycle management via RESTful APIs
- Event-driven state transitions using Kafka
- Idempotent event processing to prevent duplicate side effects
- Role-based access control for protected operations
- Reliable persistence with transactional guarantees
- Extensible architecture for downstream consumers

---

<a id="toc-architecture"></a>
## 🏗️ Architecture

The platform follows a layered, event-driven architecture:

### API Layer
- Spring Boot REST APIs for asset and work order operations
- Request validation and role-based access enforcement
- Clear separation between command handling and queries

### Domain & Service Layer
- Encapsulates business logic for asset and work order lifecycles
- Emits domain events on meaningful state changes
- Enforces invariants and consistency rules

### Event Streaming Layer
- Kafka used for publishing and consuming domain events
- Producers emit events for status transitions and side effects
- Consumers process events asynchronously with idempotency guarantees

### Persistence Layer
- PostgreSQL schema designed for relational integrity and performance
- Transactional writes for state changes
- Indexed queries supporting concurrent access patterns

---

<a id="toc-technology-stack"></a>
## 🧰 Technology Stack

- **Language:** Java  
- **Framework:** Spring Boot  
- **Database:** PostgreSQL  
- **Event Streaming:** Apache Kafka  
- **Containerization:** Docker  
- **CI/CD:** GitHub Actions  

The stack reflects commonly used technologies in enterprise backend and platform engineering.

---

<a id="toc-data-model"></a>
## 🗄️ Data Model

Core domain entities include:

- **Assets** — long-lived entities representing equipment or resources
- **Work Orders** — operational tasks associated with assets
- **Status Transitions** — controlled state changes emitting domain events

Relationships are explicitly modeled to ensure referential integrity and predictable query behavior under load.

---

<a id="toc-event-processing"></a>
## 🔄 Event Processing & Reliability

To ensure robustness in distributed environments, the system implements:

- Idempotent Kafka consumers to safely handle duplicate messages
- Transactional boundaries around state changes
- Explicit event schemas for backward compatibility
- Retry and failure handling for transient errors

These patterns help maintain consistency during retries and partial failures.

---

<a id="toc-example-workflow"></a>
## 📈 Example Workflow

1. A client creates or updates a work order via the REST API.
2. The service validates the request and applies business rules.
3. A domain event is published to Kafka for the state transition.
4. Consumers react asynchronously by:
   - Updating related records
   - Triggering notifications
   - Executing downstream integrations
5. All actions are persisted and traceable.

---

<a id="toc-local-development"></a>
## 🧪 Local Development

The platform can be run locally using Docker:

```bash
docker-compose up --build
```

---

<a id="toc-contact"></a>
## 📬 Contact

Feel free to reach out or explore more of my work:

- 📧 **Email:** [ma.shamshiri@gmail.com](mailto:ma.shamshiri@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/ma-shamshiri](https://www.linkedin.com/in/ma-shamshiri)
- 🧑‍💻 **GitHub:** [github.com/ma-shamshiri](https://github.com/ma-shamshiri)
