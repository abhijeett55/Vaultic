# ☁️ Vaultic – Cloud Storage Platform

A modern cloud storage platform built with **Angular, Java Spring Boot, Redis, and MinIO**, designed to provide reliable file management, efficient large-file uploads, and optimized metadata retrieval.


\<p align="center">   \<img src="[https://skillicons.dev/icons?i=angular,java,spring,redis,docker](https://skillicons.dev/icons?i=angular,java,spring,redis,docker)" alt="Tech Stack" />   \<img src="[https://skillicons.dev/icons?i=minio](https://skillicons.dev/icons?i=minio)" alt="MinIO" /> \</p>

\<p align="center">   \<b>A modern cloud storage platform for secure file management and efficient large-file uploads.\</b> \</p>

\<p align="center">
&#x20; \<a href="[https://vaultic-abhijeett55.vercel.app/](https://vaultic-abhijeett55.vercel.app/)">Live Demo\</a> •
&#x20; \<a href="[https://github.com/abhijeett55](https://github.com/abhijeett55)">GitHub\</a> •
&#x20; \<a href="[https://www.linkedin.com/in/abhijeett55/](https://www.linkedin.com/in/abhijeett55/)">LinkedIn\</a>
\</p>

---



🔗 **Live Demo:** [vaultic-abhijeett55.vercel.app](https://vaultic-abhijeett55.vercel.app/)

---

## 🚀 Overview

**Vaultic** is a cloud-based file storage application that enables users to upload, store, and manage files through a web-based interface.

The platform combines Spring Boot for backend services, Angular for the frontend, MinIO for object storage, and Redis for caching and faster metadata retrieval.

A key focus of the project is handling large files efficiently through **chunked multipart uploads**, reducing the limitations associated with conventional single-request file uploads.

## ✨ Key Features

- ☁️ **Cloud File Storage** – Upload and manage files using object storage powered by MinIO.
- 📦 **Chunked Multipart Uploads** – Split large files into smaller chunks for efficient uploading.
- 📂 **Large File Support** – Tested file uploads of up to 2 GB.
- ⚡ **Redis Caching** – Optimize frequently accessed file metadata.
- 🚀 **Performance Optimization** – Achieved a reported 70% reduction in metadata lookup latency through Redis-based optimization.
- 🖥️ **Web-Based Interface** – Manage stored files through an Angular frontend.
- 🔗 **Backend REST APIs** – Spring Boot-powered APIs for frontend-backend communication.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Angular |
| Backend | Java, Spring Boot |
| Object Storage | MinIO |
| Caching | Redis |
| API Communication | REST APIs |
| Deployment | Vercel (Frontend) |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Angular Frontend]
    B --> C[Spring Boot Backend]
    C --> D[Redis Cache]
    C --> E[MinIO Object Storage]
    C --> F[(Metadata Database)]
    D -.-> F
```

**Architecture Overview:**

1. **Angular Frontend:** Provides the user interface for uploading and managing files.
2. **Spring Boot Backend:** Handles API requests and coordinates file-related operations.
3. **Redis:** Caches frequently accessed metadata to reduce repeated database lookups.
4. **MinIO:** Stores file objects and supports multipart upload workflows.
5. **Metadata Database:** Maintains file-related information separately from the actual stored objects.

## 📤 Large File Upload Workflow

Vaultic implements chunked multipart uploading to handle large files more efficiently.

```mermaid
flowchart TD
    A[Select File] --> B[Split File into Chunks]
    B --> C[Upload Chunks]
    C --> D[Backend Coordinates Upload]
    D --> E[MinIO Multipart Storage]
    E --> F[Complete Multipart Upload]
    F --> G[File Successfully Stored]
```

**Workflow:**

1. The user selects a file through the Angular interface.
2. The file is divided into smaller chunks.
3. Chunks are uploaded through the backend workflow.
4. MinIO handles multipart object storage.
5. The multipart upload is completed to produce the stored file.

## ⚡ Performance Optimization

One of the primary engineering challenges was improving file metadata retrieval performance.

Vaultic integrates Redis caching to reduce repeated database lookups for frequently requested metadata.

**Reported result:**
- Approximately **70% reduction in metadata lookup latency** after Redis-based optimization.

## 💡 Engineering Highlights

- Implemented large-file upload workflows using chunked multipart uploads.
- Integrated MinIO as an object storage solution.
- Used Redis to optimize frequently accessed metadata.
- Developed REST APIs using Java and Spring Boot.
- Integrated an Angular frontend with backend services.
- Tested large-file upload workflows with files up to 2 GB.

## 🌐 Live Application

Try Vaultic here:

👉 [https://vaultic-abhijeett55.vercel.app/](https://vaultic-abhijeett55.vercel.app/)

---

## 👨‍💻 Author

**Abhijeet Biswas**

- GitHub: [@abhijeett55](https://github.com/abhijeett55)
- LinkedIn: [abhijeett55](https://www.linkedin.com/in/abhijeett55/)

---

⭐ If you find this project interesting, consider giving the repository a star!
