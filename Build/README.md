# HealthCamp Manager

**HealthCamp Manager** is a responsive, modern smart health web application built with **React**, **Vite**, and **Tailwind CSS** to help hospitals and NGOs organize and run free health camps in rural villages.

## Key Features

- **Role-Based Authentication**: Secure login with 3 roles — `Admin`, `Doctor`, and `Receptionist/Staff` (with clinical health records strictly restricted to `Admin` and `Doctor`).
- **Dashboard & Smart Analytics**: Visual charts for camp patient turnout, common diagnoses, medicine usage, upcoming camp reminders, and low-stock/expiry alerts.
- **Module 1 — Patient Registration**: Register patients with auto-generated unique Patient IDs (`HCM-P-xxxx`) and camp-wise Token Numbers (`T-01`, `T-02`, ...), search/filter, edit/delete, and view camp-wise patient lists.
- **Module 2 — Doctor Scheduling & Live Queue**: Manage doctor profiles, create village health camps with time slots, assign doctors with **automatic double-booking prevention**, assign patients to doctors, and manage the live consultation queue.
- **Module 3 — Digital Health Records**: Record symptoms, diagnosis, vitals (BP, sugar, weight, temperature), upload lab reports/files, view full patient history timelines across camps, and download or print formatted prescriptions (`Rx`).
- **Module 4 — Medicine Inventory Management**: Add medicine batches with expiry dates, receive low-stock and expiry alerts, **automatically deduct stock when a doctor prescribes**, and audit full Stock In/Out history.
- **Reports, Dark Mode & Export**: Export CSV reports for Patients, Camps, Inventory, Stock History, and Clinical Records; print executive summaries; toggle persistent Dark Mode.
- **Public & Staff Inquiries**: Anyone can submit camp requests, volunteer applications, or inquiries directly from the landing page (`Request Camp / Inquiry`) or from the `Inquiries` dashboard page.
- **Supabase Backend**: Connected to Supabase Postgres (`inquiries`, `patients`, `doctors`, `camps`, `camp_assignments`, `health_records`, `medicines`, `stock_history`, `notifications`, `app_settings`). Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env` (see `.env.example`).

## Demo Login Credentials

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@healthcamp.org` | `admin123` |
| **Doctor** | `doctor@healthcamp.org` | `doctor123` |
| **Receptionist / Staff** | `staff@healthcamp.org` | `staff123` |

*(You can also click any of the quick-fill role cards directly on the Login page.)*

## Setup Instructions

1. **Install dependencies**:
   ```bash
   npm install
   ```
   *(On Windows PowerShell if script execution policy blocks `npm`, use `npm.cmd install`.)*

2. **Start the development server**:
   ```bash
   npm run dev
   ```

3. **Build for production**:
   ```bash
   npm run build
   ```
