# SpareSeat — TicketReserve Platform

## Project Overview

SpareSeat is a centralized online event ticket reservation platform built as part of the SOEN 345 term project at Concordia University. The system replaces manual, fragmented booking methods with a streamlined digital experience that allows customers to browse events, reserve tickets, and receive email confirmations, all while giving event organizers full control over event creation, modification, and cancellation.

The application follows a two-tier client-server architecture. The backend is a Spring Boot REST API built with Java, backed by a relational database via JPA and secured with BCrypt password hashing. The frontend is a native Android application that communicates with the backend over HTTP/JSON using Retrofit 2. Two distinct user roles — **Customer** and **Host** — drive role-based routing and feature access throughout the system.

### Key Features

- **Account management** — Register and authenticate with email or phone number
- **Event browsing** — View, search, and filter events by date, location, or category
- **Ticket reservation** — Reserve tickets for events with automatic email confirmation
- **Event management** — Hosts can create, edit, and delete events from a dedicated dashboard
- **Session persistence** — Stay logged in across app restarts with local session storage

### Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot, Spring Data JPA, Spring Mail |
| Database | Relational DB (JPA/Hibernate) |
| Security | BCrypt (via Spring Security PasswordEncoder) |
| Client | Android (Java), Retrofit 2, Gson, Material Components |
| Build | Maven (backend), Gradle (client) |
| CI/CD | Codecov for coverage reporting |

## Contributors

| Name | GitHub Username | Student ID |
|------|----------------|------------|
|Gregory Sacciadis| SacciadisG |40207512|
|Benjamin Liu| benjaminsunliu |40280899|
|Jordan Yeh| YehJordan |40283075|
|Hendrik Tebeng| hendriktebeng |40282196|
|Akshey Visuvalingam| Akshey-Visu |40270505|

## Project Demo

https://github.com/user-attachments/assets/e806300c-ffc0-42fb-ab38-447cb90bf6a9

[YouTube Link to Demo](https://www.youtube.com/watch?v=jjJl4lh1TS4)