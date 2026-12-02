# 🛡️ Kavach — Campus Safety, Emergency Response & Student Wellbeing

**A comprehensive campus safety and student wellbeing platform built for BIT Sindri.**

Kavach is a full-stack campus safety ecosystem designed to connect students with campus administration through emergency response tools, community-driven problem reporting, verified student authentication, fundraisers, and an intelligent campus chatbot.

It aims to make the campus safer, more connected, and more responsive through technology.

---

## 🚀 Key Features

### 🚨 1. One-Tap SOS & Emergency Response
- One-tap emergency alert with live location sharing.
- Sends SMS alerts containing Google Maps location links to emergency contacts and campus administration.
- 10-second cancellation window before alert dispatch.
- Voice-activated SOS using keywords like **"Help", "Bachao", and "Madad"**.
- Maximum 10 SOS alerts per student per hour.
- Offline fallback with automatic alert queuing and retry.
- Emergency alert tracking and delivery status.

### 🔐 2. Verified Student Authentication
- Registration restricted to verified college roster records or `@bitsindri.ac.in` email addresses.
- OTP-based email and phone verification.
- Login using name, email, or phone number.
- Forgot password and secure password reset.
- Student information automatically populated from the college roster.

### 🏫 3. Campus Community & Problem Reporting
- Students can report campus problems with descriptions and photographs.
- Community reactions and discussion through comments.
- Admin-managed problem tracking workflow:
  - Marked for Solving
  - In Progress
  - Under Review
  - Solved
- Mutual resolution confirmation between students and administrators.
- Students can close or reopen their reported issues.

### 🛡️ 4. Moderation & Administration
- Report inappropriate or malicious posts.
- Admin can hide posts and moderate discussions.
- Suspend, ban, and reinstate user accounts.
- Problem prioritisation based on severity and reports.
- Administrative audit logs for accountability.

### 💰 5. Student Fundraisers
- Create fundraisers with multiple payment QR codes.
- Upload supporting proof documents.
- Admin approval required before publication.
- Track reported fundraising amounts.
- Private proof-document access for organisers and administrators.

### 🤖 6. Intelligent Campus Chatbot
- Answers student queries using a college-specific knowledge base.
- Knowledge base managed directly through the admin panel.
- PostgreSQL full-text search for knowledge retrieval.
- Optional AI-powered responses using Anthropic API.
- Automatic knowledge-base fallback if AI services fail.
- Crisis-resource-first responses for self-harm-related messages.

### 📱 7. Progressive Web Application (PWA)
- Installable student application.
- Offline application shell and cached resources.
- Offline SOS fallback.
- Light and dark themes.
- Responsive interface for mobile and desktop.
- Service-worker-based caching using Workbox.

### 💚 8. Student Wellbeing
- Private daily mood check-ins stored on the device.
- Tele-MANAS helpline integration (14416).
- Emergency helpline information.
- Wellbeing resources accessible through the application.

---

## 🧰 Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Routing | React Router |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| Authentication | JWT, OTP, bcrypt |
| Validation | Zod |
| Maps | Leaflet, OpenStreetMap |
| SMS | Twilio |
| Email | Nodemailer, SMTP |
| AI Integration | Anthropic API |
| PWA | Vite PWA, Workbox |
| File Uploads | Multer |
| Infrastructure | Docker, Docker Compose, Nginx |

---

## 🏗️ Project Architecture

Kavach follows a modular architecture consisting of three primary applications.

