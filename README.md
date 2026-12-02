# 🚗 DriveEase – Smart Car & Bike Rental Platform

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=DriveEase&fontSize=65&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Your%20Journey%2C%20Your%20Wheels&descAlignY=55&descSize=20](https://capsule-render.vercel.app/api?type=waving\&color=0:0F2027,50:203A43,100:2C5364\&height=200\&section=header\&text=DriveEase\&fontSize=65\&fontColor=ffffff\&animation=fadeIn\&fontAlignY=35\&desc=Your%20Journey%2C%20Your%20Wheels\&descAlignY=55\&descSize=20)" width="100%" />

\<a href="[https://driveease-j21p.onrender.com/](https://driveease-j21p.onrender.com/)">   \<img src="[https://img.shields.io/badge/🌐\_LIVE_DEMO-Visit_DriveEase-00C853?style=for-the-badge](https://img.shields.io/badge/🌐_LIVE_DEMO-Visit_DriveEase-00C853?style=for-the-badge)" /> \</a> \<a href="[https://github.com/SHAIKCHINNAJANU/DRIVEEASE](https://github.com/SHAIKCHINNAJANU/DRIVEEASE)">   \<img src="[https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge\&logo=github)" /> \</a>

\<br/>

\<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00C853&center=true&vCenter=true&width=700&lines=Smart+Car+%26+Bike+Rental+Platform;Powered+by+Java+%26+Spring+Boot;AI+Powered+Travel+Assistance;Live+GPS+Tracking+%7C+Smart+Bookings;Your+Journey%2C+Your+Wheels](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=20\&pause=1000\&color=00C853\&center=true\&vCenter=true\&width=700\&lines=Smart+Car+%26+Bike+Rental+Platform;Powered+by+Java+%26+Spring+Boot;AI+Powered+Travel+Assistance;Live+GPS+Tracking+%7C+Smart+Bookings;Your+Journey%2C+Your+Wheels)!" alt="Typing SVG" />

\<br/>







\


\</div>

---

## 🌟 About DriveEase

**DriveEase** is a full-stack car and bike rental management platform developed using Java and Spring Boot. It provides a convenient digital solution for customers to explore vehicles, compare rental prices, make bookings, complete simulated payments, and monitor their trips.

The platform combines smart booking management, transparent pricing, AI-powered travel assistance, OTP-based pickup verification, live GPS tracking, and emergency support in one application.

Whether someone needs a car for a family trip or a bike for daily commuting, DriveEase makes vehicle rental simple, secure, and convenient.

### 🎯 Project Vision

To create a smart, user-friendly, and technology-driven vehicle rental ecosystem that improves the rental experience through automation, intelligent assistance, and real-time trip monitoring.

\<div align="center">

### 🚀 Explore DriveEase

