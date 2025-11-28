## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [TECHNICAL STACK](#2-technical-stack)
3. [EMPLOYEE MANAGEMENT FLOW](#3-employee-management-flow)
4. [API SPECIFICATIONS](#4-api-specifications)
5. [DATABASE SCHEMA](#5-database-schema)
6. [FACEID INTEGRATION](#6-faceid-integration)
7. [ATTENDANCE TRACKING](#7-attendance-tracking)
8. [LEAVE MANAGEMENT](#8-leave-management)
9. [SECURITY REQUIREMENTS](#9-security-requirements)
10. [ERROR HANDLING](#10-error-handling)
11. [IMPLEMENTATION DETAILS](#11-implementation-details)
12. [TESTING STRATEGY](#12-testing-strategy)
13. [DEPLOYMENT](#13-deployment)

---

## 1. OVERVIEW

### 1.1 Purpose

SmartEntry Pro tizimida xodimlarni boshqarish, FaceID orqali kirish-chiqish nazorati, davomat tracking va HR operatsiyalarini avtomatlashtirish.

### 1.2 Scope

- **Employee Management**: Xodimlar ro'yxati, profil ma'lumotlari
- **FaceID Registration**: Yuz tanish tizimiga ro'yxatdan o'tkazish
- **Attendance Tracking**: Kirish-chiqish, ish soatlari hisoblash
- **Leave Management**: Ta'til, kasallik, ruxsatlar boshqaruvi
- **Shift Management**: Smena rejalari va nazorati
- **Payroll Integration**: Maosh hisoblash uchun ma'lumotlar
- **Performance Tracking**: Kechikishlar, overtimlar
- **Department Management**: Bo'limlar va ularning boshqaruvi
- **Reports**: HR hisobotlari va analytics

### 1.3 Goals

- ✅ FaceID orqali 1-2 soniyada kirish
- ✅ Real-time davomat monitoring
- ✅ Avtomatik kechikish aniqlash
- ✅ Overtime hisoblash
- ✅ Ta'til so'rovlarini boshqarish
- ✅ Maosh hisoblash uchun to'liq ma'lumotlar
- ✅ Mobile app integration
- ✅ Self-service portal

### 1.4 Employee Categories

```yaml
Employee Types:
  Full-Time:
    - Regular working hours: 9:00 - 18:00
    - Break time: 1 hour
    - Weekly days: 5 days
    - Monthly salary

  Part-Time:
    - Flexible hours
    - Hourly rate
    - No fixed schedule

  Contract:
    - Fixed-term contract
    - Project-based
    - Specific deliverables

  Intern:
    - Limited duration
    - Training period
    - Supervised work

Work Schedules:
  Day Shift:
    - Start: 08:00 - 09:00
    - End: 17:00 - 18:00

  Night Shift:
    - Start: 20:00 - 22:00
    - End: 05:00 - 07:00

  Rotating:
    - Weekly rotation
    - Day/Night alternation

  Flexible:
    - Core hours: 10:00 - 16:00
    - Flexible start/end

Access Levels:
  - Level 1: Basic - Main entrance only
  - Level 2: Extended - All public areas
  - Level 3: Restricted - Restricted zones
  - Level 4: Full - All areas including secure zones
```

---

## 2. TECHNICAL STACK

```yaml
Backend: NestJS 10.x + TypeScript 5.x
Database: PostgreSQL 16.x
Cache: Redis 7.x
FaceID:
  - OpenCV 4.x
  - face-api.js
  - InsightFace Python API
Face Recognition:
  - DeepFace library
  - MTCNN for detection
  - FaceNet for embedding
Storage: AWS S3 (face images)
Queue: Bull Queue (attendance processing)
Real-time: Socket.io
Mobile: React Native (employee app)
Biometrics: WebAuthn API
Notifications: FCM (Firebase Cloud Messaging)
Calendar: Google Calendar API integration
```

**System Architecture:**

```
┌─────────────────────────────────────┐
│        Frontend Applications        │
│  - Admin Dashboard (React)          │
│  - Employee Portal (React)          │
│  - Mobile App (React Native)        │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│         NestJS API Layer            │
│  - Employee Service                 │
│  - Attendance Service               │
│  - Leave Service                    │
│  - FaceID Service                   │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│      Business Logic Layer           │
│  - Shift Calculator                 │
│  - Payroll Calculator               │
│  - Leave Approval Workflow          │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│      Data & Integration Layer       │
│  - PostgreSQL (employee data)       │
│  - Redis (cache, sessions)          │
│  - FaceID Engine (Python service)   │
│  - S3 (face images, documents)      │
└─────────────────────────────────────┘
```

---

## 3. EMPLOYEE MANAGEMENT FLOW

### 3.1 System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Applications"
        ADMIN[Admin Dashboard]
        EMPLOYEE[Employee Portal]
        MOBILE[Mobile App]
    end

    subgraph "API Gateway"
        API[NestJS API]
        AUTH[Auth Service]
        WS[WebSocket Server]
    end

    subgraph "Core Services"
        EMPLOYEE_SVC[Employee Service]
        ATTENDANCE_SVC[Attendance Service]
        LEAVE_SVC[Leave Service]
        FACEID_SVC[FaceID Service]
        SHIFT_SVC[Shift Service]
    end

    subgraph "Processing"
        CALCULATOR[Payroll Calculator]
        WORKFLOW[Approval Workflow]
        ANALYZER[Analytics Engine]
    end

    subgraph "External Systems"
        FACEID_ENGINE[FaceID Recognition<br/>Python API]
        TURNSTILE[Turnstile System]
        PAYROLL[Payroll System]
    end

    subgraph "Data Storage"
        POSTGRES[(PostgreSQL)]
        REDIS[(Redis)]
        S3[AWS S3<br/>Face Images]
    end

    ADMIN --> API
    EMPLOYEE --> API
    MOBILE --> API

    API --> AUTH
    API --> EMPLOYEE_SVC
    API --> ATTENDANCE_SVC
    API --> LEAVE_SVC
    API --> FACEID_SVC

    EMPLOYEE_SVC --> POSTGRES
    ATTENDANCE_SVC --> POSTGRES
    LEAVE_SVC --> WORKFLOW

    FACEID_SVC --> FACEID_ENGINE
    FACEID_SVC --> S3

    ATTENDANCE_SVC --> TURNSTILE
    ATTENDANCE_SVC --> CALCULATOR

    WORKFLOW --> POSTGRES
    CALCULATOR --> PAYROLL

    ATTENDANCE_SVC --> WS
    WS --> MOBILE
```

### 3.2 Employee Registration Flow

```mermaid
sequenceDiagram
    participant HR as HR Admin
    participant API as HR API
    participant DB as Database
    participant FaceID as FaceID Engine
    participant Storage as S3 Storage
    participant Turnstile as Turnstile System
    participant Email as Email Service

    HR->>API: POST /employees (create)
    API->>API: Validate employee data

    API->>DB: Check duplicate (email, phone)
    DB-->>API: No duplicates

    API->>DB: INSERT INTO Employee
    DB-->>API: Employee ID

    API->>API: Generate employee code
    API->>API: Create user account

    API->>DB: INSERT INTO User (linked to employee)
    DB-->>API: User created

    Note over HR,API: FaceID Registration
    HR->>API: Upload face photos (5 images)
    API->>FaceID: Process and extract features
    FaceID->>FaceID: Detect faces
    FaceID->>FaceID: Generate embeddings
    FaceID-->>API: Face embeddings

    API->>Storage: Save face images
    Storage-->>API: Image URLs

    API->>DB: Save FaceID data
    DB-->>API: FaceID registered

    Note over API,Turnstile: Grant Access
    API->>Turnstile: Register employee face
    Turnstile-->>API: Access granted

    API->>Email: Send welcome email
    Email->>Email: Login credentials
    Email->>Email: Employee handbook
    Email-->>API: Email sent

    API-->>HR: Employee created successfully
```

### 3.3 Daily Attendance Flow

```mermaid
flowchart TD
    START([Xodim kameraga qaradi]) --> DETECT[Face Detection]
    DETECT --> CAPTURE[Capture Face Image]

    CAPTURE --> PREPROCESS[Image Preprocessing]
    PREPROCESS --> EXTRACT[Extract Face Embeddings]

    EXTRACT --> SEARCH[Search in Database]
    SEARCH --> MATCH{Match Found?}

    MATCH -->|Yes| CONFIDENCE{Confidence > 95%?}
    MATCH -->|No| UNKNOWN[Unknown Person]

    CONFIDENCE -->|Yes| IDENTIFY[Identify Employee]
    CONFIDENCE -->|No| LOW_CONF[Low Confidence]

    IDENTIFY --> CHECK_STATUS{Check Employment Status}
    CHECK_STATUS -->|Active| CHECK_SCHEDULE{Check Schedule}
    CHECK_STATUS -->|Inactive| DENIED[Access Denied]

    CHECK_SCHEDULE -->|On Schedule| CHECK_ACTION{Check Action Type}
    CHECK_SCHEDULE -->|Off Schedule| WARNING[Off-Schedule Warning]

    CHECK_ACTION -->|Check-In| CHECKIN[Record Check-In]
    CHECK_ACTION -->|Check-Out| CHECKOUT[Record Check-Out]

    CHECKIN --> CALC_LATE{Calculate Late?}
    CALC_LATE -->|Yes| MARK_LATE[Mark as Late]
    CALC_LATE -->|No| NORMAL[Normal Entry]

    MARK_LATE --> OPEN_GATE
    NORMAL --> OPEN_GATE[Open Turnstile]
    CHECKOUT --> CALC_HOURS[Calculate Work Hours]

    CALC_HOURS --> OVERTIME{Overtime?}
    OVERTIME -->|Yes| RECORD_OT[Record Overtime]
    OVERTIME -->|No| RECORD_NORMAL[Record Normal Hours]

    RECORD_OT --> OPEN_GATE
    RECORD_NORMAL --> OPEN_GATE

    OPEN_GATE --> GREET[Display Greeting]
    GREET --> NOTIFY[Send Notification]
    NOTIFY --> UPDATE_DB[Update Database]
    UPDATE_DB --> BROADCAST[Broadcast Real-time]
    BROADCAST --> END([End])

    UNKNOWN --> ALERT_SEC[Alert Security]
    LOW_CONF --> RETRY[Request Retry]
    DENIED --> LOG_ATTEMPT[Log Denied Attempt]
    WARNING --> ALERT_HR[Notify HR]

    ALERT_SEC --> END
    RETRY --> DETECT
    LOG_ATTEMPT --> END
    ALERT_HR --> OPEN_GATE
```

### 3.4 Step-by-Step FaceID Entry Flow

```
[XODIM KAMERAGA QARADI]
    ↓
[1. FACE DETECTION] (200-300ms)
├─ Camera captures frame (720p/1080p)
├─ MTCNN face detector:
│  ├─ Detect face bounding box
│  ├─ Extract facial landmarks (eyes, nose, mouth)
│  └─ Validate face quality (brightness, angle, blur)
│
├─ Quality checks:
│  ├─ Face size: > 80x80 pixels
│  ├─ Face angle: < 30 degrees
│  ├─ Brightness: 40-200 (0-255 scale)
│  ├─ Blur detection: Laplacian variance > 100
│  └─ Eye detection: Both eyes visible
│
└─ If quality insufficient → Request retry

    ↓
[2. IMAGE PREPROCESSING] (50-100ms)
├─ Crop face region (with margin)
├─ Resize to 160x160 pixels
├─ Normalize pixel values (0-1 range)
├─ Histogram equalization (lighting correction)
└─ Convert to RGB format

    ↓
[3. FEATURE EXTRACTION] (100-200ms)
├─ FaceNet model inference:
│  ├─ Input: 160x160x3 image
│  ├─ CNN layers processing
│  └─ Output: 128-dimensional embedding vector
│
├─ Embedding properties:
│  ├─ Unique face signature
│  ├─ Invariant to pose, lighting
│  └─ Comparable via Euclidean distance
│
└─ Normalize embedding (L2 norm = 1)

    ↓
[4. DATABASE SEARCH] (50-100ms)
├─ Query all active employees:
│  SELECT id, face_embeddings
│  FROM Employee
│  WHERE status = 'ACTIVE'
│    AND face_registered = true
│
├─ Calculate distances:
│  FOR EACH employee:
│    distance = euclidean_distance(
│      captured_embedding,
│      employee_embedding
│    )
│
├─ Find best match:
│  min_distance = MIN(all_distances)
│  matched_employee = employee with min_distance
│
└─ Threshold check: distance < 0.6

    ↓
[5. CONFIDENCE ANALYSIS]
├─ Calculate confidence score:
│  confidence = (1 - distance) * 100
│  Example: distance=0.4 → confidence=60%
│
├─ Confidence levels:
│  ├─ > 95%: High confidence ✓
│  ├─ 90-95%: Medium confidence ⚠️
│  ├─ 85-90%: Low confidence (retry)
│  └─ < 85%: No match ✗
│
└─ Decision:
   IF confidence > 95%:
     → Proceed to identification
   ELSE:
     → Request retry or manual verification

    ↓
[6. EMPLOYEE IDENTIFICATION] (Confidence > 95%)
├─ Load employee details:
│  SELECT e.*, u.*, d.name as department
│  FROM Employee e
│  JOIN User u ON e.user_id = u.id
│  JOIN Department d ON e.department_id = d.id
│  WHERE e.id = matched_employee_id
│
├─ Check employment status:
│  ├─ ACTIVE → Continue
│  ├─ ON_LEAVE → Check leave dates
│  ├─ SUSPENDED → Deny access
│  └─ TERMINATED → Deny access
│
└─ Verify access level:
   IF employee.access_level >= required_level:
     → Grant access
   ELSE:
     → Deny (insufficient privileges)

    ↓
[7. SCHEDULE VALIDATION]
├─ Get today's schedule:
│  SELECT * FROM Shift
│  WHERE employee_id = ?
│    AND date = CURRENT_DATE
│
├─ Check if on schedule:
│  ├─ Has shift today? YES/NO
│  ├─ Shift start time
│  ├─ Shift end time
│  └─ Break times
│
├─ Determine action type:
│  ├─ No check-in today → CHECK-IN
│  ├─ Has check-in, no check-out → CHECK-OUT
│  └─ Already checked out → EXTRA (overtime?)
│
└─ Off-schedule handling:
   IF not on schedule:
     → Log as off-schedule visit
     → Notify HR
     → Still allow entry (with flag)

    ↓
[8. CHECK-IN PROCESSING]
├─ Record attendance:
│  INSERT INTO Attendance (
│    employee_id,
│    date,
│    check_in_time,
│    check_in_method,
│    location,
│    status
│  ) VALUES (
│    employee_id,
│    CURRENT_DATE,
│    CURRENT_TIME,
│    'FACE_ID',
│    turnstile_location,
│    'PRESENT'
│  )
│
├─ Calculate lateness:
│  scheduled_start = shift.start_time
│  actual_start = check_in_time
│  late_minutes = actual_start - scheduled_start
│
│  IF late_minutes > grace_period (5 min):
│    status = 'LATE'
│    late_duration = late_minutes
│
├─ Apply policies:
│  ├─ Late < 15 min: Warning
│  ├─ Late 15-30 min: 0.25 day deduction
│  ├─ Late 30-60 min: 0.5 day deduction
│  └─ Late > 60 min: 1 day deduction
│
└─ Update statistics:
   UPDATE Employee SET
     total_days_present = total_days_present + 1,
     total_late_days = total_late_days + (is_late ? 1 : 0)

    ↓
[9. CHECK-OUT PROCESSING]
├─ Find today's check-in:
│  SELECT * FROM Attendance
│  WHERE employee_id = ?
│    AND date = CURRENT_DATE
│    AND check_out_time IS NULL
│
├─ Record check-out:
│  UPDATE Attendance SET
│    check_out_time = CURRENT_TIME,
│    check_out_method = 'FACE_ID'
│  WHERE id = attendance_id
│
├─ Calculate work duration:
│  work_hours = check_out_time - check_in_time - break_time
│
│  Example:
│    Check-in: 09:00
│    Check-out: 18:30
│    Break: 1 hour
│    Work hours: 8.5 hours
│
├─ Calculate overtime:
│  scheduled_hours = shift.duration
│  actual_hours = work_hours
│  overtime_hours = MAX(0, actual_hours - scheduled_hours)
│
│  IF overtime_hours > 0:
│    overtime_pay = overtime_hours * hourly_rate * 1.5
│
└─ Update totals:
   UPDATE Attendance SET
     work_hours = work_hours,
     overtime_hours = overtime_hours,
     total_pay = base_pay + overtime_pay

    ↓
[10. TURNSTILE CONTROL] (100ms)
├─ Send OPEN command to turnstile
├─ Direction: ENTRY or EXIT
├─ Duration: 5 seconds
└─ Await confirmation

    ↓
[11. USER GREETING] (50ms)
├─ Display on monitor:
│  ┌────────────────────────────────┐
│  │   ✓ Xush kelibsiz!             │
│  │                                 │
│  │   Aziz Rahimov                  │
│  │   IT Bo'limi                    │
│  │                                 │
│  │   Kirish: 09:05                 │
│  │   Kechikish: 5 daqiqa           │
│  └────────────────────────────────┘
│
├─ Voice greeting (optional):
│  "Xush kelibsiz, Aziz"
│
└─ LED indicator: Green

    ↓
[12. NOTIFICATION] (100ms)
├─ Push notification to mobile app:
│  {
│    title: "Check-in muvaffaqiyatli",
│    body: "09:05 da kirgansiz (5 min kechikish)",
│    data: {
│      type: "CHECK_IN",
│      time: "09:05",
│      location: "Asosiy kirish"
│    }
│  }
│
├─ Email summary (optional):
│  - Daily attendance report
│  - Work hours summary
│  - Overtime notifications
│
└─ SMS (for critical events):
   - Excessive lateness
   - Overtime approval needed

    ↓
[13. REAL-TIME BROADCAST] (50ms)
├─ WebSocket event to HR dashboard:
│  {
│    event: 'attendance_update',
│    data: {
│      employee_id: '123',
│      name: 'Aziz Rahimov',
│      action: 'CHECK_IN',
│      time: '09:05',
│      status: 'LATE',
│      late_minutes: 5
│    }
│  }
│
├─ Update live statistics:
│  ├─ Total present today
│  ├─ Total late today
│  ├─ Currently in office
│  └─ Department breakdown
│
└─ Trigger alerts (if needed):
   ├─ Multiple late arrivals
   ├─ Unexpected overtime
   └─ Off-schedule access

    ↓
[14. ANALYTICS UPDATE] (Background - 100ms)
├─ Update daily metrics:
│  ├─ Attendance rate
│  ├─ Average arrival time
│  ├─ Lateness trend
│  └─ Overtime hours
│
├─ Update employee KPIs:
│  ├─ Punctuality score
│  ├─ Attendance percentage
│  └─ Overtime utilization
│
└─ Generate insights:
   ├─ Identify patterns
   ├─ Predict absences
   └─ Recommend interventions

    ↓
[15. AUDIT LOG] (50ms)
├─ INSERT INTO AuditLog:
│  {
│    action: 'EMPLOYEE_ATTENDANCE',
│    module: 'HR',
│    entity_type: 'Attendance',
│    entity_id: attendance_id,
│    user_id: employee_id,
│    metadata: {
│      action_type: 'CHECK_IN',
│      method: 'FACE_ID',
│      confidence: 98.5,
│      location: 'Turnstile-001',
│      status: 'LATE',
│      late_minutes: 5
│    },
│    ip_address: turnstile_ip,
│    timestamp: NOW()
│  }
│
└─ Retention: 7 years (compliance)

    ↓
[END] → System ready for next employee

═══════════════════════════════════════════════
TOTAL TIME BREAKDOWN:

1. Face detection:       250ms  (12%)
2. Preprocessing:         75ms  (4%)
3. Feature extraction:   150ms  (7%)
4. Database search:       75ms  (4%)
5. Identification:        50ms  (2%)
6. Schedule check:        50ms  (2%)
7. Attendance record:    100ms  (5%)
8. Turnstile control:    100ms  (5%)
9. Display greeting:      50ms  (2%)
10. Notification:        100ms  (5%)
11. Broadcast:            50ms  (2%)
12. Analytics:           100ms  (5%)
13. Audit log:            50ms  (2%)
───────────────────────────────────────────────
TOTAL:                   2050ms (100%)
User perception:         ~1-2 seconds
═══════════════════════════════════════════════

PARALLEL OPTIMIZATIONS:
- Feature extraction + DB prep (parallel)
- Notifications + Analytics (async background)
- Audit logging (queue-based)
- Real-time broadcast (non-blocking)
```

---

## 4. API SPECIFICATIONS

### 4.1 Create Employee

#### **POST** `/api/v1/employees`

**Description:** Yangi xodim qo'shish

**Headers:**

```http
Authorization: Bearer {accessToken}
Content-Type: application/json
```

**Request Body:**

```typescript
interface CreateEmployeeDto {
  // Personal Info
  firstName: string;
  lastName: string;
  middleName?: string;
  dateOfBirth: string; // ISO 8601
  gender: "MALE" | "FEMALE";
  phone: string;
  email: string;
  address?: string;

  // Employment Info
  employeeCode?: string; // Auto-generated if not provided
  departmentId: string;
  positionId: string;
  employmentType: "FULL_TIME" | "PART_TIME" | "CONTRACT" | "INTERN";
  employmentStatus: "ACTIVE" | "ON_LEAVE" | "SUSPENDED";

  // Work Schedule
  workScheduleId: string;
  startDate: string; // ISO 8601
  endDate?: string; // For contracts

  // Compensation
  salary?: number;
  hourlyRate?: number;
  currency: string; // Default: 'UZS'

  // Access
  accessLevel: number; // 1-4

  // Documents
  passportNumber?: string;
  inn?: string; // Tax ID
}
```

**Example Request:**

```json
{
  "firstName": "Aziz",
  "lastName": "Rahimov",
  "middleName": "Akbarovich",
  "dateOfBirth": "1995-05-15",
  "gender": "MALE",
  "phone": "+998901234567",
  "email": "aziz.rahimov@company.uz",
  "address": "Tashkent, Yunusabad district",

  "departmentId": "dept-it-001",
  "positionId": "pos-developer-001",
  "employmentType": "FULL_TIME",
  "employmentStatus": "ACTIVE",

  "workScheduleId": "schedule-day-001",
  "startDate": "2025-01-15",

  "salary": 5000000,
  "currency": "UZS",

  "accessLevel": 2,

  "passportNumber": "AA1234567",
  "inn": "123456789"
}
```

**Success Response (201 Created):**

```json
{
  "status": "success",
  "data": {
    "employee": {
      "id": "emp-2025-001",
      "employeeCode": "EMP001",
      "firstName": "Aziz",
      "lastName": "Rahimov",
      "email": "aziz.rahimov@company.uz",
      "department": {
        "id": "dept-it-001",
        "name": "IT Bo'limi"
      },
      "position": {
        "id": "pos-developer-001",
        "title": "Backend Developer"
      },
      "status": "ACTIVE",
      "faceRegistered": false,
      "createdAt": "2025-01-13T15:00:00Z"
    },
    "user": {
      "id": "user-123",
      "username": "aziz.rahimov",
      "tempPassword": "TempPass123!"
    }
  },
  "message": "Xodim muvaffaqiyatli qo'shildi. FaceID ro'yxatdan o'tkazish kerak.",
  "timestamp": "2025-01-13T15:00:00Z"
}
```

---

### 4.2 Register FaceID

#### **POST** `/api/v1/employees/:id/faceid/register`

**Description:** Xodim yuzini ro'yxatdan o'tkazish

**Headers:**

```http
Authorization: Bearer {accessToken}
Content-Type: multipart/form-data
```

**Request Body (FormData):**

```typescript
interface RegisterFaceIDDto {
  photos: File[]; // 5-10 face photos from different angles
}
```

**Example Request:**

```
POST /api/v1/employees/emp-2025-001/faceid/register
Content-Type: multipart/form-data

photos: [photo1.jpg, photo2.jpg, photo3.jpg, photo4.jpg, photo5.jpg]
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "employeeId": "emp-2025-001",
    "faceId": "face-abc123",
    "photosProcessed": 5,
    "qualityScores": [98.5, 97.2, 99.1, 96.8, 98.3],
    "averageQuality": 98.0,
    "embeddingsGenerated": true,
    "registeredAt": "2025-01-13T15:05:00Z"
  },
  "message": "FaceID muvaffaqiyatli ro'yxatdan o'tkazildi",
  "timestamp": "2025-01-13T15:05:00Z"
}
```

**Error Response (400 Bad Request):**

```json
{
  "status": "error",
  "error": {
    "code": "FACE_QUALITY_LOW",
    "message": "Ba'zi rasmlar sifati past. Iltimos qaytadan urinib ko'ring",
    "details": {
      "failedPhotos": [2, 4],
      "reasons": [
        "Photo 2: Face angle too extreme (> 30 degrees)",
        "Photo 4: Image too blurry (Laplacian variance: 85)"
      ]
    }
  },
  "timestamp": "2025-01-13T15:05:00Z"
}
```

---

### 4.3 Get Attendance History

#### **GET** `/api/v1/employees/:id/attendance`

**Query Parameters:**

```typescript
interface AttendanceQuery {
  dateFrom?: string; // ISO 8601
  dateTo?: string;
  status?: "PRESENT" | "ABSENT" | "LATE" | "ON_LEAVE";
  page?: number;
  limit?: number;
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "attendance": [
      {
        "id": "att-001",
        "date": "2025-01-13",
        "checkInTime": "09:05:00",
        "checkOutTime": "18:30:00",
        "workHours": 8.5,
        "overtimeHours": 0.5,
        "status": "LATE",
        "lateMinutes": 5,
        "checkInMethod": "FACE_ID",
        "checkOutMethod": "FACE_ID",
        "location": "Asosiy kirish"
      },
      {
        "id": "att-002",
        "date": "2025-01-12",
        "checkInTime": "08:55:00",
        "checkOutTime": "18:00:00",
        "workHours": 8.0,
        "overtimeHours": 0,
        "status": "PRESENT",
        "lateMinutes": 0,
        "checkInMethod": "FACE_ID",
        "checkOutMethod": "FACE_ID"
      }
    ],
    "statistics": {
      "totalDays": 20,
      "presentDays": 18,
      "lateDays": 3,
      "absentDays": 2,
      "totalWorkHours": 144.5,
      "totalOvertimeHours": 8.5,
      "attendanceRate": 90.0,
      "punctualityRate": 83.3
    },
    "pagination": {
      "total": 20,
      "page": 1,
      "limit": 10
    }
  },
  "timestamp": "2025-01-13T15:10:00Z"
}
```

---

### 4.4 Request Leave

#### **POST** `/api/v1/leaves/request`

**Description:** Ta'til/Ruxsat so'rovi

**Request Body:**

```typescript
interface LeaveRequestDto {
  leaveType:
    | "ANNUAL"
    | "SICK"
    | "PERSONAL"
    | "UNPAID"
    | "MATERNITY"
    | "EMERGENCY";
  startDate: string; // ISO 8601
  endDate: string;
  reason: string;
  attachments?: string[]; // Document URLs (for sick leave)
  emergencyContact?: string;
}
```

**Example Request:**

```json
{
  "leaveType": "ANNUAL",
  "startDate": "2025-02-01",
  "endDate": "2025-02-05",
  "reason": "Oilaviy dam olish",
  "emergencyContact": "+998901234567"
}
```

**Success Response (201 Created):**

```json
{
  "status": "success",
  "data": {
    "leaveRequest": {
      "id": "leave-001",
      "employeeId": "emp-2025-001",
      "leaveType": "ANNUAL",
      "startDate": "2025-02-01",
      "endDate": "2025-02-05",
      "totalDays": 5,
      "status": "PENDING",
      "reason": "Oilaviy dam olish",
      "requestedAt": "2025-01-13T15:15:00Z",
      "approvalWorkflow": {
        "currentStage": "MANAGER_APPROVAL",
        "stages": [
          {
            "stage": "MANAGER_APPROVAL",
            "approver": "manager-001",
            "status": "PENDING"
          },
          {
            "stage": "HR_APPROVAL",
            "approver": "hr-001",
            "status": "PENDING"
          }
        ]
      }
    },
    "remainingLeaves": {
      "annual": 15,
      "sick": 10,
      "personal": 3
    }
  },
  "message": "Ta'til so'rovi yuborildi. Tasdiq kutilmoqda.",
  "timestamp": "2025-01-13T15:15:00Z"
}
```

---

### 4.5 Approve/Reject Leave

#### **PUT** `/api/v1/leaves/:id/approve`

**Request Body:**

```json
{
  "action": "APPROVE",
  "comment": "Ruxsat berildi. Yaxshi dam oling!"
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "leaveRequest": {
      "id": "leave-001",
      "status": "APPROVED",
      "approvedBy": "manager-001",
      "approvedAt": "2025-01-13T16:00:00Z",
      "comment": "Ruxsat berildi. Yaxshi dam oling!"
    }
  },
  "timestamp": "2025-01-13T16:00:00Z"
}
```

---

### 4.6 Get Employee Dashboard

#### **GET** `/api/v1/employees/me/dashboard`

**Description:** Xodimning shaxsiy dashboard ma'lumotlari

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "employee": {
      "id": "emp-2025-001",
      "name": "Aziz Rahimov",
      "employeeCode": "EMP001",
      "department": "IT Bo'limi",
      "position": "Backend Developer",
      "avatar": "https://storage.../avatar.jpg"
    },
    "todayAttendance": {
      "checkInTime": "09:05:00",
      "checkInStatus": "LATE",
      "lateMinutes": 5,
      "currentlyInOffice": true,
      "workHoursToday": 6.5
    },
    "thisMonthStats": {
      "workDays": 20,
      "presentDays": 18,
      "lateDays": 3,
      "absentDays": 2,
      "workHours": 144.5,
      "overtimeHours": 8.5,
      "attendanceRate": 90.0
    },
    "leaveBalance": {
      "annual": { "total": 20, "used": 5, "remaining": 15 },
      "sick": { "total": 10, "used": 0, "remaining": 10 },
      "personal": { "total": 3, "used": 0, "remaining": 3 }
    },
    "pendingLeaves": [
      {
        "id": "leave-001",
        "type": "ANNUAL",
        "startDate": "2025-02-01",
        "endDate": "2025-02-05",
        "status": "PENDING"
      }
    ],
    "upcomingShifts": [
      {
        "date": "2025-01-14",
        "startTime": "09:00",
        "endTime": "18:00",
        "type": "DAY_SHIFT"
      }
    ]
  },
  "timestamp": "2025-01-13T16:30:00Z"
}
```

## EMPLOYEE RETRIEVAL API ENDPOINTS

### 4.7 Get All Employees

#### **GET** `/api/v1/employees`

**Description:** Barcha xodimlar ro'yxatini olish (pagination, filter, search)

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Query Parameters:**

```typescript
interface GetEmployeesQuery {
  // Pagination
  page?: number; // Default: 1
  limit?: number; // Default: 20, Max: 100

  // Sorting
  sortBy?: "name" | "employeeCode" | "createdAt" | "department";
  sortOrder?: "ASC" | "DESC"; // Default: ASC

  // Filtering
  departmentId?: string;
  positionId?: string;
  employmentType?: "FULL_TIME" | "PART_TIME" | "CONTRACT" | "INTERN";
  employmentStatus?: "ACTIVE" | "ON_LEAVE" | "SUSPENDED" | "TERMINATED";
  accessLevel?: number; // 1-4

  // Search
  search?: string; // Search in name, email, phone, employeeCode

  // Special filters
  faceRegistered?: boolean; // Filter by FaceID registration status
  onLeaveToday?: boolean; // Filter employees on leave today
}
```

**Example Requests:**

```http
# 1. Get all active employees (paginated)
GET /api/v1/employees?page=1&limit=20&employmentStatus=ACTIVE

# 2. Search employees by name
GET /api/v1/employees?search=aziz

# 3. Get IT department employees
GET /api/v1/employees?departmentId=dept-it-001&sortBy=name

# 4. Get employees without FaceID
GET /api/v1/employees?faceRegistered=false

# 5. Get full-time active employees
GET /api/v1/employees?employmentType=FULL_TIME&employmentStatus=ACTIVE&sortBy=createdAt&sortOrder=DESC
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "employees": [
      {
        "id": "emp-2025-001",
        "employeeCode": "EMP001",
        "firstName": "Aziz",
        "lastName": "Rahimov",
        "middleName": "Akbarovich",
        "phone": "+998901234567",
        "avatar": "https://storage.../avatar.jpg",
        "department": {
          "id": "dept-it-001",
          "name": "IT Bo'limi",
          "code": "IT"
        },
        "position": {
          "id": "pos-developer-001",
          "title": "Backend Developer",
          "level": "Senior"
        },
        "employmentType": "FULL_TIME",
        "employmentStatus": "ACTIVE",
        "accessLevel": 2,
        "faceRegistered": true,
        "startDate": "2025-01-15",
        "createdAt": "2025-01-13T15:00:00Z"
      },
      {
        "id": "emp-2025-002",
        "employeeCode": "EMP002",
        "firstName": "Malika",
        "lastName": "Karimova",
        "middleName": null,
        "email": "malika.karimova@company.uz",
        "phone": "+998901234568",
        "avatar": null,
        "department": {
          "id": "dept-hr-001",
          "name": "HR Bo'limi",
          "code": "HR"
        },
        "position": {
          "id": "pos-hr-001",
          "title": "HR Manager",
          "level": "Mid"
        },
        "employmentType": "FULL_TIME",
        "employmentStatus": "ACTIVE",
        "accessLevel": 3,
        "faceRegistered": false,
        "startDate": "2024-06-01",
        "createdAt": "2024-05-20T10:00:00Z"
      }
      // ... more employees
    ],
    "pagination": {
      "total": 150,
      "page": 1,
      "limit": 20,
      "totalPages": 8,
      "hasNextPage": true,
      "hasPreviousPage": false
    },
    "summary": {
      "totalActive": 142,
      "totalOnLeave": 5,
      "totalSuspended": 2,
      "totalTerminated": 1,
      "faceRegisteredCount": 128,
      "faceNotRegisteredCount": 22
    }
  },
  "timestamp": "2025-01-16T10:00:00Z"
}
```

**Error Responses:**

```json
// 400 Bad Request - Invalid query parameters
{
  "status": "error",
  "error": {
    "code": "INVALID_QUERY",
    "message": "Invalid sort field",
    "details": {
      "field": "sortBy",
      "allowedValues": ["name", "employeeCode", "createdAt", "department"]
    }
  },
  "timestamp": "2025-01-16T10:00:00Z"
}

// 403 Forbidden - Insufficient permissions
{
  "status": "error",
  "error": {
    "code": "FORBIDDEN",
    "message": "Xodimlar ro'yxatini ko'rish huquqingiz yo'q"
  },
  "timestamp": "2025-01-16T10:00:00Z"
}
```

---

### 4.8 Get Single Employee by ID

#### **GET** `/api/v1/employees/:id`

**Description:** Bitta xodimning to'liq ma'lumotlarini olish

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Path Parameters:**

- `id` (string, required): Employee ID

**Query Parameters:**

```typescript
interface GetEmployeeQuery {
  include?: string[]; // Additional data to include
  // Options: 'statistics', 'recentAttendance', 'leaves', 'shifts'
}
```

**Example Requests:**

```http
# 1. Get basic employee info
GET /api/v1/employees/emp-2025-001

# 2. Get employee with statistics
GET /api/v1/employees/emp-2025-001?include=statistics

# 3. Get employee with all related data
GET /api/v1/employees/emp-2025-001?include=statistics,recentAttendance,leaves,shifts
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "employee": {
      "id": "emp-2025-001",
      "employeeCode": "EMP001",

      // Personal Information
      "firstName": "Aziz",
      "lastName": "Rahimov",
      "middleName": "Akbarovich",
      "dateOfBirth": "1995-05-15",
      "gender": "MALE",
      "phone": "+998901234567",
      "email": "aziz.rahimov@company.uz",
      "address": "Tashkent, Yunusabad district",
      "avatar": "https://storage.../avatar.jpg",

      // Employment Information
      "department": {
        "id": "dept-it-001",
        "code": "IT",
        "name": "IT Bo'limi",
        "manager": {
          "id": "emp-2020-005",
          "name": "Sardor Tursunov"
        }
      },
      "position": {
        "id": "pos-developer-001",
        "code": "DEV-BACKEND",
        "title": "Backend Developer",
        "level": "Senior",
        "requiredSkills": ["Node.js", "PostgreSQL", "Redis"]
      },
      "employmentType": "FULL_TIME",
      "employmentStatus": "ACTIVE",

      // Work Schedule
      "workSchedule": {
        "id": "schedule-day-001",
        "name": "Day Shift",
        "type": "DAY_SHIFT",
        "startTime": "09:00",
        "endTime": "18:00",
        "breakDuration": 60,
        "workDays": [1, 2, 3, 4, 5]
      },
      "startDate": "2025-01-15",
      "endDate": null,

      // Compensation
      "salary": 5000000,
      "currency": "UZS",

      // Access Control
      "accessLevel": 2,

      // FaceID
      "faceRegistered": true,
      "lastFaceUpdate": "2025-01-13T15:05:00Z",

      // Documents
      "passportNumber": "AA1234567",
      "inn": "123456789",

      // Statistics (if include=statistics)
      "statistics": {
        "totalDaysPresent": 150,
        "totalDaysLate": 12,
        "totalDaysAbsent": 3,
        "totalWorkHours": 1200.5,
        "totalOvertimeHours": 45.5,
        "attendanceRate": 98.0,
        "punctualityRate": 92.0
      },

      // Leave Balances
      "leaveBalance": {
        "annual": {
          "total": 20,
          "used": 5,
          "remaining": 15,
          "expiresAt": "2025-12-31"
        },
        "sick": {
          "total": 10,
          "used": 0,
          "remaining": 10
        },
        "personal": {
          "total": 3,
          "used": 1,
          "remaining": 2
        }
      },

      // Recent Attendance (if include=recentAttendance)
      "recentAttendance": [
        {
          "date": "2025-01-15",
          "checkInTime": "09:02:00",
          "checkOutTime": "18:10:00",
          "status": "PRESENT",
          "workHours": 8.13
        },
        {
          "date": "2025-01-14",
          "checkInTime": "09:05:00",
          "checkOutTime": "18:30:00",
          "status": "LATE",
          "workHours": 8.42,
          "lateMinutes": 5
        }
      ],

      // Pending/Upcoming Leaves (if include=leaves)
      "leaves": [
        {
          "id": "leave-001",
          "type": "ANNUAL",
          "startDate": "2025-02-01",
          "endDate": "2025-02-05",
          "totalDays": 5,
          "status": "PENDING"
        }
      ],

      // Upcoming Shifts (if include=shifts)
      "upcomingShifts": [
        {
          "date": "2025-01-17",
          "startTime": "09:00",
          "endTime": "18:00",
          "type": "DAY_SHIFT"
        }
      ],

      // System
      "userId": "user-123",
      "isActive": true,
      "createdAt": "2025-01-13T15:00:00Z",
      "updatedAt": "2025-01-15T10:30:00Z"
    }
  },
  "timestamp": "2025-01-16T10:05:00Z"
}
```

**Error Responses:**

```json
// 404 Not Found
{
  "status": "error",
  "error": {
    "code": "EMPLOYEE_NOT_FOUND",
    "message": "Xodim topilmadi",
    "details": {
      "employeeId": "emp-9999-999"
    }
  },
  "timestamp": "2025-01-16T10:05:00Z"
}

// 403 Forbidden
{
  "status": "error",
  "error": {
    "code": "FORBIDDEN",
    "message": "Bu xodim ma'lumotlarini ko'rish huquqingiz yo'q"
  },
  "timestamp": "2025-01-16T10:05:00Z"
}
```

---

### 4.9 Get Employee by Code

#### **GET** `/api/v1/employees/by-code/:employeeCode`

**Description:** Employee code orqali xodim topish

**Example Request:**

```http
GET /api/v1/employees/by-code/EMP001
```

**Response:** Same as Get Single Employee by ID

---

### 4.10 Search Employees

#### **POST** `/api/v1/employees/search`

**Description:** Kengaytirilgan qidiruv (advanced search)

**Request Body:**

```typescript
interface AdvancedSearchDto {
  // Text search
  query?: string; // Search in name, email, phone, code

  // Filters
  filters?: {
    departments?: string[];
    positions?: string[];
    employmentTypes?: string[];
    employmentStatuses?: string[];
    accessLevels?: number[];
    faceRegistered?: boolean;

    // Date ranges
    startDateFrom?: string;
    startDateTo?: string;

    // Compensation
    salaryMin?: number;
    salaryMax?: number;
  };

  // Sorting
  sortBy?: string;
  sortOrder?: "ASC" | "DESC";

  // Pagination
  page?: number;
  limit?: number;
}
```

**Example Request:**

```json
{
  "query": "developer",
  "filters": {
    "departments": ["dept-it-001", "dept-tech-001"],
    "employmentTypes": ["FULL_TIME"],
    "employmentStatuses": ["ACTIVE"],
    "salaryMin": 3000000,
    "salaryMax": 10000000,
    "faceRegistered": true
  },
  "sortBy": "salary",
  "sortOrder": "DESC",
  "page": 1,
  "limit": 20
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "results": [
      {
        "id": "emp-2025-001",
        "employeeCode": "EMP001",
        "name": "Aziz Rahimov",
        "email": "aziz.rahimov@company.uz",
        "department": "IT Bo'limi",
        "position": "Backend Developer",
        "salary": 5000000,
        "relevanceScore": 0.95,
        "matchedFields": ["position", "department"]
      }
      // ... more results
    ],
    "pagination": {
      "total": 15,
      "page": 1,
      "limit": 20,
      "totalPages": 1
    },
    "filters": {
      "applied": {
        "departments": 2,
        "employmentTypes": 1,
        "salaryRange": true
      }
    }
  },
  "timestamp": "2025-01-16T10:10:00Z"
}
```

---

### 4.11 Get Department Employees

#### **GET** `/api/v1/departments/:departmentId/employees`

**Description:** Ma'lum bo'lim xodimlari ro'yxati

**Query Parameters:**

```typescript
interface DepartmentEmployeesQuery {
  includeSubDepartments?: boolean; // Include child departments
  employmentStatus?: string;
  page?: number;
  limit?: number;
}
```

**Example Request:**

```http
GET /api/v1/departments/dept-it-001/employees?includeSubDepartments=true&employmentStatus=ACTIVE
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "department": {
      "id": "dept-it-001",
      "name": "IT Bo'limi",
      "code": "IT"
    },
    "employees": [
      {
        "id": "emp-2025-001",
        "employeeCode": "EMP001",
        "name": "Aziz Rahimov",
        "position": "Backend Developer",
        "employmentStatus": "ACTIVE",
        "avatar": "https://..."
      }
      // ... more employees
    ],
    "summary": {
      "totalEmployees": 25,
      "byStatus": {
        "ACTIVE": 23,
        "ON_LEAVE": 2,
        "SUSPENDED": 0
      },
      "byEmploymentType": {
        "FULL_TIME": 20,
        "PART_TIME": 3,
        "CONTRACT": 2
      }
    },
    "pagination": {
      "total": 25,
      "page": 1,
      "limit": 20
    }
  },
  "timestamp": "2025-01-16T10:15:00Z"
}
```

---

### 4.12 Get Employee Statistics

#### **GET** `/api/v1/employees/:id/statistics`

**Description:** Xodimning batafsil statistikasi

**Query Parameters:**

```typescript
interface EmployeeStatsQuery {
  period?: "week" | "month" | "quarter" | "year" | "all";
  dateFrom?: string;
  dateTo?: string;
}
```

**Example Request:**

```http
GET /api/v1/employees/emp-2025-001/statistics?period=month
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "employeeId": "emp-2025-001",
    "period": {
      "type": "month",
      "from": "2025-01-01",
      "to": "2025-01-31"
    },
    "attendance": {
      "workDays": 20,
      "presentDays": 18,
      "lateDays": 3,
      "absentDays": 2,
      "onLeaveDays": 0,
      "attendanceRate": 90.0,
      "punctualityRate": 83.3,
      "averageArrivalTime": "09:03",
      "averageDepartureTime": "18:15"
    },
    "workHours": {
      "totalWorkHours": 144.5,
      "regularHours": 136.0,
      "overtimeHours": 8.5,
      "averagePerDay": 8.03,
      "trend": "STABLE"
    },
    "leaves": {
      "taken": {
        "annual": 5,
        "sick": 0,
        "personal": 1
      },
      "remaining": {
        "annual": 15,
        "sick": 10,
        "personal": 2
      },
      "pending": 1
    },
    "performance": {
      "punctualityScore": 83,
      "attendanceScore": 90,
      "overallScore": 86.5,
      "ranking": 25,
      "totalEmployees": 150
    },
    "trends": {
      "attendanceImprovement": 5.2,
      "punctualityImprovement": -2.1,
      "overtimeIncrease": 15.3
    }
  },
  "timestamp": "2025-01-16T10:20:00Z"
}
```

---

### 4.13 Get Employees On Leave Today

#### **GET** `/api/v1/employees/on-leave/today`

**Description:** Bugun ta'tilda bo'lgan xodimlar

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "date": "2025-01-16",
    "employees": [
      {
        "id": "emp-2025-015",
        "name": "Nodira Toshmatova",
        "department": "Sales",
        "leaveType": "ANNUAL",
        "startDate": "2025-01-15",
        "endDate": "2025-01-20",
        "totalDays": 4,
        "reason": "Family vacation"
      }
      // ... more employees
    ],
    "summary": {
      "total": 5,
      "byType": {
        "ANNUAL": 3,
        "SICK": 1,
        "PERSONAL": 1
      }
    }
  },
  "timestamp": "2025-01-16T10:25:00Z"
}
```

---

### 4.14 Get Recently Added Employees

#### **GET** `/api/v1/employees/recent`

**Description:** So'nggi qo'shilgan xodimlar

**Query Parameters:**

```typescript
interface RecentEmployeesQuery {
  days?: number; // Default: 7 (last 7 days)
  limit?: number; // Default: 10
}
```

**Example Request:**

```http
GET /api/v1/employees/recent?days=30&limit=20
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "period": {
      "from": "2024-12-17",
      "to": "2025-01-16"
    },
    "employees": [
      {
        "id": "emp-2025-025",
        "employeeCode": "EMP025",
        "name": "Jahongir Alimov",
        "department": "IT Bo'limi",
        "position": "Frontend Developer",
        "startDate": "2025-01-10",
        "createdAt": "2025-01-05T14:00:00Z",
        "daysUntilStart": -6,
        "faceRegistered": false
      }
      // ... more employees
    ],
    "summary": {
      "total": 8,
      "faceRegistered": 5,
      "faceNotRegistered": 3,
      "alreadyStarted": 6,
      "notStartedYet": 2
    }
  },
  "timestamp": "2025-01-16T10:30:00Z"
}
```

---

## IMPLEMENTATION NOTES

### Service Layer

```typescript
// employee.service.ts (additional methods)

@Injectable()
export class EmployeeService {
  constructor(
    private prisma: PrismaService,
    private cacheService: CacheService
  ) {}

  /**
   * Get all employees with pagination and filters
   */
  async findAll(query: GetEmployeesQuery): Promise {
    const {
      page = 1,
      limit = 20,
      sortBy = "createdAt",
      sortOrder = "DESC",
      search,
      ...filters
    } = query;

    const skip = (page - 1) * limit;

    // Build where clause
    const where: any = {};

    if (filters.departmentId) {
      where.departmentId = filters.departmentId;
    }

    if (filters.employmentStatus) {
      where.employmentStatus = filters.employmentStatus;
    }

    if (filters.faceRegistered !== undefined) {
      where.faceRegistered = filters.faceRegistered;
    }

    // Search
    if (search) {
      where.OR = [
        { firstName: { contains: search, mode: "insensitive" } },
        { lastName: { contains: search, mode: "insensitive" } },
        { email: { contains: search, mode: "insensitive" } },
        { employeeCode: { contains: search, mode: "insensitive" } },
      ];
    }

    // Execute query
    const [employees, total] = await Promise.all([
      this.prisma.employee.findMany({
        where,
        skip,
        take: limit,
        orderBy: { [sortBy]: sortOrder.toLowerCase() },
        include: {
          department: { select: { id: true, name: true, code: true } },
          position: { select: { id: true, title: true, level: true } },
        },
      }),
      this.prisma.employee.count({ where }),
    ]);

    // Get summary
    const summary = await this.getEmployeesSummary();

    return {
      employees,
      pagination: {
        total,
        page,
        limit,
        totalPages: Math.ceil(total / limit),
        hasNextPage: page * limit < total,
        hasPreviousPage: page > 1,
      },
      summary,
    };
  }

  /**
   * Get single employee by ID
   */
  async findOne(id: string, include?: string[]): Promise {
    const employee = await this.prisma.employee.findUnique({
      where: { id },
      include: {
        department: {
          include: {
            manager: { select: { id: true, firstName: true, lastName: true } },
          },
        },
        position: true,
        workSchedule: true,
        ...(include?.includes("recentAttendance") && {
          attendances: {
            take: 10,
            orderBy: { date: "desc" },
          },
        }),
        ...(include?.includes("leaves") && {
          leaves: {
            where: { status: "PENDING" },
          },
        }),
      },
    });

    if (!employee) {
      throw new NotFoundException("Xodim topilmadi");
    }

    // Add statistics if requested
    if (include?.includes("statistics")) {
      employee["statistics"] = await this.getEmployeeStatistics(id, "all");
    }

    return employee;
  }

  /**
   * Get employees summary
   */
  private async getEmployeesSummary(): Promise {
    const [
      totalActive,
      totalOnLeave,
      totalSuspended,
      totalTerminated,
      faceRegisteredCount,
    ] = await Promise.all([
      this.prisma.employee.count({ where: { employmentStatus: "ACTIVE" } }),
      this.prisma.employee.count({ where: { employmentStatus: "ON_LEAVE" } }),
      this.prisma.employee.count({ where: { employmentStatus: "SUSPENDED" } }),
      this.prisma.employee.count({ where: { employmentStatus: "TERMINATED" } }),
      this.prisma.employee.count({ where: { faceRegistered: true } }),
    ]);

    const total = totalActive + totalOnLeave + totalSuspended + totalTerminated;

    return {
      totalActive,
      totalOnLeave,
      totalSuspended,
      totalTerminated,
      faceRegisteredCount,
      faceNotRegisteredCount: total - faceRegisteredCount,
    };
  }
}
```

---

## PERMISSIONS MATRIX

| Endpoint                 | ADMIN | HR  | MANAGER       | EMPLOYEE       |
| ------------------------ | ----- | --- | ------------- | -------------- |
| Get All Employees        | ✅    | ✅  | ✅ (Own dept) | ❌             |
| Get Single Employee      | ✅    | ✅  | ✅ (Own dept) | ✅ (Self only) |
| Search Employees         | ✅    | ✅  | ✅ (Own dept) | ❌             |
| Get Department Employees | ✅    | ✅  | ✅ (Own dept) | ❌             |
| Get Employee Statistics  | ✅    | ✅  | ✅ (Own dept) | ✅ (Self only) |
| Get On Leave Today       | ✅    | ✅  | ✅            | ❌             |
| Get Recent Employees     | ✅    | ✅  | ❌            | ❌             |

---

## CACHING STRATEGY

```yaml
Employee List:
  TTL: 5 minutes
  Cache Key: employees:list:{query_hash}
  Invalidate on: Employee create/update/delete

Single Employee:
  TTL: 10 minutes
  Cache Key: employee:{id}
  Invalidate on: Employee update

Employee Statistics:
  TTL: 1 hour
  Cache Key: employee:{id}:stats:{period}
  Invalidate on: Attendance record

Department Employees:
  TTL: 5 minutes
  Cache Key: department:{id}:employees
  Invalidate on: Employee department change
```

---

## 5. DATABASE SCHEMA

```prisma
model Employee {
  id                String          @id @default(uuid())

  // Personal Information
  employeeCode      String          @unique // EMP001
  firstName         String          @db.VarChar(50)
  lastName          String          @db.VarChar(50)
  middleName        String?         @db.VarChar(50)
  dateOfBirth       DateTime        @db.Date
  gender            Gender
  phone             String          @unique @db.VarChar(20)
  email             String          @unique @db.VarChar(100)
  address           String?         @db.Text

  // Employment Information
  departmentId      String
  positionId        String
  employmentType    EmploymentType
  employmentStatus  EmploymentStatus @default(ACTIVE)

  // Work Schedule
  workScheduleId    String
  startDate         DateTime        @db.Date // Employment start date
  endDate           DateTime?       @db.Date // For contracts

  // Compensation
  salary            Decimal?        @db.Decimal(15,2)
  hourlyRate        Decimal?        @db.Decimal(10,2)
  currency          String          @default("UZS") @db.VarChar(3)

  // Access Control
  accessLevel       Int             @default(1) // 1-4

  // FaceID
  faceRegistered    Boolean         @default(false)
  faceImages        String[]        // S3 URLs
  faceEmbeddings    Json?           // Face recognition embeddings
  lastFaceUpdate    DateTime?

  // Documents
  passportNumber    String?         @db.VarChar(20)
  inn               String?         @unique @db.VarChar(20) // Tax ID
  documents         Json?           // Contract, certificates, etc.

  // Statistics
  totalDaysPresent  Int             @default(0)
  totalDaysLate     Int             @default(0)
  totalDaysAbsent   Int             @default(0)
  totalWorkHours    Decimal         @default(0) @db.Decimal(10,2)
  totalOvertimeHours Decimal        @default(0) @db.Decimal(10,2)

  // Leave Balances
  annualLeaveBalance    Int         @default(20) // Days per year
  sickLeaveBalance      Int         @default(10)
  personalLeaveBalance  Int         @default(3)

  // System
  userId            String          @unique // Linked User account
  isActive          Boolean         @default(true)
  notes             String?         @db.Text

  // Timestamps
  createdBy         String?
  createdAt         DateTime        @default(now())
  updatedAt         DateTime        @updatedAt

  // Relations
  user              User            @relation(fields: [userId], references: [id])
  department        Department      @relation(fields: [departmentId], references: [id])
  position          Position        @relation(fields: [positionId], references: [id])
  workSchedule      WorkSchedule    @relation(fields: [workScheduleId], references: [id])
  attendances       Attendance[]
  leaves            Leave[]
  shifts            ShiftAssignment[]

  @@index([employeeCode])
  @@index([email])
  @@index([departmentId])
  @@index([employmentStatus])
  @@map("employees")
}

enum Gender {
  MALE
  FEMALE
}

enum EmploymentType {
  FULL_TIME
  PART_TIME
  CONTRACT
  INTERN
}

enum EmploymentStatus {
  ACTIVE
  ON_LEAVE
  SUSPENDED
  TERMINATED
}

model Department {
  id              String      @id @default(uuid())

  code            String      @unique @db.VarChar(20) // IT, HR, SALES
  name            String      @db.VarChar(100) // IT Bo'limi
  description     String?     @db.Text

  // Hierarchy
  parentId        String?
  managerId       String?     // Department head

  // Location
  location        String?     @db.VarChar(100)
  floor           Int?

  // Budget (optional)
  annualBudget    Decimal?    @db.Decimal(15,2)

  // Status
  isActive        Boolean     @default(true)

  // Timestamps
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  parent          Department?  @relation("DepartmentHierarchy", fields: [parentId], references: [id])
  children        Department[] @relation("DepartmentHierarchy")
  manager         Employee?    @relation("DepartmentManager", fields: [managerId], references: [id])
  employees       Employee[]

  @@index([code])
  @@index([managerId])
  @@map("departments")
}

model Position {
  id              String      @id @default(uuid())

  code            String      @unique @db.VarChar(20)
  title           String      @db.VarChar(100) // Backend Developer
  description     String?     @db.Text

  // Requirements
  requiredSkills  String[]
  requiredEducation String?   @db.VarChar(100)
  experienceYears Int?

  // Compensation Range
  minSalary       Decimal?    @db.Decimal(15,2)
  maxSalary       Decimal?    @db.Decimal(15,2)

  // Level
  level           String?     @db.VarChar(20) // Junior, Mid, Senior

  // Status
  isActive        Boolean     @default(true)

  // Timestamps
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  employees       Employee[]

  @@index([code])
  @@map("positions")
}

model WorkSchedule {
  id              String      @id @default(uuid())

  name            String      @db.VarChar(100) // Day Shift, Night Shift
  type            ScheduleType

  // Timing
  startTime       String      @db.VarChar(5) // 09:00
  endTime         String      @db.VarChar(5) // 18:00
  breakDuration   Int         @default(60) // minutes

  // Weekly Pattern
  workDays        Int[]       // [1,2,3,4,5] = Monday-Friday

  // Grace Period
  lateGracePeriod Int         @default(5) // minutes
  earlyLeaveGracePeriod Int   @default(5)

  // Flexibility
  isFlexible      Boolean     @default(false)
  coreHoursStart  String?     @db.VarChar(5) // 10:00 (for flexible)
  coreHoursEnd    String?     @db.VarChar(5) // 16:00

  // Status
  isActive        Boolean     @default(true)

  // Timestamps
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  employees       Employee[]

  @@map("work_schedules")
}

enum ScheduleType {
  DAY_SHIFT
  NIGHT_SHIFT
  ROTATING
  FLEXIBLE
}

model Attendance {
  id              String      @id @default(uuid())

  employeeId      String
  date            DateTime    @db.Date

  // Check-in/out
  checkInTime     DateTime?   @db.Time
  checkOutTime    DateTime?   @db.Time
  checkInMethod   String?     @db.VarChar(20) // FACE_ID, MANUAL, CARD
  checkOutMethod  String?     @db.VarChar(20)

  // Location
  checkInLocation String?     @db.VarChar(100)
  checkOutLocation String?    @db.VarChar(100)

  // Work Hours
  workHours       Decimal?    @db.Decimal(5,2) // 8.5
  breakHours      Decimal?    @db.Decimal(5,2) // 1.0
  overtimeHours   Decimal?    @db.Decimal(5,2) // 2.0

  // Status
  status          AttendanceStatus
  lateMinutes     Int?        // Minutes late
  earlyLeaveMinutes Int?

  // Approval
  isApproved      Boolean     @default(false)
  approvedBy      String?
  approvedAt      DateTime?

  // Notes
  notes           String?     @db.Text

  // Timestamps
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  employee        Employee    @relation(fields: [employeeId], references: [id])

  @@unique([employeeId, date])
  @@index([employeeId])
  @@index([date])
  @@index([status])
  @@map("attendances")
}

enum AttendanceStatus {
  PRESENT
  LATE
  ABSENT
  ON_LEAVE
  HALF_DAY
  WEEKEND
  HOLIDAY
}

model Leave {
  id              String      @id @default(uuid())

  employeeId      String
  leaveType       LeaveType

  // Dates
  startDate       DateTime    @db.Date
  endDate         DateTime    @db.Date
  totalDays       Int         // Working days count

  // Request Info
  reason          String      @db.Text
  attachments     String[]    // Document URLs
  emergencyContact String?    @db.VarChar(20)

  // Status
  status          LeaveStatus @default(PENDING)

  // Approval Workflow
  currentApprover String?
  approvalStage   String?     // MANAGER, HR, DIRECTOR
  approvalHistory Json?       // Array of approval steps

  // Final Decision
  approvedBy      String?
  approvedAt      DateTime?
  rejectedBy      String?
  rejectedAt      DateTime?
  rejectionReason String?     @db.Text

  // Timestamps
  requestedAt     DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  employee        Employee    @relation(fields: [employeeId], references: [id])

  @@index([employeeId])
  @@index([status])
  @@index([startDate, endDate])
  @@map("leaves")
}

enum LeaveType {
  ANNUAL          // Yillik ta'til
  SICK            // Kasallik
  PERSONAL        // Shaxsiy
  UNPAID          // Maoshsiz
  MATERNITY       // Dekret
  PATERNITY       // Otalik
  EMERGENCY       // Favqulodda
  BEREAVEMENT     // Dafn marosimi
  STUDY           // O'qish
}

enum LeaveStatus {
  PENDING         // Kutilmoqda
  APPROVED        // Tasdiqlangan
  REJECTED        // Rad etilgan
  CANCELLED       // Bekor qilingan
}

model ShiftAssignment {
  id              String      @id @default(uuid())

  employeeId      String
  date            DateTime    @db.Date

  // Shift Details
  shiftType       String      @db.VarChar(20) // DAY, NIGHT, EVENING
  startTime       DateTime    @db.Time
  endTime         DateTime    @db.Time

  // Location
  location        String?     @db.VarChar(100)
  department      String?     @db.VarChar(100)

  // Status
  isActive        Boolean     @default(true)
  isCancelled     Boolean     @default(false)

  // Swap/Trade
  swapRequested   Boolean     @default(false)
  swapWithEmployeeId String?

  // Timestamps
  createdBy       String?
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Relations
  employee        Employee    @relation(fields: [employeeId], references: [id])

  @@unique([employeeId, date])
  @@index([employeeId])
  @@index([date])
  @@map("shift_assignments")
}
```

---

## 6. FACEID INTEGRATION

### 6.1 Face Recognition Service

```typescript
// faceid.service.ts
import * as faceapi from "face-api.js";
import { Canvas, Image } from "canvas";
import * as tf from "@tensorflow/tfjs-node";

@Injectable()
export class FaceIDService {
  private modelsLoaded = false;

  async initialize() {
    if (this.modelsLoaded) return;

    // Load face detection models
    await faceapi.nets.ssdMobilenetv1.loadFromDisk("./models");
    await faceapi.nets.faceLandmark68Net.loadFromDisk("./models");
    await faceapi.nets.faceRecognitionNet.loadFromDisk("./models");

    this.modelsLoaded = true;
    this.logger.log("FaceID models loaded successfully");
  }

  async registerFace(employeeId: string, photos: Express.Multer.File[]) {
    await this.initialize();

    if (photos.length < 5) {
      throw new BadRequestException("Kamida 5 ta rasm kerak");
    }

    const embeddings: number[][] = [];
    const qualityScores: number[] = [];

    for (const photo of photos) {
      try {
        // Load image
        const img = await this.loadImage(photo.buffer);

        // Detect face
        const detection = await faceapi
          .detectSingleFace(img)
          .withFaceLandmarks()
          .withFaceDescriptor();

        if (!detection) {
          throw new Error("Yuz aniqlanmadi");
        }

        // Quality checks
        const quality = this.assessQuality(detection, img);

        if (quality.score < 80) {
          throw new Error(`Rasm sifati past: ${quality.issues.join(", ")}`);
        }

        qualityScores.push(quality.score);
        embeddings.push(Array.from(detection.descriptor));
      } catch (error) {
        this.logger.error(`Photo processing failed: ${error.message}`);
        throw new BadRequestException(error.message);
      }
    }

    // Calculate average embedding
    const avgEmbedding = this.calculateAverageEmbedding(embeddings);

    // Save to database
    await this.prisma.employee.update({
      where: { id: employeeId },
      data: {
        faceRegistered: true,
        faceEmbeddings: {
          embeddings,
          average: avgEmbedding,
          version: "1.0",
        },
        lastFaceUpdate: new Date(),
      },
    });

    // Upload photos to S3
    const imageUrls = await this.uploadPhotos(employeeId, photos);

    await this.prisma.employee.update({
      where: { id: employeeId },
      data: { faceImages: imageUrls },
    });

    return {
      photosProcessed: photos.length,
      qualityScores,
      averageQuality:
        qualityScores.reduce((a, b) => a + b) / qualityScores.length,
      embeddingsGenerated: true,
    };
  }

  async recognizeFace(imageBuffer: Buffer): Promise<RecognitionResult> {
    await this.initialize();

    // Load image
    const img = await this.loadImage(imageBuffer);

    // Detect and extract descriptor
    const detection = await faceapi
      .detectSingleFace(img)
      .withFaceLandmarks()
      .withFaceDescriptor();

    if (!detection) {
      return {
        success: false,
        error: "NO_FACE_DETECTED",
      };
    }

    const capturedDescriptor = detection.descriptor;

    // Load all employee embeddings
    const employees = await this.prisma.employee.findMany({
      where: {
        faceRegistered: true,
        employmentStatus: "ACTIVE",
      },
      select: {
        id: true,
        firstName: true,
        lastName: true,
        faceEmbeddings: true,
      },
    });

    // Find best match
    let bestMatch: any = null;
    let minDistance = Infinity;

    for (const employee of employees) {
      const embeddings = employee.faceEmbeddings as any;
      const avgEmbedding = embeddings.average;

      const distance = this.euclideanDistance(
        Array.from(capturedDescriptor),
        avgEmbedding
      );

      if (distance < minDistance) {
        minDistance = distance;
        bestMatch = employee;
      }
    }

    // Threshold check
    const threshold = 0.6;
    const confidence = (1 - minDistance) * 100;

    if (minDistance > threshold || confidence < 95) {
      return {
        success: false,
        error: "NO_MATCH_FOUND",
        confidence: Math.round(confidence * 10) / 10,
      };
    }

    return {
      success: true,
      employee: {
        id: bestMatch.id,
        name: `${bestMatch.firstName} ${bestMatch.lastName}`,
      },
      confidence: Math.round(confidence * 10) / 10,
      distance: Math.round(minDistance * 1000) / 1000,
    };
  }

  private assessQuality(detection: any, img: any): QualityAssessment {
    const issues: string[] = [];
    let score = 100;

    // Face size check
    const faceBox = detection.detection.box;
    const faceArea = faceBox.width * faceBox.height;
    const imageArea = img.width * img.height;
    const faceRatio = faceArea / imageArea;

    if (faceRatio < 0.05) {
      issues.push("Yuz juda kichik");
      score -= 20;
    }

    // Face angle check (using landmarks)
    const landmarks = detection.landmarks;
    const leftEye = landmarks.getLeftEye();
    const rightEye = landmarks.getRightEye();

    const eyeDistance = this.pointDistance(leftEye[0], rightEye[3]);

    if (eyeDistance < 40) {
      issues.push("Yuz burchagi noto'g'ri");
      score -= 15;
    }

    // Brightness check (simplified)
    // In production, analyze actual pixel values

    return {
      score,
      issues,
    };
  }

  private euclideanDistance(a: number[], b: number[]): number {
    let sum = 0;
    for (let i = 0; i < a.length; i++) {
      sum += Math.pow(a[i] - b[i], 2);
    }
    return Math.sqrt(sum);
  }

  private calculateAverageEmbedding(embeddings: number[][]): number[] {
    const dimensions = embeddings[0].length;
    const avg = new Array(dimensions).fill(0);

    for (const embedding of embeddings) {
      for (let i = 0; i < dimensions; i++) {
        avg[i] += embedding[i];
      }
    }

    return avg.map((v) => v / embeddings.length);
  }

  private async loadImage(buffer: Buffer): Promise<any> {
    const img = new Image();
    img.src = buffer;
    return img;
  }

  private pointDistance(p1: any, p2: any): number {
    return Math.sqrt(Math.pow(p2.x - p1.x, 2) + Math.pow(p2.y - p1.y, 2));
  }
}

interface RecognitionResult {
  success: boolean;
  employee?: {
    id: string;
    name: string;
  };
  confidence?: number;
  distance?: number;
  error?: string;
}

interface QualityAssessment {
  score: number;
  issues: string[];
}
```

---

## 7. ATTENDANCE TRACKING

### 7.1 Attendance Service

```typescript
// attendance.service.ts
@Injectable()
export class AttendanceService {
  constructor(
    private prisma: PrismaService,
    private faceIDService: FaceIDService,
    private notificationService: NotificationService,
    private wsGateway: HRGateway
  ) {}

  async recordAttendance(
    employeeId: string,
    action: "CHECK_IN" | "CHECK_OUT",
    method: string,
    location?: string
  ) {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    // Get employee with schedule
    const employee = await this.prisma.employee.findUnique({
      where: { id: employeeId },
      include: {
        workSchedule: true,
      },
    });

    if (!employee) {
      throw new NotFoundException("Xodim topilmadi");
    }

    if (action === "CHECK_IN") {
      return await this.processCheckIn(employee, method, location);
    } else {
      return await this.processCheckOut(employee, method, location);
    }
  }

  private async processCheckIn(
    employee: any,
    method: string,
    location?: string
  ) {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    // Check if already checked in
    const existing = await this.prisma.attendance.findUnique({
      where: {
        employeeId_date: {
          employeeId: employee.id,
          date: today,
        },
      },
    });

    if (existing && existing.checkInTime) {
      throw new BadRequestException("Bugun allaqachon kirish qayd etilgan");
    }

    const now = new Date();
    const schedule = employee.workSchedule;

    // Calculate lateness
    const scheduledStart = this.parseTime(schedule.startTime);
    const actualStart = now;
    const lateMinutes = Math.max(
      0,
      Math.floor((actualStart.getTime() - scheduledStart.getTime()) / 60000)
    );

    const isLate = lateMinutes > schedule.lateGracePeriod;

    // Determine status
    let status: AttendanceStatus = "PRESENT";
    if (isLate) {
      status = "LATE";
    }

    // Create or update attendance
    const attendance = await this.prisma.attendance.upsert({
      where: {
        employeeId_date: {
          employeeId: employee.id,
          date: today,
        },
      },
      create: {
        employeeId: employee.id,
        date: today,
        checkInTime: now,
        checkInMethod: method,
        checkInLocation: location,
        status,
        lateMinutes: isLate ? lateMinutes : null,
      },
      update: {
        checkInTime: now,
        checkInMethod: method,
        checkInLocation: location,
        status,
        lateMinutes: isLate ? lateMinutes : null,
      },
    });

    // Update employee statistics
    await this.prisma.employee.update({
      where: { id: employee.id },
      data: {
        totalDaysPresent: { increment: 1 },
        totalDaysLate: { increment: isLate ? 1 : 0 },
      },
    });

    // Send notification
    await this.notificationService.sendPushNotification(employee.userId, {
      title: "Check-in muvaffaqiyatli",
      body: isLate
        ? `${lateMinutes} daqiqa kechikish bilan kirgansiz`
        : "Vaqtida kirgansiz",
    });

    // Broadcast real-time update
    this.wsGateway.broadcastAttendanceUpdate({
      employeeId: employee.id,
      name: `${employee.firstName} ${employee.lastName}`,
      action: "CHECK_IN",
      time: now,
      status,
      lateMinutes: isLate ? lateMinutes : 0,
    });

    return {
      success: true,
      attendance,
      message: isLate
        ? `Kirish qayd etildi (${lateMinutes} daqiqa kechikish)`
        : "Kirish qayd etildi",
    };
  }

  private async processCheckOut(
    employee: any,
    method: string,
    location?: string
  ) {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    // Find today's attendance
    const attendance = await this.prisma.attendance.findUnique({
      where: {
        employeeId_date: {
          employeeId: employee.id,
          date: today,
        },
      },
    });

    if (!attendance || !attendance.checkInTime) {
      throw new BadRequestException("Bugun kirish qayd etilmagan");
    }

    if (attendance.checkOutTime) {
      throw new BadRequestException("Bugun allaqachon chiqish qayd etilgan");
    }

    const now = new Date();
    const schedule = employee.workSchedule;

    // Calculate work hours
    const checkInTime = attendance.checkInTime;
    const checkOutTime = now;
    const totalMinutes = Math.floor(
      (checkOutTime.getTime() - checkInTime.getTime()) / 60000
    );

    const workHours = (totalMinutes - schedule.breakDuration) / 60;

    // Calculate overtime
    const scheduledHours = this.calculateScheduledHours(schedule);
    const overtimeHours = Math.max(0, workHours - scheduledHours);

    // Update attendance
    const updatedAttendance = await this.prisma.attendance.update({
      where: { id: attendance.id },
      data: {
        checkOutTime: now,
        checkOutMethod: method,
        checkOutLocation: location,
        workHours,
        breakHours: schedule.breakDuration / 60,
        overtimeHours: overtimeHours > 0 ? overtimeHours : null,
      },
    });

    // Update employee statistics
    await this.prisma.employee.update({
      where: { id: employee.id },
      data: {
        totalWorkHours: { increment: workHours },
        totalOvertimeHours: { increment: overtimeHours },
      },
    });

    // Send notification
    await this.notificationService.sendPushNotification(employee.userId, {
      title: "Check-out muvaffaqiyatli",
      body: `Ish soatlari: ${workHours.toFixed(1)} soat${
        overtimeHours > 0 ? `, Overtime: ${overtimeHours.toFixed(1)} soat` : ""
      }`,
    });

    // Broadcast real-time update
    this.wsGateway.broadcastAttendanceUpdate({
      employeeId: employee.id,
      name: `${employee.firstName} ${employee.lastName}`,
      action: "CHECK_OUT",
      time: now,
      workHours,
      overtimeHours,
    });

    return {
      success: true,
      attendance: updatedAttendance,
      message: "Chiqish qayd etildi",
    };
  }

  async getAttendanceHistory(employeeId: string, dateFrom: Date, dateTo: Date) {
    const attendances = await this.prisma.attendance.findMany({
      where: {
        employeeId,
        date: {
          gte: dateFrom,
          lte: dateTo,
        },
      },
      orderBy: { date: "desc" },
    });

    // Calculate statistics
    const statistics = {
      totalDays: attendances.length,
      presentDays: attendances.filter((a) =>
        ["PRESENT", "LATE"].includes(a.status)
      ).length,
      lateDays: attendances.filter((a) => a.status === "LATE").length,
      absentDays: attendances.filter((a) => a.status === "ABSENT").length,
      totalWorkHours: attendances.reduce(
        (sum, a) => sum + (a.workHours?.toNumber() || 0),
        0
      ),
      totalOvertimeHours: attendances.reduce(
        (sum, a) => sum + (a.overtimeHours?.toNumber() || 0),
        0
      ),
    };

    statistics["attendanceRate"] =
      (statistics.presentDays / statistics.totalDays) * 100;
    statistics["punctualityRate"] =
      ((statistics.presentDays - statistics.lateDays) /
        statistics.presentDays) *
      100;

    return {
      attendances,
      statistics,
    };
  }

  private parseTime(timeString: string): Date {
    const [hours, minutes] = timeString.split(":").map(Number);
    const date = new Date();
    date.setHours(hours, minutes, 0, 0);
    return date;
  }

  private calculateScheduledHours(schedule: any): number {
    const start = this.parseTime(schedule.startTime);
    const end = this.parseTime(schedule.endTime);
    const totalMinutes = (end.getTime() - start.getTime()) / 60000;
    return (totalMinutes - schedule.breakDuration) / 60;
  }
}
```

---

## 8. LEAVE MANAGEMENT

### 8.1 Leave Service

```typescript
// leave.service.ts
@Injectable()
export class LeaveService {
  constructor(
    private prisma: PrismaService,
    private workflowService: WorkflowService,
    private notificationService: NotificationService
  ) {}

  async requestLeave(employeeId: string, dto: LeaveRequestDto) {
    // Get employee
    const employee = await this.prisma.employee.findUnique({
      where: { id: employeeId },
      include: { department: true },
    });

    if (!employee) {
      throw new NotFoundException("Xodim topilmadi");
    }

    // Calculate working days
    const workingDays = this.calculateWorkingDays(
      new Date(dto.startDate),
      new Date(dto.endDate)
    );

    // Check leave balance
    if (dto.leaveType === "ANNUAL") {
      if (employee.annualLeaveBalance < workingDays) {
        throw new BadRequestException(
          `Yetarli ta'til kuni yo'q. Qolgan: ${employee.annualLeaveBalance} kun`
        );
      }
    }

    // Create leave request
    const leave = await this.prisma.leave.create({
      data: {
        employeeId,
        leaveType: dto.leaveType,
        startDate: new Date(dto.startDate),
        endDate: new Date(dto.endDate),
        totalDays: workingDays,
        reason: dto.reason,
        attachments: dto.attachments || [],
        emergencyContact: dto.emergencyContact,
        status: "PENDING",
      },
    });

    // Initialize approval workflow
    await this.workflowService.initializeLeaveApproval(leave, employee);

    // Send notifications to approvers
    await this.notificationService.notifyApprovers(leave);

    return leave;
  }

  async approveLeave(leaveId: string, approverId: string, comment?: string) {
    const leave = await this.prisma.leave.findUnique({
      where: { id: leaveId },
      include: { employee: true },
    });

    if (!leave) {
      throw new NotFoundException("Ta'til so'rovi topilmadi");
    }

    // Check if approver is authorized
    const canApprove = await this.workflowService.canApprove(leave, approverId);

    if (!canApprove) {
      throw new ForbiddenException("Tasdiqlash huquqingiz yo'q");
    }

    // Process approval
    const { isComplete, nextStage } =
      await this.workflowService.processApproval(
        leave,
        approverId,
        "APPROVED",
        comment
      );

    if (isComplete) {
      // Final approval - update leave status
      await this.prisma.leave.update({
        where: { id: leaveId },
        data: {
          status: "APPROVED",
          approvedBy: approverId,
          approvedAt: new Date(),
        },
      });

      // Deduct from leave balance
      if (leave.leaveType === "ANNUAL") {
        await this.prisma.employee.update({
          where: { id: leave.employeeId },
          data: {
            annualLeaveBalance: {
              decrement: leave.totalDays,
            },
          },
        });
      }

      // Create attendance records for leave period
      await this.createLeaveAttendanceRecords(leave);

      // Notify employee
      await this.notificationService.sendPushNotification(
        leave.employee.userId,
        {
          title: "Ta'til tasdiqlandi",
          body: `${leave.startDate} - ${leave.endDate} ta\'tilingiz tasdiqlandi`,
        }
      );
    } else {
      // Move to next approval stage
      await this.notificationService.notifyNextApprover(leave, nextStage);
    }

    return {
      success: true,
      isComplete,
      nextStage,
    };
  }

  async rejectLeave(leaveId: string, approverId: string, reason: string) {
    const leave = await this.prisma.leave.findUnique({
      where: { id: leaveId },
      include: { employee: true },
    });

    if (!leave) {
      throw new NotFoundException("Ta'til so'rovi topilmadi");
    }

    // Update leave status
    await this.prisma.leave.update({
      where: { id: leaveId },
      data: {
        status: "REJECTED",
        rejectedBy: approverId,
        rejectedAt: new Date(),
        rejectionReason: reason,
      },
    });

    // Notify employee
    await this.notificationService.sendPushNotification(leave.employee.userId, {
      title: "Ta'til rad etildi",
      body: `Sizning ta\'til so\'rovingiz rad etildi: ${reason}`,
    });

    return {
      success: true,
      message: "Ta'til so'rovi rad etildi",
    };
  }

  private calculateWorkingDays(startDate: Date, endDate: Date): number {
    let count = 0;
    const current = new Date(startDate);

    while (current <= endDate) {
      const dayOfWeek = current.getDay();
      // Skip weekends (Saturday = 6, Sunday = 0)
      if (dayOfWeek !== 0 && dayOfWeek !== 6) {
        count++;
      }
      current.setDate(current.getDate() + 1);
    }

    return count;
  }

  private async createLeaveAttendanceRecords(leave: any) {
    const current = new Date(leave.startDate);
    const end = new Date(leave.endDate);

    while (current <= end) {
      const dayOfWeek = current.getDay();

      // Skip weekends
      if (dayOfWeek !== 0 && dayOfWeek !== 6) {
        await this.prisma.attendance.create({
          data: {
            employeeId: leave.employeeId,
            date: new Date(current),
            status: "ON_LEAVE",
          },
        });
      }

      current.setDate(current.getDate() + 1);
    }
  }
}
```

### 8.2 Approval Workflow Service

```typescript
// workflow.service.ts
@Injectable()
export class WorkflowService {
  constructor(private prisma: PrismaService) {}

  async initializeLeaveApproval(leave: any, employee: any) {
    const workflow = [];

    // Stage 1: Direct Manager
    const manager = await this.getEmployeeManager(employee.departmentId);
    if (manager) {
      workflow.push({
        stage: "MANAGER_APPROVAL",
        approver: manager.id,
        status: "PENDING",
      });
    }

    // Stage 2: HR
    const hrManager = await this.getHRManager();
    if (hrManager) {
      workflow.push({
        stage: "HR_APPROVAL",
        approver: hrManager.id,
        status: "PENDING",
      });
    }

    // Stage 3: Director (for leaves > 5 days)
    if (leave.totalDays > 5) {
      const director = await this.getDirector();
      if (director) {
        workflow.push({
          stage: "DIRECTOR_APPROVAL",
          approver: director.id,
          status: "PENDING",
        });
      }
    }

    await this.prisma.leave.update({
      where: { id: leave.id },
      data: {
        currentApprover: workflow[0].approver,
        approvalStage: workflow[0].stage,
        approvalHistory: workflow,
      },
    });
  }

  async canApprove(leave: any, approverId: string): Promise<boolean> {
    return leave.currentApprover === approverId;
  }

  async processApproval(
    leave: any,
    approverId: string,
    decision: "APPROVED" | "REJECTED",
    comment?: string
  ) {
    const workflow = leave.approvalHistory as any[];
    const currentIndex = workflow.findIndex((w) => w.approver === approverId);

    if (currentIndex === -1) {
      throw new Error("Invalid approver");
    }

    // Update current stage
    workflow[currentIndex].status = decision;
    workflow[currentIndex].comment = comment;
    workflow[currentIndex].approvedAt = new Date();

    // Check if more stages
    const nextIndex = currentIndex + 1;
    const isComplete = nextIndex >= workflow.length;

    let nextStage = null;
    if (!isComplete) {
      nextStage = workflow[nextIndex];

      await this.prisma.leave.update({
        where: { id: leave.id },
        data: {
          currentApprover: nextStage.approver,
          approvalStage: nextStage.stage,
          approvalHistory: workflow,
        },
      });
    }

    return {
      isComplete,
      nextStage,
    };
  }

  private async getEmployeeManager(departmentId: string) {
    const department = await this.prisma.department.findUnique({
      where: { id: departmentId },
      include: { manager: true },
    });
    return department?.manager;
  }

  private async getHRManager() {
    const hrDept = await this.prisma.department.findFirst({
      where: { code: "HR" },
      include: { manager: true },
    });
    return hrDept?.manager;
  }

  private async getDirector() {
    const employee = await this.prisma.employee.findFirst({
      where: {
        position: {
          title: { contains: "Director" },
        },
      },
    });
    return employee;
  }
}
```

---

## 9. SECURITY REQUIREMENTS

### 9.1 Employee Data Protection

```typescript
// employee.guard.ts
@Injectable()
export class EmployeeDataGuard implements CanActivate {
  constructor(private prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    const employeeId = request.params.id;

    // Admin and HR have full access
    if (["ADMIN", "HR"].includes(user.role)) {
      return true;
    }

    // Check if accessing own data
    const employee = await this.prisma.employee.findUnique({
      where: { id: employeeId },
    });

    if (employee?.userId === user.id) {
      return true;
    }

    // Check if direct manager
    if (user.role === "MANAGER") {
      const isManager = await this.isDirectManager(user.id, employeeId);
      if (isManager) {
        return true;
      }
    }

    throw new ForbiddenException("Ma'lumotlarga kirish taqiqlangan");
  }

  private async isDirectManager(
    managerId: string,
    employeeId: string
  ): Promise<boolean> {
    const employee = await this.prisma.employee.findUnique({
      where: { id: employeeId },
      include: {
        department: {
          include: { manager: true },
        },
      },
    });

    return employee?.department?.manager?.userId === managerId;
  }
}
```

### 9.2 FaceID Data Security

```typescript
// faceid-security.service.ts
@Injectable()
export class FaceIDSecurityService {
  // Encrypt face embeddings before storage
  encryptEmbedding(embedding: number[]): string {
    const cipher = crypto.createCipheriv(
      "aes-256-gcm",
      Buffer.from(process.env.FACE_ENCRYPTION_KEY, "hex"),
      crypto.randomBytes(16)
    );

    const encrypted = Buffer.concat([
      cipher.update(JSON.stringify(embedding), "utf8"),
      cipher.final(),
    ]);

    return encrypted.toString("base64");
  }

  // Decrypt face embeddings for recognition
  decryptEmbedding(encryptedData: string): number[] {
    const decipher = crypto.createDecipheriv(
      "aes-256-gcm",
      Buffer.from(process.env.FACE_ENCRYPTION_KEY, "hex"),
      Buffer.from(encryptedData.slice(0, 16))
    );

    const decrypted = Buffer.concat([
      decipher.update(Buffer.from(encryptedData, "base64")),
      decipher.final(),
    ]);

    return JSON.parse(decrypted.toString("utf8"));
  }

  // Anonymize face data for analytics
  anonymizeFaceData(employeeId: string): string {
    const hash = crypto.createHash("sha256");
    hash.update(employeeId + process.env.ANONYMIZATION_SALT);
    return hash.digest("hex");
  }
}
```

---

## 10. ERROR HANDLING

### 10.1 Error Codes

| Code                         | HTTP Status | Description                    |
| ---------------------------- | ----------- | ------------------------------ |
| `EMPLOYEE_NOT_FOUND`         | 404         | Xodim topilmadi                |
| `DUPLICATE_EMPLOYEE`         | 400         | Xodim allaqachon mavjud        |
| `FACE_QUALITY_LOW`           | 400         | Yuz rasmi sifati past          |
| `FACE_NOT_DETECTED`          | 400         | Yuz aniqlanmadi                |
| `NO_MATCH_FOUND`             | 404         | Mos xodim topilmadi            |
| `ALREADY_CHECKED_IN`         | 400         | Kirish allaqachon qayd etilgan |
| `NO_CHECK_IN_RECORD`         | 400         | Kirish qayd etilmagan          |
| `INSUFFICIENT_LEAVE_BALANCE` | 400         | Yetarli ta'til kuni yo'q       |
| `LEAVE_ALREADY_APPROVED`     | 400         | Ta'til allaqachon tasdiqlangan |
| `UNAUTHORIZED_APPROVER`      | 403         | Tasdiqlash huquqi yo'q         |

---

## 11. IMPLEMENTATION DETAILS

### 11.1 Employee Controller

```typescript
// employee.controller.ts
@Controller("api/v1/employees")
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class EmployeeController {
  constructor(private employeeService: EmployeeService) {}

  @Post()
  @UseGuards(RolesGuard)
  @Roles("ADMIN", "HR")
  @ApiOperation({ summary: "Create new employee" })
  async createEmployee(@Body() dto: CreateEmployeeDto) {
    const employee = await this.employeeService.create(dto);

    return {
      status: "success",
      data: { employee },
      timestamp: new Date().toISOString(),
    };
  }

  @Post(":id/faceid/register")
  @UseGuards(EmployeeDataGuard)
  @UseInterceptors(FilesInterceptor("photos", 10))
  @ApiOperation({ summary: "Register FaceID" })
  async registerFaceID(
    @Param("id") id: string,
    @UploadedFiles() photos: Express.Multer.File[]
  ) {
    const result = await this.employeeService.registerFaceID(id, photos);

    return {
      status: "success",
      data: result,
      timestamp: new Date().toISOString(),
    };
  }

  @Get(":id/attendance")
  @UseGuards(EmployeeDataGuard)
  @ApiOperation({ summary: "Get attendance history" })
  async getAttendance(
    @Param("id") id: string,
    @Query() query: AttendanceQueryDto
  ) {
    const attendance = await this.employeeService.getAttendance(id, query);

    return {
      status: "success",
      data: attendance,
      timestamp: new Date().toISOString(),
    };
  }

  @Get("me/dashboard")
  @ApiOperation({ summary: "Get employee dashboard" })
  async getDashboard(@Req() req) {
    const dashboard = await this.employeeService.getDashboard(req.user.id);

    return {
      status: "success",
      data: dashboard,
      timestamp: new Date().toISOString(),
    };
  }
}
```

---

## 12. TESTING STRATEGY

### 12.1 Unit Tests

```typescript
// employee.service.spec.ts
describe("EmployeeService", () => {
  let service: EmployeeService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        EmployeeService,
        {
          provide: PrismaService,
          useValue: mockPrismaService,
        },
      ],
    }).compile();

    service = module.get<EmployeeService>(EmployeeService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe("create", () => {
    it("should create employee successfully", async () => {
      const dto = {
        firstName: "Aziz",
        lastName: "Rahimov",
        email: "aziz@company.uz",
        phone: "+998901234567",
        departmentId: "dept-001",
        positionId: "pos-001",
        employmentType: "FULL_TIME",
        workScheduleId: "schedule-001",
        startDate: "2025-01-15",
        salary: 5000000,
        accessLevel: 2,
      };

      const result = await service.create(dto);

      expect(result).toHaveProperty("id");
      expect(result.email).toBe(dto.email);
      expect(prisma.employee.create).toHaveBeenCalled();
    });

    it("should throw error for duplicate email", async () => {
      jest.spyOn(prisma.employee, "findUnique").mockResolvedValue({
        id: "existing",
      } as any);

      await expect(service.create({} as any)).rejects.toThrow(
        "Email allaqachon mavjud"
      );
    });
  });
});
```

---

## 13. DEPLOYMENT

### 13.1 Environment Variables

```bash
# .env.production

# FaceID
FACE_ENCRYPTION_KEY=your-32-byte-hex-key
ANONYMIZATION_SALT=your-random-salt
FACEID_CONFIDENCE_THRESHOLD=95
FACEID_QUALITY_THRESHOLD=80

# Leave Policy
DEFAULT_ANNUAL_LEAVE_DAYS=20
DEFAULT_SICK_LEAVE_DAYS=10
DEFAULT_PERSONAL_LEAVE_DAYS=3

# Attendance
LATE_GRACE_PERIOD_MINUTES=5
EARLY_LEAVE_GRACE_PERIOD_MINUTES=5
AUTO_CHECKOUT_HOURS=12

# Notifications
FCM_SERVER_KEY=your-fcm-key
PUSH_NOTIFICATION_ENABLED=true

# S3 Storage
AWS_S3_FACE_IMAGES_BUCKET=smartentry-face-images
```

### 13.2 Deployment Checklist

- [ ] FaceID models downloaded and deployed
- [ ] Face encryption keys generated
- [ ] S3 bucket for face images created
- [ ] FCM configured for push notifications
- [ ] Leave approval workflows configured
- [ ] Work schedules created
- [ ] Departments and positions set up
- [ ] Mobile app published
- [ ] Employee handbook prepared
- [ ] Privacy policy updated (GDPR/local compliance)

---

**End of RFC-008**

**Status:** Draft  
**Next Review:** 2025-01-20  
**Approval Required:** HR Director, Technical Lead, Legal Team  
**Contact:** tech@mbos-union.com

---

_This RFC provides complete specifications for the SmartEntry Pro HR Management System including employee management, FaceID integration, attendance tracking, and leave management._# SMARTENTRY PRO - RFC-008: HR MANAGEMENT SYSTEM

**RFC Number:** RFC-008  
**Title:** Human Resources and Employee Management System  
**Version:** 1.0  
**Date:** 2025-01-13  
**Status:** Draft  
**Authors:** Mbos-Union Development Team  
**Depends On:** RFC-001 (Authentication), RFC-007 (Turnstile)

---
