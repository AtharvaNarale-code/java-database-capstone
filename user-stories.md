
1. Admin User Stories

Focus: Access control, user management, and overall system oversight.
• US-A1: Admin Authentication & Dashboard
• Story: As an Admin, I want to securely log in to an admin dashboard so that I can monitor system activity and manage platform operations.
• Acceptance Criteria:
• Admin logs in using validated credentials with role-based access control (ROLE_ADMIN).
• Dashboard displays key metrics (total registered patients, active doctors, and daily appointments).
• US-A2: Manage Doctor Accounts
• Story: As an Admin, I want to add, update, or deactivate doctor profiles so that only verified practitioners are available to patients.
• Acceptance Criteria:
• Admin can create a doctor account with specialization, license number, and contact details.
• Deactivating a doctor hides them from patient search results without deleting historical appointment records.
• US-A3: Manage Patient Access
• Story: As an Admin, I want to view registered patients and suspend or reactivate accounts so that I can handle policy violations or duplicate profiles.
• Acceptance Criteria:
• Admin can search patients by name, email, or ID.
• Suspended patients cannot log in or book new appointments.
• US-A4: System-Wide Appointment Oversight
• Story: As an Admin, I want to view and filter all appointments across the system so that I can resolve scheduling conflicts or track clinic utilization.
• Acceptance Criteria:
• Admin can filter appointments by date, doctor, department, or status (BOOKED, CANCELLED, COMPLETED).

2. Patient User Stories

Focus: Registration, searching for doctors, and booking/managing appointments.
• US-P1: Patient Registration & Login
• Story: As a Patient, I want to register an account and log in securely so that I can access my personal profile and appointment history.
• Acceptance Criteria:
• Registration validates unique email format and strong password rules.
• Patient receives confirmation upon successful registration and is assigned ROLE_PATIENT.
• US-P2: Search & Filter Doctors
• Story: As a Patient, I want to search for doctors by specialization, name, or availability so that I can find the right specialist for my needs.
• Acceptance Criteria:
• Search returns matching active doctors along with their specialization and available time slots.
• US-P3: Book an Appointment
• Story: As a Patient, I want to select an available date and time slot with a doctor to book an appointment so that I can receive medical consultation.
• Acceptance Criteria:
• System prevents double-booking of the same doctor and time slot.
• Appointment status defaults to BOOKED and appears in the patient's upcoming appointments list.
• US-P4: Reschedule or Cancel an Appointment
• Story: As a Patient, I want to reschedule or cancel an upcoming appointment so that I can adjust my plans if needed.
• Acceptance Criteria:
• Cancellation/rescheduling is allowed up to a set cutoff window (e.g., 24 hours prior).
• Cancelling frees up the doctor's time slot for other patients.
• US-P5: View Appointment History
• Story: As a Patient, I want to view my past and upcoming appointments so that I can keep track of my healthcare visits and doctor notes.
• Acceptance Criteria:
• Appointments are separated into "Upcoming" and "Past" tabs, showing date, doctor name, status, and consultation notes.

3. Doctor User Stories

Focus: Managing schedules, viewing daily appointments, and updating consultation statuses.
• US-D1: Doctor Login & Profile Management
• Story: As a Doctor, I want to log in and update my profile details (bio, consultation fee, specialization) so that patients see accurate information.
• Acceptance Criteria:
• Doctor logs in with ROLE_DOCTOR permissions.
• Profile updates immediately reflect on the patient search page.
• US-D2: Set & Manage Availability
• Story: As a Doctor, I want to define my working days, hours, and leave dates so that patients can only book appointments when I am available.
• Acceptance Criteria:
• Doctor can add recurring weekly slots or block specific dates.
• Blocked dates prevent new bookings and alert the doctor if existing bookings conflict.
• US-D3: View Scheduled Appointments
• Story: As a Doctor, I want to view my daily and upcoming appointment schedule along with patient details so that I can prepare for consultations.
• Acceptance Criteria:
• Schedule displays appointment time, patient name, age/gender, and reason for visit.
• US-D4: Update Appointment Status & Add Notes
• Story: As a Doctor, I want to mark an appointment as completed or cancelled and add post-visit notes/prescriptions so that patient records remain up to date.
• Acceptance Criteria:
• Doctor can change status from BOOKED to COMPLETED or CANCELLED.
• Saved notes become visible to the patient under their appointment history.