```text
kavach/
│
├── backend/
│   ├── Node.js + Express REST API
│   ├── PostgreSQL integration
│   ├── Authentication & authorization
│   ├── SOS and emergency services
│   ├── Community & fundraiser APIs
│   ├── Email and SMS services
│   └── File upload management
│
├── student/
│   ├── React application
│   ├── Student dashboard
│   ├── SOS emergency interface
│   ├── Community
│   ├── Fundraisers
│   └── Installable PWA
│
├── admin/
│   ├── React admin dashboard
│   ├── Student roster management
│   ├── SOS monitoring
│   ├── Problem moderation
│   ├── Fundraiser approvals
│   └── Chatbot knowledge management
│
├── samples/
│   └── student-roster-sample.csv
│
├── scripts/
│   └── setup-env.js
│
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Getting Started

Follow these steps to run Kavach locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) — Version 18.18 or newer (Node.js 20 LTS recommended).
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — For PostgreSQL.
- Git — For cloning the repository.

Verify your installations:

```bash
node -v
npm -v
docker -v
```

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd kavach
```

### 2. Install Dependencies & Configure Environment

```bash
npm run setup
```

This command installs dependencies across the project and generates `backend/.env` with strong secrets.

### 3. Start PostgreSQL

Make sure Docker Desktop is running.

```bash
npm run db:up
```

### 4. Start All Applications

```bash
npm run dev
```

This starts the backend, student application, and admin panel together.

### 5. Access the Applications

| Application | Local URL |
|---|---|
| Student Application | http://localhost:5173 |
| Admin Dashboard | http://localhost:5174 |
| Backend API Health | http://localhost:5000/api/health |

---

## 🧪 Testing the Application

### OTP Authentication

Until SMTP and Twilio credentials are configured, OTPs are displayed in the backend terminal.

You can use the demo student records seeded automatically in development:

| Name | Email | Phone |
|---|---|---|
| Aarav Kumar | aarav.22cse001@bitsindri.ac.in | 9000000001 |
| Priya Singh | priya.23ece014@bitsindri.ac.in | 9000000002 |
| Rohit Mahato | rohit.21me042@bitsindri.ac.in | 9000000003 |
| Sneha Oraon | — | 9000000004 |

Register using these records or an eligible college email address.

### Admin Login

The development environment seeds an admin account:

- Email: `rockingav9876@gmail.com`
- OTP: Displayed in the backend terminal.

**Important:** Change the default development admin account and credentials before production deployment.

### Import Student Records

Administrators can import student records through:

**Admin Dashboard → Student Roster → Import CSV or Excel**

Supported formats:
- CSV
- XLSX

The system provides a preview of new, updated, and problematic records before importing.

---

## 🔑 Environment Configuration

Configure the following integrations in `backend/.env`.

### Email Configuration (SMTP)

