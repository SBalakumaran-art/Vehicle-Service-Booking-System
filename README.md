[project_readme.md](https://github.com/user-attachments/files/35624869/project_readme.md)
# AutoCare Service Hub 🚗🔧

A responsive, single-page web application for booking vehicle servicing appointments and tracking real-time repair progress through a multi-stage workflow.

## 📋 Overview

**AutoCare Service Hub** provides a clean, side-by-side interface designed for both customers and service center staff:
- **Left Panel (Book a Service):** An interactive booking form with real-time field validation and date restrictions.
- **Right Panel (Service Progress Tracker):** A live dashboard displaying active service tickets, visual progress steppers, timestamps, and stage-advancement controls.

---

## ✨ Features

- **Service Booking Form:**
  - Captures customer name, vehicle registration number (auto-formatted to uppercase), vehicle type (`Car`, `Two-Wheeler`, `SUV`), service package, preferred date, and optional issue notes.
  - Prevents selecting past dates by dynamically setting the minimum date to today.
  - Client-side validation with clear inline error feedback.
- **5-Stage Repair Progress Stepper:**
  - Tracks vehicles across five distinct milestones:
    1. **Booked**
    2. **Vehicle Received**
    3. **In Repair**
    4. **Quality Check**
    5. **Ready**
  - Visual color-coded indicators for completed (green), active (amber), and upcoming (gray) stages.
- **Interactive Stage Management:**
  - Advance any active booking through service stages with a single click (`Advance Stage`).
  - Automatically updates the `Updated` timestamp and disables the button once a vehicle reaches the `Ready` stage.
- **Responsive Design:**
  - Adapts seamlessly across desktop, tablet, and mobile viewports using CSS Grid and custom CSS variables.

---

## 🛠️ Tech Stack

- **HTML5:** Semantic markup and accessible form/section landmarks (`aria-labelledby`).
- **CSS3:** Custom properties (`:root` variables), CSS Grid, Flexbox, and responsive media queries.
- **Vanilla JavaScript (ES6+):** DOM manipulation, form validation, event delegation, and client-side state management.

---

## 🚀 Getting Started

No build tools, package managers, or backend servers are required to run this project.

1. **Clone or download** the repository/file (`bala3.html`).
2. **Open `bala3.html`** directly in any modern web browser (Chrome, Edge, Firefox, Safari).

---

## 📂 Project Structure

```text
├── bala3.html      # Complete single-file application (HTML, CSS, and JS)
└── README.md       # Project documentation
```

---

## 💡 Future Enhancements

- Persist booking records in `localStorage` or connect to a backend REST API.
- Add search and filter options by booking ID (`SRV-XXXX`), vehicle number, or service stage.
- Include estimated completion times and SMS/email notification triggers.
