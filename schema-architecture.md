This Spring Boot application uses both MVC and REST controllers. Thymeleaf templates are used for the Admin and Doctor dashboards, while REST APIs serve all other modules. The application interacts with two databases—MySQL (for patient, doctor, appointment, and admin data) and MongoDB (for prescriptions). All controllers route requests through a common service layer, which in turn delegates to the appropriate repositories. MySQL uses JPA entities while MongoDB uses
document models.
1. User accesses AdminDashboard or Appointment pages.
2. The action is routed to the appropriate Thymeleaf or REST controller.
3. The controller calls the service layer which has actual business logic
4. Service layer uses extended methods from repository layer which has extended jpa repo
5. Jpa has many built in methods in order to facilitate searching and sorting
6. thing calls models class which holds parameters and schema
7. done

# Database Schema Design — Smart Clinic Management System

This document outlines the hybrid persistence architecture for the **Smart Clinic Management System** capstone project. It uses:
- **MySQL (Relational Database)** for structured, transactional core data requiring strict ACID compliance and referential integrity (`admin`, `patients`, `doctors`, `doctor_available_times`, and `appointments`).
- **MongoDB (NoSQL Document Database)** for flexible, semi-structured clinical documents (`prescriptions`) with nested arrays and evolving medical details.

---

## 1. MySQL Database Design

### Schema Overview & Relationships
- **`admin`**: Stores administrator credentials for portal oversight.
- **`patients`**: Stores registered patient demographics and login credentials.
- **`doctors`**: Stores physician profiles, specialties, and contact details.
- **`doctor_available_times`**: Normalized helper table storing atomic availability slots per doctor (avoids multi-valued columns in `doctors`).
- **`appointments`**: Core transactional table linking `patients` and `doctors` via foreign keys (`Many-to-One` to both `patients` and `doctors`).

---

### Table Specifications

#### 1.1 `admin`
Stores administrator accounts responsible for managing doctors, clinic operations, and analytics.

| Column Name | Data Type | Keys | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `admin_id` | `INT` | **PK** | `AUTO_INCREMENT`, `NOT NULL` | Unique identifier for each admin |
| `username` | `VARCHAR(50)` | — | `NOT NULL`, `UNIQUE` | Login username |
| `password_hash` | `VARCHAR(255)` | — | `NOT NULL` | BCrypt-hashed password |
| `email` | `VARCHAR(100)` | — | `NOT NULL`, `UNIQUE` | Admin email address |
| `full_name` | `VARCHAR(100)` | — | `NOT NULL` | Full name of the administrator |
| `created_at` | `TIMESTAMP` | — | `DEFAULT CURRENT_TIMESTAMP` | Record creation timestamp |

#### 1.2 `patients`
Stores registered patient records and portal authentication credentials.

| Column Name | Data Type | Keys | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `patient_id` | `INT` | **PK** | `AUTO_INCREMENT`, `NOT NULL` | Unique identifier for each patient |
| `name` | `VARCHAR(100)` | — | `NOT NULL` | Patient's full name |
| `email` | `VARCHAR(100)` | — | `NOT NULL`, `UNIQUE` | Email used for login and reminders |
| `password_hash` | `VARCHAR(255)` | — | `NOT NULL` | BCrypt-hashed password |
| `phone` | `VARCHAR(15)` | — | `NOT NULL`, `UNIQUE` | Contact phone number |
| `address` | `VARCHAR(255)` | — | `NOT NULL` | Residential address |
| `date_of_birth` | `DATE` | — | `NULL` | Date of birth (optional) |
| `created_at` | `TIMESTAMP` | — | `DEFAULT CURRENT_TIMESTAMP` | Account registration timestamp |

#### 1.3 `doctors`
Stores doctor directory records, specialties, and authentication details.

| Column Name | Data Type | Keys | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `doctor_id` | `INT` | **PK** | `AUTO_INCREMENT`, `NOT NULL` | Unique identifier for each doctor |
| `name` | `VARCHAR(100)` | — | `NOT NULL` | Doctor's full name |
| `specialty` | `VARCHAR(100)` | — | `NOT NULL` | Medical specialty (e.g., Cardiology) |
| `email` | `VARCHAR(100)` | — | `NOT NULL`, `UNIQUE` | Email used for login and notifications |
| `password_hash` | `VARCHAR(255)` | — | `NOT NULL` | BCrypt-hashed password |
| `phone` | `VARCHAR(15)` | — | `NOT NULL`, `UNIQUE` | Contact phone number |
| `created_at` | `TIMESTAMP` | — | `DEFAULT CURRENT_TIMESTAMP` | Profile creation timestamp |

#### 1.4 `doctor_available_times`
Normalizes each doctor's daily available time slots into atomic rows (1NF compliance).