Example using Gmail:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
MAIL_FROM="Kavach BIT Sindri"
```

Use a Gmail App Password instead of your regular account password.

### SMS Configuration (Twilio)

```env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_FROM_NUMBER=+1XXXXXXXXXX
```

Indian phone numbers are automatically converted to the `+91` format.

### Optional AI Configuration

```env
ANTHROPIC_API_KEY=your_anthropic_api_key
CHATBOT_MODEL=claude-haiku-5-5
```

Without an API key, the chatbot continues to work using PostgreSQL full-text search.

---

## 🔒 Security Features

Security is a core part of Kavach's architecture.

- **Password Security:** bcrypt hashing with 12 rounds.
- **OTP Security:** Cryptographically secure 6-digit OTPs stored as HMAC-SHA256 hashes.
- **OTP Expiration:** Codes expire after 5 minutes and lock after 5 incorrect attempts.
- **Rate Limiting:** Database-backed rate limits to protect against brute-force attacks and abuse.
- **JWT Authentication:** Separate JWT secrets and audiences for students and administrators.
- **Session Revocation:** Immediate token invalidation after account suspension, banning, or password changes.
- **Input Validation:** Zod-based request validation.
- **SQL Injection Protection:** Parameterised SQL queries.
- **Upload Security:** File type verification based on actual file contents.
- **Privacy:** Student contact information is not exposed to other students.
- **HTTP Security:** Helmet, CORS allow-list, HPP protection, and request body limits.
- **Audit Logging:** Administrative actions and sign-ins are recorded.
- **Production Protection:** Application refuses to start with missing or default production secrets.

---

## 📡 API Overview

All API endpoints are prefixed with `/api`.

| Module | Endpoints |
|---|---|
| Authentication | `/auth/register`, `/auth/login`, `/auth/otp` |
| Student Profile | `/me`, `/me/contacts`, `/me/notifications` |
| Emergency SOS | `/sos` |
| Community | `/posts`, `/posts/:id/comments` |
| Fundraisers | `/fundraisers` |
| Chatbot | `/chat` |
| Admin Authentication | `/admin/auth` |
| Admin Dashboard | `/admin/dashboard` |
| Student Management | `/admin/students` |
| Moderation | `/admin/posts`, `/admin/reports` |
| Fundraiser Management | `/admin/fundraisers` |
| SOS Monitoring | `/admin/sos` |
| Settings & Audit | `/admin/settings`, `/admin/audit` |

Refer to the backend source code for complete route definitions and request specifications.

---

## 🐳 Docker Deployment

Kavach supports running the complete application through Docker Compose.

First, configure the environment variables and production secrets.

Then execute:

```bash
docker compose --profile full up -d --build
```

Default service URLs:

| Service | URL |
|---|---|
| Student Application | http://localhost:8080 |
| Admin Dashboard | http://localhost:8081 |
| Backend API | http://localhost:5000 |

The frontend applications are served through Nginx, which also proxies API and upload requests to the backend.

For production deployment, configure HTTPS, domain names, secure database credentials, and appropriate CORS origins.

---

## 📱 Testing the PWA

Build the production applications:

```bash
npm run build
```

Start the preview environment:

```bash
npm run preview
```

Open:

- Student: http://localhost:4173
- Admin: http://localhost:4174

Install the application through the browser's install option.

To test offline functionality:

1. Open Chrome or Edge DevTools.
2. Navigate to Application → Service Workers.
3. Enable Offline mode.
4. Reload the application.

**Note:** Geolocation, microphone access, and service workers require HTTPS on real devices, except on localhost.

---

## 🛠️ Available Scripts

| Command | Description |
|---|---|
| `npm run setup` | Install dependencies and generate environment configuration |
| `npm run db:up` | Start PostgreSQL |
| `npm run db:down` | Stop PostgreSQL |
| `npm run db:reset` | Reset the database and delete existing data |
| `npm run dev` | Start all applications in development mode |
| `npm run build` | Build student and admin applications |
| `npm run preview` | Preview production builds |
| `npm run docker:full` | Build and run the complete Docker stack |

---

## ⚠️ Important Notes

- Real SMS delivery requires valid Twilio credentials.
- Real email delivery requires SMTP configuration.
- Voice SOS works only while the application is open in the foreground.
- OpenStreetMap tiles require internet access unless previously cached.
- Fundraisers facilitate direct payments through QR codes and UPI; Kavach does not process payments.
- Review and update the seeded chatbot knowledge base before launch.
- In production, import the actual college roster instead of relying on demo records.
- Always call **112** in immediate danger.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature-name
```

3. Commit your changes.

```bash
git commit -m "Add: your feature description"
```

4. Push your branch.

```bash
git push origin feature/your-feature-name
```

5. Open a Pull Request describing your changes.

---

## 📄 Open-Source Credits & Licenses

Kavach is built using several open-source technologies, including:

- React.js
- Node.js
- Express.js
- PostgreSQL
- Tailwind CSS
- Leaflet
- OpenStreetMap
- Vite
- Workbox
- Docker
- Nginx

Refer to the respective project licenses and the dependency manifests in each application for detailed licensing information.

**Special Note:** React Leaflet is distributed under the Hippocratic License 2.1, which is not OSI-approved. Review its licensing requirements before redistributing the project.

---

## 💚 Built for a Safer Campus

**Kavach — Because every student deserves a safer campus.**

Designed and developed for the students and administration of **BIT Sindri**.

*Technology with a purpose. Safety without compromise.*
