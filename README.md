# StudentHub — Campus Ecosystem Web Application

> **Tagline:** *Your Campus. Your Services. One Place.*

StudentHub is an all-in-one university student portal prototype designed to solve common student problems through one clean, responsive, and intuitive web application.

---

## 📖 Table of Contents

1. [Project Overview & Purpose](#-project-overview--purpose)
2. [Syllabus Compliance & Core Principles](#-syllabus-compliance--core-principles)
3. [Technologies Used](#-technologies-used)
4. [Key Features & Modules](#-key-features--modules)
5. [Folder Structure](#-folder-structure)
6. [How to Install and Run](#-how-to-install-and-run)
7. [How LocalStorage Persistence Works](#-how-localstorage-persistence-works)
8. [Help Desk Student ↔ Staff Admin Workflow](#-help-desk-student--staff-admin-workflow)
9. [Class Schedule & Real Attendance Math](#-class-schedule--real-attendance-math)
10. [Project Design Philosophy & Limitations](#-project-design-philosophy--limitations)

---

## 🎯 Project Overview & Purpose

University students often struggle with fragmented campus services: separate portals for hostel bookings, mess menus, food canteen orders, library book availability, academic timetables, attendance tracking, and complaint registers.

**StudentHub** integrates all these student services into a single, unified, modern web application.

---

## 🚨 Syllabus Compliance & Core Principles

This project strictly adheres to the university syllabus (Lectures 1–42):

- **Lecture 1–6:** HTML5 semantic structure, modern responsive CSS3, Flexbox, CSS Grid, mobile-first design and media queries.
- **Lecture 7–12:** JavaScript ES6+ fundamentals: variables (`let`/`const`), arrow functions, arrays, objects, loops, and modular code.
- **Lecture 13–18:** Array destructuring, spread operator, modules (import/export), DOM events, forms, JSON, and `localStorage`.
- **Lecture 19–24:** React JSX, functional components, props, controlled form inputs, event handling, and Vite tooling.
- **Lecture 25–30:** Component-based architecture, state management, list rendering with keys, and conditional rendering.
- **Lecture 31–36:** React Hooks (`useState`, `useEffect`, `useRef`), reusable UI composition, and lifting state up.
- **Lecture 37–42:** Component-based routing, modal views, tabs, and 404/empty state handling.

### 🚫 Strictly No Over-Engineering:
- **NO** Redux or external complex state libraries (uses React `useState` and `localStorage`).
- **NO** TypeScript, Next.js, or complex custom hooks.
- **NO** external paid AI APIs, Firebase, or complex backend databases.
- **NO** real payment gateways or delivery networks — realistic **Campus Pickup** flow is used.
- «*Simple code is more important than advanced code.*»

---

## 💻 Technologies Used

- **Frontend Library:** React 18
- **Build Tool:** Vite 5
- **Languages:** JavaScript (ES6+), JSX, HTML5
- **Styling:** Modern Pure CSS3 (CSS Variables, Flexbox, CSS Grid, Media Queries)
- **Icons:** Lightweight, custom-crafted inline SVG components (`Icons.jsx`)
- **Data Persistence:** Browser `localStorage`

---

## 🌟 Key Features & Modules

The application contains **14 fully functional modules**:

| # | Module | Description & Realistic Interactions |
|---|--------|--------------------------------------|
| 1 | **Dashboard** | Unified student overview: next lecture card, attendance gauge, today's 4-meal mess preview, active food order tracking, unread notice preview, active help request, upcoming events, and quick shortcuts. |
| 2 | **Hostel** | 4 Hostels (Franklin, Alfred Nobel, Newton, Einstein). 4 room tiers (1-Seater AC, 2-Seater AC, 3-Seater AC, 2-Seater Non-AC) with pricing, amenities, room booking modal, and "My Allotment" manager. |
| 3 | **Daily Mess** | Date-based meal schedule with calendar selector (defaults to current date), day switcher (Monday–Sunday), and 4 meals per day (Breakfast, Lunch, Evening Snacks, Dinner) with timings and special feast tags. |
| 4 | **Food Outlets** | 4 Campus Cafés (Campus Café, Food Court, Juice Corner, Snack Station). Add/remove items with quantity stepper, floating cart drawer, Campus Pickup checkout, and live order tracking (`Placed` ➔ `Preparing` ➔ `Ready for Pickup`). |
| 5 | **Digital Library** | 10 required subjects (Java, Python, C, OS, Linux, DSA, DBMS, CN, Maths, AI) with 35+ books. Search by title/author/shelf, availability filters (🟢 Available / 🔴 Issued), and 1-click book reservation with 48h counter pickup tokens. |
| 6 | **Class Schedule** | Automatically selects today's actual date on open. Student can pick any date. Shows lectures, lab rooms, and instructors. Displays `🏖️ Holiday — No Classes Today` for holidays or `No Classes Scheduled`. |
| 7 | **Attendance & Calculator** | Subject cards with progress bars and shortage warnings (<75%). Features a **real JavaScript Attendance Calculator** computing exact classes needed to attend or safe classes you can miss. |
| 8 | **Campus Notices** | Categorized circulars (Academic, Hostel, Library, Campus, Events). Unread badges, individual "Mark as Read", "Mark All as Read", and detailed circular popup modal. |
| 9 | **Campus Help Desk** | Student maintenance complaint submission (Wi-Fi, Electricity, Water, Cleaning, Mess, etc.) generating ticket IDs (e.g. #REQ-1042). Includes a **Staff Admin Panel** to update status in real-time. |
| 10 | **Lost & Found** | Repository of misplaced items across campus with location and contact information. Includes report forms for lost/found items and claim verification. |
| 11 | **Campus Events** | Tech fests, annual hackathons, coding contests, and masterclasses. Instant 1-click registration generating a digital Campus Entry Pass with QR simulation. |
| 12 | **Campus Store** | Stationery (spiral notebooks, gel pens, lab records) and college essentials (water bottles, cables, backpacks, calculators) with cart and campus counter pickup. |
| 13 | **Hub Assistant** | Friendly rule-based campus chatbot ("HubBot") answering queries on library timings, hostel rooms, mess food, complaints, store items, and class locations with suggested chips. |
| 14 | **Student Profile** | Student bio, roll number, course, batch, CGPA, and consolidated records summary (hostel allotment, orders count, reserved books, event passes, help tickets, emergency helplines). |

---

## 📁 Folder Structure

```
StudentHub/
│
├── public/
│   └── favicon.svg              # Campus hub SVG icon
│
├── src/
│   ├── components/
│   │   ├── Icons.jsx            # Reusable, lightweight SVG icons
│   │   ├── Sidebar.jsx          # Desktop navigation sidebar with badge counters
│   │   ├── Topbar.jsx           # Top header with live date/time & student profile pill
│   │   ├── MobileNav.jsx        # Mobile bottom navigation bar & drawer menu
│   │   ├── Modal.jsx            # Reusable popup modal component
│   │   └── Toast.jsx            # Notification toast alerts
│   │
│   ├── pages/
│   │   ├── Dashboard.jsx        # Central student snapshot & widgets
│   │   ├── Hostel.jsx           # Hostels, room types & booking flow
│   │   ├── Mess.jsx             # Date-based daily & weekly meal menus
│   │   ├── FoodOutlets.jsx      # 4 Outlets, active cart & order tracking
│   │   ├── Library.jsx          # 10 subjects, 35+ books & reservations
│   │   ├── Schedule.jsx         # Date-aware timetable & holiday handler
│   │   ├── Attendance.jsx       # Subject breakdown & pure JS calculator
│   │   ├── Notices.jsx          # Campus announcements & read/unread tracking
│   │   ├── HelpDesk.jsx         # Student complaint form & Staff Admin panel
│   │   ├── LostAndFound.jsx     # Found items gallery & report submission
│   │   ├── Events.jsx           # Events, 1-click register & digital pass
│   │   ├── CampusStore.jsx      # Stationery store, cart & campus pickup
│   │   ├── Assistant.jsx        # HubBot rule-based campus assistant
│   │   └── Profile.jsx          # Student credentials & activity logs
│   │
│   ├── data/
│   │   ├── initialData.js       # Realistic seed data for all 14 campus modules
│   │   └── chatbotRules.js      # Natural keyword parsing logic for HubBot
│   │
│   ├── utils/
│   │   └── storage.js           # Safe localStorage reader, writer & reset helper
│   │
│   ├── App.jsx                  # Main root application & global state
│   ├── main.jsx                 # Vite entrypoint
│   └── index.css                # Master clean CSS design system
│
├── index.html                   # HTML template
├── package.json                 # Project dependencies & scripts
├── vite.config.js               # Vite configuration
└── README.md                    # Project documentation
```

---

## 🚀 How to Install and Run

### Prerequisites
- Node.js (v16 or higher installed on your computer)
- npm (comes bundled with Node.js)

### Step-by-Step Instructions

1. **Extract the ZIP or Open the Project Folder:**
   ```bash
   cd StudentHub
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Start the Development Server:**
   ```bash
   npm run dev
   ```

4. **Open in Your Browser:**
   Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

5. **Build for Production (Optional):**
   ```bash
   npm run build
   ```

---

## 💾 How LocalStorage Persistence Works

StudentHub uses a clean utility in `src/utils/storage.js`:

```javascript
// Reading from storage with initial fallback:
export function loadFromStorage(key, defaultValue) {
  try {
    const saved = localStorage.getItem(`studenthub_${key}`);
    if (saved !== null) return JSON.parse(saved);
  } catch (e) {
    console.error(e);
  }
  return defaultValue;
}

// Saving to storage:
export function saveToStorage(key, value) {
  localStorage.setItem(`studenthub_${key}`, JSON.stringify(value));
}
```

The following student actions persist automatically across page reloads:
- 🛒 **Food Outlets & Cart:** Added food items and placed campus orders.
- 🏢 **Hostel Booking:** Room allocation and booking status.
- 📚 **Library Reservations:** Reserved textbooks and pickup tokens.
- 📢 **Notice Read State:** Marked circulars remain read.
- 🛠️ **Help Desk Requests:** Submitted tickets and Staff Admin status updates.
- 🔎 **Lost & Found:** User-submitted lost/found item reports.
- 🎉 **Events:** Registered events and generated digital passes.
- 🛍️ **Campus Store:** Store cart items and pickup orders.

---

## 👨‍💼 Help Desk Student ↔ Staff Admin Workflow

The Help Desk module demonstrates real-time state sharing between students and campus staff:

1. **Student submits a ticket:**
   - Student selects category (e.g. `Wi-Fi`), enters location (`Franklin A — Room 204`), and describes the issue.
   - Status defaults to **🟡 Pending** with auto-generated ID (e.g. `#REQ-1042`).
2. **Staff opens the "Staff Admin Panel" tab:**
   - Staff sees all tickets filed by students across campus.
   - Staff selects a new status from the dropdown: `In Progress` or `Resolved`.
3. **Student's "My Requests" tab updates immediately:**
   - Because state and `localStorage` are synchronized, the student's request status instantly updates to **🔵 In Progress** (with staff notes) or **🟢 Resolved**.

---

## 🧮 Class Schedule & Real Attendance Math

### 1. Date-Aware Class Schedule
- When the Schedule page opens, it automatically executes:
  ```javascript
  const today = new Date();
  const year = today.getFullYear();
  const month = String(today.getMonth() + 1).padStart(2, '0');
  const day = String(today.getDate()).padStart(2, '0');
  // Auto-selected: YYYY-MM-DD
  ```
- The student can manually pick any other date via the calendar.
- If the selected date is a holiday (e.g. Sunday or registered campus break), it renders:
  `🏖️ Holiday — No Classes Today`
- If no lectures are scheduled: `No Classes Scheduled`.

### 2. Pure JavaScript Attendance Calculator
The calculator performs pure mathematical calculation based on three inputs:
- Total Classes ($T$)
- Classes Attended ($A$)
- Target Percentage ($R\%$, default 75%)

**Formulas Applied:**
1. **Current Attendance:**
   $$\text{Current } \% = \left(\frac{A}{T}\right) \times 100$$

2. **Classes Needed (Shortage Case when Current $\% < R\%$):**
   $$\text{Classes to Attend } (x) = \left\lceil \frac{R \cdot T - 100 \cdot A}{100 - R} \right\rceil$$

3. **Classes You Can Safely Miss (Safe Case when Current $\% \ge R\%$):**
   $$\text{Missable Classes } (y) = \left\lfloor \frac{100 \cdot A - R \cdot T}{R} \right\rfloor$$

---

## 🎨 Project Design Philosophy & Limitations

### Design Philosophy
- **Modern & Sober:** Clean cards, rounded corners (`border-radius: 12px/16px`), subtle shadows, consistent typography (Plus Jakarta Sans & Inter), and meaningful color accents (Deep Indigo, Emerald, Amber, Rose).
- **Realistic Feel:** Feels like a real university student portal rather than a generic CRUD project.
- **Easy to Understand:** Simple component structure that any beginner can easily read, explain, and defend in evaluations.

### Realistic Prototype Limitations
- Uses simulated campus counter pickup instead of real payment gateways or real GPS delivery.
- Uses rule-based keyword matching for the campus assistant instead of paid external API keys.
- Uses browser `localStorage` for offline persistence instead of external database servers.

---

*Built with ❤️ for student campus life.*
