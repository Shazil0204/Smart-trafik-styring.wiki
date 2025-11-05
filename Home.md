# Table of Contents

- [Introduction](#introduction)
- [Project Goals](#project-goals)
- [Dividing Labour](#dividing-labour)
- [System Design](#system-design)
  - [⚙️ Architecture Overview](#️-architecture-overview)
  - [1. Hardware Layer](#1-hardware-layer)
  - [2. Messaging & Data Pipeline](#2-messaging--data-pipeline)
  - [3. API](#3-api)
    - [Backend Services](#backend-services)
    - [Why ASPNET Core](#why-aspnet-core)
    - [Sensor Log Flow](#sensor-log-flow)
  - [4. Frontend](#4-frontend)
    - [Why Blazor Server](#why-blazor-server)
  - [5. Database Layer](#5-database-layer)
  - [6. Deployment & Environment](#6-deployment--environment)
  - [7. Theoretical Section](#7-theoretical-section)
    - [Big Data Characteristics](#big-data-characteristics)
      - [Volume](#volume)
      - [Velocity](#velocity)
      - [Variety](#variety)
      - [Veracity](#veracity)
      - [Value](#value)
    - [Data Structure](#data-structure)
    - [Pipeline](#pipeline)
  - [8. Packages and Libraries](#8-packages-and-libraries)
    - [Arduino](#arduino)
    - [Backend and Frontend](#backend-and-frontent)
    - [Backend (ASP.NET Core API)](#backend-aspnet-core-api)
    - [Frontend (Blazor Server)](#frontend-blazor-server)
  - [9. Transport Protocols](#9-transport-protocols)
  - [10. GDPR Compliance](#10-gdpr-compliance)
  - [11. Data Streaming](#11-data-streaming)


# Introduction

Urban areas face growing challenges with traffic congestion and delays in public transport. These issues reduce efficiency, increase pollution, and frustrate commuters.  

To address this, the city of **Ringsted** has deployed a network of IoT sensors that continuously collect data on vehicle movements and traffic flow.  

This project proposes a **big data solution** that will:
- Collect and process real-time traffic data  
- Present insights to city planners for immediate decision-making  
- Store selected data for long-term analysis  

By leveraging data-driven insights, the project aims to optimize traffic flow, improve safety, and enhance public transportation efficiency.

---

# Project Goals

Our guiding principle is to deliver a functional MVP within the project deadline. Every technology choice was made based on experience and time constraints. We decided to use technologies we are familiar with, ensuring we could create something both **functional** and **scalable** within the available timeframe.

---

# Dividing Labour

We divided our labour in a way to make the most out of it. Each gets to do something and work is divided in a way so that each and everyone is working and work is not pushed on a single person

**Magnus**: MQTT, Arduino, Infrastructure

**Marcus**: Frontend

**Rune & Shazil**: API

---
# System Design

## ⚙️ Architecture Overview

The Smart Traffic system integrates IoT devices, real-time messaging, backend services, and a web-based dashboard. The solution is containerized using Docker for portability and scalability.

---

## 1. Hardware Layer
- **[Arduino](https://github.com/Shazil0204/Smart-trafik-styring/blob/main/arduino/)**: Collects sensor data such as vehicle detection.  
- Publishes data via the **MQTT protocol** to the messaging system.

---

## 2. Messaging & Data Pipeline
- **MQTT Broker**: Lightweight protocol for IoT devices to publish/subscribe traffic data.

---

## 3. [API](https://github.com/Shazil0204/Smart-trafik-styring/tree/main/api/Smart-trafic-controller-api)
The API is the communication layer between the database and the frontend. It also serves as a point of data validation, ensuring that incoming data meets our defined requirements before being saved.

### Backend Services
- **ASP.NET Core API**:
  - Acts as the central gateway for data access.  
  - Provides REST endpoints for the frontend and external systems.  

- #### Why ASP.NET Core?
  - Fast to produce an MVP (Minimum Viable Product)  
  - Easy integration with Blazor frontend and MariaDB  
  - Strong framework for building REST APIs quickly  

- #### Sensor Log Flow
  - SensorLog Service receives updates from the Arduino through MQTT whenever a traffic event occurs.
  - The SensorLog entry is stored in the database.
  - The frontend fetches the latest updates through endpoint.

## 4. [Frontend](https://github.com/Shazil0204/Smart-trafik-styring/tree/main/frontend/SmartTraficControlSystem)
- **Blazor (Server)**:
  - Provides a dashboard for city planners.    
  - Allows interaction with stored data.  

- #### Why Blazor Server?
  - Fast to produce an MVP  
  - Tight integration with .NET backend  

---

## 5. Database Layer
- **MariaDB**:
  - Stores historical traffic data for long-term analysis.  
  - Supports queries for trend detection, reporting, and optimization.  

---

## 6. Deployment & Environment
- **Docker Containers**:
  - You can look at our Docker documentation **[here](https://github.com/Shazil0204/Smart-trafik-styring/tree/main/docker)**
  - Each component (API, Blazor frontend, MariaDB) runs in isolated containers.  
  - Ensures portability, scalability, and simplified deployment.  

- **Arduino**:
  - To setup the Arduino, read the documentation **[here](https://github.com/Shazil0204/Smart-trafik-styring/tree/main/arduino)**

## 7. Theoretical section
### Big Data characteristics
The main characteristics of Big Data are described by the 5 V’s: Volume, Velocity, Variety, Veracity, and Value. Understanding these five dimensions helps us determine which data processing methods and techniques are most appropriate for our case.

---

#### Volume

The data volume in this case can increase exponentially. With only one IoT device, the amount of data generated is minimal, but the total volume can grow quickly as more devices are added or if each device transmits data more frequently. In our current setup, increasing the frequency doesn’t make much sense, but we’ve still designed the system to handle large amounts of data in real-time efficiently.

---

#### Velocity

Velocity refers to how quickly data can be transmitted and analyzed. In our case, thanks to the MQTT broker, data transfer feels almost instantaneous due to its fast and lightweight communication protocol.

---

#### Variety

Variety refers to the different types and structures of data. For example:
- Unstructured data includes plain text, emails, images, and videos.
- Semi-structured data often comes in formats like JSON, XML, or HTML.
- Structured data is highly organized, such as data stored in relational databases.

---

#### Veracity

Veracity refers to the quality and reliability of the data — essentially, how accurate, consistent, and clean the data is. In our case, since we built the IoT device ourselves, the data being transmitted and used is relatively clean and trustworthy.

---

#### Value

The value of data depends on how useful it is for the specific purpose. For example, if our goal is simply to detect whether a car is present or not, there’s no real value in storing the entire license plate number. Only the information relevant to our objective, that provides meaningful value.

---

### Data structure

In our project, we chose to use semi-structured data, specifically JSON.
- **Because**:
  - JSON is a semi-structured data format that is widely used and easy for both humans and machines to understand.
  - JSON is the format used by MQTT to structure its data during transmission.
  - Since JSON is a text-based format, it is easy to debug and map between objects.
   
---

### Pipeline

The term **pipeline** refers to a sequence of processes through which data flows. In our case, the pipeline works as follows:
- Consume data from the IoT device.
- Analyze and map the consumed data.
- Store the analyzed and mapped data in the database.
- The dashboard retrieves data in real-time through a subscription, which notifies it when to call the API for display and further analysis.

---

## 8. Packages and Libraries

This section lists the main libraries and packages used across different parts of the system.

### Arduino

  - PubSubClient – Used to handle MQTT communication between the IoT device and the backend.
  - WiFiS3 – Manages wireless networking on the Arduino UNO R4 WiFi. (Pre-installed, no manual installation required.)

### Backend and Frontent

  - Both use the MQTTnet NuGet package to subscribe to our MQTT broker and handle data from our IoT device in real-time.

### Backend (ASP.NET Core API)

  - Microsoft.AspNetCore.Mvc.NewtonsoftJson (v8.0.0) – Enables JSON serialization and formatting.
  - Microsoft.EntityFrameworkCore.Design (v8.0.0) – Provides tools for working with Entity Framework migrations and design-time services.
  - Microsoft.Extensions.Configuration.Json (v8.0.0) – Supports configuration management using JSON files.
  - MQTTnet (v3.0.5) – Provides MQTT protocol support for message publishing and subscription.
  - Newtonsoft.Json (v13.0.3) – Handles JSON parsing and serialization.
  - Pomelo.EntityFrameworkCore.MySql (v8.0.0) – Enables Entity Framework Core integration with MariaDB/MySQL.
  - Swashbuckle.AspNetCore (v9.0.6) – Adds Swagger documentation for the API.

### Frontend (Blazor Server)

  - MudBlazor (v8.13.0) – Provides a modern and responsive UI component library for Blazor, used to build the dashboard interface.
  - MQTTnet (v3.0.5) – Provides MQTT protocol support for message publishing and subscription.

Each package was selected to accelerate MVP development and ensure compatibility between services

---

## 9. Transport Protocols
### Arduino → Backend
  - Communication happens via the MQTT protocol, which provides lightweight and reliable message delivery in real-time between IoT devices and the backend service.

### Backend ↔ Frontend
  - Data is exchanged using HTTP requests with JSON as the payload format, ensuring simple and consistent data serialization between the API and Blazor frontend.

---

## 10. GDPR Compliance
Our system complies with GDPR principles by design
  - The Arduino only sends non-personal data such as VEHICLE_GREEN and VEHICLE_RED states.
  - No personally identifiable information (PII) is collected, stored, or processed at any stage.

Therefore, GDPR concerns are minimal in this project’s current scope

---

## 11. Data Streaming
*Data streaming refers to the continuous and flow of data from producers (IoT devices) to consumers (backend services and the dashboard).*

in our setup 
  - The Arduino continuously streams sensor data via MQTT, publishing messages whenever a traffic event (like VEHICLE_GREEN or VEHICLE_RED) occurs
  - The Backend subscribes to the MQTT topic, processes the message instantly, and updates the database or triggers related events.
  - The Frontend Dashboard retrieves the updates from the API when an event occurs, ensuring that city planners see traffic conditions in real-time.

This data flow forms the foundation of our smart traffic system, allowing quick detection, analysis, and response to traffic situations
