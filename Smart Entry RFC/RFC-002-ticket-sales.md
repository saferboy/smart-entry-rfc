# SMARTENTRY PRO - RFC-002: TICKET SALES SYSTEM

**RFC Number:** RFC-002  
**Title:** Ticket Sales and Management System  
**Version:** 1.0  
**Date:** 2025-11-05  
**Status:** Draft  
**Authors:** Muxtor  
**Depends On:** RFC-001 (Authentication)

---

## TABLE OF CONTENTS

1. [OVERVIEW](#1-overview)
2. [BUSINESS FLOW](#2-business-flow)
3. [API SPECIFICATIONS](#3-api-specifications)
4. [DATABASE SCHEMA](#4-database-schema)
5. [VALIDATION RULES](#5-validation-rules)
6. [ERROR HANDLING](#6-error-handling)
7. [IMPLEMENTATION](#7-implementation)

---

## 1. OVERVIEW

### 1.1 Purpose

Bilet sotish, QR kod generatsiya qilish, to'lov qabul qilish va biletlarni boshqarish tizimini batafsil tavsiflash.

### 1.2 Scope

- Bilet kategoriyalarini boshqarish
- Bilet sotish (naqd, karta)
- QR kod generatsiya va shifrlash
- Bilet bekor qilish va qaytarish
- Fiskal integratsiya
- Kassa smena boshqaruvi

### 1.3 Key Features

- ✅ Multi-ticket type support
- ✅ Real-time QR code generation
- ✅ Multiple payment methods
- ✅ Fiscal receipt integration
- ✅ Refund management
- ✅ Transaction tracking

---

## 2. BUSINESS FLOW

### 2.1 Complete Ticket Sales Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    BILET SOTISH JARAYONI                     │
└─────────────────────────────────────────────────────────────┘

[START] → Operator tizimga kirgan
    ↓
[STEP 1: SMENA TEKSHIRUVI]
├─ Operator'ning ochiq smenasi bormi?
│  ├─ YES → Davom etish
│  └─ NO → ERROR: "Avval smenani oching"
    ↓
[STEP 2: BILET KATEGORIYASINI TANLASH]
├─ GET /api/v1/ticket-categories (active only)
├─ Frontend: Dropdown/Grid view
├─ User selects: categoryId
    ↓
[STEP 3: MIQDORNI KIRITISH]
├─ Input: quantity (1-100)
├─ Validation:
│  ├─ quantity >= 1
│  ├─ quantity <= 100
│  └─ quantity is integer
    ↓
[STEP 4: NARX HISOBLASH]
├─ basePrice = category.basePrice
├─ totalAmount = basePrice * quantity
├─ Display: Umumiy summa
    ↓
[STEP 5: CHEGIRMA (optional)]
├─ User enters discount code?
│  ├─ YES → Validate discount code
│  │   ├─ Check: code exists
│  │   ├─ Check: is active
│  │   ├─ Check: validity period
│  │   ├─ Check: usage limit
│  │   ├─ Calculate discount
│  │   └─ Update: finalPrice = totalAmount - discount
│  └─ NO → finalPrice = totalAmount
    ↓
[STEP 6: MIJOZ MA'LUMOTLARI (optional)]
├─ Customer name, phone
├─ VIP card scan?
    ↓
[STEP 7: TO'LOV USULINI TANLASH]
├─ CASH (Naqd)
├─ CARD (Plastik karta)
    ↓
[STEP 8: TO'LOVNI QABUL QILISH]
├─ IF CASH:
│  ├─ Input: received amount
│  ├─ Calculate: change = received - finalPrice
│  └─ Display: Qaytim
│
├─ IF CARD:
│  ├─ Wait for terminal response
│  ├─ Get: approval code, last4, cardType
│  └─ Confirm transaction
└─
    ↓
[STEP 9: BILET GENERATSIYA]
├─ FOR EACH quantity:
│  ├─ Generate unique ticket number
│  ├─ Create QR data (encrypted)
│  ├─ Generate QR code image
│  ├─ Set validity dates
│  └─ Save to database
    ↓
[STEP 10: TRANSACTION YARATISH]
├─ Create transaction record
├─ Link to tickets
├─ Update shift statistics
    ↓
[STEP 11: FISKAL CHEK]
├─ IF fiscal enabled:
│  ├─ Call fiscal API
│  ├─ Get fiscal sign
│  └─ Attach to transaction
    ↓
[STEP 12: CHIQARISH]
├─ Print ticket(s) with QR codes
├─ Print fiscal receipt
├─ Send SMS/Email (if customer info provided)
    ↓
[STEP 13: AUDIT LOG]
├─ Log ticket sale
├─ Log transaction
    ↓
[END] → Return to sales screen
```

---

## 3. API SPECIFICATIONS

### 3.1 Get Active Ticket Categories

#### **GET** `/api/v1/ticket-categories`

**Description:**  
Faol bilet kategoriyalarini olish.

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Query Parameters:**

```typescript
interface CategoryQueryDto {
  isActive?: boolean; // default: true
  type?: TicketType; // SINGLE, GROUP, VIP, etc.
  sortBy?: string; // sortOrder, name, price
  sortOrder?: "asc" | "desc";
}
```

**Example Request:**

```http
GET /api/v1/ticket-categories?isActive=true&sortBy=sortOrder&sortOrder=asc
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "categories": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "name": "Kattalar uchun",
        "nameUz": "Kattalar uchun",
        "nameRu": "Для взрослых",
        "nameEn": "Adult Entry",
        "description": "18 yoshdan katta",
        "type": "SINGLE",
        "basePrice": 50000,
        "currency": "UZS",
        "validityDays": 1,
        "maxUsageCount": 1,
        "isActive": true,
        "color": "#4CAF50",
        "icon": "person",
        "sortOrder": 1
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440002",
        "name": "Bolalar uchun",
        "nameUz": "Bolalar uchun",
        "nameRu": "Для детей",
        "nameEn": "Child Entry",
        "description": "3-18 yosh",
        "type": "CHILD",
        "basePrice": 25000,
        "currency": "UZS",
        "validityDays": 1,
        "maxUsageCount": 1,
        "isActive": true,
        "color": "#FF9800",
        "icon": "child_care",
        "sortOrder": 2
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440003",
        "name": "VIP kirish",
        "nameUz": "VIP kirish",
        "nameRu": "VIP вход",
        "nameEn": "VIP Entry",
        "description": "VIP xona + qo'shimcha xizmatlar",
        "type": "VIP",
        "basePrice": 150000,
        "currency": "UZS",
        "validityDays": 1,
        "maxUsageCount": 1,
        "isActive": true,
        "color": "#9C27B0",
        "icon": "workspace_premium",
        "sortOrder": 3
      }
    ],
    "total": 3
  },
  "timestamp": "2025-11-05T11:00:00.000Z"
}
```

**Error Response (401 Unauthorized):**

```json
{
  "status": "error",
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Token yaroqsiz yoki muddati tugagan",
    "details": null
  },
  "timestamp": "2025-11-05T11:00:00.000Z"
}
```

---

### 3.2 Create Ticket Sale

#### **POST** `/api/v1/tickets`

**Description:**  
Bilet sotish va QR kod generatsiya qilish.

**Headers:**

```http
Authorization: Bearer {accessToken}
Content-Type: application/json
```

**Request Body:**

```typescript
interface CreateTicketDto {
  categoryId: string; // Required
  quantity: number; // Required, 1-100
  paymentMethod: PaymentMethod; // Required
  discountCode?: string; // Optional
  customer?: {
    name?: string;
    phone?: string;
  };
  paymentDetails?: {
    // For CASH
    receivedAmount?: number;

    // For CARD
    cardLast4?: string;
    cardType?: string;
    approvalCode?: string;
    terminalId?: string;
  };
  notes?: string;
}

enum PaymentMethod {
  CASH = "CASH",
  CARD = "CARD",
  MIXED = "MIXED",
}
```

**Example Request (CASH):**

```json
{
  "categoryId": "550e8400-e29b-41d4-a716-446655440001",
  "quantity": 2,
  "paymentMethod": "CASH",
  "customer": {
    "name": "Akmal Toshmatov",
    "phone": "+998901234567"
  },
  "paymentDetails": {
    "receivedAmount": 100000
  }
}
```

**Example Request (CARD):**

```json
{
  "categoryId": "550e8400-e29b-41d4-a716-446655440001",
  "quantity": 1,
  "paymentMethod": "CARD",
  "discountCode": "SUMMER2025",
  "customer": {
    "name": "Dilshod Rahimov",
    "phone": "+998901234568"
  },
  "paymentDetails": {
    "cardLast4": "4242",
    "cardType": "VISA",
    "approvalCode": "12345A",
    "terminalId": "TERM-001"
  }
}
```

**Success Response (201 Created):**

```json
{
  "status": "success",
  "data": {
    "tickets": [
      {
        "id": "650e8400-e29b-41d4-a716-446655440100",
        "ticketNumber": "TKT-20251105-00001",
        "qrCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
        "qrData": "encrypted_base64_string_here",
        "category": {
          "id": "550e8400-e29b-41d4-a716-446655440001",
          "name": "Kattalar uchun",
          "type": "SINGLE"
        },
        "price": 50000,
        "discount": 0,
        "finalPrice": 50000,
        "status": "SOLD",
        "validFrom": "2025-11-05T00:00:00.000Z",
        "validUntil": "2025-11-05T23:59:59.000Z",
        "maxUsage": 1,
        "usageCount": 0,
        "customerName": "Akmal Toshmatov",
        "customerPhone": "+998901234567"
      },
      {
        "id": "650e8400-e29b-41d4-a716-446655440101",
        "ticketNumber": "TKT-20251105-00002",
        "qrCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
        "qrData": "encrypted_base64_string_here",
        "category": {
          "id": "550e8400-e29b-41d4-a716-446655440001",
          "name": "Kattalar uchun",
          "type": "SINGLE"
        },
        "price": 50000,
        "discount": 0,
        "finalPrice": 50000,
        "status": "SOLD",
        "validFrom": "2025-11-05T00:00:00.000Z",
        "validUntil": "2025-11-05T23:59:59.000Z",
        "maxUsage": 1,
        "usageCount": 0,
        "customerName": "Akmal Toshmatov",
        "customerPhone": "+998901234567"
      }
    ],
    "transaction": {
      "id": "750e8400-e29b-41d4-a716-446655440200",
      "receiptNumber": "RCP-20251105-00001",
      "type": "SALE",
      "amount": 100000,
      "paymentMethod": "CASH",
      "status": "SUCCESS",
      "fiscalData": {
        "fiscalSign": "3897542160",
        "fiscalDocumentNumber": "123456",
        "fiscalDateTime": "2025-11-05T11:15:00.000Z",
        "kkmSerialNumber": "KKM-001-2024"
      },
      "paymentDetails": {
        "receivedAmount": 100000,
        "changeAmount": 0
      },
      "processedAt": "2025-11-05T11:15:00.000Z"
    },
    "shift": {
      "id": "850e8400-e29b-41d4-a716-446655440300",
      "shiftNumber": "SFT-20251105-001",
      "operator": {
        "id": "450e8400-e29b-41d4-a716-446655440400",
        "name": "Madina Karimova"
      }
    },
    "summary": {
      "totalTickets": 2,
      "subtotal": 100000,
      "discount": 0,
      "total": 100000,
      "currency": "UZS"
    },
    "receipt": {
      "printUrl": "/api/v1/receipts/750e8400-e29b-41d4-a716-446655440200/print",
      "downloadUrl": "/api/v1/receipts/750e8400-e29b-41d4-a716-446655440200/download",
      "emailSent": false,
      "smsSent": false
    }
  },
  "message": "Biletlar muvaffaqiyatli sotildi",
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**Error Responses:**

**400 Bad Request - Validation Error:**

```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Ma'lumotlar noto'g'ri",
    "details": [
      {
        "field": "categoryId",
        "message": "Bilet kategoriyasi majburiy",
        "value": null
      },
      {
        "field": "quantity",
        "message": "Miqdor 1 dan 100 gacha bo'lishi kerak",
        "value": 0
      }
    ]
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**400 Bad Request - No Open Shift:**

```json
{
  "status": "error",
  "error": {
    "code": "NO_ACTIVE_SHIFT",
    "message": "Sizda ochiq smena yo'q. Avval smenani oching",
    "details": {
      "operatorId": "450e8400-e29b-41d4-a716-446655440400",
      "lastShiftClosedAt": "2025-11-04T18:00:00.000Z"
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**404 Not Found - Category Not Found:**

```json
{
  "status": "error",
  "error": {
    "code": "CATEGORY_NOT_FOUND",
    "message": "Bilet kategoriyasi topilmadi",
    "details": {
      "categoryId": "invalid-uuid-here"
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**400 Bad Request - Category Inactive:**

```json
{
  "status": "error",
  "error": {
    "code": "CATEGORY_INACTIVE",
    "message": "Bu bilet kategoriyasi faol emas",
    "details": {
      "categoryId": "550e8400-e29b-41d4-a716-446655440001",
      "categoryName": "Old Category",
      "isActive": false
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**400 Bad Request - Invalid Discount Code:**

```json
{
  "status": "error",
  "error": {
    "code": "INVALID_DISCOUNT_CODE",
    "message": "Chegirma kodi noto'g'ri yoki muddati tugagan",
    "details": {
      "discountCode": "SUMMER2025",
      "reason": "EXPIRED",
      "validUntil": "2025-10-31T23:59:59.000Z"
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**400 Bad Request - Discount Usage Limit:**

```json
{
  "status": "error",
  "error": {
    "code": "DISCOUNT_LIMIT_REACHED",
    "message": "Bu chegirma kodidan maksimal foydalanish limitiga yetilgan",
    "details": {
      "discountCode": "PROMO100",
      "maxUsage": 100,
      "currentUsage": 100
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**400 Bad Request - Payment Failed:**

```json
{
  "status": "error",
  "error": {
    "code": "PAYMENT_FAILED",
    "message": "To'lov amalga oshmadi",
    "details": {
      "paymentMethod": "CARD",
      "reason": "INSUFFICIENT_FUNDS",
      "terminalMessage": "Kartada mablag' yetarli emas"
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**500 Internal Server Error - Fiscal Error:**

```json
{
  "status": "error",
  "error": {
    "code": "FISCAL_ERROR",
    "message": "Fiskal qurilmada xatolik yuz berdi",
    "details": {
      "kkmSerialNumber": "KKM-001-2024",
      "errorCode": "DEVICE_OFFLINE",
      "errorMessage": "Fiskal qurilma javob bermayapti",
      "ticketsCreated": true,
      "ticketIds": [
        "650e8400-e29b-41d4-a716-446655440100",
        "650e8400-e29b-41d4-a716-446655440101"
      ],
      "action": "MANUAL_FISCAL_REQUIRED"
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

**500 Internal Server Error - QR Generation Failed:**

```json
{
  "status": "error",
  "error": {
    "code": "QR_GENERATION_FAILED",
    "message": "QR kod yaratishda xatolik",
    "details": {
      "reason": "QR library timeout",
      "retryable": true
    }
  },
  "timestamp": "2025-11-05T11:15:00.000Z"
}
```

---

### 3.3 Validate Discount Code

#### **POST** `/api/v1/discounts/validate`

**Description:**  
Chegirma kodini tekshirish va chegirma miqdorini hisoblash.

**Request Body:**

```json
{
  "code": "SUMMER2025",
  "categoryId": "550e8400-e29b-41d4-a716-446655440001",
  "quantity": 2,
  "totalAmount": 100000
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "valid": true,
    "discount": {
      "id": "950e8400-e29b-41d4-a716-446655440500",
      "code": "SUMMER2025",
      "name": "Yozgi chegirma",
      "description": "20% chegirma barcha biletlarga",
      "type": "PERCENTAGE",
      "value": 20,
      "validFrom": "2025-06-01T00:00:00.000Z",
      "validUntil": "2025-08-31T23:59:59.000Z",
      "maxUsage": 1000,
      "currentUsage": 234,
      "remainingUsage": 766
    },
    "calculation": {
      "subtotal": 100000,
      "discountAmount": 20000,
      "finalAmount": 80000,
      "savingsPercent": 20
    }
  },
  "timestamp": "2025-11-05T11:10:00.000Z"
}
```

**Error Response (400 Bad Request):**

```json
{
  "status": "error",
  "error": {
    "code": "DISCOUNT_NOT_APPLICABLE",
    "message": "Bu chegirma kodi ushbu bilet turiga tegishli emas",
    "details": {
      "code": "VIP_ONLY",
      "applicableCategories": ["VIP"],
      "requestedCategory": "SINGLE"
    }
  },
  "timestamp": "2025-11-05T11:10:00.000Z"
}
```

---

### 3.4 Cancel/Refund Ticket

#### **POST** `/api/v1/tickets/{ticketId}/refund`

**Description:**  
Biletni bekor qilish va pulni qaytarish.

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Path Parameters:**

- `ticketId` (string, required) - Bilet ID

**Request Body:**

```typescript
interface RefundTicketDto {
  reason: string; // Required, min 10 chars
  commission?: number; // Optional, 0-100 (percentage)
  refundMethod?: PaymentMethod; // Default: same as original
}
```

**Example Request:**

```json
{
  "reason": "Mijoz fikrini o'zgartirdi va biletni qaytarmoqchi",
  "commission": 5.0,
  "refundMethod": "CASH"
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "refund": {
      "id": "a50e8400-e29b-41d4-a716-446655440600",
      "ticketId": "650e8400-e29b-41d4-a716-446655440100",
      "status": "COMPLETED",
      "amount": 50000,
      "commission": 2500,
      "refundedAmount": 47500,
      "reason": "Mijoz fikrini o'zgartirdi va biletni qaytarmoqchi",
      "processedBy": {
        "id": "450e8400-e29b-41d4-a716-446655440400",
        "name": "Madina Karimova"
      },
      "processedAt": "2025-11-05T11:20:00.000Z"
    },
    "ticket": {
      "id": "650e8400-e29b-41d4-a716-446655440100",
      "ticketNumber": "TKT-20251105-00001",
      "status": "REFUNDED",
      "cancelledAt": "2025-11-05T11:20:00.000Z"
    },
    "refundReceipt": {
      "printUrl": "/api/v1/refunds/a50e8400-e29b-41d4-a716-446655440600/receipt",
      "downloadUrl": "/api/v1/refunds/a50e8400-e29b-41d4-a716-446655440600/download"
    }
  },
  "message": "Bilet muvaffaqiyatli qaytarildi",
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

**Error Responses:**

**404 Not Found - Ticket Not Found:**

```json
{
  "status": "error",
  "error": {
    "code": "TICKET_NOT_FOUND",
    "message": "Bilet topilmadi",
    "details": {
      "ticketId": "invalid-id"
    }
  },
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

**400 Bad Request - Already Used:**

```json
{
  "status": "error",
  "error": {
    "code": "TICKET_ALREADY_USED",
    "message": "Bu bilet allaqachon ishlatilgan va qaytarib bo'lmaydi",
    "details": {
      "ticketNumber": "TKT-20251105-00001",
      "status": "USED",
      "firstUsedAt": "2025-11-05T10:30:00.000Z",
      "usageCount": 1
    }
  },
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

**400 Bad Request - Already Refunded:**

```json
{
  "status": "error",
  "error": {
    "code": "TICKET_ALREADY_REFUNDED",
    "message": "Bu bilet allaqachon qaytarilgan",
    "details": {
      "ticketNumber": "TKT-20251105-00001",
      "refundedAt": "2025-11-05T10:00:00.000Z",
      "refundId": "a50e8400-e29b-41d4-a716-446655440600"
    }
  },
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

**400 Bad Request - Refund Period Expired:**

```json
{
  "status": "error",
  "error": {
    "code": "REFUND_PERIOD_EXPIRED",
    "message": "Biletni qaytarish muddati o'tib ketgan",
    "details": {
      "ticketNumber": "TKT-20251105-00001",
      "soldAt": "2025-11-04T10:00:00.000Z",
      "refundDeadline": "2025-11-04T23:59:59.000Z",
      "currentTime": "2025-11-05T11:20:00.000Z"
    }
  },
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

**403 Forbidden - No Permission:**

```json
{
  "status": "error",
  "error": {
    "code": "INSUFFICIENT_PERMISSIONS",
    "message": "Sizda biletni qaytarish huquqi yo'q",
    "details": {
      "requiredRole": ["ADMIN", "OPERATOR"],
      "userRole": "TECHNICAL"
    }
  },
  "timestamp": "2025-11-05T11:20:00.000Z"
}
```

---

## 4. DATABASE SCHEMA

### 4.1 TicketCategory

```prisma
model TicketCategory {
  id              String    @id @default(uuid())     // Kategoriya ID
  name            String                            // Kategoriya nomi (asosiy)
  nameUz          String?                           // Uzbekcha nomi
  nameRu          String?                           // Ruscha nomi
  nameEn          String?                           // Inglizcha nomi
  description     String?                           // Izoh

  type            TicketType                        // Bilet turi (enum)
  basePrice       Decimal   @db.Decimal(10, 2)       // Asosiy narx
  currency        String    @default("UZS")          // Valyuta (standart UZS)

  validityDays    Int       @default(1)              // Necha kun amal qiladi
  maxUsageCount   Int       @default(1)              // Nechi marta ishlatish mumkin

  isActive        Boolean   @default(true)           // Kategoriya faolligi
  color           String?                           // UI uchun rang
  icon            String?                           // UI uchun ikon
  sortOrder       Int       @default(0)              // Tartiblash ketma-ketligi

  createdAt       DateTime  @default(now())          // Yaratilgan vaqt
  updatedAt       DateTime  @updatedAt               // Yangilangan vaqt

  tickets         Ticket[]                           // Ushbu turdagi barcha biletlarga bog‘liq
  discounts       Discount[]                         // Ushbu kategoriya uchun chegirmalar
}


enum TicketType {
  SINGLE      // Yakka bilet (1 odam uchun)
  GROUP       // Guruh bilet (bir necha odam uchun)
  VIP         // VIP hududga kirish bileti
  STUDENT     // Talabalar uchun imtiyozli bilet
  CHILD       // Bolalar uchun bilet
  SENIOR      // Pensiya yoshidagilar uchun bilet
  SEASON      // Mavsum uchun abonement
  EVENT       // Maxsus tadbir bileti (konsert, festival va h.k.)
}
```

### 4.2 Ticket

```prisma
model Ticket {
  id              String        @id @default(uuid())       // Ticket ID
  ticketNumber    String        @unique                    // Unikal bilet raqami
  qrCode          String        @unique                    // QR code (shifrlangan)
  categoryId      String                                    // Kategoriya ID
  sellerId        String                                    // Sotgan operator ID
  shiftId         String?                                   // Sotilgan smena ID

  price           Decimal       @db.Decimal(10, 2)          // Asosiy narx
  discount        Decimal       @default(0) @db.Decimal(10, 2) // Chegirma summasi
  finalPrice      Decimal       @db.Decimal(10, 2)          // Yakuniy narx
  paymentMethod   PaymentMethod                             // To‘lov turi

  status          TicketStatus  @default(SOLD)              // Bilet statusi
  validFrom       DateTime                                    // Amalda bo‘lish boshlanishi
  validUntil      DateTime                                    // Amalda bo‘lish tugashi
  usageCount      Int           @default(0)                  // Foydalanish soni
  maxUsage        Int           @default(1)                  // Maksimal ruxsat etilgan foydalanish

  customerName    String?                                    // Xaridor F.I.O (ixtiyoriy)
  customerPhone   String?                                    // Telefon raqam
  customerEmail   String?                                    // Email

  notes           String?                                    // Izoh
  metadata        Json?                                      // Qo‘shimcha ma’lumotlar

  soldAt          DateTime      @default(now())              // Sotilgan vaqt
  firstUsedAt     DateTime?                                  // Birinchi foydalanish vaqti
  lastUsedAt      DateTime?                                  // Oxirgi foydalanish vaqti
  cancelledAt     DateTime?                                  // Bekor qilingan vaqt

  createdAt       DateTime      @default(now())              // Yaratilgan vaqt
  updatedAt       DateTime      @updatedAt                   // Yangilangan vaqt
}


enum TicketStatus {
  AVAILABLE   // Mavjud (hali sotilmagan)
  SOLD        // Sotilgan
  USED        // Foydalanilgan (turniketdan o‘tilgan)
  EXPIRED     // Muddati tugagan
  CANCELLED   // Bekor qilingan
  REFUNDED    // Qaytarilgan (pul qaytarilgan)
}

enum PaymentMethod {
  CASH        // Naqd pul
  CARD        // Plastik karta
  QR_PAYMENT  // Click/Payme orqali to'lov
  TRANSFER    // Bank o'tkazmasi
  MIXED       // Turli to'lov turi birga qo'llanilgan
}
```

### 4.3 Discount

```prisma
model Discount {
  id              String    @id @default(uuid())          // Chegirma ID
  name            String                                  // Chegirma nomi
  description     String?                                 // Qo‘shimcha izoh
  code            String?   @unique                       // Promokod

  categoryId      String?                                 // Faqat ma'lum kategoriya uchun (ixtiyoriy)

  percentage      Decimal?  @db.Decimal(5, 2)             // % Chegirma
  fixedAmount     Decimal?  @db.Decimal(10, 2)            // Summaviy chegirma

  isActive        Boolean   @default(true)                // Faolligi
  validFrom       DateTime                                // Boshlanish sanasi
  validUntil      DateTime                                // Tugash sanasi

  maxUsageCount   Int?                                    // Maks ishlatilish soni
  currentUsage    Int       @default(0)                   // Hozirgi ishlatilish soni
  minTicketCount  Int       @default(1)                   // Kamida nechta biletga taalluqli

  createdAt       DateTime  @default(now())               // Yaratilgan
  updatedAt       DateTime  @updatedAt                    // Yangilangan
}

```

### 4.4 Transaction

```prisma
model Transaction {
  id              String        @id @default(uuid())      // Tranzaksiya ID
  ticketId        String        @unique                   // Bilet bilan bog‘langan
  shiftId         String?                                 // Smena ID

  type            String        // SALE, REFUND, VOID      // Tranzaksiya turi
  amount          Decimal       @db.Decimal(12, 2)        // Summasi
  paymentMethod   PaymentMethod                           // To‘lov usuli

  receiptNumber   String?       @unique                   // Fiskal chek raqami (agar bo‘lsa)
  fiscalData      Json?                                   // Fiskal qurilma javobi

  status          String        // SUCCESS, PENDING, FAILED, CANCELLED
  errorMessage    String?                                 // Xato holati bo'lsa sababi

  processedAt     DateTime      @default(now())           // Tranzaksiya vaqti

  ticket          Ticket        @relation(fields: [ticketId], references: [id])
  shift           Shift?        @relation(fields: [shiftId], references: [id])

  @@index([status])
  @@index([processedAt])
  @@index([type])
  @@index([receiptNumber])
}
```

### 4.5 Refund

```prisma
model Refund {
 id              String    @id @default(uuid())         // Refund ID
  ticketId        String    @unique                      // Qaysi biletga tegishli
  processedBy     String                                // Operatsiyani bajargan xodim ID

  reason          String                                // Qaytarish sababi
  amount          Decimal   @db.Decimal(10, 2)          // Asosiy summa
  commission      Decimal   @default(0) @db.Decimal(10, 2) // Komissiya
  refundedAmount  Decimal   @db.Decimal(10, 2)          // Real qaytarilgan summa
  paymentMethod   PaymentMethod                         // Qaytarish usuli

  status          String    // PENDING, APPROVED, REJECTED, COMPLETED
  approvedBy      String?                               // Tasdiqlagan admin ID
  notes           String?                               // Izoh

  processedAt     DateTime  @default(now())             // Qaytarish boshlanishi
  approvedAt      DateTime?                             // Tasdiqlangan vaqt
  completedAt     DateTime?                             // Yakunlangan vaqt

  ticket          Ticket    @relation(fields: [ticketId], references: [id])
  processor       User      @relation(fields: [processedBy], references: [id])

  @@index([status])
  @@index([processedAt])
}
```

---

## 5. VALIDATION RULES

### 5.1 Create Ticket Validation

```typescript
import {
  IsUUID,
  IsInt,
  Min,
  Max,
  IsEnum,
  IsOptional,
  IsString,
  ValidateNested,
  IsNumber,
  MinLength,
  MaxLength,
} from "class-validator";
import { Type } from "class-transformer";

export class CreateTicketDto {
  @IsUUID("4", { message: "CategoryId UUID formatida bo'lishi kerak" })
  categoryId: string;

  @IsInt({ message: "Miqdor butun son bo'lishi kerak" })
  @Min(1, { message: "Miqdor kamida 1 bo'lishi kerak" })
  @Max(100, { message: "Miqdor 100 dan oshmasligi kerak" })
  quantity: number;

  @IsEnum(PaymentMethod, { message: "To'lov usuli noto'g'ri" })
  paymentMethod: PaymentMethod;

  @IsOptional()
  @IsString()
  @MinLength(3, {
    message: "Chegirma kodi kamida 3 ta belgidan iborat bo'lishi kerak",
  })
  @MaxLength(50)
  discountCode?: string;

  @IsOptional()
  @ValidateNested()
  @Type(() => CustomerDto)
  customer?: CustomerDto;

  @IsOptional()
  @ValidateNested()
  @Type(() => PaymentDetailsDto)
  paymentDetails?: PaymentDetailsDto;

  @IsOptional()
  @IsString()
  @MaxLength(500)
  notes?: string;
}

export class CustomerDto {
  @IsOptional()
  @IsString()
  @MaxLength(100)
  name?: string;

  @IsOptional()
  @IsString()
  @Matches(/^\+998\d{9}$/, {
    message: "Telefon raqam +998XXXXXXXXX formatida bo'lishi kerak",
  })
  phone?: string;

  @IsOptional()
  @IsEmail({}, { message: "Email noto'g'ri formatda" })
  email?: string;
}

export class PaymentDetailsDto {
  // CASH
  @IsOptional()
  @IsNumber()
  @Min(0)
  receivedAmount?: number;

  // CARD
  @IsOptional()
  @IsString()
  @Length(4, 4)
  cardLast4?: string;

  @IsOptional()
  @IsString()
  cardType?: string;

  @IsOptional()
  @IsString()
  approvalCode?: string;

  @IsOptional()
  @IsString()
  terminalId?: string;

  // QR_PAYMENT
  @IsOptional()
  @IsString()
  qrPaymentId?: string;

  @IsOptional()
  @IsString()
  qrProvider?: string;
}
```

### 5.2 Refund Validation

```typescript
export class RefundTicketDto {
  @IsString({ message: "Sabab kiritilishi shart" })
  @MinLength(10, {
    message: "Sabab kamida 10 ta belgidan iborat bo'lishi kerak",
  })
  @MaxLength(500, { message: "Sabab 500 ta belgidan oshmasligi kerak" })
  reason: string;

  @IsOptional()
  @IsNumber()
  @Min(0, { message: "Komissiya 0 dan kichik bo'lmasligi kerak" })
  @Max(100, { message: "Komissiya 100% dan oshmasligi kerak" })
  commission?: number;

  @IsOptional()
  @IsEnum(PaymentMethod)
  refundMethod?: PaymentMethod;
}
```

---

## 6. ERROR HANDLING

### 6.1 Custom Exceptions

```typescript
// exceptions/ticket.exceptions.ts
import { HttpException, HttpStatus } from "@nestjs/common";

export class NoActiveShiftException extends HttpException {
  constructor(operatorId: string, lastShiftClosedAt?: Date) {
    super(
      {
        status: "error",
        error: {
          code: "NO_ACTIVE_SHIFT",
          message: "Sizda ochiq smena yo'q. Avval smenani oching",
          details: {
            operatorId,
            lastShiftClosedAt,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class CategoryNotFoundException extends HttpException {
  constructor(categoryId: string) {
    super(
      {
        status: "error",
        error: {
          code: "CATEGORY_NOT_FOUND",
          message: "Bilet kategoriyasi topilmadi",
          details: { categoryId },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.NOT_FOUND
    );
  }
}

export class CategoryInactiveException extends HttpException {
  constructor(categoryId: string, categoryName: string) {
    super(
      {
        status: "error",
        error: {
          code: "CATEGORY_INACTIVE",
          message: "Bu bilet kategoriyasi faol emas",
          details: {
            categoryId,
            categoryName,
            isActive: false,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class InvalidDiscountCodeException extends HttpException {
  constructor(code: string, reason: string, details?: any) {
    super(
      {
        status: "error",
        error: {
          code: "INVALID_DISCOUNT_CODE",
          message: "Chegirma kodi noto'g'ri yoki muddati tugagan",
          details: {
            discountCode: code,
            reason,
            ...details,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class DiscountLimitReachedException extends HttpException {
  constructor(code: string, maxUsage: number, currentUsage: number) {
    super(
      {
        status: "error",
        error: {
          code: "DISCOUNT_LIMIT_REACHED",
          message: "Bu chegirma kodidan maksimal foydalanish limitiga yetilgan",
          details: {
            discountCode: code,
            maxUsage,
            currentUsage,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class TicketAlreadyUsedException extends HttpException {
  constructor(ticketNumber: string, usedAt: Date) {
    super(
      {
        status: "error",
        error: {
          code: "TICKET_ALREADY_USED",
          message: "Bu bilet allaqachon ishlatilgan va qaytarib bo'lmaydi",
          details: {
            ticketNumber,
            status: "USED",
            firstUsedAt: usedAt,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class RefundPeriodExpiredException extends HttpException {
  constructor(ticketNumber: string, soldAt: Date, deadline: Date) {
    super(
      {
        status: "error",
        error: {
          code: "REFUND_PERIOD_EXPIRED",
          message: "Biletni qaytarish muddati o'tib ketgan",
          details: {
            ticketNumber,
            soldAt,
            refundDeadline: deadline,
            currentTime: new Date(),
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class FiscalException extends HttpException {
  constructor(
    kkmSerial: string,
    errorCode: string,
    errorMessage: string,
    ticketIds?: string[]
  ) {
    super(
      {
        status: "error",
        error: {
          code: "FISCAL_ERROR",
          message: "Fiskal qurilmada xatolik yuz berdi",
          details: {
            kkmSerialNumber: kkmSerial,
            errorCode,
            errorMessage,
            ticketsCreated: !!ticketIds,
            ticketIds,
            action: "MANUAL_FISCAL_REQUIRED",
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.INTERNAL_SERVER_ERROR
    );
  }
}
```

---

## 7. IMPLEMENTATION

### 7.1 Ticket Service

```typescript
// tickets/tickets.service.ts
import { Injectable } from "@nestjs/common";
import { PrismaService } from "../prisma/prisma.service";
import { QRCodeService } from "../qrcode/qrcode.service";
import { FiscalService } from "../fiscal/fiscal.service";
import { EncryptionService } from "../encryption/encryption.service";
import * as QRCode from "qrcode";

@Injectable()
export class TicketsService {
  constructor(
    private prisma: PrismaService,
    private qrcodeService: QRCodeService,
    private fiscalService: FiscalService,
    private encryptionService: EncryptionService
  ) {}

  async createTickets(
    createTicketDto: CreateTicketDto,
    userId: string,
    req: Request
  ) {
    // STEP 1: Validate operator has open shift
    const openShift = await this.prisma.shift.findFirst({
      where: {
        operatorId: userId,
        status: "OPEN",
      },
    });

    if (!openShift) {
      throw new NoActiveShiftException(userId);
    }

    // STEP 2: Validate category
    const category = await this.prisma.ticketCategory.findUnique({
      where: { id: createTicketDto.categoryId },
    });

    if (!category) {
      throw new CategoryNotFoundException(createTicketDto.categoryId);
    }

    if (!category.isActive) {
      throw new CategoryInactiveException(category.id, category.name);
    }

    // STEP 3: Calculate pricing
    const basePrice = category.basePrice;
    let totalAmount = basePrice.toNumber() * createTicketDto.quantity;
    let discountAmount = 0;
    let discount = null;

    // STEP 4: Apply discount if provided
    if (createTicketDto.discountCode) {
      discount = await this.validateAndApplyDiscount(
        createTicketDto.discountCode,
        category.id,
        createTicketDto.quantity,
        totalAmount
      );

      discountAmount = discount.discountAmount;
      totalAmount -= discountAmount;
    }

    const finalPrice = totalAmount / createTicketDto.quantity;

    // STEP 5: Create tickets
    const tickets = [];
    const ticketPromises = [];

    for (let i = 0; i < createTicketDto.quantity; i++) {
      const ticketNumber = await this.generateTicketNumber();

      // Calculate validity dates
      const validFrom = new Date();
      validFrom.setHours(0, 0, 0, 0);
      const validUntil = new Date(validFrom);
      validUntil.setDate(validUntil.getDate() + category.validityDays);
      validUntil.setHours(23, 59, 59, 999);

      // Generate QR data
      const qrData = await this.generateQRData({
        ticketNumber,
        categoryId: category.id,
        validUntil,
      });

      // Generate QR code image
      const qrCodeImage = await this.qrcodeService.generate(qrData);

      const ticketData = {
        ticketNumber,
        qrCode: qrData,
        categoryId: category.id,
        sellerId: userId,
        shiftId: openShift.id,
        price: basePrice,
        discount: discountAmount / createTicketDto.quantity,
        finalPrice,
        paymentMethod: createTicketDto.paymentMethod,
        status: "SOLD" as TicketStatus,
        validFrom,
        validUntil,
        maxUsage: category.maxUsageCount,
        customerName: createTicketDto.customer?.name,
        customerPhone: createTicketDto.customer?.phone,
        customerEmail: createTicketDto.customer?.email,
        notes: createTicketDto.notes,
      };

      ticketPromises.push(
        this.prisma.ticket
          .create({
            data: ticketData,
            include: {
              category: true,
              seller: {
                select: {
                  id: true,
                  firstName: true,
                  lastName: true,
                },
              },
            },
          })
          .then((ticket) => ({
            ...ticket,
            qrCodeImage,
          }))
      );
    }

    const createdTickets = await Promise.all(ticketPromises);

    // STEP 6: Create transaction
    const receiptNumber = await this.generateReceiptNumber();

    let fiscalData = null;
    try {
      // STEP 7: Process fiscal if enabled
      fiscalData = await this.fiscalService.registerSale({
        amount: totalAmount,
        items: createdTickets.map((t) => ({
          name: t.category.name,
          price: t.finalPrice.toNumber(),
          quantity: 1,
        })),
        paymentMethod: createTicketDto.paymentMethod,
      });
    } catch (error) {
      // Log fiscal error but don't fail the transaction
      console.error("Fiscal error:", error);
      // Optionally create alert for manual fiscal processing
    }

    const transaction = await this.prisma.transaction.create({
      data: {
        ticketId: createdTickets[0].id, // Link to first ticket
        shiftId: openShift.id,
        type: "SALE",
        amount: totalAmount,
        paymentMethod: createTicketDto.paymentMethod,
        receiptNumber,
        fiscalData,
        cardLast4: createTicketDto.paymentDetails?.cardLast4,
        cardType: createTicketDto.paymentDetails?.cardType,
        approvalCode: createTicketDto.paymentDetails?.approvalCode,
        terminalId: createTicketDto.paymentDetails?.terminalId,
        qrPaymentId: createTicketDto.paymentDetails?.qrPaymentId,
        qrProvider: createTicketDto.paymentDetails?.qrProvider,
        status: "SUCCESS",
      },
    });

    // STEP 8: Update shift statistics
    await this.updateShiftStatistics(
      openShift.id,
      createTicketDto.quantity,
      totalAmount,
      createTicketDto.paymentMethod
    );

    // STEP 9: Update discount usage
    if (discount) {
      await this.prisma.discount.update({
        where: { id: discount.id },
        data: {
          currentUsage: { increment: 1 },
        },
      });
    }

    // STEP 10: Send notifications (async, don't wait)
    this.sendTicketNotifications(
      createdTickets,
      createTicketDto.customer
    ).catch((err) => console.error("Notification error:", err));

    // STEP 11: Audit log
    await this.prisma.auditLog.create({
      data: {
        userId,
        action: "TICKET_SALE",
        module: "TICKETS",
        entityType: "Ticket",
        entityId: createdTickets[0].id,
        newValue: {
          tickets: createdTickets.map((t) => t.id),
          amount: totalAmount,
        },
        ipAddress: req.ip,
        userAgent: req.headers["user-agent"],
        status: "SUCCESS",
      },
    });

    // STEP 12: Return response
    return {
      tickets: createdTickets.map((ticket) => ({
        id: ticket.id,
        ticketNumber: ticket.ticketNumber,
        qrCode: ticket.qrCodeImage, // Base64 image
        qrData: ticket.qrCode, // Encrypted string for scanning
        category: {
          id: ticket.category.id,
          name: ticket.category.name,
          type: ticket.category.type,
        },
        price: ticket.price.toNumber(),
        discount: ticket.discount.toNumber(),
        finalPrice: ticket.finalPrice.toNumber(),
        status: ticket.status,
        validFrom: ticket.validFrom,
        validUntil: ticket.validUntil,
        maxUsage: ticket.maxUsage,
        usageCount: ticket.usageCount,
        customerName: ticket.customerName,
        customerPhone: ticket.customerPhone,
      })),
      transaction: {
        id: transaction.id,
        receiptNumber: transaction.receiptNumber,
        type: transaction.type,
        amount: transaction.amount.toNumber(),
        paymentMethod: transaction.paymentMethod,
        status: transaction.status,
        fiscalData: transaction.fiscalData,
        processedAt: transaction.processedAt,
      },
      shift: {
        id: openShift.id,
        shiftNumber: openShift.shiftNumber,
        operator: {
          id: userId,
          name: `${openShift.operator?.firstName} ${openShift.operator?.lastName}`,
        },
      },
      summary: {
        totalTickets: createTicketDto.quantity,
        subtotal: basePrice.toNumber() * createTicketDto.quantity,
        discount: discountAmount,
        total: totalAmount,
        currency: category.currency,
      },
      receipt: {
        printUrl: `/api/v1/receipts/${transaction.id}/print`,
        downloadUrl: `/api/v1/receipts/${transaction.id}/download`,
        emailSent: false,
        smsSent: false,
      },
    };
  }

  private async generateTicketNumber(): Promise<string> {
    const today = new Date();
    const dateStr = today.toISOString().split("T")[0].replace(/-/g, "");

    // Get count of tickets created today
    const count = await this.prisma.ticket.count({
      where: {
        soldAt: {
          gte: new Date(today.setHours(0, 0, 0, 0)),
        },
      },
    });

    const sequence = (count + 1).toString().padStart(5, "0");
    return `TKT-${dateStr}-${sequence}`;
  }

  private async generateReceiptNumber(): Promise<string> {
    const today = new Date();
    const dateStr = today.toISOString().split("T")[0].replace(/-/g, "");

    const count = await this.prisma.transaction.count({
      where: {
        processedAt: {
          gte: new Date(today.setHours(0, 0, 0, 0)),
        },
      },
    });

    const sequence = (count + 1).toString().padStart(5, "0");
    return `RCP-${dateStr}-${sequence}`;
  }

  private async generateQRData(data: any): Promise<string> {
    const payload = {
      t: data.ticketNumber,
      c: data.categoryId,
      v: data.validUntil.getTime(),
      s: Date.now(), // timestamp for uniqueness
    };

    // Encrypt the payload
    return this.encryptionService.encrypt(JSON.stringify(payload));
  }

  private async validateAndApplyDiscount(
    code: string,
    categoryId: string,
    quantity: number,
    totalAmount: number
  ) {
    const discount = await this.prisma.discount.findFirst({
      where: {
        code: code.toUpperCase(),
        isActive: true,
        validFrom: { lte: new Date() },
        validUntil: { gte: new Date() },
      },
    });

    if (!discount) {
      throw new InvalidDiscountCodeException(code, "NOT_FOUND");
    }

    // Check category applicability
    if (discount.categoryId && discount.categoryId !== categoryId) {
      throw new InvalidDiscountCodeException(code, "NOT_APPLICABLE", {
        applicableCategory: discount.categoryId,
        requestedCategory: categoryId,
      });
    }

    // Check usage limit
    if (
      discount.maxUsageCount &&
      discount.currentUsage >= discount.maxUsageCount
    ) {
      throw new DiscountLimitReachedException(
        code,
        discount.maxUsageCount,
        discount.currentUsage
      );
    }

    // Check minimum ticket count
    if (quantity < discount.minTicketCount) {
      throw new InvalidDiscountCodeException(code, "MINIMUM_QUANTITY_NOT_MET", {
        minTicketCount: discount.minTicketCount,
        requestedQuantity: quantity,
      });
    }

    // Calculate discount amount
    let discountAmount = 0;
    if (discount.percentage) {
      discountAmount = (totalAmount * discount.percentage.toNumber()) / 100;
    } else if (discount.fixedAmount) {
      discountAmount = discount.fixedAmount.toNumber();
    }

    return {
      id: discount.id,
      discountAmount,
      percentage: discount.percentage?.toNumber(),
      fixedAmount: discount.fixedAmount?.toNumber(),
    };
  }

  private async updateShiftStatistics(
    shiftId: string,
    ticketCount: number,
    amount: number,
    paymentMethod: PaymentMethod
  ) {
    const updateData: any = {
      ticketsSold: { increment: ticketCount },
      totalSales: { increment: amount },
    };

    if (paymentMethod === "CASH") {
      updateData.cashSales = { increment: amount };
    } else if (paymentMethod === "CARD") {
      updateData.cardSales = { increment: amount };
    } else if (paymentMethod === "QR_PAYMENT") {
      updateData.qrSales = { increment: amount };
    }

    await this.prisma.shift.update({
      where: { id: shiftId },
      data: updateData,
    });
  }

  private async sendTicketNotifications(tickets: any[], customer?: any) {
    if (!customer) return;

    // Send SMS
    if (customer.phone) {
      // await this.smsService.sendTicket(customer.phone, tickets);
    }

    // Send Email
    if (customer.email) {
      // await this.emailService.sendTicket(customer.email, tickets);
    }
  }

  // Refund ticket
  async refundTicket(
    ticketId: string,
    refundDto: RefundTicketDto,
    userId: string
  ) {
    // Find ticket
    const ticket = await this.prisma.ticket.findUnique({
      where: { id: ticketId },
      include: {
        category: true,
        transaction: true,
      },
    });

    if (!ticket) {
      throw new TicketNotFoundException(ticketId);
    }

    // Check if already refunded
    if (ticket.status === "REFUNDED") {
      const existingRefund = await this.prisma.refund.findUnique({
        where: { ticketId },
      });
      throw new TicketAlreadyRefundedException(
        ticket.ticketNumber,
        existingRefund.processedAt
      );
    }

    // Check if already used
    if (ticket.status === "USED" || ticket.usageCount > 0) {
      throw new TicketAlreadyUsedException(
        ticket.ticketNumber,
        ticket.firstUsedAt
      );
    }

    // Check refund period (e.g., within 24 hours)
    const refundDeadline = new Date(ticket.soldAt);
    refundDeadline.setHours(refundDeadline.getHours() + 24);

    if (new Date() > refundDeadline) {
      throw new RefundPeriodExpiredException(
        ticket.ticketNumber,
        ticket.soldAt,
        refundDeadline
      );
    }

    // Calculate refund amount
    const amount = ticket.finalPrice.toNumber();
    const commission = refundDto.commission || 0;
    const refundedAmount = amount - (amount * commission) / 100;

    // Create refund record
    const refund = await this.prisma.refund.create({
      data: {
        ticketId,
        processedBy: userId,
        reason: refundDto.reason,
        amount,
        commission,
        refundedAmount,
        paymentMethod: refundDto.refundMethod || ticket.paymentMethod,
        status: "COMPLETED", // or PENDING if requires approval
      },
      include: {
        processor: {
          select: {
            id: true,
            firstName: true,
            lastName: true,
          },
        },
      },
    });

    // Update ticket status
    await this.prisma.ticket.update({
      where: { id: ticketId },
      data: {
        status: "REFUNDED",
        cancelledAt: new Date(),
      },
    });

    // Update shift statistics
    if (ticket.shiftId) {
      await this.prisma.shift.update({
        where: { id: ticket.shiftId },
        data: {
          refundsCount: { increment: 1 },
          refundsAmount: { increment: refundedAmount },
        },
      });
    }

    return {
      refund: {
        id: refund.id,
        ticketId: refund.ticketId,
        status: refund.status,
        amount: refund.amount.toNumber(),
        commission: refund.commission.toNumber(),
        refundedAmount: refund.refundedAmount.toNumber(),
        reason: refund.reason,
        processedBy: {
          id: refund.processor.id,
          name: `${refund.processor.firstName} ${refund.processor.lastName}`,
        },
        processedAt: refund.processedAt,
      },
      ticket: {
        id: ticket.id,
        ticketNumber: ticket.ticketNumber,
        status: "REFUNDED",
        cancelledAt: new Date(),
      },
      refundReceipt: {
        printUrl: `/api/v1/refunds/${refund.id}/receipt`,
        downloadUrl: `/api/v1/refunds/${refund.id}/download`,
      },
    };
  }
}
```

### 7.2 Tickets Controller

```typescript
// tickets/tickets.controller.ts
import {
  Controller,
  Get,
  Post,
  Body,
  Param,
  Query,
  UseGuards,
  Req,
  HttpCode,
  HttpStatus,
} from "@nestjs/common";
import {
  ApiTags,
  ApiOperation,
  ApiResponse,
  ApiBearerAuth,
  ApiQuery,
} from "@nestjs/swagger";
import { TicketsService } from "./tickets.service";
import { CreateTicketDto, RefundTicketDto } from "./dto";
import { JwtAuthGuard } from "../auth/guards/jwt-auth.guard";
import { RolesGuard } from "../auth/guards/roles.guard";
import { Roles } from "../auth/decorators/roles.decorator";

@ApiTags("Tickets")
@Controller("api/v1/tickets")
@UseGuards(JwtAuthGuard, RolesGuard)
@ApiBearerAuth()
export class TicketsController {
  constructor(private readonly ticketsService: TicketsService) {}

  @Get("categories")
  @Roles("ADMIN", "OPERATOR")
  @ApiOperation({ summary: "Get active ticket categories" })
  @ApiQuery({ name: "isActive", required: false, type: Boolean })
  @ApiQuery({
    name: "type",
    required: false,
    enum: ["SINGLE", "GROUP", "VIP", "STUDENT", "CHILD"],
  })
  @ApiResponse({
    status: 200,
    description: "Categories retrieved successfully",
  })
  async getCategories(
    @Query("isActive") isActive?: boolean,
    @Query("type") type?: string
  ) {
    const categories = await this.ticketsService.getCategories({
      isActive: isActive !== false,
      type,
    });

    return {
      status: "success",
      data: {
        categories,
        total: categories.length,
      },
      timestamp: new Date().toISOString(),
    };
  }

  @Post()
  @Roles("ADMIN", "OPERATOR")
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: "Create ticket sale" })
  @ApiResponse({ status: 201, description: "Tickets created successfully" })
  @ApiResponse({ status: 400, description: "Bad request - validation error" })
  @ApiResponse({ status: 404, description: "Category not found" })
  async createTickets(@Body() createTicketDto: CreateTicketDto, @Req() req) {
    const result = await this.ticketsService.createTickets(
      createTicketDto,
      req.user.id,
      req
    );

    return {
      status: "success",
      data: result,
      message: "Biletlar muvaffaqiyatli sotildi",
      timestamp: new Date().toISOString(),
    };
  }

  @Post(":id/refund")
  @Roles("ADMIN", "OPERATOR")
  @ApiOperation({ summary: "Refund ticket" })
  @ApiResponse({ status: 200, description: "Ticket refunded successfully" })
  @ApiResponse({
    status: 400,
    description: "Bad request - ticket cannot be refunded",
  })
  @ApiResponse({ status: 404, description: "Ticket not found" })
  async refundTicket(
    @Param("id") ticketId: string,
    @Body() refundDto: RefundTicketDto,
    @Req() req
  ) {
    const result = await this.ticketsService.refundTicket(
      ticketId,
      refundDto,
      req.user.id
    );

    return {
      status: "success",
      data: result,
      message: "Bilet muvaffaqiyatli qaytarildi",
      timestamp: new Date().toISOString(),
    };
  }

  @Get(":id")
  @Roles("ADMIN", "OPERATOR", "TECHNICAL")
  @ApiOperation({ summary: "Get ticket by ID" })
  @ApiResponse({ status: 200, description: "Ticket found" })
  @ApiResponse({ status: 404, description: "Ticket not found" })
  async getTicket(@Param("id") ticketId: string) {
    const ticket = await this.ticketsService.getTicketById(ticketId);

    return {
      status: "success",
      data: ticket,
      timestamp: new Date().toISOString(),
    };
  }

  @Get(":ticketNumber/verify")
  @Roles("ADMIN", "OPERATOR", "TECHNICAL")
  @ApiOperation({ summary: "Verify ticket by ticket number" })
  @ApiResponse({ status: 200, description: "Ticket verified" })
  async verifyTicket(@Param("ticketNumber") ticketNumber: string) {
    const verification = await this.ticketsService.verifyTicket(ticketNumber);

    return {
      status: "success",
      data: verification,
      timestamp: new Date().toISOString(),
    };
  }
}
```

### 7.3 QR Code Service

```typescript
// qrcode/qrcode.service.ts
import { Injectable } from "@nestjs/common";
import * as QRCode from "qrcode";

@Injectable()
export class QRCodeService {
  async generate(data: string): Promise<string> {
    try {
      // Generate QR code as base64 data URL
      const qrCodeDataUrl = await QRCode.toDataURL(data, {
        errorCorrectionLevel: "H",
        type: "image/png",
        quality: 1,
        margin: 1,
        width: 300,
        color: {
          dark: "#000000",
          light: "#FFFFFF",
        },
      });

      return qrCodeDataUrl;
    } catch (error) {
      throw new Error(`QR code generation failed: ${error.message}`);
    }
  }

  async generateBuffer(data: string): Promise<Buffer> {
    try {
      return await QRCode.toBuffer(data, {
        errorCorrectionLevel: "H",
        type: "png",
        width: 300,
      });
    } catch (error) {
      throw new Error(`QR code buffer generation failed: ${error.message}`);
    }
  }

  async verify(qrData: string): Promise<boolean> {
    // Basic validation - check if data is not empty and properly formatted
    if (!qrData || qrData.length === 0) {
      return false;
    }

    try {
      // Additional validation logic here
      return true;
    } catch (error) {
      return false;
    }
  }
}
```

### 7.4 Encryption Service

```typescript
// encryption/encryption.service.ts
import { Injectable } from "@nestjs/common";
import * as crypto from "crypto";

@Injectable()
export class EncryptionService {
  private readonly algorithm = "aes-256-gcm";
  private readonly key: Buffer;

  constructor() {
    // Get encryption key from environment
    const secretKey =
      process.env.ENCRYPTION_SECRET || "your-32-character-secret-key!!";
    this.key = crypto.scryptSync(secretKey, "salt", 32);
  }

  encrypt(text: string): string {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);

    let encrypted = cipher.update(text, "utf8", "hex");
    encrypted += cipher.final("hex");

    const authTag = cipher.getAuthTag();

    // Return IV + authTag + encrypted data as single string
    return `${iv.toString("hex")}:${authTag.toString("hex")}:${encrypted}`;
  }

  decrypt(encryptedData: string): string {
    try {
      const parts = encryptedData.split(":");

      if (parts.length !== 3) {
        throw new Error("Invalid encrypted data format");
      }

      const iv = Buffer.from(parts[0], "hex");
      const authTag = Buffer.from(parts[1], "hex");
      const encrypted = parts[2];

      const decipher = crypto.createDecipheriv(this.algorithm, this.key, iv);
      decipher.setAuthTag(authTag);

      let decrypted = decipher.update(encrypted, "hex", "utf8");
      decrypted += decipher.final("utf8");

      return decrypted;
    } catch (error) {
      throw new Error(`Decryption failed: ${error.message}`);
    }
  }

  hash(text: string): string {
    return crypto.createHash("sha256").update(text).digest("hex");
  }
}
```

### 7.5 Fiscal Service (Mock)

```typescript
// fiscal/fiscal.service.ts
import { Injectable } from "@nestjs/common";
import { ConfigService } from "@nestjs/config";

interface FiscalSaleRequest {
  amount: number;
  items: Array<{
    name: string;
    price: number;
    quantity: number;
  }>;
  paymentMethod: string;
}

interface FiscalResponse {
  fiscalSign: string;
  fiscalDocumentNumber: string;
  fiscalDateTime: Date;
  kkmSerialNumber: string;
}

@Injectable()
export class FiscalService {
  private readonly kkmSerial: string;
  private readonly fiscalEnabled: boolean;

  constructor(private configService: ConfigService) {
    this.kkmSerial = this.configService.get(
      "FISCAL_KKM_SERIAL",
      "KKM-001-2024"
    );
    this.fiscalEnabled =
      this.configService.get("FISCAL_ENABLED", "false") === "true";
  }

  async registerSale(
    request: FiscalSaleRequest
  ): Promise<FiscalResponse | null> {
    if (!this.fiscalEnabled) {
      return null;
    }

    try {
      // TODO: Integrate with actual fiscal device API
      // This is a mock implementation

      // Simulate API call delay
      await this.delay(500);

      // Generate mock fiscal data
      const fiscalResponse: FiscalResponse = {
        fiscalSign: this.generateFiscalSign(),
        fiscalDocumentNumber: this.generateDocumentNumber(),
        fiscalDateTime: new Date(),
        kkmSerialNumber: this.kkmSerial,
      };

      return fiscalResponse;
    } catch (error) {
      console.error("Fiscal registration failed:", error);
      throw new FiscalException(this.kkmSerial, "DEVICE_ERROR", error.message);
    }
  }

  async registerRefund(
    originalFiscalData: any,
    amount: number
  ): Promise<FiscalResponse | null> {
    if (!this.fiscalEnabled) {
      return null;
    }

    try {
      // TODO: Implement refund fiscal registration
      await this.delay(500);

      return {
        fiscalSign: this.generateFiscalSign(),
        fiscalDocumentNumber: this.generateDocumentNumber(),
        fiscalDateTime: new Date(),
        kkmSerialNumber: this.kkmSerial,
      };
    } catch (error) {
      console.error("Fiscal refund registration failed:", error);
      throw error;
    }
  }

  private generateFiscalSign(): string {
    // Generate 10-digit fiscal sign
    return Math.floor(1000000000 + Math.random() * 9000000000).toString();
  }

  private generateDocumentNumber(): string {
    // Generate 6-digit document number
    return Math.floor(100000 + Math.random() * 900000).toString();
  }

  private delay(ms: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, ms));
  }
}
```

---

## 8. TESTING

### 8.1 Unit Tests

```typescript
// tickets.service.spec.ts
import { Test, TestingModule } from "@nestjs/testing";
import { TicketsService } from "./tickets.service";
import { PrismaService } from "../prisma/prisma.service";
import { QRCodeService } from "../qrcode/qrcode.service";
import { FiscalService } from "../fiscal/fiscal.service";
import { EncryptionService } from "../encryption/encryption.service";

describe("TicketsService", () => {
  let service: TicketsService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        TicketsService,
        {
          provide: PrismaService,
          useValue: {
            ticket: {
              create: jest.fn(),
              findUnique: jest.fn(),
              count: jest.fn(),
            },
            shift: {
              findFirst: jest.fn(),
              update: jest.fn(),
            },
            ticketCategory: {
              findUnique: jest.fn(),
            },
          },
        },
        {
          provide: QRCodeService,
          useValue: {
            generate: jest.fn().mockResolvedValue("mock-qr-base64"),
          },
        },
        {
          provide: FiscalService,
          useValue: {
            registerSale: jest.fn(),
          },
        },
        {
          provide: EncryptionService,
          useValue: {
            encrypt: jest.fn().mockReturnValue("encrypted-data"),
            decrypt: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<TicketsService>(TicketsService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe("createTickets", () => {
    it("should throw NoActiveShiftException when no open shift", async () => {
      jest.spyOn(prisma.shift, "findFirst").mockResolvedValue(null);

      await expect(
        service.createTickets(
          { categoryId: "test", quantity: 1, paymentMethod: "CASH" },
          "user-id",
          {} as any
        )
      ).rejects.toThrow(NoActiveShiftException);
    });

    it("should create tickets successfully", async () => {
      const mockShift = {
        id: "shift-id",
        operatorId: "user-id",
        status: "OPEN",
      };

      const mockCategory = {
        id: "category-id",
        name: "Adult Entry",
        basePrice: 50000,
        isActive: true,
        validityDays: 1,
        maxUsageCount: 1,
      };

      jest.spyOn(prisma.shift, "findFirst").mockResolvedValue(mockShift as any);
      jest
        .spyOn(prisma.ticketCategory, "findUnique")
        .mockResolvedValue(mockCategory as any);
      jest.spyOn(prisma.ticket, "count").mockResolvedValue(0);

      const result = await service.createTickets(
        {
          categoryId: "category-id",
          quantity: 1,
          paymentMethod: "CASH",
        },
        "user-id",
        { ip: "127.0.0.1", headers: {} } as any
      );

      expect(result).toBeDefined();
      expect(result.tickets).toHaveLength(1);
      expect(result.summary.totalTickets).toBe(1);
    });

    it("should apply discount correctly", async () => {
      // Test discount application
    });

    it("should handle fiscal error gracefully", async () => {
      // Test fiscal error handling
    });
  });

  describe("refundTicket", () => {
    it("should throw TicketNotFoundException for invalid ticket", async () => {
      jest.spyOn(prisma.ticket, "findUnique").mockResolvedValue(null);

      await expect(
        service.refundTicket("invalid-id", { reason: "test" }, "user-id")
      ).rejects.toThrow(TicketNotFoundException);
    });

    it("should throw TicketAlreadyUsedException for used ticket", async () => {
      const usedTicket = {
        id: "ticket-id",
        status: "USED",
        usageCount: 1,
        firstUsedAt: new Date(),
      };

      jest
        .spyOn(prisma.ticket, "findUnique")
        .mockResolvedValue(usedTicket as any);

      await expect(
        service.refundTicket("ticket-id", { reason: "test" }, "user-id")
      ).rejects.toThrow(TicketAlreadyUsedException);
    });

    it("should refund ticket successfully", async () => {
      // Test successful refund
    });
  });
});
```

### 8.2 Integration Tests

```typescript
// tickets.e2e-spec.ts
import { Test } from "@nestjs/testing";
import { INestApplication, ValidationPipe } from "@nestjs/common";
import * as request from "supertest";
import { AppModule } from "../app.module";

describe("Tickets (e2e)", () => {
  let app: INestApplication;
  let accessToken: string;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleRef.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    await app.init();

    // Login to get access token
    const loginResponse = await request(app.getHttpServer())
      .post("/api/v1/auth/login")
      .send({
        username: "operator",
        password: "password123",
      });

    accessToken = loginResponse.body.data.tokens.accessToken;
  });

  afterAll(async () => {
    await app.close();
  });

  describe("POST /api/v1/tickets", () => {
    it("should create ticket successfully", () => {
      return request(app.getHttpServer())
        .post("/api/v1/tickets")
        .set("Authorization", `Bearer ${accessToken}`)
        .send({
          categoryId: "valid-category-id",
          quantity: 2,
          paymentMethod: "CASH",
          customer: {
            name: "Test Customer",
            phone: "+998901234567",
          },
        })
        .expect(201)
        .expect((res) => {
          expect(res.body.status).toBe("success");
          expect(res.body.data.tickets).toHaveLength(2);
          expect(res.body.data.tickets[0]).toHaveProperty("qrCode");
          expect(res.body.data.transaction).toHaveProperty("receiptNumber");
        });
    });

    it("should return 400 for invalid quantity", () => {
      return request(app.getHttpServer())
        .post("/api/v1/tickets")
        .set("Authorization", `Bearer ${accessToken}`)
        .send({
          categoryId: "valid-category-id",
          quantity: 0,
          paymentMethod: "CASH",
        })
        .expect(400)
        .expect((res) => {
          expect(res.body.status).toBe("error");
          expect(res.body.error.code).toBe("VALIDATION_ERROR");
        });
    });

    it("should return 404 for invalid category", () => {
      return request(app.getHttpServer())
        .post("/api/v1/tickets")
        .set("Authorization", `Bearer ${accessToken}`)
        .send({
          categoryId: "invalid-category-id",
          quantity: 1,
          paymentMethod: "CASH",
        })
        .expect(404)
        .expect((res) => {
          expect(res.body.error.code).toBe("CATEGORY_NOT_FOUND");
        });
    });
  });

  describe("POST /api/v1/tickets/:id/refund", () => {
    it("should refund ticket successfully", async () => {
      // First create a ticket
      const createResponse = await request(app.getHttpServer())
        .post("/api/v1/tickets")
        .set("Authorization", `Bearer ${accessToken}`)
        .send({
          categoryId: "valid-category-id",
          quantity: 1,
          paymentMethod: "CASH",
        });

      const ticketId = createResponse.body.data.tickets[0].id;

      // Then refund it
      return request(app.getHttpServer())
        .post(`/api/v1/tickets/${ticketId}/refund`)
        .set("Authorization", `Bearer ${accessToken}`)
        .send({
          reason: "Customer changed mind",
          commission: 5,
        })
        .expect(200)
        .expect((res) => {
          expect(res.body.status).toBe("success");
          expect(res.body.data.refund).toHaveProperty("refundedAmount");
          expect(res.body.data.ticket.status).toBe("REFUNDED");
        });
    });
  });
});
```

---

## 9. PERFORMANCE CONSIDERATIONS

### 9.1 Database Indexes

```sql
-- Critical indexes for ticket operations
CREATE INDEX idx_ticket_ticketNumber ON "Ticket"("ticketNumber");
CREATE INDEX idx_ticket_qrCode ON "Ticket"("qrCode");
CREATE INDEX idx_ticket_status ON "Ticket"("status");
CREATE INDEX idx_ticket_soldAt ON "Ticket"("soldAt");
CREATE INDEX idx_ticket_validDates ON "Ticket"("validFrom", "validUntil");
CREATE INDEX idx_ticket_categoryId ON "Ticket"("categoryId");

-- Transaction indexes
CREATE INDEX idx_transaction_receiptNumber ON "Transaction"("receiptNumber");
CREATE INDEX idx_transaction_processedAt ON "Transaction"("processedAt");

-- Discount indexes
CREATE INDEX idx_discount_code ON "Discount"("code");
CREATE INDEX idx_discount_dates ON "Discount"("validFrom", "validUntil");
```

### 9.2 Caching Strategy

```typescript
// Use Redis for caching
@Injectable()
export class TicketCacheService {
  constructor(@Inject("REDIS_CLIENT") private redis: Redis) {}

  async cacheCategory(category: TicketCategory) {
    await this.redis.setex(
      `category:${category.id}`,
      3600, // 1 hour
      JSON.stringify(category)
    );
  }

  async getCachedCategory(categoryId: string) {
    const cached = await this.redis.get(`category:${categoryId}`);
    return cached ? JSON.parse(cached) : null;
  }
}
```

---

## 10. DEPLOYMENT CHECKLIST

- [ ] Database migrations applied
- [ ] Encryption keys configured
- [ ] Fiscal device integrated and tested
- [ ] QR code generation tested
- [ ] Payment methods configured
- [ ] Email/SMS services integrated
- [ ] Receipt templates created
- [ ] Monitoring and logging enabled
- [ ] Backup strategy implemented
- [ ] Load testing completed

---

**End of RFC-002**
