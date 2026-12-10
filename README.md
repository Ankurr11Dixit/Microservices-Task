# Skill Test 1 - Docker and Docker Compose

## Project Overview

This project demonstrates the containerization and deployment
of a Node.js-based microservices application using Docker
and Docker Compose.

The application consists of four independent microservices
that communicate through a shared Docker network named
`skilltest1network`.

## Microservices

| Service | Port | Description |
|---|---|---|
| User Service | 3000 | Retrieves user information |
| Product Service | 3001 | Retrieves product information |
| Order Service | 3002 | Creates and retrieves orders |
| Gateway Service | 3003 | Routes requests to backend services |

## Technologies Used

- Node.js
- Express.js
- Axios
- Docker
- Docker Compose
- Docker Networking
- Git and GitHub

## Prerequisites

Ensure the following are installed on your local machine:

- Docker Desktop
- Docker Compose
- Git

Verify the installation:

```bash
docker --version
docker compose version
git --version
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/Ankurr11Dixit/Microservices-Task.git
```

### 2. Navigate to the project directory

```bash
cd Microservices-Task/Microservices
```

### 3. Create the shared Docker network

If the network does not already exist, run:

```bash
docker network create skilltest1network
```

All four microservices communicate through this network.

### 4. Validate the Docker Compose configuration

```bash
docker compose config
```

### 5. Build and start all microservices

```bash
docker compose up --build -d
```

This command builds the Docker images using their respective
Dockerfiles and starts all four containers in detached mode.

### 6. Verify running containers

```bash
docker compose ps
```

All four services should be in the running state.

## Testing Instructions

### User Service

URL: http://localhost:3000/users

```bash
curl http://localhost:3000/users
```

Expected response:

```json
[
  {"id": 1, "name": "John Doe"},
  {"id": 2, "name": "Jane Smith"}
]
```

### Product Service

URL: http://localhost:3001/products

```bash
curl http://localhost:3001/products
```

Expected response:

```json
[
  {"id": 1, "name": "Laptop", "price": 999},
  {"id": 2, "name": "Phone", "price": 699}
]
```

### Order Service

URL: http://localhost:3002/orders

```bash
curl http://localhost:3002/orders
```

Expected initial response:

```json
[]
```

An empty array indicates that no orders have been created.

### Gateway Service

URL: http://localhost:3003/health

```bash
curl http://localhost:3003/health
```

Expected response:

```json
{
  "status": "Gateway Service is healthy"
}
```

### Inter-service Communication Testing

The following endpoints can be used to verify communication
between the Gateway Service and the backend microservices.

```bash
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

### Create an Order

```bash
curl -X POST http://localhost:3003/api/orders \
-H "Content-Type: application/json" \
-d '{"userId":1,"productId":1}'
```

Verify the created order:

```bash
curl http://localhost:3003/api/orders
```

Note: Orders are stored in memory and will be lost when
the Order Service restarts.

## Basic Troubleshooting

### 1. Docker Desktop is not running

Start Docker Desktop and verify connectivity:

```bash
docker info
```

### 2. Port is already in use

Check existing running containers:

```bash
docker ps
```

Stop the conflicting container:

```bash
docker stop <container-name>
```

### 3. Docker network not found

Check available networks:

```bash
docker network ls
```

Create the required network if it does not exist:

```bash
docker network create skilltest1network
```

### 4. Container fails to start

Check container status and logs:

```bash
docker compose ps -a
docker compose logs
```

Check logs for a specific service:

```bash
docker compose logs gateway-service
```

### 5. Inter-service communication failure

Verify that all containers are connected to the shared
Docker network:

```bash
docker network inspect skilltest1network
```

Ensure that service names and internal ports match
the URLs configured in the Gateway Service.

### 6. Rebuild containers after configuration changes

```bash
docker compose down
docker compose up --build -d
```

## ScreenShots

### All Four Containers Running Through Docker Compose

![Docker Compose Running](ScreenShots/Docker-compose-running.png)

### User Service - Port 3000

![User Service](ScreenShots/User-service-3000.webp)

### Product Service - Port 3001

![Product Service](ScreenShots/Product-service-3001.webp)

### Order Service - Port 3002

![Order Service](ScreenShots/Order-service-3002.webp)

### Gateway Service - Port 3003

![Gateway Service](ScreenShots/Gateway-service-3003.webp)

## Stop the Application

To stop and remove the containers:

```bash
docker compose down
```

The external Docker network will remain available.

## Conclusion

All four microservices were successfully containerized,
deployed using Docker Compose and individually validated
through their respective localhost endpoints.

The project demonstrates Docker image creation, container
management, shared networking, multi-container deployment
and REST API testing.

## Author

Ankur Dixit
