# API Gateway Service

A Spring Boot-based API Gateway for routing and proxying requests among microservices.

## Table of Contents

- [Overview](#overview)  
- [Features](#features)  
- [Prerequisites](#prerequisites)  
- [Getting Started](#getting-started)  
- [Configuration](#configuration)  
- [Running the Gateway](#running-the-gateway)  
- [Project Structure](#project-structure)  
- [Contributing](#contributing)  
- [License](#license)  

---

## Overview

This project implements an API Gateway as part of a microservices architecture. The gateway acts as a single entry point for client requests, forwarding them to appropriate backend services based on routing rules. It also allows for centralized configuration of cross-cutting concerns like security, authentication, rate limiting, logging, and routing.

The gateway is built using Spring Boot and Spring Cloud Gateway (or equivalent routing mechanism), and is designed to integrate with other microservices (e.g. user service, transaction service, authentication service, etc.).

---

## Features

- Request routing and proxying to backend microservices.  
- (Optional) Authentication & authorization checks at gateway level.  
- Centralized handling of cross-cutting concerns (logging, rate limiting, CORS, etc.).  
- Easy configuration of routes via properties / YAML.  
- Seamless integration with downstream Spring Boot microservices.  
- Compatible with your tech stack (Java 17, Spring 6, Tomcat 11.4).  

---

## Prerequisites

- Java 17 or higher  
- Maven (or your preferred build tool)  
- (Optional) Configuration for security/auth if used — e.g. JWT, OAuth, etc.  
- (Optional) Other microservices that the gateway will route to (e.g. user-service, transaction-service, etc.)  

---

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/GokulakrishnanMuthan/api-gateway-service.git
   cd api-gateway-service
