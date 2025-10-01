
# Hospital Management System (HMS)

A full-stack web application to manage hospital operations including patients, doctors, lab reports, and billing.

## Features

- **User Roles**: ADMIN, DOCTOR, RECEPTION, LAB
- **Authentication**: JWT-based login and registration
- **Patients Management**: Add, view, and manage patients
- **Doctor Treatments**: Add treatments for patients
- **Lab Reports**: Upload lab reports (PDF)
- **Billing**: Generate and view patient bills
- **Dashboard**: Overview of hospital data

## Tech Stack

- **Backend**: Node.js, Express.js, Prisma ORM, PostgreSQL
- **Frontend**: React.js, Vite, TailwindCSS, React Router
- **Authentication**: JWT
- **File Uploads**: Multer
- **PDF Generation**: PDFKit
- **Dev Tools**: Postman for API testing

## Backend Setup

1. Clone the repository
```bash
git clone https://github.com/sampremm/hospatal-management-system.git
cd Hospatel-Management-system/Backend
````

2. Install dependencies

```bash
npm install
```

3. Create `.env` from `.env.example` and fill in your database and JWT secret

4. Setup database with Prisma

```bash
npx prisma migrate dev --name init
npx prisma db seed
```

5. Start backend server

```bash
npm run dev
```

* Server runs at `http://localhost:5000`

---

## Frontend Setup

1. Navigate to frontend

```bash
cd ../frontend
```

2. Install dependencies

```bash
npm install
```

3. Start frontend server

```bash
npm run dev
```

* Frontend runs at `http://localhost:5173` (Vite default)

---

## Postman API Endpoints

### Auth

* **Register**: `POST /api/auth/register`
  Body: `{ name, email, password, role }`

* **Login**: `POST /api/auth/login`
  Body: `{ email, password }`

### Patients

* **Get All Patients**: `GET /api/patients` (Requires ADMIN or RECEPTION)
* **Create Patient**: `POST /api/patients` (Requires ADMIN or RECEPTION)
  Body: `{ name, age, gender, contact, doctorId }`
* **Get Single Patient**: `GET /api/patients/:id` (Requires token)

### Doctors

* **Get My Patients**: `GET /api/doctors/my-patients` (DOCTOR)
* **Add Treatment**: `POST /api/doctors/:patientId/treatments` (DOCTOR)
  Body: `{ description, date }`

### Labs

* **Upload Lab Report**: `POST /api/labs` (LAB)
  Form-data: `file` (PDF) and `patientId`

### Bills

* **Get Bills**: `GET /api/bills` (ADMIN, RECEPTION)
* **Get Bill Details**: `GET /api/bills/:id` (ADMIN, RECEPTION)

---

## Environment Variables

```
DATABASE_URL=postgresql://username:password@host:port/dbname
JWT_SECRET=your_jwt_secret
PORT=5000
```

---

## Git Ignore

Include `.env` and `node_modules`:

```
node_modules/
.env
dist/
.DS_Store
.vite/
*.log
```

---
