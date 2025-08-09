# Service Discovery

A microservice responsible for **registering and discovering** other services in a distributed system.  
It acts as a **central registry** that keeps track of active services, their locations, and statuses, enabling other services to communicate without hardcoding addresses.

---

## 🚀 Features
- **Centralized service registry** for microservices.
- **Dynamic registration & deregistration** when services start/stop.
- **Heartbeat mechanism** to monitor service availability.
- **Client-side load balancing** support.
- **Integration with API Gateway** for request routing.
- Works seamlessly with **Docker** and **Kubernetes**.

---

## 🛠 Tech Stack
- **Language:** Java (Spring Boot)
- **Framework:** Spring Cloud Netflix Eureka (Server & Client)
- **Build Tool:** Maven / Gradle
- **Deployment:** Docker + Kubernetes
- **Config Management:** Spring Cloud Config