| Column Name | Data Type | Keys | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `slot_id` | `INT` | **PK** | `AUTO_INCREMENT`, `NOT NULL` | Unique identifier for the slot |
| `doctor_id` | `INT` | **FK** | `NOT NULL`, references `doctors(doctor_id)` | Associated doctor |
| `available_time` | `VARCHAR(50)` | — | `NOT NULL` | Time slot (e.g., `09:00-10:00`) |

> **Composite Constraint:** `UNIQUE (doctor_id, available_time)` prevents duplicate time slots for the same doctor.

#### 1.5 `appointments`
Tracks scheduled, completed, and cancelled consultations between patients and doctors.

| Column Name | Data Type | Keys | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `appointment_id` | `INT` | **PK** | `AUTO_INCREMENT`, `NOT NULL` | Unique identifier for each appointment |
| `doctor_id` | `INT` | **FK** | `NOT NULL`, references `doctors(doctor_id)` | Assigned doctor |
| `patient_id` | `INT` | **FK** | `NOT NULL`, references `patients(patient_id)` | Booking patient |
| `appointment_time` | `DATETIME` | — | `NOT NULL` | Date and time of the appointment |
| `status` | `ENUM` | — | `NOT NULL`, `DEFAULT 'SCHEDULED'` | `'SCHEDULED'`, `'COMPLETED'`, `'CANCELLED'` |
| `notes` | `TEXT` | — | `NULL` | Optional reason for visit or remarks |
| `created_at` | `TIMESTAMP` | — | `DEFAULT CURRENT_TIMESTAMP` | Booking creation timestamp |

> **Composite Constraint:** `UNIQUE (doctor_id, appointment_time)` prevents double-booking the same doctor at the exact same timestamp.

---

### MySQL DDL Script

```sql
CREATE DATABASE IF NOT EXISTS cms;
USE cms;

CREATE TABLE admin (
    admin_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    full_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE patients (
    patient_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(15) NOT NULL UNIQUE,
    address VARCHAR(255) NOT NULL,
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE doctors (
    doctor_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    specialty VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    phone VARCHAR(15) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE doctor_available_times (
    slot_id INT AUTO_INCREMENT PRIMARY KEY,
    doctor_id INT NOT NULL,
    available_time VARCHAR(50) NOT NULL,
    CONSTRAINT fk_available_doctor
        FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
        ON DELETE CASCADE,
    CONSTRAINT uq_doctor_slot
        UNIQUE (doctor_id, available_time)
);

CREATE TABLE appointments (
    appointment_id INT AUTO_INCREMENT PRIMARY KEY,
    doctor_id INT NOT NULL,
    patient_id INT NOT NULL,
    appointment_time DATETIME NOT NULL,
    status ENUM('SCHEDULED', 'COMPLETED', 'CANCELLED') NOT NULL DEFAULT 'SCHEDULED',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_appointment_doctor
        FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_appointment_patient
        FOREIGN KEY (patient_id) REFERENCES patients(patient_id)
        ON DELETE CASCADE,
    CONSTRAINT uq_doctor_appointment_time
        UNIQUE (doctor_id, appointment_time)
);
{
  "_id": "66b1f8c2a9d4e7001c8b4567", // Auto-generated MongoDB ObjectId
  "appointmentId": 1042,             // Cross-reference to MySQL appointments.appointment_id
  "patientId": 205,                  // Cross-reference to MySQL patients.patient_id for fast history lookups
  "patientName": "Aarav Sharma",     // Denormalized snapshot so historical prescriptions remain intact
  "doctorId": 14,                    // Cross-reference to MySQL doctors.doctor_id
  "doctorName": "Dr. Priya Nair",    // Denormalized snapshot for zero-join reads in the UI
  "issuedAt": "2026-12-23T11:30:00Z",// ISO-8601 UTC timestamp
  "diagnosis": "Acute Upper Respiratory Infection",
  "medications": [                   // Embedded array avoids a separate SQL join table
    {
      "name": "Amoxicillin",
      "dosage": "500mg",
      "frequency": "Twice daily",
      "duration": "7 days",
      "instructions": "Take after meals"
    },
    {
      "name": "Paracetamol",
      "dosage": "650mg",
      "frequency": "As needed",
      "duration": "3 days",
      "instructions": "Do not exceed 3 tablets in 24 hours"
    }
  ],
  "labTests": [                      // Optional flexible array; omitted if no tests are ordered
    "Complete Blood Count (CBC)"
  ],
  "doctorNotes": "Maintain hydration and rest. Follow up if fever persists beyond 72 hours.",
  "followUpDate": "2026-12-30",      // Optional field; null if no follow-up is required
  "tags": ["respiratory", "antibiotic", "outpatient"] // Supports flexible search & analytics
}