[🌐 Live Website](https://driveease-j21p.onrender.com/) • [💻 Source Code](https://github.com/SHAIKCHINNAJANU/DRIVEEASE)

\</div>

---

## ✨ Key Features

### 🚘 1. Smart Vehicle Rental

- Explore a fleet of 10 cars and 10 bikes.
- Search and filter vehicles based on category, fuel, transmission, seats, and price.
- Check vehicle availability for selected dates.
- View vehicle details and rental pricing.

### 💰 2. Dynamic Pricing System

- Hourly and daily rental calculations.
- Weekend pricing adjustments.
- Long-duration rental discounts.
- Insurance and security deposit calculations.
- Additional services and optional add-ons.
- Coupon code validation.
- Automatic 18% GST calculation.
- Transparent price breakdown before checkout.

### 🛡️ 3. Insurance & Safety

- Basic insurance.
- Standard insurance.
- Premium Zero-Dep insurance.
- Professional driver selection.
- Emergency contact information.

### 📅 4. Smart Booking Management

- Easy vehicle reservation.
- Four-step checkout process.
- Customer KYC information.
- Driving licence and emergency contact details.
- Booking confirmation and cancellation.
- Booking status management.
- Automatic expiration of unpaid reservations.

### 💳 5. Multiple Payment Options

- UPI payments.
- Debit and credit cards.
- Net banking.
- Digital wallets.
- Pay at pickup.
- Saved payment methods using masked details and tokens.

> Note: The current payment gateway is simulated. No real financial transactions are processed.

### 🔐 6. OTP-Based Pickup Verification

- Unique four-digit trip OTP.
- OTP verification before starting a trip.
- Helps prevent unauthorized vehicle pickup.

### 📍 7. Live GPS Trip Tracking

- Interactive tracking map.
- Vehicle location simulation.
- Trip route visualization.
- Live speed and ETA information.
- Distance and free-kilometre tracking.
- Overspeed notifications.
- Shareable trip tracking link for family members.

### 🚨 8. SOS & Emergency Assistance

- SOS emergency alerts.
- Accident reporting.
- Medical assistance requests.
- Vehicle breakdown alerts.
- Roadside support.
- Live location sharing with the admin team.

### 🤖 9. AI-Powered Travel Assistant

- Built-in offline intelligent assistant.
- Understands English and common Telugu words.
- Recommends vehicles based on user requirements.
- Helps calculate rental quotations.
- Answers booking and policy-related questions.
- Optional Claude AI integration through an API key.

### 🛠️ 10. Admin Dashboard

- Booking management.
- Customer management.
- Driver management.
- Vehicle fleet management.
- Revenue overview and analytics.
- Live fleet tracking.
- Emergency alerts management.
- Payment and refund records.
- Vehicle pricing and maintenance management.

---

## 🧰 Technology Stack

| Layer            | Technologies                            |
| ---------------- | --------------------------------------- |
| Backend          | Java 17, Spring Boot 3.5                |
| Frontend         | HTML5, CSS3, JavaScript                 |
| Database         | H2 Database                             |
| ORM              | Spring Data JPA, Hibernate              |
| Build Tool       | Apache Maven                            |
| AI Integration   | Built-in NLP Engine, Optional Claude AI |
| Maps             | Leaflet, OpenStreetMap                  |
| Charts           | Chart.js                                |
| Deployment       | Render                                  |
| Containerization | Docker                                  |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["👤 Customer / Admin"] --> B["🌐 Frontend"]
    B --> C["⚙️ Spring Boot Backend"]

    C --> D["🔐 Authentication"]
    C --> E["🚘 Vehicle Management"]
    C --> F["📅 Booking Management"]
    C --> G["💰 Pricing & Payments"]
    C --> H["🤖 AI Assistant"]
    C --> I["📍 GPS Tracking"]
    C --> J["🚨 Emergency Alerts"]

    D --> K[("🗄️ H2 Database")]
    E --> K
    F --> K
    G --> K
    I --> K
    J --> K

    H --> L["🧠 Offline AI / Optional Claude"]
    C --> M["🛠️ Admin Dashboard"]
```

### 🔄 Booking Lifecycle

```mermaid
flowchart LR
    A["Pending Payment"] --> B["Confirmed"]
    B --> C["Ongoing Trip"]
    C --> D["Completed"]
    A --> E["Cancelled"]
    B --> E
```

---

## 📂 Project Structure

```text
DRIVEEASE/
│
├── src/
│   ├── main/
│   │   ├── java/com/driveease/
│   │   │   ├── DriveEaseApplication.java
│   │   │   │
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   ├── ai/
│   │   │   ├── web/
│   │   │   ├── dto/
│   │   │   └── config/
│   │   │
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │
│   └── test/
│
├── Dockerfile
├── pom.xml
├── .gitignore
├── run.cmd
├── run.ps1
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run DriveEase locally.

### 1. Prerequisites

Make sure you have installed:

- Java JDK 17 or above.
- IntelliJ IDEA / Eclipse / VS Code.
- Git (optional).
- Internet connection for the first dependency download.

**No separate database installation is required.** The project uses an embedded H2 database.

### 2. Clone the Repository

```bash
git clone https://github.com/SHAIKCHINNAJANU/DRIVEEASE.git
```

### 3. Open the Project

Open the cloned project folder in IntelliJ IDEA or your preferred Java IDE.

### 4. Run the Application

**Option A – Windows**

```powershell
.\run.cmd
```

**Option B – Maven**

```bash
mvn spring-boot:run
```

### 5. Open in Browser

```text
http://localhost:8080
```

The application will start, and the initial sample data will be loaded automatically.

### 6. Run Tests

```bash
mvn test
```

---

## 🔑 Demo Login Credentials

| User Type | Username / Email                               | Password |
| --------- | ---------------------------------------------- | -------- |
| Customer  | [demo@driveease.in](mailto\:demo@driveease.in) | demo123  |
| Admin     | admin                                          | admin123 |

Admin Dashboard:

```text
http://localhost:8080/admin.html
```

> These are demonstration credentials for the sample application. Change them before using the application in a real deployment.

---

## 💳 Test Payment Details

DriveEase currently uses a simulated payment gateway.

| Payment Method | Test Details        |
| -------------- | ------------------- |
| UPI Success    | yourname\@okhdfc    |
| UPI Failure    | fail\@upi           |
| Card Success   | 4111 1111 1111 1111 |
| Card Failure   | 4000 0000 0000 0002 |
| Net Banking    | Simulated success   |
| Wallet         | Simulated success   |
| Pay at Pickup  | Simulated success   |

For card testing, use any future expiry date and any CVV.

---

## 🔗 Important API Endpoints

| HTTP Method | Endpoint                     | Description                   |
| ----------- | ---------------------------- | ----------------------------- |
| GET         | `/api/vehicles`              | Retrieve available vehicles   |
| POST        | `/api/pricing/quote`         | Calculate rental price        |
| POST        | `/api/auth/register`         | Register a customer           |
| POST        | `/api/auth/login`            | User login                    |
| POST        | `/api/bookings`              | Create a booking              |
| POST        | `/api/bookings/{ref}/pay`    | Process simulated payment     |
| POST        | `/api/bookings/{ref}/cancel` | Cancel booking                |
| POST        | `/api/bookings/{ref}/start`  | Start a trip                  |
| POST        | `/api/bookings/{ref}/end`    | End a trip                    |
| GET         | `/api/tracking/{ref}`        | Retrieve tracking information |
| POST        | `/api/ai/chat`               | Communicate with AI assistant |
| GET         | `/api/admin/**`              | Admin operations              |

---

## 🤖 Optional Claude AI Integration

DriveEase includes an offline AI assistant by default.

For optional Claude AI integration, configure your Anthropic API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:ANTHROPIC_API_KEY="YOUR_API_KEY"
mvn spring-boot:run
```

Never commit your API key to GitHub.

---

## 📸 Application Screenshots

Screenshots of the application can be added here to showcase the interface.

| Home Page               | Vehicle Listings               |
| ----------------------- | ------------------------------ |
| Add homepage screenshot | Add vehicle listing screenshot |

| Booking & Checkout      | Admin Dashboard                |
| ----------------------- | ------------------------------ |
| Add checkout screenshot | Add admin dashboard screenshot |

**Tip:** Upload your screenshots to a folder named `screenshots` in the repository and replace the placeholder text with:

```markdown
![Home Page](screenshots/home.png)
```

---

## 🔒 Security & Reliability

- Password hashing using PBKDF2-SHA256.
- Token-based sessions.
- Separate admin authentication token.
- Saved payment information uses tokens and masked details.
- Full card numbers and CVV are not stored.
- Booking availability checks prevent overlapping reservations.
- Trip OTP verification.
- Emergency alert management.

---

## 🚀 Future Enhancements

The project can be extended with:

- [ ] Real payment gateway integration using Razorpay.
- [ ] Spring Security and JWT authentication.
- [ ] SMS and WhatsApp notifications.
- [ ] Real GPS hardware integration.
- [ ] Driver mobile application.
- [ ] Driving licence OCR verification.
- [ ] Advanced AI-based vehicle recommendations.
- [ ] Customer loyalty and reward system.
- [ ] Advanced analytics and reporting.
- [ ] Cloud database integration.

---

## ⚠️ Project Disclaimer

DriveEase is a demonstration project.

Certain features, including payments, GPS tracking, and emergency notifications, use simulated functionality. Sample vehicle, driver, and customer data are included for demonstration purposes.

The project should undergo additional security, payment, and operational testing before being used as a real-world rental service.

---

## 👨‍💻 Developer

**Developed by: Shaik Chinna Janu**

Java | Spring Boot | Full-Stack Development | AI Integration

\<div align="center">

\<a href="[https://github.com/SHAIKCHINNAJANU](https://github.com/SHAIKCHINNAJANU)">
&#x20; \<img src="[https://img.shields.io/badge/GitHub-Shaik_Chinna_Janu-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Shaik_Chinna_Janu-181717?style=for-the-badge\&logo=github)" />
\</a>

\<br/>\<br/>

### ⭐ If you like DriveEase, consider giving this repository a star!

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=120&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:0F2027,50:203A43,100:2C5364\&height=120\&section=footer)" width="100%" />

**DriveEase – Your Journey, Your Wheels. 🚗**

\</div>
