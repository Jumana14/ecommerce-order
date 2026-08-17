# ecommerce-order
# Ecommerce Order Microservice

This microservice is responsible for fetching and managing user orders in an ecommerce system.  
It provides APIs to retrieve order details, order history, and related information for authenticated users.

## Features
- Fetch all orders for a given user
- Retrieve specific order details by order ID
- Support for filtering orders (e.g., by status, date range)
- Lightweight and scalable design for microservice architecture

## Tech Stack
- Language: Node.js / Java / Python (choose based on your implementation)
- Framework: Express / Spring Boot / FastAPI
- Database: MySQL / PostgreSQL / MongoDB
- Authentication: JWT / OAuth2

## API Endpoints
- `GET /orders/{userId}` → Fetch all orders for a user
- `GET /orders/{userId}/{orderId}` → Fetch details of a specific order
- `GET /orders/{userId}?status=delivered` → Filter orders by status
