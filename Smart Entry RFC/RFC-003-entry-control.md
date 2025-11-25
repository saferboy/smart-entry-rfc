# SMARTENTRY PRO - RFC-003: ENTRY CONTROL SYSTEM

**RFC Number:** RFC-003  
**Title:** Entry Control and Turnstile Management System  
**Version:** 1.0  
**Date:** 2025-11-05  
**Status:** Draft  
**Authors:** Development Team  
**Depends On:** RFC-001 (Authentication), RFC-002 (Ticket Sales)

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [BUSINESS FLOW](#2-business-flow)
3. [API SPECIFICATIONS](#3-api-specifications)
4. [DATABASE SCHEMA](#4-database-schema)
5. [QR CODE VALIDATION](#5-qr-code-validation)
6. [FACEID INTEGRATION](#6-faceid-integration)
7. [TURNSTILE COMMUNICATION](#7-turnstile-communication)
8. [ERROR HANDLING](#8-error-handling)
9. [IMPLEMENTATION](#9-implementation)
10. [TESTING](#10-testing)
11. [PERFORMANCE](#11-performance)

---

## 1. OVERVIEW

### 1.1 Purpose

Turniketlar orqali kirish-chiqishni real-time nazorat qilish, QR kod va FaceID orqali identifikatsiya qilish tizimini tavsiflash.

### 1.2 Scope

- QR kod skanerlash va validatsiya
- FaceID yuz tanish tizimi (xodimlar uchun)
- Turniket boshqaruvi (ochish/yopish)
- Real-time kirish monitoring
- Davomat qayd etish
- Statistika va hisobotlar

### 1.3 System Requirements

- ✅ **Always Online**: Internet va server doim mavjud bo'lishi shart
- ✅ **Real-time Processing**: 500ms dan kam validatsiya vaqti
- ✅ **High Availability**: 99.9% uptime guarantee
- ✅ **Duplicate Prevention**: 10 soniya ichida takroriy scan oldini olish
- ✅ **Multi-turnstile Support**: Ko'p turniketlarni bir vaqtda boshqarish
- ✅ **WebSocket Updates**: Real-time dashboard yangilanish

### 1.4 Key Features

- ⚡ Ultra-fast validation (200-400ms QR, 1000-1500ms FaceID)
- 🔒 Encrypted QR codes (AES-256-GCM)
- 🤖 AI-powered face recognition (95%+ accuracy)
- 📊 Real-time statistics
- 🚨 Instant alerts va notifications
- 📱 WebSocket real-time updates

---

## 2. BUSINESS FLOW

### 2.1 QR Code Entry Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────┐
│              QR KOD ORQALI KIRISH JARAYONI                   │
│                    (ONLINE MODE ONLY)                        │
└─────────────────────────────────────────────────────────────┘

[START] → Mijoz turniketga yaqinlashadi
    ↓
[STEP 1: QR KOD SKANERLASH]
├─ Turnstile scanner biletni o'qiydi
├─ Time: ~100-200ms
├─ Scanner sends: encrypted QR data
├─ Via: TCP/UDP socket → Server
    ↓
[STEP 2: SERVER CONNECTION CHECK]
├─ Check internet connection
├─ Check server availability
│  └─ If NOT available → Show error: "Server bilan aloqa yo'q"
│     └─ LED: Yellow, Sound: Warning
│     └─ Action: DENY_ACCESS
│     └─ [END]
├─ Connection OK → Continue
    ↓
[STEP 3: DATA DECRYPTION]
├─ Server decrypts QR data
├─ Parse JSON payload
├─ Extract: {ticketNumber, categoryId, validUntil, signature}
├─ Verify signature integrity
├─ Time: ~30-50ms
    ↓
[STEP 4: DUPLICATE CHECK (Redis)]
├─ Key: `entry:scan:${qrCode}`
├─ Check if scanned in last 10 seconds
│  ├─ EXISTS → DENY (duplicate scan)
│  │   ├─ Reason: "DUPLICATE_SCAN"
│  │   ├─ Message: "Bilet hozirgina skanerlangan"
│  │   └─ Wait: 10 seconds
│  └─ NOT EXISTS → Continue
├─ Time: ~10ms
    ↓
[STEP 5: DATABASE LOOKUP]
├─ Query: SELECT * FROM Ticket WHERE ticketNumber = ?
├─ Use indexed search
├─ Include: category, seller, transaction
├─ Time: ~20-50ms
    ↓
[STEP 6: TICKET VALIDATION]
├─ Check 1: Ticket exists?
│  └─ NO → DENY (TICKET_NOT_FOUND)
│
├─ Check 2: Status = 'SOLD'?
│  ├─ CANCELLED → DENY (ticket cancelled)
│  ├─ REFUNDED → DENY (ticket refunded)
│  ├─ EXPIRED → DENY (ticket expired)
│  └─ USED (maxUsage reached) → DENY (already used)
│
├─ Check 3: Valid time range?
│  ├─ now < validFrom → DENY (not yet valid)
│  └─ now > validUntil → DENY (expired)
│
├─ Check 4: Usage count check
│  └─ usageCount >= maxUsage → DENY (limit reached)
│
├─ All checks passed → GRANT ACCESS
    ↓
[STEP 7: CREATE ENTRY RECORD]
├─ INSERT INTO Entry:
│  ├─ ticketId
│  ├─ turnstileId
│  ├─ type: 'ENTRANCE'
│  ├─ method: 'QR_CODE'
│  ├─ status: 'SUCCESS'
│  ├─ timestamp: NOW()
│  ├─ processedIn: elapsed_time
│  └─ ipAddress, deviceInfo
├─ Time: ~20-30ms
    ↓
[STEP 8: UPDATE TICKET]
├─ UPDATE Ticket SET:
│  ├─ usageCount = usageCount + 1
│  ├─ firstUsedAt = NOW() (if first use)
│  ├─ lastUsedAt = NOW()
│  └─ status = 'USED' (if usageCount >= maxUsage)
├─ Time: ~15-20ms
    ↓
[STEP 9: REDIS CACHE]
├─ SET `entry:scan:${qrCode}` = 1
├─ EXPIRE 10 seconds
├─ Prevent duplicate scans
├─ Time: ~5ms
    ↓
[STEP 10: TURNSTILE COMMAND]
├─ Send to turnstile hardware:
│  ├─ Command: OPEN
│  ├─ Duration: 3000ms
│  ├─ LED: GREEN
│  ├─ Sound: SUCCESS_BEEP
│  └─ Display: "Xush kelibsiz! [Customer name]"
├─ Protocol: TCP socket
├─ Time: ~30-50ms
    ↓
[STEP 11: REAL-TIME UPDATE]
├─ WebSocket broadcast:
│  ├─ Event: 'entry.created'
│  ├─ Data: entry + ticket details
│  └─ Clients: Dashboard, monitoring
├─ Time: ~10ms
    ↓
[STEP 12: STATISTICS UPDATE]
├─ Increment Redis counters:
│  ├─ Daily visitors: +1
│  ├─ Turnstile usage: +1
│  ├─ Hourly distribution: +1
│  └─ Current visitors: +1
├─ Time: ~10ms
    ↓
[STEP 13: RESPONSE]
├─ Return to turnstile:
│  ├─ Status: SUCCESS
│  ├─ Action: GRANT_ACCESS
│  ├─ Message: "Xush kelibsiz!"
│  ├─ Customer name (if available)
│  └─ Processing time: 245ms
│
├─ Total processing time: 200-400ms ✅
    ↓
[END] → Mijoz o'tadi, turniket 3s dan keyin yopiladi

═══════════════════════════════════════════════════════════════

DENIAL FLOW (Rad etilgan):

[Validation Failed at any step]
    ↓
[CREATE ENTRY RECORD]
├─ status: 'DENIED'
├─ denialReason: specific reason code
├─ timestamp: NOW()
    ↓
[TURNSTILE COMMAND]
├─ LED: RED
├─ Sound: ERROR_BEEP
├─ Stay: CLOSED
├─ Display: Error message
    ↓
[LOG INCIDENT]
├─ Save to database
├─ If repeated failures (3+ in 5min):
│  └─ Alert security staff
│  └─ WebSocket alert to dashboard
    ↓
[RESPONSE]
├─ Status: FAILED
├─ Action: DENY_ACCESS
├─ Reason: specific code
├─ Message: user-friendly UZ message
    ↓
[END] → Mijoz o'ta olmaydi

═══════════════════════════════════════════════════════════════

CONNECTION FAILURE HANDLING:

[Server unavailable detected]
    ↓
[TURNSTILE BEHAVIOR]
├─ LED: YELLOW (warning)
├─ Sound: BEEP_WARNING
├─ Display: "Tizim ishlamayapti"
├─ Action: STAY_CLOSED
    ↓
[ALERT NOTIFICATION]
├─ If configured: Send SMS to admin
├─ Email to technical team
├─ Dashboard alert (if connected)
    ↓
[WAIT FOR RECONNECTION]
├─ Keep trying every 5 seconds
├─ Show status on turnstile display
    ↓
[WHEN RECONNECTED]
├─ LED: GREEN flash
├─ Sound: SUCCESS_BEEP
├─ Display: "Tizim qayta ulandi"
├─ Resume normal operation
```

### 2.2 FaceID Entry Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────┐
│              FACEID ORQALI KIRISH JARAYONI                   │
│                    (ONLINE MODE ONLY)                        │
└─────────────────────────────────────────────────────────────┘

[START] → Xodim kameraga qaradi
    ↓
[STEP 1: CONNECTION CHECK]
├─ Check server connection
│  └─ If offline → Show: "Server bilan aloqa yo'q"
│     └─ [END]
    ↓
[STEP 2: FACE CAPTURE]
├─ Camera captures image
├─ Resolution: 1280x720 minimum
├─ Format: JPEG
├─ Size: ~300-500KB
├─ Time: ~100ms
    ↓
[STEP 3: IMAGE QUALITY CHECK]
├─ Check lighting (must be > 60%)
├─ Check blur (must be < 50%)
├─ Check face size (must be > 100x100px)
├─ If poor quality:
│  └─ Message: "Yoritish yetarli emas" or "Rasm xira"
│  └─ Action: Request retry (max 3 attempts)
│  └─ If 3 fails: Manual check required
├─ Time: ~50ms
    ↓
[STEP 4: FACE DETECTION (AI)]
├─ AI Model: MTCNN / RetinaFace
├─ Detect face in image
├─ Extract bounding box
├─ Confidence score > 90% required
├─ If no face detected:
│  └─ Message: "Yuz topilmadi"
│  └─ Retry (max 3 times)
├─ Time: ~200-300ms
    ↓
[STEP 5: FACE ALIGNMENT]
├─ Detect facial landmarks (68 points)
├─ Align face to standard pose
├─ Normalize image
├─ Crop to 112x112 or 224x224
├─ Time: ~100ms
    ↓
[STEP 6: FEATURE EXTRACTION (AI)]
├─ AI Model: FaceNet / ArcFace
├─ Input: Aligned face image
├─ Output: 128 or 512-D embedding vector
├─ This is the "face fingerprint"
├─ Time: ~300-500ms
    ↓
[STEP 7: DATABASE SEARCH]
├─ Compare with all employee embeddings
├─ Algorithm: Cosine similarity
├─ Formula: similarity = cos(θ) = A·B / (||A|| ||B||)
├─ Search optimization:
│  ├─ Use FAISS index (fast approximate search)
│  ├─ Or pre-filter by department/shift
│  ├─ Or use GPU acceleration
├─ Find best match where similarity > 0.95
├─ Time: ~100-300ms (depends on employee count)
    ↓
[STEP 8: IDENTITY VERIFICATION]
├─ Best match found?
│  ├─ NO → DENY (FACE_NOT_RECOGNIZED)
│  │   └─ Log failed attempt with photo
│  │   └─ After 3 fails: Alert security
│  └─ YES → Continue
│
├─ Confidence score > 95%?
│  ├─ YES → IDENTIFIED
│  └─ NO → DENY (LOW_CONFIDENCE)
│
├─ Result: Employee object + match score
    ↓
[STEP 9: EMPLOYEE STATUS CHECK]
├─ Check employee.status = 'ACTIVE'?
│  ├─ SUSPENDED → DENY (suspended employee)
│  ├─ TERMINATED → DENY (terminated employee)
│  ├─ ON_LEAVE → DENY (employee on vacation)
│  └─ ACTIVE → Continue
│
├─ Check work schedule (if configured):
│  └─ Is employee supposed to work today?
│  └─ Is it within work hours?
    ↓
[STEP 10: DETERMINE CHECK-IN/OUT]
├─ Query last entry today:
│  └─ SELECT * FROM Entry
│      WHERE employeeId = ?
│      AND DATE(timestamp) = TODAY
│      ORDER BY timestamp DESC
│      LIMIT 1
│
├─ Decision logic:
│  ├─ No entry today → CHECK_IN
│  ├─ Last entry type = 'ENTRANCE' → CHECK_OUT
│  └─ Last entry type = 'EXIT' → RE_ENTRANCE
├─ Time: ~30ms
    ↓
[STEP 11: ATTENDANCE CALCULATION]
├─ If CHECK_IN:
│  ├─ Get work schedule start time
│  ├─ Calculate: lateMinutes = now - scheduledStart
│  ├─ Status:
│  │   ├─ lateMinutes > 0 → LATE
│  │   ├─ lateMinutes < -15 → EARLY (came 15+ min early)
│  │   └─ else → ON_TIME
│  └─ Result: AttendanceType + lateMinutes
│
├─ If CHECK_OUT:
│  ├─ Get check-in time from Attendance
│  ├─ Calculate: workHours = (now - checkInTime) / 3600
│  ├─ Get scheduled work hours (e.g., 9 hours)
│  ├─ Calculate: overtimeHours = max(0, workHours - scheduledHours)
│  ├─ Calculate: earlyLeaveMinutes = max(0, scheduledEnd - now)
│  └─ Result: workHours, overtimeHours, earlyLeaveMinutes
├─ Time: ~20ms
    ↓
[STEP 12: CREATE ENTRY RECORD]
├─ INSERT INTO Entry:
│  ├─ employeeId
│  ├─ turnstileId
│  ├─ type: 'ENTRANCE' | 'EXIT'
│  ├─ method: 'FACE_ID'
│  ├─ status: 'SUCCESS'
│  ├─ faceMatchScore: 98.5
│  ├─ photoUrl: encrypted_storage_path
│  ├─ timestamp: NOW()
│  └─ processedIn: elapsed_time
├─ Time: ~30ms
    ↓
[STEP 13: UPDATE/CREATE ATTENDANCE]
├─ If CHECK_IN:
│  └─ UPSERT Attendance:
│     ├─ employeeId
│     ├─ date: TODAY
│     ├─ checkInTime: NOW()
│     ├─ type: 'PRESENT' | 'LATE'
│     ├─ lateMinutes: calculated
│     └─ isAutoCalculated: true
│
├─ If CHECK_OUT:
│  └─ UPDATE Attendance SET:
│     ├─ checkOutTime: NOW()
│     ├─ workHours: calculated
│     ├─ overtimeHours: calculated
│     └─ earlyLeaveMinutes: calculated
├─ Time: ~30ms
    ↓
[STEP 14: TURNSTILE COMMAND]
├─ Send command:
│  ├─ Command: OPEN
│  ├─ LED: GREEN
│  ├─ Sound: SUCCESS_BEEP
│  └─ Display: greeting message
│
├─ Greeting based on type:
│  ├─ CHECK_IN: "Xayrli tong, [Firstname]!"
│  └─ CHECK_OUT: "Xayr, [Firstname]!"
├─ Time: ~50ms
    ↓
[STEP 15: NOTIFICATIONS]
├─ WebSocket broadcast to HR dashboard:
│  ├─ Event: 'employee.entry'
│  ├─ Data: employee + attendance info
│  └─ Real-time attendance update
│
├─ If LATE (> 15 min):
│  └─ Send alert to supervisor
│
├─ Optional SMS/Email to employee (if configured)
├─ Time: ~20ms
    ↓
[STEP 16: RESPONSE]
├─ Return to turnstile:
│  ├─ Status: SUCCESS
│  ├─ Employee: name, department, position
│  ├─ Attendance: type, status, hours
│  ├─ Display: personalized message
│  └─ Processing time: 1250ms
│
├─ Total time: 1000-1500ms ✅
    ↓
[END] → Xodim o'tadi

═══════════════════════════════════════════════════════════════

FAILURE SCENARIOS:

[No Face Detected]
├─ Message: "Iltimos kameraga to'g'ri qarang"
├─ Action: Retry
├─ Max retries: 3
└─ After 3 fails: Manual check required

[Low Quality Image]
├─ Message: "Yoritish yetarli emas" or "Rasm aniq emas"
├─ Suggestion: "Yaxshiroq yoritilgan joyga o'ting"
├─ Action: Retry
└─ Max retries: 3

[Face Not Recognized]
├─ Message: "Yuz tanilmadi"
├─ Match score: < 95%
├─ Log: Failed attempt with encrypted photo
├─ Action: Retry (max 3 times)
└─ After 3 fails:
   ├─ Alert security staff
   ├─ Show: "Qo'lda kiriting yoki admin chaqiring"
   └─ Log incident for investigation

[Employee Not Active]
├─ Message: "Sizda kirish huquqi yo'q"
├─ Submessage: "HR bo'limi bilan bog'laning"
├─ Status: SUSPENDED / TERMINATED / ON_LEAVE
├─ Log: Attempted access
└─ Notify: HR department via email

[Server Connection Lost During Process]
├─ Show: "Server bilan aloqa uzildi"
├─ Action: DENY_ACCESS
├─ LED: YELLOW
└─ Wait for reconnection
```

---

## 3. API SPECIFICATIONS

### 3.1 Validate QR Code Entry

#### **POST** `/api/v1/entries/validate-qr`

**Description:**  
QR kod orqali biletni tekshirish va kirishga ruxsat berish. **Server online bo'lishi shart!**

**Headers:**

```http
Authorization: Bearer {accessToken}
X-Turnstile-ID: {turnstileId}
X-Device-Info: {deviceInfo}
```

**Request Body:**

```typescript
interface ValidateQRDto {
  qrData: string; // Required - Encrypted QR code data
  turnstileId: string; // Required - UUID
  entryType: "ENTRANCE" | "EXIT"; // Required
}
```

**Example Request:**

```json
{
  "qrData": "a8f5c9d1:3f7e2b8a:9c4d1f6e8a2b5c3d7e9f0a1b2c3d4e5f...",
  "turnstileId": "550e8400-e29b-41d4-a716-446655440050",
  "entryType": "ENTRANCE"
}
```

**Success Response (200 OK) - Access Granted:**

```json
{
  "status": "success",
  "data": {
    "valid": true,
    "action": "GRANT_ACCESS",
    "entry": {
      "id": "750e8400-e29b-41d4-a716-446655440100",
      "type": "ENTRANCE",
      "method": "QR_CODE",
      "status": "SUCCESS",
      "timestamp": "2025-11-05T14:30:15.234Z",
      "processedIn": 245
    },
    "ticket": {
      "id": "650e8400-e29b-41d4-a716-446655440100",
      "ticketNumber": "TKT-20251105-00001",
      "category": {
        "name": "Kattalar uchun",
        "type": "SINGLE"
      },
      "customerName": "Akmal Toshmatov",
      "usageCount": 1,
      "maxUsage": 1,
      "remainingUsage": 0
    },
    "turnstile": {
      "command": "OPEN",
      "duration": 3000,
      "led": "green",
      "sound": "success"
    },
    "display": {
      "message": "Xush kelibsiz!",
      "customerName": "Akmal Toshmatov",
      "color": "green"
    }
  },
  "timestamp": "2025-11-05T14:30:15.479Z"
}
```

**Error Response (200 OK) - Access Denied:**

```json
{
  "status": "success",
  "data": {
    "valid": false,
    "action": "DENY_ACCESS",
    "reason": "TICKET_EXPIRED",
    "entry": {
      "id": "750e8400-e29b-41d4-a716-446655440101",
      "type": "ENTRANCE",
      "method": "QR_CODE",
      "status": "DENIED",
      "denialReason": "Bilet muddati tugagan",
      "timestamp": "2025-11-05T14:30:15.234Z",
      "processedIn": 189
    },
    "ticket": {
      "ticketNumber": "TKT-20251104-00099",
      "status": "EXPIRED",
      "validUntil": "2025-11-04T23:59:59.000Z"
    },
    "turnstile": {
      "command": "STAY_CLOSED",
      "led": "red",
      "sound": "error"
    },
    "display": {
      "message": "Bilet muddati tugagan",
      "submessage": "Iltimos yangi bilet sotib oling",
      "color": "red"
    }
  },
  "timestamp": "2025-11-05T14:30:15.423Z"
}
```

**All Denial Reason Codes:**

| Code                  | Message UZ                | HTTP Status |
| --------------------- | ------------------------- | ----------- |
| `INVALID_QR`          | Noto'g'ri QR kod          | 200         |
| `TICKET_NOT_FOUND`    | Bilet topilmadi           | 200         |
| `TICKET_CANCELLED`    | Bilet bekor qilingan      | 200         |
| `TICKET_REFUNDED`     | Bilet qaytarilgan         | 200         |
| `TICKET_EXPIRED`      | Bilet muddati tugagan     | 200         |
| `NOT_YET_VALID`       | Bilet hali faol emas      | 200         |
| `ALREADY_USED`        | Bilet ishlatilgan         | 200         |
| `USAGE_LIMIT_REACHED` | Kirish limiti tugagan     | 200         |
| `DUPLICATE_SCAN`      | Takroriy skanerlash (10s) | 200         |

**Error Response (503 Service Unavailable) - Server Offline:**

```json
{
  "status": "error",
  "error": {
    "code": "SERVER_UNAVAILABLE",
    "message": "Server bilan aloqa yo'q",
    "details": {
      "suggestion": "Internetni tekshiring yoki administratorga murojaat qiling",
      "lastOnline": "2025-11-05T14:25:00.000Z"
    }
  },
  "timestamp": "2025-11-05T14:30:15.234Z"
}
```

---

### 3.2 Validate FaceID Entry

#### **POST** `/api/v1/entries/validate-faceid`

**Description:**  
Yuz tanish orqali xodimni identifikatsiya qilish va kirishga ruxsat berish.

**Request Body:**

```typescript
interface ValidateFaceIDDto {
  faceImage: string; // Required - Base64 encoded JPEG
  turnstileId: string; // Required - UUID
  entryType: "ENTRANCE" | "EXIT"; // Required
}
```

**Example Request:**

```json
{
  "faceImage": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD...",
  "turnstileId": "550e8400-e29b-41d4-a716-446655440050",
  "entryType": "ENTRANCE"
}
```

**Success Response (200 OK) - Employee Identified (Check-In):**

```json
{
  "status": "success",
  "data": {
    "valid": true,
    "action": "GRANT_ACCESS",
    "entry": {
      "id": "850e8400-e29b-41d4-a716-446655440200",
      "type": "ENTRANCE",
      "method": "FACE_ID",
      "status": "SUCCESS",
      "faceMatchScore": 98.5,
      "timestamp": "2025-11-05T08:30:00.000Z",
      "processedIn": 1250
    },
    "employee": {
      "id": "450e8400-e29b-41d4-a716-446655440400",
      "employeeNumber": "EMP-001",
      "firstName": "Akmal",
      "lastName": "Karimov",
      "department": {
        "name": "IT Bo'limi"
      },
      "position": {
        "name": "Senior Developer"
      }
    },
    "attendance": {
      "type": "CHECK_IN",
      "time": "2025-11-05T08:30:00.000Z",
      "status": "ON_TIME",
      "scheduledStart": "2025-11-05T09:00:00.000Z",
      "earlyMinutes": 30
    },
    "turnstile": {
      "command": "OPEN",
      "duration": 3000,
      "led": "green",
      "sound": "success"
    },
    "display": {
      "greeting": "Xayrli tong, Akmal!",
      "message": "30 daqiqa erta keldingiz",
      "color": "green"
    }
  },
  "timestamp": "2025-11-05T08:30:01.250Z"
}
```

**Success Response - Check Out:**

```json
{
  "status": "success",
  "data": {
    "valid": true,
    "action": "GRANT_ACCESS",
    "entry": {
      "type": "EXIT",
      "method": "FACE_ID",
      "status": "SUCCESS",
      "faceMatchScore": 97.8
    },
    "employee": {
      "firstName": "Akmal",
      "lastName": "Karimov"
    },
    "attendance": {
      "type": "CHECK_OUT",
      "time": "2025-11-05T18:15:00.000Z",
      "workHours": 9.75,
      "normalHours": 9.0,
      "overtimeHours": 0.75
    },
    "display": {
      "greeting": "Xayr, Akmal!",
      "message": "Bugun 9.75 soat ishladingiz",
      "submessage": "45 daqiqa ortiqcha",
      "color": "blue"
    }
  }
}
```

**Error Response - Face Not Recognized:**

```json
{
  "status": "success",
  "data": {
    "valid": false,
    "action": "DENY_ACCESS",
    "reason": "FACE_NOT_RECOGNIZED",
    "entry": {
      "status": "DENIED",
      "denialReason": "Yuz tanilmadi",
      "faceMatchScore": 62.3
    },
    "display": {
      "message": "Yuz tanilmadi",
      "submessage": "Qayta urinib ko'ring (qolgan: 2)",
      "color": "red"
    },
    "attemptCount": 1,
    "maxAttempts": 3
  }
}
```

**Error Response - No Face Detected:**

```json
{
  "status": "error",
  "error": {
    "code": "NO_FACE_DETECTED",
    "message": "Rasmda yuz aniqlanmadi",
    "details": {
      "suggestion": "Iltimos kameraga to'g'ri qarang",
      "imageQuality": {
        "lighting": 45,
        "blur": 65,
        "minRequired": { "lighting": 60, "blur": 50 }
      }
    }
  },
  "timestamp": "2025-11-05T08:30:00.234Z"
}
```

**Error Response - Employee Not Active:**

```json
{
  "status": "success",
  "data": {
    "valid": false,
    "action": "DENY_ACCESS",
    "reason": "EMPLOYEE_NOT_ACTIVE",
    "employee": {
      "fullName": "Vali Valiyev",
      "status": "SUSPENDED"
    },
    "display": {
      "message": "Sizda kirish huquqi yo'q",
      "submessage": "HR bo'limi bilan bog'laning",
      "color": "red"
    }
  }
}
```

---

### 3.3 Get Entry Statistics

#### **GET** `/api/v1/entries/statistics`

**Query Parameters:**

```typescript
interface EntryStatsQuery {
  period?: "today" | "week" | "month" | "custom";
  startDate?: string; // ISO 8601
  endDate?: string;
  turnstileId?: string;
  method?: "QR_CODE" | "FACE_ID";
}
```

**Example Request:**

```http
GET /api/v1/entries/statistics?period=today
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "period": "today",
    "date": "2025-11-05",
    "summary": {
      "totalEntries": 1547,
      "totalExits": 1289,
      "currentVisitors": 258,
      "peakHour": "14:00-15:00",
      "peakVisitors": 892,
      "avgProcessingTime": 287
    },
    "byMethod": {
      "QR_CODE": {
        "count": 1420,
        "percentage": 91.8,
        "avgProcessingTime": 245
      },
      "FACE_ID": {
        "count": 127,
        "percentage": 8.2,
        "avgProcessingTime": 1180
      }
    },
    "byTurnstile": [
      {
        "turnstileId": "550e8400-e29b-41d4-a716-446655440050",
        "name": "Gate 1 - Main Entrance",
        "entries": 892,
        "exits": 734,
        "denials": 12,
        "successRate": 98.7,
        "isOnline": true
      }
    ],
    "hourlyDistribution": [
      { "hour": "08:00", "entries": 245, "exits": 12 },
      { "hour": "09:00", "entries": 398, "exits": 45 },
      { "hour": "14:00", "entries": 456, "exits": 389 }
    ],
    "denials": {
      "total": 23,
      "byReason": {
        "TICKET_EXPIRED": 12,
        "ALREADY_USED": 6,
        "DUPLICATE_SCAN": 3,
        "FACE_NOT_RECOGNIZED": 2
      }
    }
  },
  "timestamp": "2025-11-05T15:00:00.000Z"
}
```

---

## 4. DATABASE SCHEMA

### 4.1 Entry Model

```prisma
model Entry {
  id              String      @id @default(uuid())    // Kirish yozuvi uchun unikal ID
  ticketId        String?   // Agar kirish chipta orqali bo‘lsa → Ticket bilan bog‘lanadi
  employeeId      String?   // Agar kirish FaceID bilan xodim tomonidan bo‘lsa → Employee bilan bog‘lanadi
  turnstileId     String    // Qaysi turniket orqali kirilganini ko‘rsatadi
  type            EntryType     // Kirish yoki chiqish turi (ENTRANCE / EXIT / RE_ENTRANCE)
  method          EntryMethod   // Identifikatsiya turi (QR_CODE, FACE_ID, CARD, MANUAL)
  status          EntryStatus   // Kirish yakuni (SUCCESS, FAILED, DENIED, SUSPICIOUS)
  faceMatchScore  Decimal?      @db.Decimal(5, 2)   // Yuz tanishdagi o‘xshashlik foizi (faqat FACE_ID uchun)
  qrCodeData      String?     // Dekodlangan QR ma’lumot (audit + offline qayta tekshirish uchun)
  denialReason    String?     // Agar rad etilgan bo‘lsa — sababi (masalan: "TICKET_EXPIRED")
  ipAddress       String?     // Kirishni qayd qilgan qurilmaning IP manzili
  deviceInfo      String?     // Qurilma modeli / OS / ilova versiyasi haqida info
  photoUrl        String?     // FaceID holatida surat saqlanadigan joy (encrypted storage path)
  timestamp       DateTime      @default(now())  // Kirish/chiqish sodir bo‘lgan vaqt
  processedIn     Int?        // Tasdiqlash jarayoni qancha vaqt olgan (ms)
  ticket          Ticket?       @relation(fields: [ticketId], references: [id])  // Ticket bilan bog‘lanish (agar mavjud bo‘lsa)
  employee        Employee?     @relation(fields: [employeeId], references: [id])  // Employee bilan bog‘lanish (agar mavjud bo‘lsa)
  turnstile       Turnstile     @relation(fields: [turnstileId], references: [id])  // Qaysi turniket bo‘lganini ko‘rsatadi

  @@index([ticketId])
  @@index([employeeId])
  @@index([turnstileId])
  @@index([status])
  @@index([timestamp])
  @@index([method])
  @@index([type])
}

enum EntryType {
  ENTRANCE      // Kirish
  EXIT          // Chiqish
  RE_ENTRANCE   // Takroriy kirish
}

enum EntryMethod {
  QR_CODE       // QR kod
  FACE_ID       // Yuz tanish
  MANUAL        // Qo'lda
  CARD          // Karta
}

enum EntryStatus {
  SUCCESS       // Muvaffaqiyatli
  FAILED        // Muvaffaqiyatsiz
  DENIED        // Rad etilgan
  SUSPICIOUS    // Shubhali
}
```

### 4.2 Turnstile Model

```prisma
model Turnstile {
  id              String    @id @default(uuid()) // Turniket uchun unikal ID
  name            String                        // Turniket nomi (masalan: “Kirish 1 (Bosh eshik)”)
  location        String                        // Turniket joylashuv manzili yoki zonasi
  type            String                        // ENTRANCE / EXIT / BIDIRECTIONAL (faqat kirish, faqat chiqish yoki ikkala yo‘nalish)
  ipAddress       String                        // Turniketning lokal yoki global IP manzili
  port            Int       @default(8080)      // Turniket bilan TCP orqali aloqa porti
  macAddress      String?                       // Tarmoqdagi unikal MAC manzil (identifikatsiya uchun)
  firmwareVersion String?                       // Turniketdagi dasturiy ta’minot versiyasi
  isOnline        Boolean   @default(true)      // Turniket hozir online yoki yo‘q (heartbeat orqali yangilanadi)
  isActive        Boolean   @default(true)      // Turniket tizimda faollashtirilgan yoki o‘chirib qo‘yilgan
  openDuration    Int       @default(3000)      // Turniket necha millisekund davomida ochiq turadi
  ledEnabled      Boolean   @default(true)      // Turniketdagi LED indikatorlar ishlatiladimi
  soundEnabled    Boolean   @default(true)      // Signal ovozlar yoqilganmi
  lastPingAt      DateTime?                     // Turniketning serverga oxirgi bog‘langan vaqti
  lastMaintenanceAt DateTime?                   // Oxirgi texnik xizmat ko‘rish sanasi
  nextMaintenanceAt DateTime?                   // Keyingi rejalashtirilgan texnik xizmat muddati
  metadata        Json?                         // Qo‘shimcha moslamalar parametrlari (dinamik sozlamalar)
  notes           String?                       // Admin tomonidan yozilgan izoh
  createdAt       DateTime  @default(now())     // Yaratilgan sana
  updatedAt       DateTime  @updatedAt          // Har qanday o‘zgarishda avtomatik yangilanadi
  entries         Entry[]                       // Ushbu turniket orqali amalga oshirilgan barcha kirish/chiqishlar ro‘yxati
  alerts          Alert[]                       // Turniketga tegishli ogohlantirishlar
}

```

### 4.3 Attendance Model

```prisma
model Attendance {
  id                String          @id @default(uuid())    // Davomat yozuvi ID
  employeeId        String                                  // Qaysi xodimga tegishli
  date              DateTime        @db.Date                // Davomat sanasi (kunlik)
  checkInTime       DateTime?       // Xodim birinchi kirgan vaqt
  checkOutTime      DateTime?       // Xodim chiqib ketgan vaqt
  type              AttendanceType  @default(PRESENT)   // Davomat statusi (kelgan, kechikkan, yarim kun va h.k.)
  workHours         Decimal?        @db.Decimal(5, 2)   // Hisoblangan ish soatlari (check-in/out asosida)
  overtimeHours     Decimal?        @db.Decimal(5, 2)   // Qo‘shimcha ishlagan soatlar
  lateMinutes       Int?            // Necha daqiqa kechikkan
  earlyLeaveMinutes Int?            // Necha daqiqa oldin ketgan
  notes             String?         // HR yoki boshqaruv tomonidan izoh
  isAutoCalculated  Boolean         @default(true)     // Sistemaning o'zi hisoblab chiqganmi yoki qo‘lda kiritilganmi
  createdAt         DateTime        @default(now())   // Yaratilgan vaqt
  updatedAt         DateTime        @updatedAt        // Yangilangan vaqt
  employee          Employee        @relation(fields: [employeeId], references: [id], onDelete: Cascade)// Xodim bilan bog‘lanish
  @@unique([employeeId, date])      // Har xodim uchun bir kunda bitta yozuv
  @@index([date])
  @@index([type])
}

enum AttendanceType {
  PRESENT       // Har kuni normal kelgan
  ABSENT        // Umuman kelmagan
  LATE          // Kechikkan
  EARLY_LEAVE   // Erta ketgan
  HALF_DAY      // Yarim kun ishlagan
  SICK_LEAVE    // Kasallik bo‘yicha yo‘qlik
  VACATION      // Ta'tilda
  BUSINESS_TRIP // Xizmat safarida
}
```

---

## 5. QR CODE VALIDATION

### 5.1 QR Data Structure

```typescript
interface QRCodePayload {
  t: string; // ticketNumber
  c: string; // categoryId
  v: number; // validUntil (timestamp)
  s: number; // issued timestamp
}

// Example
const payload: QRCodePayload = {
  t: "TKT-20251105-00001",
  c: "550e8400-e29b-41d4-a716-446655440001",
  v: 1730841599000, // Nov 5, 2025 23:59:59
  s: 1730755200000, // Nov 5, 2025 10:00:00
};

// Encryption
const jsonString = JSON.stringify(payload);
const encrypted = encryptionService.encrypt(jsonString);
// Result: "iv:authTag:encryptedData"
```

### 5.2 Validation Algorithm

```typescript
async function validateQRCode(
  qrData: string,
  turnstileId: string
): Promise<ValidationResult> {
  const startTime = Date.now();

  // Step 1: Decrypt (30-50ms)
  const  decrypted = encryptionService.decrypt(qrData);
  const payload: QRCodePayload = JSON.parse(decrypted);

  // Step 2: Duplicate check (Redis - 10ms)
  const cacheKey = `entry:scan:${qrData}`;
  if (await redis.exists(cacheKey)) {
    return { valid: false, reason: "DUPLICATE_SCAN" };
  }

  // Step 3: Database lookup (20-50ms)
  const ticket = await prisma.ticket.findUnique({
    where: { ticketNumber: payload.t },
    include: { category: true },
  });

  if (!ticket) {
    return { valid: false, reason: "TICKET_NOT_FOUND" };
  }

  // Step 4: Status validation
  if (ticket.status === "CANCELLED") {
    return { valid: false, reason: "TICKET_CANCELLED" };
  }

  if (ticket.status === "REFUNDED") {
    return { valid: false, reason: "TICKET_REFUNDED" };
  }

  // Step 5: Time validation
  const now = new Date();
  if (now < ticket.validFrom) {
    return { valid: false, reason: "NOT_YET_VALID" };
  }

  if (now > ticket.validUntil) {
    return { valid: false, reason: "TICKET_EXPIRED" };
  }

  // Step 6: Usage validation
  if (ticket.usageCount >= ticket.maxUsage) {
    return { valid: false, reason: "ALREADY_USED" };
  }

  // Step 7: Create entry
  const entry = await prisma.entry.create({
    data: {
      ticketId: ticket.id,
      turnstileId,
      type: "ENTRANCE",
      method: "QR_CODE",
      status: "SUCCESS",
      timestamp: new Date(),
      processedIn: Date.now() - startTime,
    },
  });

  // Step 8: Update ticket
  await prisma.ticket.update({
    where: { id: ticket.id },
    data: {
      usageCount: { increment: 1 },
      firstUsedAt: ticket.firstUsedAt || new Date(),
      lastUsedAt: new Date(),
      status: ticket.usageCount + 1 >= ticket.maxUsage ? "USED" : ticket.status,
    },
  });

  // Step 9: Cache to prevent duplicate
  await redis.setex(cacheKey, 10, "1");

  // Step 10: Send turnstile command
  await turnstileService.grantAccess(turnstileId, ticket.customerName);

  // Step 11: WebSocket update
  websocketGateway.broadcastEntry(entry, ticket);

  return {
    valid: true,
    action: "GRANT_ACCESS",
    entry,
    ticket,
    processedIn: Date.now() - startTime,
  };
}
```

---

## 6. FACEID INTEGRATION

### 6.1 Face Recognition Pipeline

```typescript
class FaceRecognitionService {
  private faceDetector: MTCNN;
  private faceRecognizer: FaceNet;

  async recognizeFace(imageBase64: string): Promise<RecognitionResult> {
    const startTime = Date.now();

    // Step 1: Decode image (50ms)
    const imageBuffer = Buffer.from(imageBase64.split(",")[1], "base64");

    // Step 2: Detect face (200-300ms)
    const detection = await this.faceDetector.detect(imageBuffer);

    if (!detection.detected || detection.confidence < 0.9) {
      throw new NoFaceDetectedException();
    }

    // Step 3: Check quality (50ms)
    const quality = await this.assessQuality(detection.face);

    if (quality.lighting < 0.6) {
      throw new PoorQualityException("Yoritish yetarli emas");
    }

    // Step 4: Align face (100ms)
    const aligned = await this.alignFace(detection.face);

    // Step 5: Extract features (300-500ms)
    const embedding = await this.faceRecognizer.extract(aligned);
    // Result: Float32Array[512]

    // Step 6: Search in database (100-300ms)
    const employees = await prisma.employee.findMany({
      where: { status: "ACTIVE" },
      select: { id: true, faceEmbedding: true },
    });

    let bestMatch = null;
    let bestScore = 0;

    for (const emp of employees) {
      const score = this.cosineSimilarity(
        embedding,
        new Float32Array(emp.faceEmbedding)
      );

      if (score > bestScore) {
        bestScore = score;
        bestMatch = emp;
      }
    }

    if (!bestMatch || bestScore < 0.95) {
      throw new FaceNotRecognizedException();
    }

    // Step 7: Get full employee data
    const employee = await prisma.employee.findUnique({
      where: { id: bestMatch.id },
      include: { user: true, department: true, position: true },
    });

    return {
      employee,
      matchScore: bestScore * 100,
      processedIn: Date.now() - startTime,
    };
  }

  private cosineSimilarity(a: Float32Array, b: Float32Array): number {
    let dotProduct = 0;
    let normA = 0;
    let normB = 0;

    for (let i = 0; i < a.length; i++) {
      dotProduct += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }

    return dotProduct / (Math.sqrt(normA) * Math.sqrt(normB));
  }
}
```

---

## 7. TURNSTILE COMMUNICATION

### 7.1 Connection Management

```typescript
class TurnstileService {
  private connections: Map<string, Socket> = new Map();

  async connectTurnstile(turnstile: Turnstile): Promise<void> {
    const socket = new Socket();

    socket.connect(turnstile.port, turnstile.ipAddress, () => {
      console.log(`✅ Connected: ${turnstile.name}`);
      this.connections.set(turnstile.id, socket);
      this.updateStatus(turnstile.id, true);
    });

    socket.on("error", (error) => {
      console.error(`❌ Error: ${turnstile.name}`, error);
      this.updateStatus(turnstile.id, false);

      // Alert admin
      this.createAlert({
        type: "TURNSTILE_OFFLINE",
        severity: "HIGH",
        turnstileId: turnstile.id,
        message: `Turniket "${turnstile.name}" ishlamayapti`,
      });
    });

    socket.on("close", () => {
      console.log(`🔌 Disconnected: ${turnstile.name}`);
      this.connections.delete(turnstile.id);
      this.updateStatus(turnstile.id, false);
    });
  }

  async sendCommand(
    turnstileId: string,
    command: TurnstileCommand
  ): Promise<void> {
    const socket = this.connections.get(turnstileId);

    if (!socket) {
      throw new TurnstileOfflineException(turnstileId);
    }

    const packet = this.buildPacket(command);

    return new Promise((resolve, reject) => {
      socket.write(packet, (error) => {
        if (error) reject(error);
        else resolve();
      });
    });
  }

  async grantAccess(turnstileId: string, customerName?: string) {
    await this.sendCommand(turnstileId, {
      type: "OPEN",
      duration: 3000,
      led: "green",
      sound: true,
      display: customerName
        ? `Xush kelibsiz, ${customerName}!`
        : "Xush kelibsiz!",
    });
  }

  async denyAccess(turnstileId: string, message: string) {
    await this.sendCommand(turnstileId, {
      type: "STAY_CLOSED",
      led: "red",
      sound: true,
      display: message,
    });
  }
}
```

---

## 8. ERROR HANDLING

### 8.1 Custom Exceptions

```typescript
export class NoFaceDetectedException extends HttpException {
  constructor() {
    super(
      {
        status: "error",
        error: {
          code: "NO_FACE_DETECTED",
          message: "Rasmda yuz aniqlanmadi",
          details: {
            suggestion: "Iltimos kameraga to'g'ri qarang",
          },
        },
      },
      400
    );
  }
}

export class FaceNotRecognizedException extends HttpException {
  constructor() {
    super(
      {
        status: "error",
        error: {
          code: "FACE_NOT_RECOGNIZED",
          message: "Yuz tanilmadi",
          details: {
            maxAttempts: 3,
            suggestion: "Qayta urinib ko'ring",
          },
        },
      },
      401
    );
  }
}

export class TurnstileOfflineException extends HttpException {
  constructor(turnstileId: string) {
    super(
      {
        status: "error",
        error: {
          code: "TURNSTILE_OFFLINE",
          message: "Turniket ishlamayapti",
          details: { turnstileId },
        },
      },
      503
    );
  }
}

export class ServerUnavailableException extends HttpException {
  constructor() {
    super(
      {
        status: "error",
        error: {
          code: "SERVER_UNAVAILABLE",
          message: "Server bilan aloqa yo'q",
          details: {
            suggestion: "Internetni tekshiring",
          },
        },
      },
      503
    );
  }
}
```

---

## 9. IMPLEMENTATION

### 9.1 Entry Service (Complete)

```typescript
@Injectable()
export class EntriesService {
  constructor(
    private prisma: PrismaService,
    private encryptionService: EncryptionService,
    private faceService: FaceRecognitionService,
    private turnstileService: TurnstileService,
    private websocketGateway: WebSocketGateway,
    @Inject("REDIS_CLIENT") private redis: Redis
  ) {}

  async validateQREntry(
    dto: ValidateQRDto,
    requestInfo: RequestInfo
  ): Promise<EntryValidationResult> {
    const startTime = Date.now();

    try {
      // Decrypt QR
      const payload = this.parseQRData(dto.qrData);

      // Check duplicate
      await this.checkDuplicate(dto.qrData);

      // Find and validate ticket
      const ticket = await this.findAndValidateTicket(payload);

      // Create entry
      const entry = await this.createEntry({
        ticketId: ticket.id,
        turnstileId: dto.turnstileId,
        type: dto.entryType,
        method: "QR_CODE",
        status: "SUCCESS",
        timestamp: new Date(),
        processedIn: Date.now() - startTime,
      });

      // Update ticket
      await this.updateTicketUsage(ticket);

      // Cache
      await this.cacheScan(dto.qrData);

      // Turnstile command
      await this.turnstileService.grantAccess(
        dto.turnstileId,
        ticket.customerName
      );

      // WebSocket
      this.websocketGateway.broadcastEntry(entry, ticket);

      // Statistics
      await this.updateStats(entry);

      return {
        valid: true,
        action: "GRANT_ACCESS",
        entry,
        ticket,
        display: {
          message: "Xush kelibsiz!",
          customerName: ticket.customerName,
          color: "green",
        },
      };
    } catch (error) {
      return this.handleValidationError(error, dto, startTime);
    }
  }

  async validateFaceIDEntry(
    dto: ValidateFaceIDDto,
    requestInfo: RequestInfo
  ): Promise<EntryValidationResult> {
    const startTime = Date.now();

    try {
      // Recognize face
      const recognition = await this.faceService.recognizeFace(dto.faceImage);

      // Validate employee
      await this.validateEmployeeStatus(recognition.employee);

      // Determine check-in/out
      const attendanceType = await this.determineAttendanceType(
        recognition.employee.id,
        dto.entryType
      );

      // Create entry
      const entry = await this.createEntry({
        employeeId: recognition.employee.id,
        turnstileId: dto.turnstileId,
        type: dto.entryType,
        method: "FACE_ID",
        status: "SUCCESS",
        faceMatchScore: recognition.matchScore,
        timestamp: new Date(),
        processedIn: Date.now() - startTime,
      });

      // Update attendance
      const attendance = await this.updateAttendance(
        recognition.employee.id,
        attendanceType,
        new Date()
      );

      // Turnstile command
      await this.turnstileService.grantAccess(
        dto.turnstileId,
        recognition.employee.firstName
      );

      // WebSocket
      this.websocketGateway.broadcastEmployeeEntry(entry, recognition.employee);

      return {
        valid: true,
        action: "GRANT_ACCESS",
        entry,
        employee: recognition.employee,
        attendance,
        display: {
          greeting: this.getGreeting(
            attendanceType,
            recognition.employee.firstName
          ),
          message: this.getAttendanceMessage(attendance),
          color: "green",
        },
      };
    } catch (error) {
      return this.handleFaceIDError(error, dto, startTime);
    }
  }

  private async updateAttendance(
    employeeId: string,
    type: "CHECK_IN" | "CHECK_OUT",
    time: Date
  ): Promise<Attendance> {
    const date = new Date(time);
    date.setHours(0, 0, 0, 0);

    if (type === "CHECK_IN") {
      const employee = await this.prisma.employee.findUnique({
        where: { id: employeeId },
      });

      const schedule = employee.workSchedule as any;
      const scheduledStart = new Date(time);
      scheduledStart.setHours(schedule.startHour || 9, 0, 0, 0);

      const lateMinutes =
        time > scheduledStart
          ? Math.floor((time.getTime() - scheduledStart.getTime()) / 60000)
          : 0;

      return await this.prisma.attendance.upsert({
        where: { employeeId_date: { employeeId, date } },
        create: {
          employeeId,
          date,
          checkInTime: time,
          type: lateMinutes > 0 ? "LATE" : "PRESENT",
          lateMinutes: lateMinutes || null,
        },
        update: {
          checkInTime: time,
          type: lateMinutes > 0 ? "LATE" : "PRESENT",
          lateMinutes: lateMinutes || null,
        },
      });
    } else {
      const attendance = await this.prisma.attendance.findUnique({
        where: { employeeId_date: { employeeId, date } },
      });

      const workHours =
        (time.getTime() - attendance.checkInTime.getTime()) / 3600000;
      const scheduledHours = 9;
      const overtime = Math.max(0, workHours - scheduledHours);

      return await this.prisma.attendance.update({
        where: { employeeId_date: { employeeId, date } },
        data: {
          checkOutTime: time,
          workHours: Math.round(workHours * 100) / 100,
          overtimeHours: overtime > 0 ? Math.round(overtime * 100) / 100 : null,
        },
      });
    }
  }
}
```

---

## 10. TESTING

```typescript
describe("EntriesService", () => {
  it("should grant access for valid QR code", async () => {
    const result = await service.validateQREntry({
      qrData: "valid-encrypted-data",
      turnstileId: "turnstile-id",
      entryType: "ENTRANCE",
    });

    expect(result.valid).toBe(true);
    expect(result.action).toBe("GRANT_ACCESS");
  });

  it("should deny access for expired ticket", async () => {
    // Mock expired ticket
    const result = await service.validateQREntry(dto);

    expect(result.valid).toBe(false);
    expect(result.reason).toBe("TICKET_EXPIRED");
  });

  it("should prevent duplicate scan", async () => {
    // First scan
    await service.validateQREntry(dto);

    // Second scan within 10 seconds
    const result = await service.validateQREntry(dto);

    expect(result.valid).toBe(false);
    expect(result.reason).toBe("DUPLICATE_SCAN");
  });
});
```

---

## 11. PERFORMANCE

### 11.1 Target Metrics

| Operation          | Target   | P95      |
| ------------------ | -------- | -------- |
| QR Validation      | < 500ms  | < 800ms  |
| FaceID Recognition | < 1500ms | < 2000ms |
| Database Query     | < 50ms   | < 100ms  |
| Redis Operation    | < 10ms   | < 20ms   |
| Turnstile Command  | < 50ms   | < 100ms  |

### 11.2 Optimization

```sql
-- Critical indexes
CREATE INDEX idx_entry_timestamp ON "Entry"("timestamp" DESC);
CREATE INDEX idx_ticket_number_status ON "Ticket"("ticketNumber", "status");
CREATE INDEX idx_attendance_emp_date ON "Attendance"("employeeId", "date");
```

---

## 12. DEPLOYMENT CHECKLIST

- [ ] Server infrastructure ready (always online)
- [ ] Database configured and indexed
- [ ] Redis server configured
- [ ] Turnstile devices connected via TCP/IP
- [ ] FaceID cameras installed
- [ ] Employee faces enrolled (min 5 photos each)
- [ ] QR encryption keys secured
- [ ] WebSocket server configured
- [ ] Monitoring and alerts configured
- [ ] Load testing completed (1000 req/sec)
- [ ] Backup strategy implemented
- [ ] Security audit passed

---

**End of RFC-003 (Online-Only Version)**
