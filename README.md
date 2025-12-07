# 🏥 MedFlow Pro 6.0 - Advanced Hospital Management System

> **Transforming Healthcare Layouts with AI, Real-Time Connectivity, and Modern Design.**

MedFlow Pro is a state-of-the-art, cloud-native Hospital Management System (HMS) designed to streamline clinical workflows. Built with a **"Unified Ecosystem"** philosophy, it eliminates data silos between doctors, pharmacies, and laboratories, ensuring that patient care is seamless, fast, and accurate.

---

## 🌟 Why MedFlow Pro? (Market Comparison)

Unlike fragmented legacy software, MedFlow Pro is designed for the modern medical era.

| Feature | ❌ Traditional HMS | ✅ MedFlow Pro |
| :--- | :--- | :--- |
| **User Interface** | Cluttered, outdated gray menus that require training. | **Glassmorphism UI**: Modern, clean, and intuitive design that reduces eye strain. |
| **Connectivity** | Isolated modules. Pharmacy waits for paper slips. | **Real-Time Sync**: Socket.io powered. Doctor prescribes -> Pharmacy sees it *instantly*. |
| **Intelligence** | Dumb data entry. | **AI-Powered**: Voice-to-Text Dictation & AI Prescription Suggestions. |
| **Communication** | Shouting down the hall. | **Integrated Chat**: Secure, role-based internal team chat. |
| **Notifications** | None. | **Multi-Channel**: Auto-triggers SMS/WhatsApp for appointments & reports. |
| **Billing** | Manual calculations. | **Integrated POS**: Billing auto-deducts inventory stock. |

---

## 🚀 Core Modules & Features

### 1. 🖥️ Reception Dashboard
The command center of the clinic.
- **Rapid Registration**: Register new patients in under 30 seconds.
- **Live Queue Management**: Track how many patients are waiting, with doctors, or completed.
- **Token System**: Auto-generates token numbers for orderly flow.
- **Multi-Language Support**: Switch interface between English, Hindi, and Marathi.

### 2. 👨‍⚕️ Doctor Workstation
Designed to minimize screen time and maximize patient focus.
- **AI Consultation Assist**:
    - **Voice Dictation 🎤**: Dictate prescriptions and notes instead of typing.
    - **AI Suggestions ✨**: Click the 'Spark' button to get prescription suggestions based on the diagnosis.
- **Digital Queue**: See the patient list updates in real-time.
- **One-Click Actions**: Send patients to **Pharmacy** or **Lab** with a single button click.
- **Patient History**: View vitals, past visits, and attached lab reports in a unified timeline.

### 3. 💊 Pharmacy & Inventory
A complete retail solution within the HMS.
- **Smart Inventory**: Track batches, expiry dates, and stock levels.
- **Automated Alerts**: Visual warnings for **Low Stock** and **Expiring Medicines**.
- **Billing System & POS**: 
    - Generate professional invoices.
    - **Transactional Stock**: Selling an item automatically reduces inventory count.
    - **History**: View and reprint past bills.

### 4. 🔬 Laboratory Management
- **Instant Requests**: Receive lab orders directly from the Doctor's dashboard.
- **Result Processing**: Enter parameter values (BSL, CBC, etc.) and mark requests as completed.
- **Auto-Delivery**: Once results are ready, the Doctor is notified instantly, and the report is attached to the patient's file.

### 5. 💬 Communication & Notifications
- **Internal Team Chat**: A floating chat widget allows Reception, Doctors, and Lab staff to message each other instantly.
- **Patient Notifications**:
    - **Welcome SMS**: Upon registration.
    - **Prescription Link**: WhatsApp message with a link to the digital prescription.
    - **Lab Results**: SMS notification when reports are ready.

---

## 🛠 Technical Architecture

MedFlow Pro is built on a robust, scalable Modern Tech Stack:

- **Backend**: **Node.js** & **Express** (Fast, scalable API).
- **Database**: **MongoDB** (Flexible schema for complex medical data).
- **Real-Time Engine**: **Socket.io** (Bi-directional event-based communication).
- **Frontend**: **Vanilla JS** with **Glassmorphism CSS** (Lightweight, fast, no framework bloat).
- **AI Integration**: Backend endpoints ready for **OpenAI / Gemini** API integration.
- **Security**: Session-based authentication, Helmet.js for headers, Rate limiting.

---

## 📦 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (Running locally or MongoDB Atlas URI)

### Steps

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-repo/medflow-pro.git
    cd medflow-pro
    ```

2.  **Install Dependencies**
    ```bash
    npm install
    ```

3.  **Configure Environment**
    Create a `.env` file in the root directory:
    ```env
    PORT=3000
    MONGODB_URI=mongodb://localhost:27017/medflow
    SESSION_SECRET=your_super_secret_key
    
    # Optional: For Real Notifications & AI
    TWILIO_ACCOUNT_SID=...
    TWILIO_AUTH_TOKEN=...
    OPENAI_API_KEY=...
    ```

4.  **Run the Application**
    ```bash
    npm run dev
    ```

5.  **Access the Dashboards**
    - **Login**: `http://localhost:3000/login.html`
    - **Default Credentials**: `admin` / `admin` (or register a new hospital)

---

## 🔮 Future Roadmap

- [ ] **Mobile App**: React Native app for patients to book appointments.
- [ ] **Tele-Medicine**: Integrated video calling loop.
- [ ] **Insurance Claim**: Automated insurance form filling.
- [ ] **Analytics**: Advanced charts for hospital rvenue and patient trends.

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

---
*Built with ❤️ for Healthcare Professionals.*
