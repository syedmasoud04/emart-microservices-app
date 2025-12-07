# emart-app
# EMart Microservices App

EMart is a sample **microservices-based e-commerce application** deployed using **Docker** and **Docker Compose**.  
It demonstrates how to containerize multiple services (frontend, backend, databases) and run them together in a scalable way.

---

## Architecture

The application follows a **microservice architecture**:

- **Nginx (API Gateway)**  
  - Acts as a reverse proxy.  
  - Exposes endpoints: `/`, `/api`, `/webapi`.

- **Client (Angular App)**  
  - Frontend served at `/` through Nginx.  
  - Provides user interface.

- **Mart API (NodeJS Service)**  
  - Runs at `/api`.  
  - Handles core e-commerce features.  
  - Connects to **MongoDB**.

- **Books API (Java Service)**  
  - Runs at `/webapi`.  
  - Manages book-related operations.  
  - Connects to **MySQL**.

- **Databases**  
  - **MongoDB** → for Mart API.  
  - **MySQL** → for Books API.  

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)  
- [Docker Compose](https://docs.docker.com/compose/install/)  
- [Git](https://git-scm.com/)  

---

## Setup Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/syedmasoud04/emart-microservices-app.git
   cd emart-microservices-app
## DevOps Practice

- Practicing Git branching, commits, and pull requests.
