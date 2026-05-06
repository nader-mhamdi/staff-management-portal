# Staff Management Portal

A full-stack application designed to manage employee records and streamline HR administrative tasks. This system features a decoupled architecture with a Java-based REST API and a modern, responsive web interface.

---

## 🚀 Technologies Used

### 🔧 Backend (Java & Spring)
- **Spring Boot:** RESTful API development
- **Spring Data JPA:** Database communication and persistence
- **Spring Security:** Implementation of Basic HTTP Authentication
- **Database:** Support for H2 (development) and MySQL (production)
- **File System:** Integrated logic for PDF document handling

### 🎨 Frontend (React Ecosystem)
- **React + Vite:** High-performance frontend engine
- **Tailwind CSS:** Responsive and modern UI styling
- **Axios:** Asynchronous API integration
- **React Router:** Client-side navigation and routing

---

## ✅ Core Functionality

### 👨‍💼 Employee Lifecycle Management
- **Automated Identity Logic:** Unique Employee ID and Login ID generation.
- **Data Validation:** Built-in age verification (18+) and strict file-size constraints for document uploads.
- **Document Management:** Ability to upload and store employee resumes (PDF format).
- **Full CRUD Operations:** Centralized interface to Create, Read, Update, and Delete records.

### 🔍 Search & Data Oversight
- **Advanced Filtering:** Search by Name, Department, Employee ID, or Date of Birth ranges.
- **Efficient Pagination:** Server-side pagination to handle data lists smoothly.
- **Responsive Design:** Optimized layout for viewing and managing staff on different screen sizes.

---

## 🛠️ Installation & Setup

### 1. Backend Service
```bash
cd backend
./mvnw spring-boot:run
The service will run at http://localhost:8080

2. Frontend Interface
Bash
cd frontend
npm install
npm run dev
The interface will be available at http://localhost:5173

📁 Project Structure
Plaintext
├── backend/   # Spring Boot source code
├── frontend/  # React components and styling
└── docs/      # Documentation and assets
Developed by Nader Mhamdi