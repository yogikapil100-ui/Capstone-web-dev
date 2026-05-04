# MedCare – Healthcare Appointment & Health Dashboard

A full-stack-style React web application for managing healthcare appointments and patient records. Built as a capstone project demonstrating real-world React development skills.

---

## 🩺 Project Overview

**Domain:** Healthcare  
**Problem Statement:** A React-based healthcare management system to streamline appointment scheduling, patient record management, and provide actionable insights through an interactive dashboard.

---

## ✅ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 (Vite), JavaScript ES6+ |
| State Management | Redux Toolkit + React-Redux |
| Routing | React Router v6 |
| API Integration | Axios (configured), Fetch API |
| Charts | Recharts |
| Styling | Custom CSS (CSS Variables, responsive) |
| Performance | React.lazy() + Suspense (code splitting) |
| Deployment | Vercel / Netlify ready |

---

## 🚀 Features

### 1. Dashboard with Charts
- Summary stat cards (Today's appointments, Total patients, Pending, Critical cases)
- Area chart: Weekly appointment trends
- Pie chart: Appointment status distribution
- Bar chart: Appointments by medical specialty
- Upcoming appointments quick-view

### 2. Appointment Management (Search + Filter + Sort)
- Search by patient name, doctor, or specialty
- Filter by Status (Scheduled / Completed / Cancelled)
- Filter by Specialty and Appointment Type
- Sort by Date, Patient name, Doctor name
- Pagination (6 per page)
- Mark as Completed / Cancelled / Delete

### 3. Book Appointment (Multi-step Form with Validation)
- **Step 1 – Patient Info:** Name, age, gender, phone, email (all validated)
- **Step 2 – Appointment Details:** Specialty, doctor, date, time, type, notes
- **Step 3 – Review & Confirm:** Full summary before submission
- Auto-fill from existing patient registry
- Success confirmation with redirect

### 4. Patient Registry
- Card-based patient listing with search, gender filter, status filter, sort
- Add new patient with full form validation
- Remove patient with confirmation dialog
- Paginated display

### 5. Dark Mode Toggle
- Persistent dark/light mode via Redux + CSS variables

---

## 🗂 Project Structure

```
src/
├── components/
│   └── Layout.jsx          # Sidebar, topbar, navigation
├── pages/
│   ├── Dashboard.jsx        # Charts + stats overview
│   ├── Appointments.jsx     # List with search/filter/sort/pagination
│   ├── BookAppointment.jsx  # 3-step form with validation
│   └── Patients.jsx         # Patient registry with CRUD
├── store/
│   ├── store.js             # Redux store configuration
│   ├── appointmentsSlice.js # Appointment state + reducers
│   ├── patientsSlice.js     # Patient state + reducers
│   └── uiSlice.js           # Dark mode + sidebar state
├── App.jsx                  # Routes + lazy loading
├── main.jsx                 # React entry point
└── index.css                # Global design system CSS
```

---

## 🧠 Advanced Features Implemented

| Feature | Where Used |
|---------|-----------|
| ✅ Dashboard with Charts (Recharts) | Dashboard.jsx |
| ✅ Search + Filter + Sort | Appointments.jsx, Patients.jsx |
| ✅ Multi-step Forms with Validation | BookAppointment.jsx |
| ✅ Pagination | Appointments.jsx, Patients.jsx |
| ✅ Dark Mode Toggle | uiSlice.js + CSS variables |
| ✅ Redux Toolkit (State Management) | All pages |
| ✅ React Router v6 | App.jsx |
| ✅ Code Splitting (Lazy Loading) | App.jsx (React.lazy + Suspense) |
| ✅ CRUD Operations | Appointments + Patients |
| ✅ Error Boundary ready | Validation in forms |
| ✅ Responsive Design | CSS media queries |

---

## ⚙️ Setup & Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/your-username/healthcare-dashboard.git
cd healthcare-dashboard

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Build for production
npm run build

# 5. Preview production build
npm run preview
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🌐 Deployment (Vercel – Recommended)

1. Push code to GitHub
2. Go to [vercel.com](https://vercel.com) → Import Project → Select your repo
3. Framework: **Vite** (auto-detected)
4. Click **Deploy**
5. Your live URL is ready in ~60 seconds ✅

### Netlify Alternative
```bash
npm run build
# Drag and drop the `dist/` folder to netlify.com/drop
```

---

## 📊 API Integration Note

This project uses **static seed data** to simulate real-world healthcare data. To connect to a real API (e.g., a healthcare REST API):

1. Install axios: `npm install axios`
2. Create `src/services/api.js`:
```js
import axios from 'axios'
const api = axios.create({ baseURL: 'https://your-api.com/api' })
export default api
```
3. Replace slice initialState with async thunks (`createAsyncThunk`)

---

## 👨‍💻 Developer

- **Name:** [Your Name]
- **Roll No:** [Your Roll No]
- **Institution:** [Your College]
- **Domain:** Healthcare
- **Public API / Dataset:** Simulated healthcare data (extensible to real APIs)

---

## 📄 License

MIT – Free to use for academic and educational purposes.
