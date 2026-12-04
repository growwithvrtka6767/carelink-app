[github_readme_repository_description.md](https://github.com/user-attachments/files/35877612/github_readme_repository_description.md)# 🏥 CareLink

**Short GitHub Description (Copy & paste this into your GitHub "About" / Description box):**

> **CareLink** is an elder care platform connecting remote families, doctors, paid local volunteers, and Wi-Fi thermal movement sensors to keep senior citizens safe and supported at home.

---

## 📖 Overview

**CareLink** bridges the gap between elderly parents living alone and their family members living away. By combining **telehealth**, **smart-home IoT**, and **community caregiver support** into a single dashboard, CareLink ensures seniors receive timely medical and physical assistance without compromising their privacy.

---

## 🔄 How CareLink Works (Step-by-Step)

### 1. Setup & Wi-Fi Thermal Monitoring (At the Senior's Home)
* **Sensor Installation:** A Wi-Fi thermal detector is placed in key rooms (such as the bedroom and living room) to monitor movement patterns without using cameras, protecting the senior's privacy.
* **Continuous Tracking:** The sensor sends movement updates over Wi-Fi directly to the CareLink system.
* **Automatic Alerts:** If the sensor detects normal movement, the status remains green; if unusual inactivity or a suspected fall occurs, it immediately triggers a warning alert to the family.

### 2. For Senior Patients (Simple & Accessible Interface)
* **One-Tap Emergency SOS:** If the senior feels unwell or needs urgent help, they press the large **NEED HELP** button to immediately alert their family and nearby volunteers.
* **Daily Reminders:** View clear, large-text reminders for daily medications and see which volunteer is scheduled to visit.
* **Hands-Free Safety:** No complex menus or wearable devices required—the Wi-Fi sensor monitors activity automatically in the background.

### 3. For Remote Family Members (Control Center)
* **Live Safety Check:** Family members living away open the dashboard to check live thermal sensor status (`Normal Activity` vs. `Inactivity Warning`).
* **Access Medical Records:** View and download lab reports, ECGs, and prescriptions uploaded by the doctor in one place.
* **Dispatch Paid Volunteers:** Whenever a sensor alert triggers or the parent needs assistance (such as medicine delivery or wellness check-ins), the family creates a task, sets a payout amount, and dispatches a local volunteer.
* **Manage Care Wallet:** Add funds to the CareLink wallet to pay volunteers seamlessly upon task completion.

### 4. For Doctors (Digital Health Portal)
* **Select Linked Patient:** Log into the doctor portal and select the senior patient from the assigned list.
* **Upload Reports & Notes:** Upload PDF or image medical reports along with clear medication and recovery instructions.
* **Instant Family Sync:** Uploaded reports become immediately accessible to both the senior patient and their remote family members.

### 5. For Local Volunteers (Earn by Helping)
* **Browse Open Tasks:** Local youth volunteers check the app for nearby help requests posted by families.
* **Accept & Assist:** Accept an open task, visit the senior's home to provide assistance, and update the task status.
* **Receive Payouts:** Once completed, the agreed reward amount is credited directly to the volunteer's earnings wallet for withdrawal.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Tailwind CSS, Font Awesome Icons
* **Logic:** Vanilla JavaScript (ES6+)
* **Database Schema:** Structured for Google Sheets / Firebase integration (`Users`, `Medical_Reports`, `Volunteer_Tasks`, `Sensor_Alerts`)
* **IoT Hardware Ready:** Compatible with ESP32 + Thermal Array Sensors (AMG8833 / MLX90640) via HTTP Webhooks

---

## 🚀 Getting Started & Deployment

1. **Clone or Download** this repository containing `index.html`.
2. **Run Locally:** Open `index.html` in any web browser. Use the **"Viewing as"** dropdown in the top-right corner to switch between Patient, Family, Doctor, and Volunteer views.
3. **Host for Free:**
   * Push `index.html` to a public GitHub repository.
   * Connect the repository to **Vercel**, **Netlify**, or **GitHub Pages** to deploy a live, mobile-friendly web app in seconds.

---

## 🔒 Privacy & Safety Note

This repository contains a functional front-end prototype. Before deploying with real patient health records or financial transactions, ensure integration with encrypted authentication, compliant health data storage, and volunteer identity verification.
