# SMARTENTRY PRO - RFC-010: SECURITY & AUDIT SYSTEM

**RFC Number:** RFC-010  
**Title:** Security, Audit Logging, and Threat Detection System  
**Version:** 1.0  
**Date:** 2025-01-16  
**Status:** Draft  
**Authors:** Mbos-Union Security Team  

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [SECURITY ARCHITECTURE](#3-security-architecture)
4. [THREAT DETECTION FLOW](#4-threat-detection-flow)
5. [SESSION MANAGEMENT FLOW](#5-session-management-flow)
6. [AUDIT LOGGING FLOW](#6-audit-logging-flow)
7. [API SPECIFICATIONS](#7-api-specifications)
8. [DATABASE SCHEMA](#8-database-schema)
9. [IMPLEMENTATION](#9-implementation)
10. [DEPLOYMENT](#10-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimida xavfsizlik monitoring, shubhali faoliyatlarni aniqlash, session boshqaruvi va to'liq audit logging tizimini ta'minlash.

### 1.2 Scope

- **Threat Detection**: Real-time shubhali harakat aniqlash
- **Risk Scoring**: Xavf darajasini baholash algoritmi
- **Session Management**: Foydalanuvchi sessiyalarini xavfsiz boshqarish
- **Audit Logging**: Barcha muhim harakatlarni qayd etish
- **Compliance**: GDPR, ISO 27001, mahalliy qonunlarga muvofiqlik
- **Incident Response**: Xavfsizlik hodisalariga javob berish
- **Access Control**: RBAC va attribute-based access
- **Encryption**: Ma'lumotlar shifrlash va xavfsizligi

### 1.3 Security Goals

- ✅ Zero-trust architecture
- ✅ Real-time threat detection (< 1 second)
- ✅ 99.9% accurate risk scoring
- ✅ Complete audit trail (100% coverage)
- ✅ Automated incident response
- ✅ GDPR/ISO 27001 compliance
- ✅ Defense-in-depth strategy
- ✅ Continuous security monitoring

### 1.4 Threat Model

```yaml
Internal Threats:
  - Unauthorized access attempts
  - Privilege escalation
  - Data exfiltration
  - Insider abuse
  - Account takeover

External Threats:
  - Brute force attacks
  - SQL injection
  - XSS attacks
  - CSRF attacks
  - DDoS attempts
  - Man-in-the-middle

Application Threats:
  - Business logic abuse
  - API abuse
  - Rate limit bypass
  - Session hijacking
  - Token theft
```

---

## 2. TECHNICAL STACK

```yaml
Backend: NestJS 10.x + TypeScript 5.x
Database: PostgreSQL 16.x (audit logs)
Time-Series DB: TimescaleDB (security metrics)
Cache: Redis 7.x (session store, rate limiting)
Queue: Bull Queue (async security processing)
Analytics: 
  - Elasticsearch (log aggregation)
  - Kibana (visualization)
SIEM Integration: Splunk/ELK compatible
Encryption: 
  - AES-256-GCM (data at rest)
  - TLS 1.3 (data in transit)
Monitoring: Prometheus + Grafana
Alerting: PagerDuty, Slack, Email
ML Engine: TensorFlow.js (anomaly detection)
```

---

## 3. SECURITY ARCHITECTURE

```
┌─────────────────────────────────────────┐
│         Client Applications             │
│  - Web App                              │
│  - Mobile App                           │
│  - Desktop App                          │
└─────────────────────────────────────────┘
              ↓ HTTPS/TLS 1.3
┌─────────────────────────────────────────┐
│         WAF (Web Application            │
│         Firewall)                       │
│  - Rate Limiting                        │
│  - DDoS Protection                      │
│  - SQL Injection Filter                 │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│         API Gateway                     │
│  - Authentication                       │
│  - Authorization                        │
│  - Request Validation                   │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Security Layer                    │
│  ┌────────────────────────────────┐    │
│  │  Threat Detection Engine       │    │
│  │  - Pattern Analysis            │    │
│  │  - Anomaly Detection           │    │
│  │  - Risk Scoring                │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Session Manager               │    │
│  │  - Session Tracking            │    │
│  │  - Idle Detection              │    │
│  │  - Concurrent Session Control  │    │
│  └────────────────────────────────┘    │
│  ┌────────────────────────────────┐    │
│  │  Audit Logger                  │    │
│  │  - Action Logging              │    │
│  │  - Data Change Tracking        │    │
│  │  - Compliance Reporting        │    │
│  └────────────────────────────────┘    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│       Business Logic Layer              │
│  - User Service                         │
│  - Ticket Service                       │
│  - Employee Service                     │
│  - Report Service                       │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│         Data Layer                      │
│  ┌──────────────┐  ┌──────────────┐    │
│  │ PostgreSQL   │  │  TimescaleDB │    │
│  │ (main data)  │  │  (metrics)   │    │
│  └──────────────┘  └──────────────┘    │
│  ┌──────────────┐  ┌──────────────┐    │
│  │    Redis     │  │ Elasticsearch│    │
│  │  (sessions)  │  │    (logs)    │    │
│  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────┘
```

---

## 4. THREAT DETECTION FLOW

### 4.1 Shubhali faoliyat aniqlash

```
[Har bir harakat]
    ↓
[Security Interceptor] → [Harakatni ushlash]
    ↓
[Context yig'ish]:
    - User ID
    - IP address
    - Action type
    - Timestamp
    - Geolocation
    - Device info
    ↓
[Pattern Analysis Engine]
    ↓
[Parallel Threat Checks]:
    ├── [Brute Force Detection]
    │   └── Check failed login attempts in 15 min
    │       - < 3 attempts: OK
    │       - 3-4 attempts: Warning
    │       - ≥ 5 attempts: CRITICAL
    │
    ├── [Unusual Time Check]
    │   └── Check access time (22:00 - 06:00)
    │       - Compare with user's typical hours
    │       - Risk score: 50 (Medium)
    │
    ├── [Unusual Location Check]
    │   └── Check geolocation
    │       - Compare with known locations
    │       - Calculate distance (Haversine)
    │       - New location: Risk 70 (High)
    │
    ├── [Excessive Activity Check]
    │   └── Check rate limits
    │       - Ticket sales: 50/hour
    │       - API requests: 100/minute
    │       - Logins: 10/minute
    │
    └── [Privilege Abuse Check]
        └── Check privileged actions
            - First time: Risk 75 (High)
            - Requires approval
    ↓
[Calculate Composite Risk Score]
    ↓
[Risk Level Determination]:
    - 0-30: LOW
    - 31-70: MEDIUM
    - 71-90: HIGH
    - 91-100: CRITICAL
    ↓
[Threat Response] → Based on Risk Level:
    │
    ├── [LOW Risk (0-30)]
    │   └── Allow & Log
    │       └── Update user profile
    │
    ├── [MEDIUM Risk (31-70)]
    │   └── Require Extra Verification
    │       ├── Challenge with MFA/CAPTCHA
    │       ├── Send notification to user
    │       └── Monitor activity
    │
    ├── [HIGH Risk (71-90)]
    │   └── Alert Admin
    │       ├── Send high-priority alert
    │       ├── Mark for review
    │       ├── Log in security events
    │       └── Consider temporary restrictions
    │
    └── [CRITICAL Risk (91-100)]
        └── Auto-Block & Investigate
            ├── Block user account (24h)
            ├── Terminate all sessions
            ├── Send critical alert (SMS/Email)
            ├── Create incident ticket
            └── Log for investigation
    ↓
[Update Risk Profile]
    ↓
[Feed ML Model] → Improve detection
    ↓
[Audit Trail] → Complete logging
    ↓
[END]
```

### 4.2 Risk Score Calculation

```typescript
Risk Score = Weighted Sum of Threats

Brute Force:       Weight = 0.4, Score = 95
Unusual Location:  Weight = 0.3, Score = 70
Unusual Time:      Weight = 0.15, Score = 50
Excessive Activity: Weight = 0.1, Score = 80
Privilege Abuse:   Weight = 0.05, Score = 75

Composite Score = (95*0.4) + (70*0.3) + (50*0.15) + (80*0.1) + (75*0.05)
                = 38 + 21 + 7.5 + 8 + 3.75
                = 78.25 → HIGH RISK
```

---

## 5. SESSION MANAGEMENT FLOW

### 5.1 Session boshqaruvi

```
[User Login] → [POST /auth/login]
    ↓
[Validate Credentials]
    ↓
[Check Concurrent Sessions]:
    - Current active sessions: 2
    - Max allowed: 3
    - Can create: YES
    ↓
[Generate Tokens]:
    ├── [Access Token]
    │   - Algorithm: HS256
    │   - Expiry: 15 minutes
    │   - Payload: { userId, sessionId, role }
    │
    └── [Refresh Token]
        - Algorithm: HS256
        - Expiry: 7 days
        - Payload: { userId, sessionId }
    ↓
[Create Session]:
    - Generate unique session ID
    - Session data:
        ├── User ID
        ├── Device info (type, browser, OS)
        ├── IP address
        ├── Geolocation
        ├── Created at
        ├── Expires at (24 hours)
        └── Last activity
    ↓
[Save to Database] → PostgreSQL
    └── INSERT INTO sessions (...)
    ↓
[Cache in Redis] → Fast access
    └── SETEX session:{id} 86400 {...}
    ↓
[Return to Client]:
    {
      "accessToken": "eyJhbGc...",
      "refreshToken": "eyJhbGc...",
      "expiresAt": "2025-01-17T10:00:00Z"
    }
    ↓
[Start Session Monitoring]
    ↓
[Background Monitor] → Every 1 minute:
    ↓
    FOR EACH active session:
        ↓
        [Get session from Redis]
        ↓
        [Calculate idle time]:
            idle = NOW - last_activity
        ↓
        [Check thresholds]:
            │
            ├── [15 minutes idle]
            │   └── Send warning
            │       └── WebSocket: "idle_warning"
            │           └── Show modal on client
            │               └── "You will be logged out in 5 minutes"
            │
            └── [20 minutes idle]
                └── Auto logout
                    ├── Destroy session
                    ├── DELETE from Redis
                    ├── UPDATE database (ended_at)
                    └── WebSocket: "session_expired"
                        └── Redirect to login
    ↓
[User Makes Request] → Any API call
    ↓
[Validate Session]:
    ↓
    [Extract token from header]
    ↓
    [Verify JWT signature]
    ↓
    [Check Redis cache]:
        ↓
        [Found in cache]? 
            ├── YES → Fast path (5ms)
            │   └── Update last_activity
            │       └── Reset idle_minutes = 0
            │
            └── NO → Slow path (50ms)
                └── Query database
                    ↓
                    [Session found]?
                        ├── YES → Check status
                        │   ├── Active? Continue
                        │   └── Expired? Reject
                        │
                        └── NO → 401 Unauthorized
    ↓
[Process Request]
    ↓
[Update Activity]:
    - Update last_activity timestamp
    - Increment request counter
    - Reset idle timer
    ↓
[Continue]

[User Logout] → [POST /auth/logout]
    ↓
[Destroy Session]:
    ├── Remove from Redis
    │   └── DEL session:{id}
    │
    └── Update database
        └── UPDATE sessions SET
            isActive = false,
            endedAt = NOW(),
            terminationReason = 'USER_LOGOUT'
    ↓
[Invalidate tokens]
    ↓
[Clear client cookies]
    ↓
[Redirect to login page]
    ↓
[END]
```

### 5.2 Session Security Features

```yaml
Session Binding:
  - IP Address: Tracked (warnings only for mobile)
  - Device Fingerprint: Yes
  - User Agent: Tracked
  - Geolocation: Logged

Session Limits:
  - Max Duration: 24 hours
  - Idle Timeout: 20 minutes
  - Warning at: 15 minutes
  - Max Concurrent: 3 per user

Session Validation:
  - Token signature: Always verified
  - Expiry check: Every request
  - IP validation: Warning only
  - Active status: Always checked

Session Termination:
  - User logout: Immediate
  - Idle timeout: After 20 min
  - Security threat: Immediate
  - Admin action: Immediate
  - Token expiry: Automatic
```

---

## 6. AUDIT LOGGING FLOW

### 6.1 Audit log flow

```
[Har qanday muhim harakat]
    ↓
[Audit Interceptor] → [Harakatni ushlash]
    ↓
[Capture Event Data]:
    ├── Action: USER_LOGIN, TICKET_SOLD, etc.
    ├── Module: AUTH, TICKET, HR, etc.
    ├── Entity: Type & ID (User, Ticket, etc.)
    ├── User: ID, username, role
    ├── Request: Method, path, body
    └── Context: IP, user-agent, geolocation
    ↓
[Enrich with Metadata]:
    ├── Add user details (if not present)
    ├── Add geolocation from IP
    ├── Add device information
    └── Add session context
    ↓
[Calculate Changes]:
    IF (UPDATE or DELETE):
        ├── Compare old_values vs new_values
        ├── Create diff object
        └── Identify changed fields:
            {
              "email": {
                "old": "old@email.com",
                "new": "new@email.com"
              }
            }
    ↓
[Classify Sensitivity]:
    ├── Check action type
    ├── Check data fields
    └── Determine level:
        ├── PUBLIC: General actions
        ├── INTERNAL: Internal operations
        ├── CONFIDENTIAL: Sensitive data
        └── RESTRICTED: Security critical
    ↓
[Encrypt Sensitive Fields]:
    IF (CONFIDENTIAL or RESTRICTED):
        ├── Encrypt passwords
        ├── Encrypt tokens
        ├── Encrypt API keys
        └── Mask card numbers
    ↓
[Calculate Retention Date]:
    Based on sensitivity:
    ├── PUBLIC: 1 year
    ├── INTERNAL: 3 years
    ├── CONFIDENTIAL: 7 years
    └── RESTRICTED: 10 years
    ↓
[Compliance Checks]:
    ├── Is GDPR relevant?
    │   └── User data access/modification
    │
    ├── Contains PII?
    │   └── Email, phone, passport, etc.
    │
    └── ISO 27001 requirements?
        └── Security event logging
    ↓
[Save to PostgreSQL]:
    INSERT INTO audit_logs (
        action,
        module,
        entity_type,
        entity_id,
        user_id,
        username,
        old_values,
        new_values,
        changes,
        ip_address,
        user_agent,
        geolocation,
        severity,
        risk_score,
        gdpr_relevant,
        pii_accessed,
        retention_until,
        timestamp
    ) VALUES (...)
    ↓
[Index in Elasticsearch]:
    POST /audit-logs/_doc
    {
        ...audit_log_data
    }
    └── For fast searching and analytics
    ↓
[Check Compliance Requirements]:
    IF (GDPR relevant):
        └── Create compliance log entry
            └── Track data processing activity
    ↓
[Generate Alerts if Needed]:
    IF (High severity or suspicious):
        ├── Send email to admin
        ├── Create security event
        └── Trigger incident workflow
    ↓
[Update Statistics]:
    ├── Increment action counter
    ├── Update user activity metrics
    └── Feed analytics dashboard
    ↓
[Broadcast Real-time]:
    IF (Critical action):
        └── WebSocket to admin dashboard
            └── Show live notification
    ↓
[Archive if Old]:
    IF (age > retention_period):
        ├── Move to cold storage (S3 Glacier)
        ├── Update archived flag
        └── Keep reference in database
    ↓
[END]
```

### 6.2 Audit Log Structure

```json
{
  "id": "log-abc123",
  "action": "TICKET_SOLD",
  "module": "TICKET",
  "entityType": "Ticket",
  "entityId": "ticket-456",
  
  "userId": "user-789",
  "username": "operator.one",
  "userRole": "OPERATOR",
  
  "oldValues": null,
  "newValues": {
    "ticketType": "VIP",
    "quantity": 5,
    "totalAmount": 500000,
    "paymentMethod": "CASH"
  },
  "changes": null,
  
  "ipAddress": "192.168.1.100",
  "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)...",
  "requestMethod": "POST",
  "requestPath": "/api/v1/tickets",
  "responseStatus": 201,
  
  "geolocation": {
    "country": "Uzbekistan",
    "city": "Tashkent",
    "coordinates": { "lat": 41.2995, "lon": 69.2401 }
  },
  
  "metadata": {
    "sessionId": "sess-xyz789",
    "deviceType": "Desktop",
    "browser": "Chrome 120"
  },
  
  "severity": "INFO",
  "riskScore": 10,
  "threatDetected": false,
  
  "gdprRelevant": false,
  "piiAccessed": false,
  "sensitiveData": false,
  
  "duration": 145,
  "timestamp": "2025-01-16T09:15:23Z",
  "retentionUntil": "2026-01-16T00:00:00Z",
  
  "archived": false,
  "archivedAt": null
}
```

### 6.3 Audit Events Classification

```yaml
Authentication Events:
  - USER_LOGIN: User successfully logged in
  - USER_LOGOUT: User logged out
  - FAILED_LOGIN_ATTEMPT: Failed login attempt
  - PASSWORD_CHANGE: User changed password
  - PASSWORD_RESET: Password reset requested
  - MFA_ENABLED: Two-factor auth enabled
  - MFA_DISABLED: Two-factor auth disabled

User Management:
  - USER_CREATE: New user created
  - USER_UPDATE: User data updated
  - USER_DELETE: User deleted
  - ROLE_CHANGE: User role changed
  - PERMISSION_GRANT: Permission granted
  - PERMISSION_REVOKE: Permission revoked

Ticket Operations:
  - TICKET_SOLD: Ticket sold
  - TICKET_REFUND: Ticket refunded
  - TICKET_CANCEL: Ticket cancelled
  - TICKET_VOID: Ticket voided
  - BULK_TICKET_SALE: Multiple tickets sold

Financial Operations:
  - PAYMENT_RECEIVED: Payment received
  - REFUND_ISSUED: Refund processed
  - CASH_DRAWER_OPEN: Cash drawer opened
  - SHIFT_STARTED: Cashier shift started
  - SHIFT_ENDED: Cashier shift ended
  - DAILY_REPORT: Daily report generated

Security Events:
  - SECURITY_THREAT: Security threat detected
  - ACCOUNT_LOCKED: Account locked
  - ACCOUNT_UNLOCKED: Account unlocked
  - SESSION_TERMINATED: Session terminated
  - IP_BLOCKED: IP address blocked
  - SUSPICIOUS_ACTIVITY: Suspicious activity detected

System Events:
  - SYSTEM_CONFIG_CHANGE: System configuration changed
  - BACKUP_CREATED: Backup created
  - BACKUP_RESTORED: Backup restored
  - SERVICE_STARTED: Service started
  - SERVICE_STOPPED: Service stopped
  - DATABASE_MIGRATION: Database migration executed

Data Access:
  - DATA_EXPORT: Data exported
  - REPORT_GENERATED: Report generated
  - BULK_DATA_ACCESS: Bulk data accessed
  - PII_ACCESSED: Personal data accessed
  - SENSITIVE_DATA_VIEW: Sensitive data viewed
```

---

## 7. API SPECIFICATIONS

### 7.1 Get Security Dashboard

#### **GET** `/api/v1/security/dashboard`

**Description:** Real-time xavfsizlik monitoring dashboard

**Headers:**
```http
Authorization: Bearer {accessToken}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "overview": {
      "totalThreats": 45,
      "activeThreats": 3,
      "blockedAttempts": 127,
      "activeSessions": 342,
      "suspiciousActivity": 12
    },
    "recentThreats": [
      {
        "id": "threat-001",
        "type": "BRUTE_FORCE",
        "riskScore": 85,
        "userId": "user-123",
        "ipAddress": "192.168.1.100",
        "detectedAt": "2025-01-16T10:30:00Z",
        "status": "BLOCKED",
        "actions": ["AUTO_BLOCKED", "ADMIN_ALERTED"]
      }
    ],
    "metrics": {
      "last24Hours": {
        "loginAttempts": 1247,
        "failedLogins": 89,
        "successfulLogins": 1158,
        "blockedAttempts": 45
      },
      "riskDistribution": {
        "low": 1089,
        "medium": 112,
        "high": 34,
        "critical": 12
      }
    }
  },
  "timestamp": "2025-01-16T10:35:00Z"
}
```

---

### 7.2 Get Audit Logs

#### **GET** `/api/v1/audit/logs`

**Query Parameters:**
```typescript
interface AuditQueryDto {
  userId?: string;
  action?: string;
  module?: string;
  entityType?: string;
  dateFrom?: string; // ISO 8601
  dateTo?: string;
  ipAddress?: string;
  severity?: 'INFO' | 'WARNING' | 'ERROR' | 'CRITICAL';
  page?: number;
  limit?: number;
  sortBy?: 'timestamp' | 'severity';
  sortOrder?: 'ASC' | 'DESC';
}
```

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "logs": [
      {
        "id": "log-001",
        "action": "USER_LOGIN",
        "module": "AUTH",
        "userId": "user-123",
        "username": "aziz.rahimov",
        "ipAddress": "192.168.1.50",
        "severity": "INFO",
        "timestamp": "2025-01-16T09:00:00Z"
      }
    ],
    "pagination": {
      "total": 15847,
      "page": 1,
      "limit": 50,
      "totalPages": 317
    },
    "summary": {
      "info": 14523,
      "warning": 892,
      "error": 287,
      "critical": 145
    }
  },
  "timestamp": "2025-01-16T10:40:00Z"
}
```

---

### 7.3 Get User Sessions

#### **GET** `/api/v1/security/sessions/:userId`

**Success Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "userId": "user-123",
    "activeSessions": [
      {
        "id": "session-abc123",
        "deviceType": "Desktop",
        "browser": "Chrome 120",
        "ipAddress": "192.168.1.50",
        "location": {
          "city": "Tashkent",
          "country": "Uzbekistan"
        },
        "createdAt": "2025-01-16T09:00:00Z",
        "lastActivity": "2025-01-16T10:35:00Z",
        "expiresAt": "2025-01-17T09:00:00Z",
        "isCurrent": true
      }
    ],
    "sessionStats": {
      "total": 2,
      "desktop": 1,
      "mobile": 1
    }
  }
}
```

---

### 7.4 Terminate Session

#### **DELETE** `/api/v1/security/sessions/:sessionId`

**Success Response (200 OK):**
```json
{
  "status": "success",
  "message": "Sessiya muvaffaqiyatli tugatildi",
  "data": {
    "sessionId": "session-def456",
    "terminatedAt": "2025-01-16T10:45:00Z",
    "reason": "USER_REQUESTED"
  }
}
```

---

## 8. DATABASE SCHEMA

### 8.1 Audit Logs Table

```prisma
model AuditLog {
  id              String      @id @default(uuid())
  
  // Action Details
  action          String      @db.VarChar(100)
  module          String      @db.VarChar(50)
  
  // Entity Information
  entityType      String?     @db.VarChar(50)
  entityId        String?     @db.VarChar(100)
  
  // User Information
  userId          String?
  username        String?     @db.VarChar(100)
  userRole        String?     @db.VarChar(50)
  
  // Data Changes
  oldValues       Json?
  newValues       Json?
  changes         Json?
  
  // Request Context
  ipAddress       String      @db.VarChar(45)
  userAgent       String?     @db.Text
  requestMethod   String?     @db.VarChar(10)
  requestPath     String?     @db.VarChar(255)
  responseStatus  Int?
  
  // Location
  geolocation     Json?
  
  // Metadata
  metadata        Json?
  tags            String[]
  
  // Security
  severity        AuditSeverity @default(INFO)
  riskScore       Int?        @default(0)
  threatDetected  Boolean     @default(false)
  
  // Compliance
  gdprRelevant    Boolean     @default(false)
  piiAccessed     Boolean     @default(false)
  sensitiveData   Boolean     @default(false)
  
  // Timing
  duration        Int?
  timestamp       DateTime    @default(now())
  
  // Archival
  archived        Boolean     @default(false)
  archivedAt      DateTime?
  retentionUntil  DateTime
  
  @@index([userId])
  @@index([action])
  @@index([module])
  @@index([timestamp])
  @@index([severity])
  @@map("audit_logs")
}

enum AuditSeverity {
  INFO
  WARNING
  ERROR
  CRITICAL
}
```

### 8.2 Security Events Table

```prisma
model SecurityEvent {
  id              String      @id @default(uuid())
  
  // Event Classification
  eventType       SecurityEventType
  category        String      @db.VarChar(50)
  
  // Threat Information
  threatLevel     ThreatLevel
  riskScore       Int
  confidence      Float
  
  // Target Information
  userId          String?
  ipAddress       String      @db.VarChar(45)
  targetResource  String?     @db.VarChar(255)
  
  // Detection
  detectionMethod String      @db.VarChar(100)
  detectedBy      String?
  detectedAt      DateTime    @default(now())
  
  // Pattern Details
  patterns        Json
  indicators      Json
  
  // Response
  status          EventStatus @default(DETECTED)
  autoBlocked     Boolean     @default(false)
  requiresReview  Boolean     @default(false)
  
  // Actions Taken
  actionsTaken    Json[]
  blockedUntil    DateTime?
  
  // Investigation
  assignedTo      String?
  investigatedAt  DateTime?
  investigationNotes String?  @db.Text
  falsePositive   Boolean     @default(false)
  
  // Resolution
  resolvedAt      DateTime?
  resolvedBy      String?
  resolution      String?     @db.Text
  
  @@index([userId])
  @@index([eventType])
  @@index([threatLevel])
  @@index([status])
  @@map("security_events")
}

enum SecurityEventType {
  BRUTE_FORCE_ATTEMPT
  UNUSUAL_LOGIN_TIME
  UNUSUAL_LOGIN_LOCATION
  EXCESSIVE_API_CALLS
  PRIVILEGE_ESCALATION_ATTEMPT
  UNAUTHORIZED_ACCESS_ATTEMPT
  SESSION_HIJACKING_ATTEMPT
}

enum ThreatLevel {
  LOW
  MEDIUM
  HIGH
  CRITICAL
}

enum EventStatus {
  DETECTED
  UNDER_REVIEW
  INVESTIGATING
  MITIGATED
  RESOLVED
  FALSE_POSITIVE
}
```

### 8.3 Sessions Table

```prisma
model Session {
  id              String      @id @default(uuid())
  
  userId          String
  
  // Session Token
  token           String      @unique @db.VarChar(500)
  refreshToken    String?     @unique @db.VarChar(500)
  
  // Device Information
  deviceId        String?     @db.VarChar(100)
  deviceType      String?     @db.VarChar(50)
  deviceName      String?     @db.VarChar(100)
  browser         String?     @db.VarChar(100)
  browserVersion  String?     @db.VarChar(50)
  os              String?     @db.VarChar(100)
  osVersion       String?     @db.VarChar(50)
  
  // Network
  ipAddress       String      @db.VarChar(45)
  ipAddressHistory String[]
  userAgent       String?     @db.Text
  
  // Location
  geolocation     Json?
  locationHistory Json[]
  
  // Security
  isSecure        Boolean     @default(true)
  isTrusted       Boolean     @default(false)
  riskScore       Int         @default(0)
  mfaVerified     Boolean     @default(false)
  
  // Session Lifecycle
  createdAt       DateTime    @default(now())
  lastActivityAt  DateTime    @default(now())
  expiresAt       DateTime
  endedAt         DateTime?
  
  // Activity Tracking
  idleMinutes     Int         @default(0)
  totalRequests   Int         @default(0)
  failedRequests  Int         @default(0)
  
  // Status
  isActive        Boolean     @default(true)
  terminationReason String?   @db.VarChar(100)
  
  @@index([userId])
  @@index([token])
  @@index([isActive])
  @@map("sessions")
}
```

### 8.4 User Risk Profile Table

```prisma
model UserRiskProfile {
  id              String      @id @default(uuid())
  
  userId          String      @unique
  
  // Current Risk Assessment
  currentRiskScore Int        @default(0)
  riskLevel       RiskLevel   @default(LOW)
  
  // Risk Factors
  failedLoginCount Int        @default(0)
  unusualLocationCount Int    @default(0)
  unusualTimeCount Int        @default(0)
  excessiveActivityCount Int  @default(0)
  securityEventCount Int      @default(0)
  
  // Behavioral Analysis
  loginPatterns   Json?
  accessPatterns  Json?
  locationPatterns Json?
  devicePatterns  Json?
  
  // Historical Data
  peakRiskScore   Int         @default(0)
  peakRiskDate    DateTime?
  averageRiskScore Float      @default(0)
  riskTrend       String?     @db.VarChar(20)
  
  // Time Windows
  last24hRiskScore Int?
  last7dRiskScore Int?
  last30dRiskScore Int?
  
  // Recommendations
  recommendations String[]
  
  // Timestamps
  lastAssessment  DateTime    @default(now())
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
  
  @@index([userId])
  @@index([riskLevel])
  @@map("user_risk_profiles")
}

enum RiskLevel {
  LOW
  MEDIUM
  HIGH
  CRITICAL
}
```

---

## 9. IMPLEMENTATION

### 9.1 Threat Detection Service

```typescript
// threat-detection.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class ThreatDetectionService {
  private readonly logger = new Logger(ThreatDetectionService.name);

  constructor(private prisma: PrismaService) {}

  /**
   * Analyze incoming request for threats
   */
  async analyzeRequest(context: RequestContext): Promise<ThreatAnalysis> {
    const startTime = Date.now();

    // Run parallel threat checks
    const [
      bruteForceCheck,
      unusualTimeCheck,
      unusualLocationCheck,
      excessiveActivityCheck,
      privilegeAbuseCheck,
    ] = await Promise.all([
      this.checkBruteForce(context),
      this.checkUnusualTime(context),
      this.checkUnusualLocation(context),
      this.checkExcessiveActivity(context),
      this.checkPrivilegeAbuse(context),
    ]);

    // Collect all threats
    const threats: Threat[] = [
      bruteForceCheck,
      unusualTimeCheck,
      unusualLocationCheck,
      excessiveActivityCheck,
      privilegeAbuseCheck,
    ].filter(t => t.detected);

    // Calculate overall risk score
    const riskScore = this.calculateCompositeScore(threats);

    // Determine risk level
    const riskLevel = this.getRiskLevel(riskScore);

    // Create analysis result
    const analysis: ThreatAnalysis = {
      riskScore,
      riskLevel,
      threats,
      detectionTime: Date.now() - startTime,
      timestamp: new Date(),
    };

    // Take action based on risk level
    await this.handleThreatResponse(context, analysis);

    return analysis;
  }

  /**
   * Check for brute force attacks
   */
  private async checkBruteForce(context: RequestContext): Promise<Threat> {
    const { ipAddress, action } = context;

    if (action !== 'LOGIN_ATTEMPT') {
      return { detected: false, type: 'BRUTE_FORCE' };
    }

    // Check failed login attempts in last 15 minutes
    const recentFailures = await this.prisma.auditLog.count({
      where: {
        action: 'FAILED_LOGIN_ATTEMPT',
        ipAddress,
        timestamp: {
          gte: new Date(Date.now() - 15 * 60 * 1000),
        },
      },
    });

    const CRITICAL_THRESHOLD = 5;
    const WARNING_THRESHOLD = 3;

    if (recentFailures >= CRITICAL_THRESHOLD) {
      return {
        detected: true,
        type: 'BRUTE_FORCE',
        severity: 'CRITICAL',
        score: 95,
        details: { failedAttempts: recentFailures },
        recommendation: 'BLOCK_IP',
      };
    }

    if (recentFailures >= WARNING_THRESHOLD) {
      return {
        detected: true,
        type: 'BRUTE_FORCE',
        severity: 'HIGH',
        score: 75,
        details: { failedAttempts: recentFailures },
        recommendation: 'REQUIRE_MFA',
      };
    }

    return { detected: false, type: 'BRUTE_FORCE' };
  }

  /**
   * Calculate composite risk score
   */
  private calculateCompositeScore(threats: Threat[]): number {
    if (threats.length === 0) return 0;

    const weights = {
      BRUTE_FORCE: 0.4,
      UNUSUAL_LOCATION: 0.3,
      UNUSUAL_TIME: 0.15,
      EXCESSIVE_ACTIVITY: 0.1,
      PRIVILEGE_ABUSE: 0.05,
    };

    let score = 0;
    threats.forEach(threat => {
      const weight = weights[threat.type] || 0.1;
      score += (threat.score || 0) * weight;
    });

    return Math.min(100, Math.round(score));
  }

  /**
   * Determine risk level from score
   */
  private getRiskLevel(score: number): RiskLevel {
    if (score >= 91) return 'CRITICAL';
    if (score >= 71) return 'HIGH';
    if (score >= 31) return 'MEDIUM';
    return 'LOW';
  }

  /**
   * Handle threat response
   */
  private async handleThreatResponse(
    context: RequestContext,
    analysis: ThreatAnalysis,
  ): Promise<void> {
    // Create security event
    await this.prisma.securityEvent.create({
      data: {
        eventType: analysis.threats[0]?.type || 'UNKNOWN',
        category: 'ACCESS',
        threatLevel: analysis.riskLevel,
        riskScore: analysis.riskScore,
        userId: context.userId,
        ipAddress: context.ipAddress,
        detectionMethod: 'RULE_BASED',
        status: 'DETECTED',
        patterns: analysis.threats,
      },
    });

    // Take action based on level
    switch (analysis.riskLevel) {
      case 'CRITICAL':
        await this.blockUser(context);
        break;
      case 'HIGH':
        await this.alertAdmin(context);
        break;
      case 'MEDIUM':
        await this.requireMFA(context);
        break;
    }
  }
}

// Types
interface RequestContext {
  userId?: string;
  ipAddress: string;
  action: string;
  timestamp: Date;
}

interface Threat {
  detected: boolean;
  type: string;
  severity?: string;
  score?: number;
  details?: any;
  recommendation?: string;
}

interface ThreatAnalysis {
  riskScore: number;
  riskLevel: string;
  threats: Threat[];
  detectionTime: number;
  timestamp: Date;
}
```

### 9.2 Session Manager Service

```typescript
// session-manager.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { Redis } from 'ioredis';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class SessionManagerService {
  private readonly logger = new Logger(SessionManagerService.name);
  private readonly IDLE_WARNING_MINUTES = 15;
  private readonly IDLE_LOGOUT_MINUTES = 20;

  constructor(
    private prisma: PrismaService,
    private redis: Redis,
    private jwtService: JwtService,
  ) {
    this.startSessionMonitor();
  }

  /**
   * Create new session
   */
  async createSession(createDto: CreateSessionDto): Promise<SessionData> {
    const { userId, deviceInfo, ipAddress } = createDto;

    // Generate tokens
    const sessionId = this.generateSessionId();
    const accessToken = await this.jwtService.signAsync(
      { userId, sessionId },
      { expiresIn: '15m' },
    );
    const refreshToken = await this.jwtService.signAsync(
      { userId, sessionId },
      { expiresIn: '7d' },
    );

    const expiresAt = new Date(Date.now() + 24 * 60 * 60 * 1000);

    // Create in database
    const session = await this.prisma.session.create({
      data: {
        userId,
        token: accessToken,
        refreshToken,
        deviceType: deviceInfo.deviceType,
        browser: deviceInfo.browser,
        ipAddress,
        expiresAt,
        isActive: true,
      },
    });

    // Cache in Redis
    await this.redis.setex(
      `session:${session.id}`,
      24 * 60 * 60,
      JSON.stringify({
        sessionId: session.id,
        userId,
        lastActivity: new Date(),
        idleMinutes: 0,
      }),
    );

    return {
      sessionId: session.id,
      accessToken,
      refreshToken,
      expiresAt,
    };
  }

  /**
   * Validate session
   */
  async validateSession(token: string): Promise<boolean> {
    try {
      const payload = await this.jwtService.verifyAsync(token);
      const { sessionId } = payload;

      const cached = await this.redis.get(`session:${sessionId}`);
      if (!cached) return false;

      // Update activity
      const session = JSON.parse(cached);
      session.lastActivity = new Date();
      session.idleMinutes = 0;
      await this.redis.setex(
        `session:${sessionId}`,
        24 * 60 * 60,
        JSON.stringify(session),
      );

      return true;
    } catch {
      return false;
    }
  }

  /**
   * Destroy session
   */
  async destroySession(sessionId: string): Promise<void> {
    await this.redis.del(`session:${sessionId}`);
    await this.prisma.session.update({
      where: { id: sessionId },
      data: {
        isActive: false,
        endedAt: new Date(),
      },
    });
  }

  /**
   * Monitor sessions for idle timeout
   */
  private startSessionMonitor(): void {
    setInterval(async () => {
      const keys = await this.redis.keys('session:*');

      for (const key of keys) {
        const data = await this.redis.get(key);
        if (!data) continue;

        const session = JSON.parse(data);
        const lastActivity = new Date(session.lastActivity);
        const idleMinutes = Math.floor(
          (Date.now() - lastActivity.getTime()) / 60000,
        );

        if (idleMinutes >= this.IDLE_LOGOUT_MINUTES) {
          await this.destroySession(session.sessionId);
          this.logger.log(`Session ${session.sessionId} expired (idle)`);
        }
      }
    }, 60 * 1000); // Every minute
  }

  private generateSessionId(): string {
    return `sess_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

### 9.3 Audit Logger Service

```typescript
// audit-logger.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class AuditLoggerService {
  private readonly logger = new Logger(AuditLoggerService.name);

  constructor(private prisma: PrismaService) {}

  /**
   * Log audit entry
   */
  async log(entry: AuditLogEntry): Promise<void> {
    try {
      // Classify sensitivity
      const sensitivity = this.classifySensitivity(entry);

      // Calculate retention date
      const retentionUntil = this.calculateRetentionDate(sensitivity);

      // Save to database
      await this.prisma.auditLog.create({
        data: {
          action: entry.action,
          module: entry.module,
          entityType: entry.entityType,
          entityId: entry.entityId,
          userId: entry.userId,
          username: entry.username,
          oldValues: entry.oldValues,
          newValues: entry.newValues,
          ipAddress: entry.ipAddress,
          userAgent: entry.userAgent,
          severity: entry.severity || 'INFO',
          riskScore: entry.riskScore || 0,
          gdprRelevant: this.isGDPRRelevant(entry),
          piiAccessed: this.containsPII(entry),
          retentionUntil,
          timestamp: new Date(),
        },
      });
    } catch (error) {
      this.logger.error(`Audit logging failed: ${error.message}`);
    }
  }

  private classifySensitivity(entry: AuditLogEntry): string {
    const sensitiveActions = [
      'PASSWORD_CHANGE',
      'PAYMENT_PROCESSED',
    ];
    
    if (sensitiveActions.includes(entry.action)) {
      return 'CONFIDENTIAL';
    }
    
    return 'PUBLIC';
  }

  private calculateRetentionDate(sensitivity: string): Date {
    const years = sensitivity === 'CONFIDENTIAL' ? 7 : 1;
    const date = new Date();
    date.setFullYear(date.getFullYear() + years);
    return date;
  }

  private isGDPRRelevant(entry: AuditLogEntry): boolean {
    const gdprActions = [
      'USER_CREATE',
      'USER_UPDATE',
      'USER_DELETE',
    ];
    return gdprActions.includes(entry.action);
  }

  private containsPII(entry: AuditLogEntry): boolean {
    const piiFields = ['email', 'phone', 'passport'];
    const values = { ...entry.oldValues, ...entry.newValues };
    return Object.keys(values).some(key => piiFields.includes(key));
  }
}

interface AuditLogEntry {
  action: string;
  module: string;
  entityType?: string;
  entityId?: string;
  userId?: string;
  username?: string;
  oldValues?: any;
  newValues?: any;
  ipAddress: string;
  userAgent?: string;
  severity?: string;
  riskScore?: number;
}
```

---

## 10. DEPLOYMENT

### 10.1 Environment Variables

```bash
# .env.security

# JWT Configuration
JWT_SECRET=your-super-secret-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-secret-key
JWT_ACCESS_TOKEN_EXPIRY=15m
JWT_REFRESH_TOKEN_EXPIRY=7d

# Session Configuration
SESSION_MAX_DURATION=86400
SESSION_IDLE_TIMEOUT=1200
SESSION_IDLE_WARNING=900
MAX_CONCURRENT_SESSIONS=3

# Threat Detection
BRUTE_FORCE_THRESHOLD_CRITICAL=5
BRUTE_FORCE_THRESHOLD_WARNING=3
BRUTE_FORCE_TIME_WINDOW=900

# Audit Logging
AUDIT_LOG_RETENTION_PUBLIC=1
AUDIT_LOG_RETENTION_CONFIDENTIAL=7
AUDIT_LOG_RETENTION_RESTRICTED=10

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# Elasticsearch
ELASTICSEARCH_NODE=http://localhost:9200
ELASTICSEARCH_INDEX=audit-logs

# Alerting
ALERT_EMAIL_ENABLED=true
CRITICAL_ALERT_RECIPIENTS=admin@company.uz,security@company.uz
```

### 10.2 Docker Compose

```yaml
version: '3.8'

services:
  security-api:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://user:password@postgres:5432/smartentry
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis
      - elasticsearch

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: smartentry
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data

volumes:
  postgres-data:
  redis-data:
  elasticsearch-data:
```

---

## XULOSA

Ushbu RFC SmartEntry Pro uchun to'liq xavfsizlik va audit tizimini ta'minlaydi:

✅ **Real-time threat detection** - 1 soniyada xavflarni aniqlash  
✅ **Session management** - Xavfsiz sessiya boshqaruvi  
✅ **Complete audit trail** - 100% harakatlar yozuvi  
✅ **Risk-based control** - Dinamik xavfsizlik nazorati  
✅ **GDPR compliance** - Qonunchilikka muvofiqlik  
✅ **Automated response** - Avtomatik javob berish  

---
