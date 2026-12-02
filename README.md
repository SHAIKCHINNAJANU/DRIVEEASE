# 🚗 DriveEase – Smart Car & Bike Rental Platform

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=220&section=header&text=DriveEase&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Your%20Journey%2C%20Your%20Wheels&descAlignY=58&descSize=22" width="100%" />

<br/>

<a href="https://driveease-pi-henna.vercel.app/">
<img src="https://img.shields.io/badge/🌐_LIVE_DEMO-Visit_DriveEase-00C853?style=for-the-badge" />
</a>
<a href="https://github.com/SHAIKCHINNAJANU/DRIVEEASE">
<img src="https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge&logo=github" />
</a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00C853&center=true&vCenter=true&width=750&lines=Smart+Car+%26+Bike+Rental+Platform;Powered+by+Java+%26+Spring+Boot;AI+Powered+Travel+Assistant;Smart+Bookings+%7C+GPS+Tracking;Your+Journey%2C+Your+Wheels!" alt="Typing Animation" />

<br/><br/>

![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven)
![H2](https://img.shields.io/badge/Database-H2-blue?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Render](https://img.shields.io/badge/Deployed-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

<br/>

<img src="https://komarev.com/ghpvc/?username=SHAIKCHINNAJANU&repo=DRIVEEASE&color=00C853&style=flat-square&label=PROJECT+VIEWS" />

</div>

---

## 📌 Table of Contents

- [🌟 About the Project](#-about-the-project)
- [🎯 Project Objectives](#-project-objectives)
- [✨ Key Features](#-key-features)
- [🧰 Technology Stack](#-technology-stack)
- [🏗️ System Architecture](#️-system-architecture)
- [🔄 Booking Workflow](#-booking-workflow)
- [📂 Project Structure](#-project-structure)
- [⚙️ Installation & Setup](#️-installation--setup)
- [🔑 Demo Credentials](#-demo-credentials)
- [💳 Payment Testing](#-payment-testing)
- [🔗 API Endpoints](#-api-endpoints)
- [🤖 AI Integration](#-ai-integration)
- [🛡️ Security](#️-security)
- [📸 Screenshots](#-screenshots)
- [🚀 Future Enhancements](#-future-enhancements)
- [⚠️ Disclaimer](#️-disclaimer)
- [👨‍💻 Developer](#-developer)

---

## 🌟 About the Project

**DriveEase** is a full-stack Car and Bike Rental Management System developed using Java and Spring Boot.

It is designed to make vehicle rentals convenient, transparent and user-friendly by bringing vehicle discovery, booking, pricing, payments, trip monitoring and emergency assistance into one platform.

Users can explore available cars and bikes, compare rental prices, select insurance plans, book vehicles, complete checkout and monitor their trips through an interactive tracking interface.

The platform also provides an AI-powered travel assistant that understands English and common Telugu words to help customers find suitable vehicles and calculate rental quotations.

### 🌐 Live Application

<div align="center">

<a href="https://driveease-pi-henna.vercel.app/">
<img src="https://img.shields.io/badge/OPEN_DRIVEEASE-Launch_Live_Application-00C853?style=for-the-badge&logo=googlechrome&logoColor=white" />
</a>

**Experience smarter vehicle rentals with DriveEase!**

</div>

---

## 🎯 Project Objectives

- Develop a complete online car and bike rental platform.
- Simplify vehicle discovery and reservation.
- Provide transparent rental price calculations.
- Implement secure customer authentication.
- Introduce OTP-based vehicle pickup verification.
- Provide GPS-based trip tracking simulation.
- Integrate emergency assistance functionality.
- Develop an AI assistant for customer support.
- Provide an administrative dashboard for rental management.

---

## ✨ Key Features

### 🚘 1. Vehicle Rental Management

- Fleet of 20 vehicles:
  - 10 Cars.
  - 10 Bikes and scooters.
- Browse and search vehicles.
- Filter by vehicle type, category, fuel, transmission, seats and price.
- Check availability for selected dates.
- View vehicle specifications and rental prices.
- Sort available vehicles.

### 💰 2. Smart Pricing Engine

- Hourly and daily rental calculations.
- Weekend surcharge of 10%.
- Long-duration rental discounts.
- Insurance cost calculation.
- Security deposit calculation.
- Professional driver charges.
- Additional vehicle services.
- One-way rental fee.
- Coupon code validation.
- Automatic 18% GST calculation.
- Complete rental price breakdown.

**Supported coupon codes:**

| Coupon | Offer |
|---|---|
| `FIRST20` | First booking offer |
| `WEEKEND10` | Weekend offer |
| `BIKE15` | Bike rental offer |
| `EV25` | Electric vehicle offer |
| `LONGDRIVE` | Long-duration rental offer |

### 🛡️ 3. Insurance Management

Three insurance options are available:

- Basic Insurance.
- Standard Insurance.
- Premium Zero-Dep Insurance.

Features include:

- Damage liability information.
- Insurance-based deposit calculation.
- Insurance selection during checkout.

### 📅 4. Booking Management

- Easy vehicle reservation.
- Four-step checkout.
- Customer KYC information.
- Driving licence details.
- Emergency contact information.
- Booking confirmation.
- Booking cancellation.
- Refund policy calculation.
- Automatic expiration of unpaid bookings after 30 minutes.
- Booking history and status management.
- Printable tax invoices.
- Customer ratings and reviews.
- Loyalty points.

### 💳 5. Payment Management

Supported payment methods:

- UPI.
- Debit cards.
- Credit cards.
- Net banking.
- Digital wallets.
- Pay at pickup.

Additional functionality:

- Card number validation using Luhn algorithm.
- Card brand detection.
- Expiry and CVV validation.
- Saved payment methods.
- Tokenized payment method details.
- Payment records and refunds.

<sub>Note: Payments are simulated. No real financial transactions are processed.</sub>

### 🔐 6. OTP-Based Pickup Verification

- Unique four-digit trip OTP.
- OTP verification before starting a trip.
- Helps prevent unauthorized vehicle pickup.

### 📍 7. GPS Trip Tracking

- Interactive Leaflet tracking map.
- OpenStreetMap integration.
- Vehicle location simulation.
- Planned route visualization.
- Live speed information.
- ETA calculation.
- Distance tracking.
- Free-kilometre usage tracking.
- Overspeed notifications.
- Shareable tracking links for family members.

**Overspeed alert thresholds:**
- Cars: Above 90 km/h.
- Bikes: Above 70 km/h.

### 🚨 8. SOS & Emergency Assistance

Emergency options include:

- SOS alerts.
- Accident reporting.
- Medical assistance.
- Vehicle breakdown alerts.
- Customer support requests.
- Live location sharing.
- Admin emergency alert management.

Emergency numbers displayed in the application:

- 112 – Emergency.
- 108 – Ambulance.
- 100 – Police.

### 🤖 9. AI-Powered Travel Assistant

DriveEase includes an intelligent assistant available through the website.

**Offline AI Engine:**
- Understands English.
- Understands common Telugu words.
- Detects user requirements.
- Extracts budget and rental duration.
- Understands passenger requirements.
- Recommends suitable vehicles.
- Calculates rental quotations.
- Checks booking information.
- Explains rental policies.
- Provides emergency-related guidance.

**Optional Claude AI Integration:**

- Anthropic Claude API integration.
- More advanced natural-language responses.
- Telugu and multilingual assistance.
- Uses live fleet, pricing and policy information.
- Falls back to the offline AI engine if the external AI service is unavailable.

### 🛠️ 10. Admin Dashboard

The admin console provides centralized rental management.

**Dashboard Overview**
- Net revenue.
- Total bookings.
- Live trips.
- Fleet utilization.
- Open emergency alerts.
- Revenue charts.
- Booking status charts.
- Cars versus bikes analytics.
- Insurance analytics.

**Booking Management**
- Search bookings.
- Update booking status.
- Assign drivers.
- View customer information.

**Fleet Management**
- Manage vehicles.
- Update rental prices.
- Add vehicles.
- Mark vehicles for maintenance.
- Monitor live fleet locations.

**Emergency Management**
- View SOS alerts.
- View accident reports.
- View overspeed alerts.
- Acknowledge and resolve alerts.

**Additional Management**
- Customer management.
- Driver management.
- Payment ledger.
- Refund records.

---

## 🧰 Technology Stack

<div align="center">

| Category | Technology |
|---|---|
| Backend | Java 17 |
| Framework | Spring Boot 3.5 |
| Database | H2 Database |
| ORM | Spring Data JPA, Hibernate |
| Frontend | HTML5, CSS3, JavaScript |
| Build Tool | Apache Maven |
| AI | Built-in NLP Engine, Claude AI |
| Maps | Leaflet, OpenStreetMap |
| Charts | Chart.js |
| Deployment | Render |
| Containerization | Docker |

</div>

### 🛠️ Technologies & Tools

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,maven,html,css,js,git,github,docker" />

</div>

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["👤 Customer / Admin"] --> B["🌐 Frontend Interface"]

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

    H --> L["Offline AI / Optional Claude"]

    C --> M["🛠️ Admin Dashboard"]
```

### 🔄 Booking Workflow

```mermaid
flowchart TD
    A["Start"] --> B["Browse Vehicles"]
    B --> C["Select Car or Bike"]
    C --> D["Check Availability"]
    D --> E["Calculate Rental Price"]
    E --> F["Select Insurance & Add-ons"]
    F --> G["Enter Customer Details"]
    G --> H["Complete Payment"]
    H --> I["Booking Confirmation"]
    I --> J["Verify Pickup OTP"]
    J --> K["Start Trip"]
    K --> L["Track Vehicle"]
    L --> M["End Trip"]
    M --> N["Complete Booking"]
```

### 📊 Booking Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT
    PENDING_PAYMENT --> CONFIRMED
    PENDING_PAYMENT --> CANCELLED
    CONFIRMED --> ONGOING
    CONFIRMED --> CANCELLED
    ONGOING --> COMPLETED
    COMPLETED --> [*]
    CANCELLED --> [*]
```

---

## 📂 Project Structure

```text
DRIVEEASE/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── driveease/
│   │   │           │
│   │   │           ├── DriveEaseApplication.java
│   │   │           │
│   │   │           ├── model/
│   │   │           │   └── Entity classes and enums
│   │   │           │
│   │   │           ├── repository/
│   │   │           │   └── JPA repositories
│   │   │           │
│   │   │           ├── service/
│   │   │           │   └── Business logic services
│   │   │           │
│   │   │           ├── ai/
│   │   │           │   └── AI assistant components
│   │   │           │
│   │   │           ├── web/
│   │   │           │   └── REST controllers
│   │   │           │
│   │   │           ├── dto/
│   │   │           │   └── Request and response objects
│   │   │           │
│   │   │           └── config/
│   │   │               └── Application configuration
│   │   │
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html
│   │           ├── vehicles.html
│   │           ├── vehicle.html
│   │           ├── checkout.html
│   │           ├── dashboard.html
│   │           ├── track.html
│   │           ├── invoice.html
│   │           └── admin.html
│   │
│   └── test/
│
├── data/
│   └── H2 Database files
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── pom.xml
├── run.cmd
├── run.ps1
├── push-to-github.cmd
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run DriveEase on your local machine.

### 1. Prerequisites

Install the following:

- Java JDK 17 or above.
- IntelliJ IDEA / Eclipse / VS Code.
- Git (optional).
- Internet connection for initial dependency downloads.

**Important:** You do not need to install MySQL separately. DriveEase uses an embedded H2 database.

### 2. Clone the Repository

```bash
git clone https://github.com/SHAIKCHINNAJANU/DRIVEEASE.git
```

### 3. Navigate to Project Folder

```bash
cd DRIVEEASE
```

### 4. Run Using Windows Script

If Maven is not installed, use:

```powershell
.\run.cmd
```

The script downloads Maven locally on the first run and starts the application.

To execute tests:

```powershell
.\run.cmd test
```

### 5. Run Using Maven

If Maven is already installed:

```bash
mvn spring-boot:run
```

### 6. Run Using IntelliJ IDEA

1. Open IntelliJ IDEA.
2. Select the DriveEase project folder.
3. Allow Maven to download dependencies.
4. Open `DriveEaseApplication.java`.
5. Click the Run button.

### 7. Access the Application

Open your browser:

```text
http://localhost:8080
```

Admin dashboard:

```text
http://localhost:8080/admin.html
```

H2 database console:

```text
http://localhost:8080/h2-console
```

Database JDBC URL:

```text
jdbc:h2:file:./data/driveease
```

Username:

```text
sa
```

Password: Leave empty.

### 8. Run Tests

```bash
mvn test
```

---

## 🔑 Demo Credentials

Use the following credentials to explore the application.

| Account | Username | Password |
|---|---|---|
| Customer | demo@driveease.in | demo123 |
| Admin | admin | admin123 |

**Admin Dashboard URL:**

```text
http://localhost:8080/admin.html
```

The application automatically loads sample data on its first startup:

- 10 cars.
- 10 bikes.
- 8 drivers.
- 3 customers.
- Sample bookings.

The database is stored in the `data` folder. Delete that folder when you want to reset the local sample database.

---

## 💳 Payment Testing

DriveEase uses a simulated payment gateway for demonstration purposes.

| Payment Method | Successful Test | Failed Test |
|---|---|---|
| UPI | `yourname@okhdfc` | `fail@upi` |
| Card | `4111 1111 1111 1111` | `4000 0000 0000 0002` |
| Net Banking | Simulated success | — |
| Wallet | Simulated success | — |
| Pay at Pickup | Simulated success | — |

For successful card testing, use any future expiry date and any CVV.

**No real money is transferred.**

---

## 🔗 API Endpoints

The backend provides REST APIs for customer operations, vehicle management, pricing, booking, payments, tracking and administration.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/vehicles` | Retrieve vehicles and filters |
| POST | `/api/pricing/quote` | Calculate rental quotation |
| POST | `/api/auth/register` | Customer registration |
| POST | `/api/auth/login` | Customer login |
| POST | `/api/bookings` | Create booking |
| POST | `/api/bookings/{ref}/pay` | Process payment |
| POST | `/api/bookings/{ref}/cancel` | Cancel booking |
| POST | `/api/bookings/{ref}/start` | Start trip |
| POST | `/api/bookings/{ref}/end` | End trip |
| POST | `/api/bookings/{ref}/review` | Submit review |
| POST | `/api/bookings/{ref}/alerts` | Submit emergency alert |
| GET | `/api/tracking/{ref}` | Retrieve tracking data |
| GET | `/api/payment-methods` | Retrieve saved payment methods |
| POST | `/api/payment-methods` | Save payment method |
| DELETE | `/api/payment-methods` | Remove saved payment method |
| POST | `/api/ai/chat` | AI assistant |
| `/api/admin/**` | Admin operations | Requires admin token |

Admin API authentication uses the `X-Admin-Token` header.

---

## 🤖 AI Integration

DriveEase includes an offline intelligent assistant that works without an external AI API key.

### Offline AI

The built-in engine can:

- Understand customer questions.
- Identify vehicle requirements.
- Extract budget and rental duration.
- Recommend vehicles.
- Calculate rental quotations.
- Explain rental policies.
- Understand common Telugu words.

### Optional Claude AI

To enable optional Anthropic Claude integration, configure your API key.

**Windows PowerShell:**

```powershell
$env:ANTHROPIC_API_KEY="YOUR_API_KEY"
mvn spring-boot:run
```

Never upload your private API key to GitHub.

---

## 🛡️ Security & Reliability

DriveEase incorporates several security and reliability measures:

- PBKDF2-SHA256 password hashing.
- Token-based customer sessions.
- Separate admin authentication token.
- Card validation using the Luhn algorithm.
- Payment method tokenization and masking.
- No storage of full card numbers or CVV.
- Booking availability checks.
- Prevention of overlapping reservations.
- Automatic expiration of unpaid reservations.
- OTP-based pickup verification.
- Ownership checks for customer booking information.
- Controlled GPS tracking updates.

---

## 📸 Application Screenshots

Explore the DriveEase interface.

Add screenshots to a `screenshots/` folder in your GitHub repository and use the following layout.

### 🏠 Home Page

![DriveEase Home Page](screenshots/home.png)

### 🚘 Vehicle Listings

![Vehicle Listings](screenshots/vehicles.png)

### 📅 Booking & Checkout

![Booking Checkout](screenshots/checkout.png)

### 📍 Live Tracking

![Live GPS Tracking](screenshots/tracking.png)

### 🤖 AI Assistant

![AI Assistant](screenshots/ai-assistant.png)

### 🛠️ Admin Dashboard

![Admin Dashboard](screenshots/admin.png)

---

## 🚀 Future Enhancements

Potential improvements for future versions:

- [ ] Real payment gateway integration using Razorpay.
- [ ] Spring Security and JWT authentication.
- [ ] SMS and WhatsApp notifications.
- [ ] Real GPS hardware integration.
- [ ] Driver mobile application.
- [ ] Driving licence OCR verification.
- [ ] AI-based vehicle recommendation model.
- [ ] Advanced analytics and reporting.
- [ ] Customer loyalty and rewards.
- [ ] Cloud database migration.
- [ ] Automated email notifications.

---

## ⚠️ Project Disclaimer

DriveEase is a demonstration and academic development project.

Certain features, including payments, GPS tracking and emergency notifications, use simulated functionality.

The application includes sample customer, driver, vehicle and booking information for demonstration purposes.

Real-world deployment requires additional security testing, operational validation, payment gateway integration and infrastructure configuration.

---

## 👨‍💻 Developer

<div align="center">

<img src="https://img.shields.io/badge/DEVELOPED_BY-Shaik_Chinna_Janu-00C853?style=for-the-badge" />

### Shaik Chinna Janu

Java Developer | Spring Boot | Full-Stack Development | AI Integration

<a href="https://github.com/SHAIKCHINNAJANU">
<img src="https://img.shields.io/badge/GitHub-Visit_Profile-181717?style=for-the-badge&logo=github" />
</a>

<a href="https://github.com/SHAIKCHINNAJANU/DRIVEEASE">
<img src="https://img.shields.io/badge/Project-DRIVEEASE-203A43?style=for-the-badge&logo=github" />
</a>

<br/><br/>

### ⭐ If you like this project, don't forget to Star the Repository!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=140&section=footer&animation=fadeIn" width="100%" />

**🚗 DriveEase – Your Journey, Your Wheels.**

*Making every journey smarter, safer and easier.*

</div>
