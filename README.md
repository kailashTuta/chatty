# Real-Time Chat Application

## Introduction

This project aims to provide a real-time chat experience that's both scalable and secure. With a focus on modern technologies, we're building an application that's easy to use and maintain.

## Detailed Workflow Description

![Application workflow](https://github.com/user-attachments/assets/f845a188-8e70-42f7-8577-30af38e83053)

- **User interaction:** Users interact with the frontend application in their browser. This includes logging in, sending messages, and navigating through the chat interface.
- **Frontend (React app):** The frontend renders the user interface and handles user input. It communicates with the backend through HTTP requests and WebSocket connections.
- **Backend (Node.js/Express + Socket.IO):** The backend handles server-side logic and processes API requests such as authentication, message retrieval, and message storage. Socket.IO manages real-time, bidirectional communication, including typing indicators and new messages.
- **MongoDB:** MongoDB stores persistent data, including user profiles and chat messages. The backend retrieves and updates this data as needed.

## Features

- **Real-time messaging:** Send and receive messages instantly using Socket.IO.
- **User authentication and authorization:** Securely manage user access with JWT.
- **Scalable and secure architecture:** Built to handle large volumes of traffic and data.
- **Modern UI design:** A user-friendly interface crafted with React and Tailwind CSS.
- **Profile management:** Users can upload and update their profile pictures.
- **Online status:** View users' real-time online/offline status.

## Tech Stack

- **Backend:** Node.js, Express, MongoDB, Socket.IO
- **Frontend:** React, Tailwind CSS
- **Containerization:** Docker
- **Orchestration:** Kubernetes (planned)
- **Web server:** Nginx
- **State management:** Zustand
- **Authentication:** JWT
- **Styling components:** DaisyUI

## Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher)
- [Docker](https://www.docker.com/get-started/) (for containerizing the app)
- [Git](https://git-scm.com/downloads) (to clone the repository)

## Set Up the Environment File

1. Navigate to the `backend` directory:

   ```bash
   cd backend
   ```

2. Create a `.env` file with the following content. Modify the values as needed:

   ```env
   MONGODB_URI=mongodb://mongoadmin:secret@mongodb:27017/dbname?authSource=admin
   JWT_SECRET=your_jwt_secret_key
   PORT=5001
   ```

   Replace `your_jwt_secret_key` with a strong secret key of your choice.

## Clone the Repository

```bash
git clone https://github.com/kailashTuta/chatty.git
cd chatty
```

## Build and Run the Application

1. Build and start the containers:

   ```bash
   docker-compose up -d --build
   ```

   The compose setup uses MongoDB 4.4 for compatibility with CPUs that do not support AVX. MongoDB 4.4 is end-of-life; use a supported MongoDB release on AVX-capable hardware for production. Do not use this downgrade with a data volume created by MongoDB 5 or later; keep the volume and run a supported MongoDB release on AVX-capable hardware instead.

2. Open the application in your browser:

   ```text
   http://localhost:8080
   ```

## Manual Docker Setup

Follow these steps to run the application manually with Docker.

### Create a Docker Network

```bash
docker network create full-stack
```

### Build the Frontend

```bash
cd frontend
docker build -t full-stack_frontend .
```

### Run the Frontend Container

```bash
docker run -d --network=full-stack -p 5173:5173 --name frontend full-stack_frontend:latest
```

The frontend will be accessible on port 5173.

### Run the MongoDB Container

```bash
docker run -d -p 27017:27017 --name mongo mongo:latest
```

### Build the Backend

```bash
cd backend
docker build -t full-stack_backend .
```

### Run the Backend Container

```bash
docker run -d --network=full-stack --add-host=host.docker.internal:host-gateway -p 5001:5001 --env-file .env full-stack_backend
```

This starts the backend container and exposes the API on port 5001.

```text
Backend API: http://localhost:5001
```

### Verify the Connection

```bash
docker-compose logs -f
```

Once the backend and frontend containers are running, open the frontend:

```text
http://localhost
```

You can now interact with the real-time chat app and start messaging.

## Contributing

We welcome contributions from DevOps and developers of all skill levels. Here's how you can contribute:

- **Report bugs:** Open an issue with detailed information about the problem.
- **Suggest features:** Open an issue to discuss your idea.
- **Submit pull requests:** Submit your fix or feature and ensure it passes any linting or tests, if applicable.

## Join the Community

We invite you to join our community of developers and contributors. Let's work together to build an amazing real-time chat application!

- Star this repository to show your support.
- Fork this repository to contribute to the project.
- Open an issue to report bugs or suggest features.
- Submit a pull request to contribute code changes.

## Future Plans

This project is evolving, and here are some planned improvements:

- [ ] **CI/CD pipelines:** Implement continuous integration and continuous deployment pipelines.
- [ ] **Kubernetes:** Add Kubernetes manifests for container orchestration on cloud platforms such as AWS, GCP, or Azure.
- [ ] **Feature expansion:** Add features such as group chats, media sharing, and user status updates.

Stay tuned for updates as we continue to improve and expand this project.

## Project Snapshots

![Settings](frontend/public/settings.png)

![Chat](frontend/public/chat.png)

![Logout](/frontend/public/logout.png)

![Login](/frontend/public/login.png)
