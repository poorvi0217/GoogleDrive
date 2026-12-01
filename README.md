
GoogleDrive Clone

A microservices-based cloud storage and file management platform inspired by Google Drive. This project allows users to upload, organize, store, and manage files through a decoupled web interface and backend service architecture.

Architecture & Project Structure

The repository is organized into distinct services that handle routing, discovery, core logic, storage, and the user interface:
• API-Gateway — Central entry point for all incoming client requests, handling routing, load balancing, and cross-cutting concerns.
• service-registry — Service discovery server that registers and tracks active microservices across the network.
• Drive-Service — Core business logic responsible for file metadata, folder hierarchies, sharing permissions, and user operations.
• storageService — Dedicated microservice for handling binary file uploads, downloads, and physical/cloud object storage.
• Drive-UI/drive-ui — Frontend web application providing an intuitive interface for users to interact with their drive.

Key Features

• File Management — Upload, download, rename, and delete files seamlessly.
• Folder Organization — Create nested directories and structure files logically.
• Microservices Architecture — Independent scaling and deployment of gateway, storage, and metadata services.
• Service Discovery — Dynamic registration and health monitoring via the service registry.

Getting Started


Prerequisites

Ensure you have the following installed on your local machine before running the services:
• Java Development Kit (JDK) 17+ & Maven/Gradle (for backend services)
• Node.js & npm/yarn (for Drive-UI)
• Git
