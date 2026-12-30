
# BankFlow - Full-Stack Digital Banking Platform

A multi-platform digital banking application engineered around financial transaction integrity, secure access control, and reliable backend processing.

BankFlow combines an Angular web application, a Flutter mobile application, and a unified Node.js backend to demonstrate how modern digital banking systems can be designed and implemented across multiple client platforms.

**Web:** [Live Application](https://bankflowdev.vercel.app/)  
**GitHub:** [Source Code](https://github.com/Eflowz)  
**Developer:** Nze Ezekiel

---

## Overview

BankFlow started as an exploration of digital banking workflows and evolved into a full-stack engineering project focused on the architectural challenges behind financial applications.

Rather than concentrating exclusively on interface development, I designed the system around the principles that make financial software dependable: transaction consistency, concurrency control, authentication, authorization, data integrity, and predictable API behaviour.

The platform provides distinct experiences for customers and internal banking operations, with a shared backend responsible for business rules, transaction processing, and data management.

### Core Capabilities

| Module | Functionality |
|---|---|
| Customer Banking | Account creation, authentication, account management and balance monitoring |
| Transfers | Account verification, beneficiary management and fund transfers |
| Transactions | Transaction history, filtering, pagination and transaction details |
| Authentication | JWT authentication and refresh-token rotation |
| Administration | User management, account suspension and operational statistics |
| Authorization | Role-based access control across customer and internal roles |
| Mobile Security | Biometric authentication and secure credential storage |
| Financial Ledger | Double-entry transaction recording and atomic financial operations |

### Application Roles

BankFlow implements four distinct access levels:

- **CUSTOMER:** Access to personal accounts, balances, beneficiaries and transactions.
- **ADMIN:** Administrative access to platform management and user operations.
- **OPERATIONS:** Operational access to supported banking and account-management workflows.
- **AUDITOR:** Access to relevant financial and audit information.

Each role is subject to server-side authorization checks.

---

## System Architecture

BankFlow follows a decoupled, multi-client architecture. The web and mobile applications communicate with a centralized backend through RESTful APIs.

```text
                    BANKFLOW ECOSYSTEM

              ┌─────────────────────────┐
              │       API LAYER         │
              │   Node.js + Express     │
              │       TypeScript        │
              └────────────┬────────────┘
                           │
               ┌───────────┴───────────┐
               │                       │
       ┌───────▼────────┐      ┌───────▼────────┐
       │   WEB CLIENT   │      │ MOBILE CLIENT  │
       │                │      │                │
       │   Angular 22   │      │     Flutter    │
       │   TypeScript   │      │      Dart      │
       │   Tailwind CSS │      │   BLoC / Dio   │
       └────────────────┘      └────────────────┘

                           │
                  ┌────────▼────────┐
                  │   BACKEND CORE  │
                  │                 │
                  │ Business Logic  │
                  │ Authentication  │
                  │ Authorization   │
                  │ Transaction     │
                  │ Processing      │
                  └────────┬────────┘
                           │
                  ┌────────▼────────┐
                  │   DATA LAYER    │
                  │                 │
                  │   PostgreSQL    │
                  │   Prisma ORM    │
                  │                 │
                  └─────────────────┘
```

### Technology Stack

**Backend**
- Node.js
- TypeScript
- Express.js
- Prisma ORM
- PostgreSQL
- Redis (Upstash)

**Web Application**
- Angular 22
- TypeScript
- Angular Signals
- Standalone Components
- Tailwind CSS
- RxJS

**Mobile Application**
- Flutter
- Dart
- BLoC State Management
- Dio HTTP Client
- Flutter Secure Storage
- Local Authentication

**Infrastructure & Development**
- Supabase PostgreSQL
- Vercel
- Render
- Git and GitHub

---

## Engineering Decisions & Technical Challenges

The most important part of BankFlow is not the number of features. It is how the underlying financial operations are implemented.

### 1. Idempotent Financial Transfers

**Problem:** Network interruptions, repeated requests, and accidental double-clicks can cause the same transfer operation to be submitted multiple times.

**Implementation:**

BankFlow uses idempotency keys to identify individual transfer requests.

A client supplies an `Idempotency-Key` header when initiating a transfer. The backend associates the key with the request payload and its processing result.

- A repeated request with the same key and payload returns the previously recorded result rather than executing the transfer again.
- Reusing the key with a different payload results in a `409 Conflict`.
- The idempotency mechanism helps prevent duplicate financial processing when clients retry requests.

This makes transfer operations more resilient to unreliable network conditions and repeated submissions.

### 2. Atomic Transactions & Double-Entry Accounting

**Problem:** A financial transfer must never leave the sender debited without the recipient receiving the corresponding credit.

**Implementation:**

BankFlow uses PostgreSQL transactions through Prisma to execute related financial operations atomically.

A successful transfer involves:

1. Validating the source and destination accounts.
2. Checking the sender's available balance.
3. Debiting the source account.
4. Crediting the destination account.
5. Creating the corresponding transfer record.
6. Recording the debit and credit ledger entries.
7. Writing the associated audit information.

These operations are grouped within a database transaction.

If an operation fails, the transaction is rolled back, preventing partially completed financial updates.

The double-entry approach ensures that each transfer is represented by corresponding debit and credit entries.

### 3. Optimistic Concurrency Control

**Problem:** Concurrent requests can introduce race conditions when multiple transactions attempt to access or modify the same account balance.

For example, two transfer requests may independently read the same available balance and attempt to spend it.

**Implementation:**

BankFlow uses conditional database updates to protect account balances.

The debit operation includes a balance condition:

```sql
UPDATE accounts
SET balance = balance - :amount
WHERE id = :accountId
AND balance >= :amount;
```

The backend checks the number of affected rows.

If no row is updated, the operation is rejected because the account no longer satisfies the required balance condition.

This approach helps prevent concurrent withdrawals from producing an invalid negative balance.

### 4. Financial Precision & Monetary Representation

**Problem:** Floating-point arithmetic is unsuitable for financial calculations because decimal values cannot always be represented precisely in binary floating-point formats.

**Implementation:**

BankFlow represents monetary values using 64-bit integers in the smallest currency unit (kobo).

For example:

| Display Value | Stored Value |
|---|---:|
| ₦50.00 | 5000 |
| ₦50.50 | 5050 |
| ₦1,000.00 | 100000 |

Using integer-based monetary representation avoids common floating-point precision issues during financial calculations.

Values are converted into human-readable currency formats at the presentation layer.

### 5. Authentication & Role-Based Access Control

Security is implemented across both authentication and authorization boundaries.

**Authentication**
- JWT-based access authentication.
- Short-lived access tokens.
- Refresh-token rotation.
- Protected API endpoints.
- Custom HTTP interceptor for token refresh workflows on the web client.

**Authorization**

The backend enforces role-based access control across four application roles:

`CUSTOMER | ADMIN | OPERATIONS | AUDITOR`

Authorization decisions are enforced on protected backend routes rather than relying solely on frontend visibility or navigation restrictions.

**Mobile Security**

The mobile application incorporates secure credential storage and platform biometric authentication through Flutter's secure storage and local authentication capabilities.

---

## Project Structure

```text
BankFlow/
│
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   │
│   └── src/
│       ├── modules/
│       │   ├── auth/
│       │   ├── accounts/
│       │   ├── transfers/
│       │   ├── transactions/
│       │   ├── users/
│       │   └── admin/
│       │
│       ├── middleware/
│       │   ├── authentication/
│       │   ├── authorization/
│       │   └── error-handling/
│       │
│       └── utils/
│
├── frontend/
│   ├── web/
│   │   └── bankflow-web/
│   │
│   └── mobile/
│       └── bankflow-mobile/
│
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Node.js
- npm
- PostgreSQL
- Flutter SDK (for mobile development)
- Angular CLI
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Eflowz/BankFlow.git
cd BankFlow
```

### 2. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
npm install
```

Configure the environment variables:

```env
PORT=5000
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_jwt_secret
JWT_REFRESH_SECRET=your_refresh_secret
```

Add other required environment variables according to the backend configuration.

### 3. Configure the Database

```bash
npx prisma generate
npx prisma migrate deploy
```

For local development, use the appropriate development migration workflow and seed command defined in the project scripts.

### 4. Start the Backend

```bash
npm run dev
```

### 5. Start the Web Application

Navigate to the Angular application:

```bash
cd frontend/web/bankflow-web
npm install
npm start
```

### 6. Start the Mobile Application

Navigate to the Flutter application:

```bash
cd frontend/mobile/bankflow-mobile
flutter pub get
flutter run
```

---

## What I Learned Building BankFlow

Building BankFlow strengthened my understanding of the relationship between frontend experiences and backend correctness.

Some of the most valuable engineering lessons came from working through problems that are easy to overlook in ordinary CRUD applications:

- Why financial operations require atomic database transactions.
- How idempotency improves the reliability of APIs.
- Why concurrency control matters when multiple requests modify shared resources.
- How to represent and process monetary values without floating-point errors.
- Why authorization must be enforced at the backend.
- How multiple client applications can share a consistent backend architecture.
- Why designing for failure is just as important as designing for successful execution.

The project also gave me practical experience translating financial business rules into software behaviour that can be tested and reasoned about.

---

## Future Improvements

BankFlow provides a foundation for further engineering improvements, including:

- Automated integration and concurrency testing.
- Expanded transaction observability and operational monitoring.
- More comprehensive audit and reconciliation workflows.
- API documentation and versioning.
- Enhanced infrastructure automation and deployment pipelines.
- Expanded mobile banking capabilities.

---

## Disclaimer

BankFlow is an independent engineering project developed for demonstration and educational purposes. It is not a licensed financial institution, and its demonstration balances and transactions should not be interpreted as actual deposits or access to regulated banking services.

---

## Author

**Nze Ezekiel**

Full-Stack Software Engineer | TypeScript | React | Node.js | PostgreSQL

I enjoy engineering systems where architecture, reliability, security, and user experience intersect.

- LinkedIn: https://linkedin.com/in/nze-ezekiel
- GitHub: https://github.com/Eflowz
- Portfolio: https://the-nze-ezekiel.vercel.app/

---
