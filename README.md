
# 📚 CollabStudy - Real-Time Collaboration Platform

**CollabStudy** is a real-time virtual study room application that allows users to collaborate on PDF documents instantly. It features live synchronization of page turns, highlighting, drawing, and chat, making remote group study seamless.

**🔗 Live Demo:** [Click here to view the App](https://collab-frontend-git-main-arunimachakrabortys-projects.vercel.app)

---

## 🚀 Key Features

* **📄 Real-Time PDF Sync:** When one user changes the page, it updates for everyone in the room instantly.
* **🖍️ Live Collaboration:** Highlight text and add notes that sync across all connected users.
* **💬 Integrated Chat:** Real-time messaging for discussing concepts while studying.
* **🔒 Secure Authentication:** User registration and login protected by JWT (JSON Web Tokens).
* **📂 Cloud Storage:** PDFs are uploaded and served securely via the backend.

---

## 🏗️ System Architecture

CollabStudy uses a React frontend connected to a Node.js backend. REST APIs handle authentication and document operations, while Socket.io manages real-time collaboration between participants.

```mermaid
flowchart TD
    A[User 1] --> C[React Frontend]
    B[User 2] --> C

    C --> D[Node.js and Express Backend]

    D --> E[JWT Authentication]
    D --> F[REST APIs]
    D --> G[Socket.io Server]

    F --> H[Multer File Upload]
    H --> I[PDF Storage]

    E --> J[(MongoDB Atlas)]
    F --> J
    G <--> K[Real-Time Events]

    K <--> C
    I --> C
```

---

## 🔄 How It Works

### 1. User Authentication

Users can register or log in securely. The backend validates credentials and provides a JWT token that is used for authenticated requests.

```mermaid
flowchart TD
    A[User] --> B[Register or Login]
    B --> C[Frontend Authentication Request]
    C --> D[Backend Validation]
    D --> E{Credentials Valid?}
    E -->|No| F[Display Error]
    E -->|Yes| G[Generate JWT]
    G --> H[Store Authentication Token]
    H --> I[Access Protected Features]
```

### 2. PDF Upload and Rendering

Users upload PDF documents, which are handled by the backend. The frontend renders the document using PDF.js.

```mermaid
flowchart TD
    A[User Selects PDF] --> B[Frontend Upload Request]
    B --> C[Backend REST API]
    C --> D[Multer Middleware]
    D --> E[Store PDF]
    E --> F[Return Document Response]
    F --> G[Frontend Receives PDF]
    G --> H[PDF.js Rendering]
    H --> I[Display PDF]
```

### 3. Real-Time PDF Synchronization

When one participant changes the PDF page, the frontend emits a Socket.io event. The backend broadcasts the update to other users in the same study room.

```mermaid
flowchart TD
    A[User 1 Changes PDF Page] --> B[Socket.io Event]
    B --> C[Backend Socket Handler]
    C --> D[Identify Study Room]
    D --> E[Broadcast Page Update]
    E --> F[User 2 Receives Event]
    E --> G[User 3 Receives Event]
    F --> H[Update PDF Page]
    G --> H
```

### 4. Live Collaboration

Highlights, annotations, drawing activities, and chat messages are synchronized between connected participants.

```mermaid
flowchart TD
    A[User Performs Action] --> B{Action Type}
    B --> C[Highlight or Annotation]
    B --> D[Drawing]
    B --> E[Chat Message]

    C --> F[Socket.io Event]
    D --> F
    E --> F

    F --> G[Backend Event Handler]
    G --> H[Broadcast to Room]
    H --> I[Other Participants]
    I --> J[Update Frontend UI]
```

---

## 🛠️ Tech Stack

**Frontend:**

* React.js (Vite)
* Socket.io-client (Real-time communication)
* Tailwind CSS (Styling)
* PDF.js (Document rendering)

**Backend:**

* Node.js & Express.js
* MongoDB Atlas (Database)
* Socket.io (WebSockets)
* Multer (File Handling)

---

## 🔌 Communication Flow

CollabStudy uses two communication mechanisms:

| Communication | Purpose |
|---|---|
| REST API | Authentication, PDF uploads, and document-related requests |
| Socket.io | Real-time page synchronization, annotations, drawing, and chat |

```mermaid
flowchart LR
    A[React Frontend] -->|HTTP Requests| B[Express REST API]
    B --> C[(MongoDB Atlas)]

    A <-->|WebSocket Events| D[Socket.io Server]
    D <--> E[Other Connected Users]
```

---

## ⚙️ How to Run Locally

### Prerequisites

* Node.js
* npm
* Git

### 1. Clone the Repository

```bash
git clone https://github.com/Arunima2304/collab-frontend.git
cd collab-frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run the App

```bash
npm run dev
```

The frontend development server will start. Open the local URL displayed in your terminal.

**Note:** The frontend also requires the backend server to be running or its deployed URL to be configured correctly.

---

## ☁️ Deployment

The frontend application is deployed on **Vercel**.

**🔗 Live Demo:** [CollabStudy](https://collab-frontend-git-main-arunimachakrabortys-projects.vercel.app)

---

## 🔮 Future Improvements

* Improved collaborative drawing tools.
* Enhanced document and session management.
* Better annotation organization.
* Improved user experience for larger study rooms.

---

## 👥 Project

**CollabStudy** – A real-time collaborative study platform designed to make group learning more interactive and synchronized.

**Frontend Repository:** [link](https://github.com/Arunima2304/collab-frontend)
**Backend Repository:** [link](https://github.com/Arunima2304/collab-frontend)
**Live Demo:** [Open CollabStudy](https://collab-frontend-git-main-arunimachakrabortys-projects.vercel.app)

---
