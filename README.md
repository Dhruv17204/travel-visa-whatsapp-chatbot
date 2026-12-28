# Travel Visa WhatsApp Chatbot

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Meta](https://img.shields.io/badge/Meta_WhatsApp_API-0668E1?style=for-the-badge&logo=meta&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud_APIs-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

A production-ready WhatsApp chatbot designed to automate and streamline the travel visa application process. Built with NestJS, PostgreSQL, Prisma, and the official Meta WhatsApp Cloud API.

> **Disclaimer:** This is a demonstration travel-visa workflow platform and is not an official government immigration service.

---

## 1. Overview

The Travel Visa WhatsApp Chatbot acts as an automated virtual assistant, guiding applicants through Visa requirements, secure document collection, and appointment scheduling, while providing staff with a professional dashboard for case management and review.

## 2. Key Features

- **Visa Enquiries**: Guided conversational flows for identifying correct visa types.
- **Document Collection**: Secure upload, hashing (SHA-256 idempotency), and versioning of applicant documents.
- **Human Document Review**: Secure web portal for staff to approve or reject documents with reason-tracking.
- **Appointment Scheduling**: Checks availability and books introductory consultation calls seamlessly.
- **Integrations**: Automatically synchronizes with Google Drive (storage), Google Sheets (logging), and Slack (alerting).

## 3. System Architecture

```mermaid
graph TD
    Customer(Customer) -->|WhatsApp Messages| Meta[WhatsApp Cloud API]
    Meta -->|Webhooks| NestJS[NestJS Backend]
    
    subgraph Core
    NestJS --> Conversation[Conversation State Engine]
    Conversation --> VisaEnquiry[Visa Enquiry]
    Conversation --> DocProcessing[Document Processing]
    Conversation --> ApptService[Appointment Service]
    end
    
    Core --> Database[(PostgreSQL / Prisma)]
    
    subgraph Integrations
    DocProcessing --> Drive[Google Drive]
    DocProcessing --> Sheets[Google Sheets]
    DocProcessing --> Slack[Slack Alerts]
    DocProcessing --> Portal[Reviewer Portal UI]
    
    ApptService --> Calendar[Google Calendar]
    ApptService --> Sheets
    ApptService --> Slack
    end
```

## 4. User Journey

1. **Start**: User sends "Hi" on WhatsApp.
2. **Options**: System presents interactive buttons (Visa Enquiry, Document Upload, Appointment Booking, Check Status).
3. **Draft**: User drafts an enquiry or books a slot.
4. **Upload**: User uploads required media (e.g. Passport photo).
5. **Review**: Staff receives Slack alert, reviews file in Web Portal, and clicks Approve/Reject.
6. **Notification**: User receives WhatsApp alert with staff decision.

## 5. Visa Enquiry Flow
Interactive menu prompting users for nationality, destination, and visa type (Tourist/Business), terminating in a customized requirements checklist.

## 6. Document Workflow
1. User uploads an image via WhatsApp.
2. System downloads bytes securely from Meta CDN.
3. Hashes file with SHA-256 for idempotency (blocks duplicates).
4. Persists to Google Drive and creates a `RECEIVED` database record.
5. Notifies staff via Slack.

## 7. Reviewer Workflow
Staff access a secure HTML Dashboard displaying `Pending`, `Approved`, and `Rejected` documents.
- Approvals trigger an instant WhatsApp success message.
- Rejections enforce a mandatory reason, triggering a WhatsApp message asking the applicant to upload a replacement.
- Uploading a replacement increments the document to `v2` and intelligently blocks stale `v1` actions.

## 8. Appointment Workflow
Users can request an introductory call. The system dynamically queries Google Calendar for `freeBusy` slots in the `Asia/Kolkata` timezone over the next 7 days, gracefully degrading if no slots exist, and confirming real events directly onto the calendar upon selection.

## 9. Integrations
- **Meta Cloud API**: Webhook verification and conversational UI.
- **Google Drive**: Persists applicant media uploads.
- **Google Sheets**: Maintains an append-only tracking log of cases.
- **Google Calendar**: Real-time read/write availability checking.
- **Slack**: Webhook alerts to a private staff channel for review triage.

## 10. Technology Stack
- **Backend**: NestJS, TypeScript, Node.js v18+
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Testing**: Vitest
- **Linting/Formatting**: Prettier, Oxlint

## 11. Project Structure
- `/src/whatsapp` - Meta webhook handlers and Cloud API service.
- `/src/conversation` - Conversation session state machine for user flows.
- `/src/documents` - Media hashing, versioning, and the Reviewer Portal Controller.
- `/src/calendar` - Google Calendar API services.
- `/src/appointments` - Appointment slot availability and booking logic.
- `/src/drive`, `/src/sheets`, `/src/slack` - External Google Drive, Google Sheets, and Slack integrations.
- `/src/prisma`, `/src/queue`, `/src/common` - Prisma ORM, queue module, and Google OAuth2/JWT auth helper.
- `/prisma` - PostgreSQL Prisma schema (`schema.prisma`).
- `/docs` - Documentation, acceptance test results, delivery status, privacy policy, and screenshots (`docs/screenshots/`).

## 12. Local Setup
```bash
git clone https://github.com/Dhruv17204/travel-visa-whatsapp-chatbot.git
cd travel-visa-whatsapp-chatbot
npm install
npx prisma generate
npx prisma db push
```

## 13. Environment Variables
Create a `.env` file (see `.env.example`). **Never commit this.**
```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/travel_visa_chatbot?schema=public"
META_ACCESS_TOKEN=
META_APP_SECRET=
META_VERIFY_TOKEN=
META_PHONE_NUMBER_ID=
META_WABA_ID=
META_GRAPH_API_VERSION="v25.0"
REDIS_HOST="127.0.0.1"
REDIS_PORT="6379"

# Google Integrations (OAuth2 - or optional GOOGLE_CLIENT_EMAIL / GOOGLE_PRIVATE_KEY)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REFRESH_TOKEN=
GOOGLE_DRIVE_FOLDER_ID=
GOOGLE_SHEET_ID=
GOOGLE_CALENDAR_ID=

# Slack & Reviewer Portal
SLACK_WEBHOOK_URL=
REVIEWER_TOKEN="your_secure_token_here"
REVIEWER_BASE_URL="http://localhost:3000"
```

## 14. Running the Application
```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod
```
*Use `ngrok http 3000` to expose webhooks during local development.*

## 15. Testing
Comprehensive integration test suite covering API stubs, DB interactions, and HTML rendering.
```bash
npm test
```

## 16. Security Design
- **Webhook Integrity**: `X-Hub-Signature-256` validation against Meta App Secret.
- **Token Protection**: Dashboard uses strict `?token=` parameter matching against `.env`.
- **Idempotency**: Prevents file bloat via SHA-256 checking.
- **Stale Protection**: Concurrent edits to old versions are blocked safely.

## 17. Screenshots

### 1. WhatsApp Main Menu
![WhatsApp Main Menu](docs/screenshots/01_whatsapp_menu.png)

### 2. Document Received Confirmation
![Document Received](docs/screenshots/02_document_received.png)

### 3. Google Drive Persistence
![Google Drive File](docs/screenshots/03_drive_file.png)

### 4. Google Sheets Tracking
![Google Sheets Tracking](docs/screenshots/04_sheet_tracking.png)

### 5. Slack Staff Review Alert
![Slack Review Alert](docs/screenshots/05_slack_review_alert.png)

### 6. Appointment Confirmation
![Appointment Confirmation](docs/screenshots/06_appointment_confirmation.jpeg)

### 7. Appointment No-Slots Graceful Handling
![Appointment No Slots](docs/screenshots/07_appointment_no_slots.png)

### 8. Reviewer Portal Dashboard
![Reviewer Portal](docs/screenshots/08_reviewer_portal.png)

## 18. Demo
A complete 5-minute video walkthrough (`demo.mp4`, 1080p) is attached to the `v1.0.0` GitHub Release:
- **[Watch / Download `demo.mp4` (v1.0.0 Release)](https://github.com/Dhruv17204/travel-visa-whatsapp-chatbot/releases/download/v1.0.0/demo.mp4)**
- **[View Release Notes](https://github.com/Dhruv17204/travel-visa-whatsapp-chatbot/releases/tag/v1.0.0)**

## 19. Known MVP Limitations
- Queueing: API requests execute synchronously. Implementing BullMQ is recommended for scaling.
- Webhook Memory Cache: Idempotency webhooks rely on local process cache.

## 20. Disclaimer
This is a demonstration travel-visa workflow platform and is not an official government immigration service.
