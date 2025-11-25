## 1. OVERVIEW

### 1.1 Purpose

Kassa operatsiyalarini boshqarish, smena ochish/yopish, kunlik hisobotlarni generatsiya qilish va Excel eksport qilish tizimini tavsiflash.

### 1.2 Scope

- Smena ochish va yopish
- Kassa balansi nazorati
- Kunlik/haftalik/oylik hisobotlar
- Bilet turlari kesimida statistika
- Excel eksport
- Z-report (smena hisoboti)
- Kassa tekshiruvi (audit)

### 1.3 Key Features

- ✅ Operator level shift management
- ✅ Real-time cash balance tracking
- ✅ Multiple payment methods support
- ✅ Automated shift reconciliation
- ✅ Excel/PDF report export
- ✅ Transaction audit trail
- ✅ Cash variance detection
- ✅ Fiscal integration ready

### 1.4 Business Rules

- **Bir operatorning bir vaqtda faqat bitta ochiq smenasi bo'lishi mumkin**
- **Smena 24 soatdan oshmasligi kerak (avtomatik ogohlantirish)**
- **Smena yopilganda kassa balansi tekshirilishi shart**
- **Farq (difference) > 10,000 so'm bo'lsa admin tasdiqlash kerak**
- **Barcha tranzaksiyalar smena ichida qayd etiladi**
- **Smena yopilgandan keyin o'zgartirib bo'lmaydi**

---

## 2. BUSINESS FLOW

### 2.1 Smena Ochish Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────┐
│                    SMENA OCHISH JARAYONI                     │
└─────────────────────────────────────────────────────────────┘

[START] → Operator tizimga kiradi
    ↓
[STEP 1: OCHIQ SMENA TEKSHIRUVI]
├─ Query: SELECT * FROM Shift
│         WHERE operatorId = ? AND status = 'OPEN'
├─ Agar ochiq smena topilsa:
│  └─ ERROR: "Sizda allaqachon ochiq smena mavjud"
│     └─ Show: Smena ma'lumotlari
│     └─ Options:
│        ├─ Continue with existing shift
│        └─ Close old shift first
│     └─ [END]
    ↓
[STEP 2: OXIRGI SMENA MA'LUMOTLARINI OLISH]
├─ Query: SELECT * FROM Shift
│         WHERE operatorId = ?
│         ORDER BY closedAt DESC
│         LIMIT 1
├─ Oxirgi smena yopilgan balansni ko'rsatish
├─ Bu balans yangi smena uchun boshlang'ich bo'ladi
    ↓
[STEP 3: BOSHLANG'ICH BALANS KIRITISH]
├─ Operator naqd pul miqdorini kiritadi
├─ Validation:
│  ├─ Amount >= 0
│  ├─ Amount is number
│  ├─ Reasonable amount (< 100,000,000)
│  └─ Matches physical cash count
├─ Tavsiya: Oxirgi smena qoldig'iga teng bo'lsin
├─ Operator confirmation required
    ↓
[STEP 4: SMENA RAQAMI GENERATSIYA]
├─ Format: SFT-YYYYMMDD-XXX
├─ Example: SFT-20251105-001
├─ Logic:
│  ├─ Get today's date
│  ├─ Count shifts opened today
│  ├─ Increment counter
│  └─ Pad with zeros (3 digits)
├─ Ensure uniqueness (database constraint)
    ↓
[STEP 5: SMENA YARATISH]
├─ INSERT INTO Shift:
│  ├─ shiftNumber: generated
│  ├─ operatorId: current user
│  ├─ status: 'OPEN'
│  ├─ openingBalance: entered amount
│  ├─ closingBalance: NULL
│  ├─ expectedBalance: NULL
│  ├─ difference: NULL
│  ├─ cashSales: 0
│  ├─ cardSales: 0
│  ├─ qrSales: 0
│  ├─ totalSales: 0
│  ├─ ticketsSold: 0
│  ├─ refundsCount: 0
│  ├─ refundsAmount: 0
│  ├─ openedAt: NOW()
│  ├─ closedAt: NULL
│  └─ notes: operator's note (optional)
├─ Time: ~30ms
    ↓
[STEP 6: AUDIT LOG]
├─ INSERT INTO AuditLog:
│  ├─ userId: operatorId
│  ├─ action: 'SHIFT_OPEN'
│  ├─ module: 'CASH'
│  ├─ entityId: shift.id
│  ├─ newValue: shift data (JSON)
│  └─ timestamp: NOW()
    ↓
[STEP 7: CACHE UPDATE]
├─ Redis SET:
│  ├─ Key: `operator:${operatorId}:active_shift`
│  ├─ Value: shiftId
│  └─ TTL: 24 hours
├─ This allows fast lookup
    ↓
[STEP 8: NOTIFICATION]
├─ WebSocket broadcast:
│  ├─ Event: 'shift.opened'
│  ├─ Data: operator info + shift number
│  └─ Recipients: Admin dashboard
├─ Optional: SMS to supervisor
    ↓
[STEP 9: RESPONSE]
├─ Return shift details:
│  ├─ shiftNumber
│  ├─ openingBalance
│  ├─ openedAt
│  └─ operatorName
├─ Show success message
├─ Redirect to ticket sales screen
    ↓
[END] → Operator boshlaydi ishlashni

═══════════════════════════════════════════════════════════════

ERROR SCENARIOS:

[Already Has Open Shift]
├─ Message: "Sizda allaqachon ochiq smena mavjud"
├─ Show: Shift details
│  ├─ Shift number: SFT-20251105-001
│  ├─ Opened at: 09:00:00
│  ├─ Duration: 3 hours 25 minutes
│  └─ Current balance: 2,450,000 so'm
├─ Actions:
│  ├─ [Continue] → Use existing shift
│  └─ [Close Shift] → Close old, open new
    ↓
[END]

[Invalid Opening Balance]
├─ Message: "Boshlang'ich balans noto'g'ri"
├─ Details: Must be >= 0 and <= 100,000,000
├─ Action: Re-enter amount
    ↓
[RETRY]
```

### 2.2 Smena Yopish Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────┐
│                    SMENA YOPISH JARAYONI                     │
└─────────────────────────────────────────────────────────────┘

[START] → Operator "Smena yopish" tugmasini bosadi
    ↓
[STEP 1: OCHIQ SMENA TEKSHIRUVI]
├─ Find active shift for operator
├─ If not found:
│  └─ ERROR: "Ochiq smena topilmadi"
│     └─ [END]
├─ If found: Continue
    ↓
[STEP 2: SMENA MA'LUMOTLARINI YUKLASH]
├─ GET shift with all transactions
├─ Calculate current statistics:
│  ├─ Total tickets sold
│  ├─ Total sales amount
│  ├─ Cash/Card/QR breakdown
│  ├─ Refunds count and amount
│  └─ Expected cash balance
├─ Time: ~50-100ms
    ↓
[STEP 3: KUTILAYOTGAN BALANS HISOBLASH]
├─ Formula:
│  expectedBalance = openingBalance
│                    + cashSales
│                    - refundsAmount (cash only)
│
├─ Example:
│  ├─ Opening: 500,000
│  ├─ Cash sales: 2,500,000
│  ├─ Cash refunds: 50,000
│  └─ Expected: 2,950,000
    ↓
[STEP 4: JISMONIY PULI SANASH]
├─ Operator kassadagi naqd pulni sanaydi
├─ Kupyura bo'yicha breakdown (optional):
│  ├─ 100,000 x 15 = 1,500,000
│  ├─ 50,000 x 20 = 1,000,000
│  ├─ 20,000 x 10 = 200,000
│  ├─ 10,000 x 15 = 150,000
│  ├─ 5,000 x 20 = 100,000
│  └─ Total: 2,950,000
├─ Validation:
│  ├─ Total must be >= 0
│  ├─ Reasonable amount
│  └─ Confirmation dialog
    ↓
[STEP 5: FARQ HISOBLASH]
├─ difference = closingBalance - expectedBalance
│
├─ Examples:
│  ├─ 2,950,000 - 2,950,000 = 0 (Perfect! ✅)
│  ├─ 2,945,000 - 2,950,000 = -5,000 (Kam 5k)
│  └─ 2,960,000 - 2,950,000 = +10,000 (Ortiq 10k)
    ↓
[STEP 6: FARQ TAHLILI]
├─ If difference == 0:
│  └─ STATUS: PERFECT_MATCH
│     └─ Message: "Ajoyib! Balans to'g'ri"
│     └─ Auto-approve
│
├─ If |difference| <= 10,000:
│  └─ STATUS: MINOR_VARIANCE
│     └─ Message: "Kichik farq: {amount} so'm"
│     └─ Reason required (optional)
│     └─ Auto-approve
│
├─ If |difference| > 10,000:
│  └─ STATUS: MAJOR_VARIANCE
│     └─ Message: "Katta farq: {amount} so'm"
│     └─ Reason REQUIRED
│     └─ Admin approval REQUIRED
│     └─ Smena status: PENDING
│     └─ Wait for admin action
    ↓
[STEP 7: SABAB KIRITISH (if variance)]
├─ If difference != 0:
│  ├─ Operator must enter reason
│  ├─ Examples:
│  │  ├─ "Qaytim berish paytida xato"
│  │  ├─ "Kupyurani noto'g'ri hisoblagan"
│  │  └─ "Mijoz ortiqcha pul qoldirgan"
│  └─ Min length: 10 characters
    ↓
[STEP 8: ADMIN TASDIQLASH (if major variance)]
├─ If |difference| > 10,000:
│  ├─ Send notification to admin
│  ├─ Show variance details
│  ├─ Admin actions:
│  │  ├─ APPROVE → Smena yopiladi
│  │  ├─ REJECT → Operator qayta sanaydi
│  │  └─ INVESTIGATE → Tekshiruv
│  └─ Wait for admin response
│     └─ If rejected: Go back to STEP 4
    ↓
[STEP 9: SMENA YOPISH]
├─ UPDATE Shift SET:
│  ├─ status: 'CLOSED' (or 'PENDING' if waiting)
│  ├─ closingBalance: entered amount
│  ├─ expectedBalance: calculated amount
│  ├─ difference: calculated
│  ├─ closedAt: NOW()
│  ├─ closedBy: operatorId
│  ├─ notes: combined notes
│  └─ reconciledAt: NOW() (if approved)
├─ Time: ~30ms
    ↓
[STEP 10: STATISTIKA FINALIZATSIYA]
├─ Ensure all counters are accurate:
│  ├─ ticketsSold: final count
│  ├─ totalSales: final amount
│  ├─ cashSales: final cash
│  ├─ cardSales: final card
│  ├─ qrSales: final QR
│  ├─ refundsCount: final refunds
│  └─ refundsAmount: final refund amount
├─ These are frozen and cannot change
    ↓
[STEP 11: Z-REPORT GENERATSIYA]
├─ Create detailed shift report (Z-Report)
├─ Contents:
│  ├─ Operator information
│  ├─ Shift number and times
│  ├─ Opening/Closing balance
│  ├─ Sales breakdown by:
│  │  ├─ Ticket category
│  │  ├─ Payment method
│  │  └─ Hour of day
│  ├─ Refunds details
│  ├─ Cash variance
│  └─ Signatures section
├─ Format: PDF
├─ Store URL in database
├─ Time: ~500-1000ms
    ↓
[STEP 12: CACHE TOZALASH]
├─ Redis DELETE:
│  └─ Key: `operator:${operatorId}:active_shift`
├─ This marks operator as free
    ↓
[STEP 13: AUDIT LOG]
├─ INSERT INTO AuditLog:
│  ├─ action: 'SHIFT_CLOSE'
│  ├─ oldValue: shift before close
│  ├─ newValue: shift after close
│  └─ Important: Log variance amount
    ↓
[STEP 14: BILDIRISHNOMA]
├─ WebSocket broadcast:
│  ├─ Event: 'shift.closed'
│  ├─ Data: statistics summary
│  └─ Recipients: Admin dashboard
│
├─ Email to admin (if variance > 10k):
│  ├─ Subject: "Smena yopildi - Farq mavjud"
│  ├─ Details: Variance amount + reason
│  └─ Attachment: Z-Report PDF
│
├─ SMS to operator (optional):
│  └─ "Smenangiz yopildi. Umumiy savdo: X so'm"
    ↓
[STEP 15: RESPONSE]
├─ Show success screen:
│  ├─ "Smena muvaffaqiyatli yopildi"
│  ├─ Summary statistics
│  ├─ Variance (if any)
│  └─ Z-Report download link
│
├─ Actions:
│  ├─ [Download Z-Report]
│  ├─ [Print Z-Report]
│  ├─ [Open New Shift]
│  └─ [Logout]
    ↓
[END] → Operator smena tugadi

═══════════════════════════════════════════════════════════════

VARIANCE APPROVAL FLOW (Admin):

[Admin receives notification]
    ↓
[Open pending shift details]
├─ Shift number
├─ Operator name
├─ Expected balance
├─ Actual balance
├─ Variance: ±50,000 so'm
├─ Reason: "Mijoz 50k ortiqcha to'lagan, qaytarilmagan"
    ↓
[Admin decision]
├─ Option 1: APPROVE
│  └─ UPDATE Shift SET:
│     ├─ status: 'CLOSED'
│     ├─ reconciledAt: NOW()
│     ├─ reconciledBy: adminId
│     └─ approvalNote: "Tasdiqlangan"
│
├─ Option 2: REJECT
│  └─ UPDATE Shift SET:
│     ├─ status: 'OPEN'
│     └─ rejectionReason: "Qayta sanang"
│  └─ Notify operator to recount
│
└─ Option 3: INVESTIGATE
   └─ Mark for investigation
   └─ Assign investigator
   └─ Freeze shift temporarily
    ↓
[Notification to operator]
    ↓
[END]
```

### 2.3 Kassa Hisobotini Olish Flow

```
┌─────────────────────────────────────────────────────────────┐
│              KASSA HISOBOTINI OLISH JARAYONI                 │
└─────────────────────────────────────────────────────────────┘

[START] → User "Hisobotlar" bo'limiga kiradi
    ↓
[STEP 1: FILTRLARNI TANLASH]
├─ Sana oralig'i:
│  ├─ Bugun (default)
│  ├─ Kecha
│  ├─ Bu hafta
│  ├─ Bu oy
│  └─ Custom range (start-end)
│
├─ Bilet turi (optional):
│  ├─ Barchasi (default)
│  ├─ Kattalar
│  ├─ Bolalar
│  └─ VIP
│
├─ To'lov usuli (optional):
│  ├─ Barchasi (default)
│  ├─ Naqd
│  ├─ Karta
│  └─ QR to'lov
│
├─ Operator (optional - admin only):
│  ├─ Barchasi (default)
│  └─ Specific operator
│
├─ Guruplash:
│  ├─ Bilet turi bo'yicha
│  ├─ To'lov usuli bo'yicha
│  ├─ Operator bo'yicha
│  ├─ Soat bo'yicha
│  └─ Kun bo'yicha
    ↓
[STEP 2: MA'LUMOTLARNI YUPLASH]
├─ Complex SQL query with aggregations:
│
│  SELECT
│    tc.name as categoryName,
│    COUNT(t.id) as ticketCount,
│    SUM(t.finalPrice) as totalAmount,
│    SUM(CASE WHEN t.paymentMethod = 'CASH'
│        THEN t.finalPrice ELSE 0 END) as cashAmount,
│    SUM(CASE WHEN t.paymentMethod = 'CARD'
│        THEN t.finalPrice ELSE 0 END) as cardAmount,
│    AVG(t.finalPrice) as avgPrice,
│    MIN(t.soldAt) as firstSale,
│    MAX(t.soldAt) as lastSale
│  FROM Ticket t
│  INNER JOIN TicketCategory tc ON t.categoryId = tc.id
│  WHERE t.soldAt BETWEEN ? AND ?
│    AND t.status = 'SOLD'
│  GROUP BY tc.id, tc.name
│  ORDER BY totalAmount DESC
│
├─ Time: ~100-500ms (depends on data volume)
    ↓
[STEP 3: AGREGATSIYA VA HISOBLASH]
├─ Calculate totals:
│  ├─ Jami biletlar: COUNT(*)
│  ├─ Jami summa: SUM(finalPrice)
│  ├─ Naqd savdo: SUM(cash)
│  ├─ Karta savdo: SUM(card)
│  ├─ QR savdo: SUM(qr)
│  └─ O'rtacha narx: AVG(finalPrice)
│
├─ Calculate percentages:
│  ├─ Har bir kategoriya % = (category_sum / total) * 100
│  └─ Har bir to'lov usuli % = (method_sum / total) * 100
│
├─ Calculate trends (if comparing periods):
│  └─ Growth = ((current - previous) / previous) * 100
    ↓
[STEP 4: VIZUALIZATSIYA MA'LUMOTLARI]
├─ Prepare data for charts:
│  ├─ Pie chart: Sales by category
│  ├─ Bar chart: Sales by hour
│  ├─ Line chart: Sales trend
│  └─ Donut chart: Payment methods
│
├─ Format numbers:
│  ├─ Currency: 1,234,567 so'm
│  ├─ Percentage: 35.7%
│  └─ Count: 1,234 ta
    ↓
[STEP 5: JADVAL YARATISH]
├─ Create data table structure:
│
│  ┌──────────────┬────────┬───────────┬────────┬─────────┐
│  │ Bilet turi   │ Soni   │ Summa     │ Naqd   │ Karta   │
│  ├──────────────┼────────┼───────────┼────────┼─────────┤
│  │ Kattalar     │ 245    │ 12,250,000│ 8.5M   │ 3.75M   │
│  │ Bolalar      │ 156    │ 3,900,000 │ 2.8M   │ 1.1M    │
│  │ VIP          │ 23     │ 3,450,000 │ 450K   │ 3.0M    │
│  ├──────────────┼────────┼───────────┼────────┼─────────┤
│  │ JAMI         │ 424    │ 19,600,000│ 11.75M │ 7.85M   │
│  └──────────────┴────────┴───────────┴────────┴─────────┘
│
├─ Add summary row
├─ Add footer with totals
    ↓
[STEP 6: EKSPORT FORMATINI TANLASH]
├─ Excel (.xlsx)
│  ├─ Multiple sheets:
│  │  ├─ Summary (umumiy)
│  │  ├─ By Category
│  │  ├─ By Payment Method
│  │  ├─ Hourly Breakdown
│  │  └─ Transactions List
│  ├─ Formatting:
│  │  ├─ Header row: Bold, colored
│  │  ├─ Currency columns: formatted
│  │  ├─ Borders and alignment
│  │  └─ Auto-width columns
│  └─ Charts embedded
│
├─ PDF (.pdf)
│  ├─ Professional layout
│  ├─ Company logo
│  ├─ Report title and date
│  ├─ Summary section
│  ├─ Detailed tables
│  ├─ Charts/graphs
│  └─ Footer with page numbers
│
└─ CSV (.csv)
   ├─ Simple comma-separated
   ├─ UTF-8 encoding
   └─ For external processing
    ↓
[STEP 7: FAYL GENERATSIYA]
├─ If EXCEL selected:
│  ├─ Use library: exceljs / xlsx
│  ├─ Create workbook
│  ├─ Add sheets with data
│  ├─ Apply styling
│  ├─ Save to buffer
│  └─ Time: ~500-1500ms
│
├─ If PDF selected:
│  ├─ Use library: pdfkit / puppeteer
│  ├─ Create PDF document
│  ├─ Add content with styling
│  ├─ Render charts as images
│  ├─ Save to buffer
│  └─ Time: ~1000-3000ms
│
└─ If CSV selected:
   ├─ Simple text formatting
   ├─ Convert data to CSV format
   └─ Time: ~100ms
    ↓
[STEP 8: FAYL SAQLASH]
├─ Generate unique filename:
│  ├─ Format: report_{type}_{date}_{timestamp}.{ext}
│  └─ Example: report_sales_20251105_143025.xlsx
│
├─ Storage options:
│  ├─ Local disk (temporary)
│  ├─ Cloud storage (S3/Azure)
│  └─ Database (BYTEA field - small files)
│
├─ Generate download URL:
│  ├─ Signed URL (expires in 1 hour)
│  └─ Direct download link
    ↓
[STEP 9: AUDIT LOG]
├─ INSERT INTO AuditLog:
│  ├─ action: 'REPORT_GENERATED'
│  ├─ module: 'REPORTS'
│  ├─ metadata:
│  │  ├─ reportType: 'SALES'
│  │  ├─ dateRange: {start, end}
│  │  ├─ filters: applied filters
│  │  ├─ format: 'EXCEL'
│  │  └─ recordCount: number of rows
│  └─ timestamp: NOW()
    ↓
[STEP 10: RESPONSE]
├─ Return report metadata:
│  ├─ reportId
│  ├─ filename
│  ├─ downloadUrl
│  ├─ fileSize (bytes)
│  ├─ format
│  ├─ expiresAt
│  └─ summary statistics
│
├─ Frontend actions:
│  ├─ [Download] → Direct download
│  ├─ [Preview] → Show in browser
│  ├─ [Email] → Send to email
│  └─ [Share] → Generate share link
    ↓
[END] → User yuklab oladi yoki ko'radi

═══════════════════════════════════════════════════════════════

REAL-TIME HISOBOT (Dashboard):

[Dashboard loads]
    ↓
[Fetch real-time statistics]
├─ Redis cache first (fast)
├─ If not in cache → Database
├─ Update every 5 seconds (WebSocket)
    ↓
[Display metrics]
├─ Bugungi savdo: 19,600,000 so'm ↑
├─ Sotilgan biletlar: 424 ta
├─ Hozirgi tashrif buyuruvchilar: 187
├─ O'rtacha bilet narxi: 46,226 so'm
├─ Eng ko'p sotilgan: Kattalar (58%)
└─ Peak soat: 14:00-15:00 (89 ta)
    ↓
[Auto-refresh every 5s via WebSocket]
```
---

## 3. API SPECIFICATIONS

### 3.1 Open Shift

### 3.2 Close Shift

#### **POST** `/api/v1/shifts/{shiftId}/close`

**Description:**
Ochiq smenani yopish va hisobini yakunlash.

**Request Body:**

```typescript
interface CloseShiftDto {
  closingBalance: number; // Required - Jismoniy naqd pul
  cashBreakdown?: {
    // Optional - Kupyura bo'yicha
    "100000": number;
    "50000": number;
    "20000": number;
    "10000": number;
    "5000": number;
    "1000": number;
  };
  notes?: string; // Optional - Izoh
}
```

**Example Request:**

```json
{
  "closingBalance": 2950000,
  "cashBreakdown": {
    "100000": 15,
    "50000": 20,
    "20000": 10,
    "10000": 15,
    "5000": 20,
    "1000": 0
  },
  "notes": "Kunlik ish yakunlandi"
}
```

**Success Response (200 OK) - Perfect Match:**

```json
{
  "status": "success",
  "data": {
    "shift": {
      "id": "850e8400-e29b-41d4-a716-446655440300",
      "shiftNumber": "SFT-20251105-001",
      "operator": {
        "name": "Madina Karimova"
      },
      "status": "CLOSED",
      "openingBalance": 500000,
      "closingBalance": 2950000,
      "expectedBalance": 2950000,
      "difference": 0,
      "varianceStatus": "PERFECT_MATCH",
      "summary": {
        "ticketsSold": 156,
        "totalSales": 7800000,
        "cashSales": 2450000,
        "cardSales": 3250000,
        "qrSales": 2100000,
        "refundsCount": 3,
        "refundsAmount": 150000
      },
      "duration": {
        "hours": 9,
        "minutes": 15
      },
      "openedAt": "2025-11-05T09:00:00.000Z",
      "closedAt": "2025-11-05T18:15:00.000Z"
    },
    "zReport": {
      "reportId": "zrep-20251105-001",
      "downloadUrl": "/api/v1/reports/z-report/850e8400-e29b-41d4-a716-446655440300",
      "printUrl": "/api/v1/reports/z-report/850e8400-e29b-41d4-a716-446655440300/print"
    }
  },
  "message": "Smena muvaffaqiyatli yopildi. Balans to'g'ri!",
  "timestamp": "2025-11-05T18:15:00.234Z"
}
```

**Success Response (200 OK) - Minor Variance:**

```json
{
  "status": "success",
  "data": {
    "shift": {
      "id": "850e8400-e29b-41d4-a716-446655440300",
      "shiftNumber": "SFT-20251105-001",
      "status": "CLOSED",
      "openingBalance": 500000,
      "closingBalance": 2945000,
      "expectedBalance": 2950000,
      "difference": -5000,
      "varianceStatus": "MINOR_VARIANCE",
      "variancePercentage": -0.17,
      "summary": {
        "ticketsSold": 156,
        "totalSales": 7800000
      }
    },
    "variance": {
      "amount": -5000,
      "type": "SHORTAGE",
      "message": "5,000 so'm kam",
      "severity": "LOW",
      "requiresApproval": false,
      "autoApproved": true
    },
    "zReport": {
      "downloadUrl": "/api/v1/reports/z-report/850e8400-e29b-41d4-a716-446655440300"
    }
  },
  "message": "Smena yopildi. Kichik farq aniqlandi (-5,000 so'm)",
  "timestamp": "2025-11-05T18:15:00.234Z"
}
```

**Success Response (202 Accepted) - Major Variance (Pending Approval):**

```json
{
  "status": "success",
  "data": {
    "shift": {
      "id": "850e8400-e29b-41d4-a716-446655440300",
      "shiftNumber": "SFT-20251105-001",
      "status": "PENDING",
      "openingBalance": 500000,
      "closingBalance": 3000000,
      "expectedBalance": 2950000,
      "difference": 50000,
      "varianceStatus": "MAJOR_VARIANCE",
      "variancePercentage": 1.69
    },
    "variance": {
      "amount": 50000,
      "type": "OVERAGE",
      "message": "50,000 so'm ortiq",
      "severity": "HIGH",
      "requiresApproval": true,
      "reason": "Mijoz 50k ortiqcha to'lagan, qaytarilmagan",
      "approvalPending": true
    },
    "notification": {
      "message": "Admin tasdiqini kutmoqda",
      "estimatedTime": "15-30 daqiqa",
      "adminNotified": true
    }
  },
  "message": "Smena ma'lumotlari saqlandi. Admin tasdiqlashi kerak",
  "timestamp": "2025-11-05T18:15:00.234Z"
}
```

**Error Response (400 Bad Request) - Invalid Closing Balance:**

```json
{
  "status": "error",
  "error": {
    "code": "INVALID_CLOSING_BALANCE",
    "message": "Yopish balansi noto'g'ri",
    "details": {
      "closingBalance": -1000,
      "validation": {
        "min": 0,
        "message": "Balans 0 dan kichik bo'lishi mumkin emas"
      }
    }
  },
  "timestamp": "2025-11-05T18:15:00.234Z"
}
```

**Error Response (400 Bad Request) - Cash Breakdown Mismatch:**

```json
{
  "status": "error",
  "error": {
    "code": "CASH_BREAKDOWN_MISMATCH",
    "message": "Kupyuralar yig'indisi umumiy balansga mos kelmaydi",
    "details": {
      "declaredBalance": 2950000,
      "calculatedFromBreakdown": 2940000,
      "difference": -10000,
      "breakdown": {
        "100000": 15,
        "50000": 19,
        "20000": 10,
        "10000": 15,
        "5000": 20,
        "1000": 0
      }
    }
  },
  "timestamp": "2025-11-05T18:15:00.234Z"
}
```

---

### 3.3 Get Cash Report

#### **GET** `/api/v1/reports/cash`

**Description:**  
Kassa hisobotini olish (bilet turlari kesimida).

**Query Parameters:**

```typescript
interface CashReportQuery {
  startDate?: string; // ISO 8601, default: today 00:00
  endDate?: string; // ISO 8601, default: today 23:59
  categoryId?: string; // Optional filter by category
  paymentMethod?: "CASH" | "CARD" | "QR_PAYMENT";
  operatorId?: string; // Optional filter by operator
  groupBy?: "category" | "payment" | "operator" | "hour" | "day";
  format?: "json" | "excel" | "pdf" | "csv";
}
```

**Example Request:**

```http
GET /api/v1/reports/cash?startDate=2025-11-05T00:00:00Z&endDate=2025-11-05T23:59:59Z&groupBy=category&format=json
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "report": {
      "id": "report-20251105-143025",
      "type": "CASH_SALES",
      "period": {
        "start": "2025-11-05T00:00:00.000Z",
        "end": "2025-11-05T23:59:59.000Z",
        "label": "5 Noyabr 2025"
      },
      "summary": {
        "totalTickets": 424,
        "totalAmount": 19600000,
        "cashAmount": 11750000,
        "cardAmount": 7850000,
        "qrAmount": 0,
        "averageTicketPrice": 46226,
        "refundsCount": 8,
        "refundsAmount": 400000
      },
      "byCategory": [
        {
          "categoryId": "550e8400-e29b-41d4-a716-446655440001",
          "categoryName": "Kattalar uchun",
          "categoryType": "SINGLE",
          "ticketCount": 245,
          "totalAmount": 12250000,
          "percentage": 62.5,
          "cashAmount": 8500000,
          "cardAmount": 3750000,
          "averagePrice": 50000,
          "minPrice": 50000,
          "maxPrice": 50000
        },
        {
          "categoryId": "550e8400-e29b-41d4-a716-446655440002",
          "categoryName": "Bolalar uchun",
          "categoryType": "CHILD",
          "ticketCount": 156,
          "totalAmount": 3900000,
          "percentage": 19.9,
          "cashAmount": 2800000,
          "cardAmount": 1100000,
          "averagePrice": 25000,
          "minPrice": 25000,
          "maxPrice": 25000
        },
        {
          "categoryId": "550e8400-e29b-41d4-a716-446655440003",
          "categoryName": "VIP kirish",
          "categoryType": "VIP",
          "ticketCount": 23,
          "totalAmount": 3450000,
          "percentage": 17.6,
          "cashAmount": 450000,
          "cardAmount": 3000000,
          "averagePrice": 150000,
          "minPrice": 150000,
          "maxPrice": 150000
        }
      ],
      "byPaymentMethod": [
        {
          "method": "CASH",
          "count": 289,
          "amount": 11750000,
          "percentage": 59.9
        },
        {
          "method": "CARD",
          "count": 135,
          "amount": 7850000,
          "percentage": 40.1
        }
      ],
      "hourlyDistribution": [
        { "hour": "09:00", "count": 23, "amount": 1150000 },
        { "hour": "10:00", "count": 45, "amount": 2250000 },
        { "hour": "11:00", "count": 38, "amount": 1900000 },
        { "hour": "12:00", "count": 52, "amount": 2600000 },
        { "hour": "13:00", "count": 41, "amount": 2050000 },
        { "hour": "14:00", "count": 67, "amount": 3350000 },
        { "hour": "15:00", "count": 59, "amount": 2950000 },
        { "hour": "16:00", "count": 48, "amount": 2400000 },
        { "hour": "17:00", "count": 34, "amount": 1700000 },
        { "hour": "18:00", "count": 17, "amount": 850000 }
      ],
      "topOperators": [
        {
          "operatorId": "450e8400-e29b-41d4-a716-446655440400",
          "operatorName": "Madina Karimova",
          "ticketsSold": 156,
          "totalSales": 7800000,
          "percentage": 39.8
        },
        {
          "operatorId": "450e8400-e29b-41d4-a716-446655440401",
          "operatorName": "Aziz Rahimov",
          "ticketsSold": 145,
          "totalSales": 7250000,
          "percentage": 37.0
        }
      ],
      "generatedAt": "2025-11-05T14:30:25.000Z",
      "generatedBy": {
        "id": "user-id",
        "name": "Admin User"
      }
    }
  },
  "timestamp": "2025-11-05T14:30:25.123Z"
}
```

---

### 3.4 Export Cash Report

#### **POST** `/api/v1/reports/cash/export`

**Description:**  
Kassa hisobotini Excel/PDF formatida eksport qilish.

**Request Body:**

```typescript
interface ExportReportDto {
  startDate: string;
  endDate: string;
  format: "excel" | "pdf" | "csv";
  groupBy: "category" | "payment" | "operator";
  includeCharts?: boolean;
  includeSummary?: boolean;
  includeDetails?: boolean;
}
```

**Example Request:**

```json
{
  "startDate": "2025-11-05T00:00:00Z",
  "endDate": "2025-11-05T23:59:59Z",
  "format": "excel",
  "groupBy": "category",
  "includeCharts": true,
  "includeSummary": true,
  "includeDetails": true
}
```

**Success Response (200 OK):**

```json
{
  "status": "success",
  "data": {
    "report": {
      "id": "export-20251105-143530",
      "filename": "kassa_hisoboti_20251105.xlsx",
      "format": "excel",
      "fileSize": 245678,
      "downloadUrl": "https://storage.smartentry.uz/reports/kassa_hisoboti_20251105.xlsx?token=xyz",
      "expiresAt": "2025-11-05T15:35:30.000Z",
      "metadata": {
        "sheets": [
          "Umumiy ma'lumot",
          "Bilet turlari bo'yicha",
          "To'lov usullari",
          "Soatlik taqsimot",
          "Tranzaksiyalar"
        ],
        "totalRows": 428,
        "generatedIn": 1234
      }
    }
  },
  "message": "Hisobot muvaffaqiyatli yaratildi",
  "timestamp": "2025-11-05T14:35:30.123Z"
}
```

---

## 4. DATABASE SCHEMA

### 4.1 Shift Model

```prisma
// Kassa smenasi - operator ish vaqti va kassa balansi nazorati
model Shift {
  id              String    @id @default(uuid())

  // Smena identifikatori
  shiftNumber     String    @unique  // Noyob smena raqami (SFT-YYYYMMDD-XXX)

  // Operator ma'lumotlari
  operatorId      String    // Qaysi operator smenani ochgan

  // Smena holati
  status          ShiftStatus @default(OPEN)  // OPEN, CLOSED, PENDING, RECONCILED

  // Balans ma'lumotlari
  openingBalance  Decimal   @db.Decimal(12, 2)  // Smena ochish paytidagi naqd pul
  closingBalance  Decimal?  @db.Decimal(12, 2)  // Smena yopish paytidagi naqd pul
  expectedBalance Decimal?  @db.Decimal(12, 2)  // Kutilayotgan balans (hisoblangan)
  difference      Decimal?  @db.Decimal(12, 2)  // Farq (closing - expected)

  // Sotuvlar statistikasi (to'lov usuli bo'yicha)
  cashSales       Decimal   @default(0) @db.Decimal(12, 2)  // Naqd pul sotuvlari
  cardSales       Decimal   @default(0) @db.Decimal(12, 2)  // Karta orqali sotuvlar
  qrSales         Decimal   @default(0) @db.Decimal(12, 2)  // QR to'lov orqali sotuvlar
  totalSales      Decimal   @default(0) @db.Decimal(12, 2)  // Jami sotuvlar

  // Bilet statistikasi
  ticketsSold     Int       @default(0)  // Sotilgan biletlar soni

  // Qaytarish statistikasi
  refundsCount    Int       @default(0)  // Qaytarilgan biletlar soni
  refundsAmount   Decimal   @default(0) @db.Decimal(12, 2)  // Qaytarilgan summa

  // Vaqt ma'lumotlari
  openedAt        DateTime  @default(now())  // Smena ochilgan vaqt
  closedAt        DateTime?  // Smena yopilgan vaqt (NULL agar ochiq)

  // Tasdiqlash ma'lumotlari (katta farq bo'lganda)
  reconciledAt    DateTime?  // Qachon tasdiqlangan
  reconciledBy    String?    // Kim tasdiqlagan (admin ID)
  approvalNote    String?    // Tasdiqlash izohi

  // Qo'shimcha ma'lumotlar
  notes           String?    // Operator izohlari
  metadata        Json?      // Qo'shimcha JSON ma'lumotlar (masalan: kupyura breakdown)

  // Audit
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt

  // Munosabatlar
  operator        User      @relation("ShiftOperator", fields: [operatorId], references: [id])
  tickets         Ticket[]  // Ushbu smenada sotilgan biletlar
  transactions    Transaction[]  // Ushbu smenadagi tranzaksiyalar

  // Indexlar (tez qidiruv uchun)
  @@index([operatorId])        // Operator bo'yicha qidiruv
  @@index([status])            // Status bo'yicha qidiruv
  @@index([openedAt])          // Sana bo'yicha qidiruv
  @@index([shiftNumber])       // Smena raqami bo'yicha qidiruv
  @@index([operatorId, status]) // Operator va status kombinatsiyasi
}

// Smena statuslari
enum ShiftStatus {
  OPEN        // Ochiq - operator ishlayapti
  CLOSED      // Yopilgan - smena yakunlangan
  PENDING     // Kutilmoqda - admin tasdiqini kutmoqda (katta farq bo'lganda)
  RECONCILED  // Tasdiqlangan - admin tasdiqlagan
}
```

### 4.2 Report Model

```prisma
// Hisobotlar - yaratilgan va saqlangan hisobotlar
model Report {
  id              String    @id @default(uuid())

  // Hisobot turi va nomi
  type            ReportType  // DAILY, WEEKLY, MONTHLY, CUSTOM, Z_REPORT
  name            String      // Hisobot nomi (masalan: "Kunlik savdo hisoboti")
  description     String?     // Qisqacha tavsif

  // Hisobot parametrlari (JSON formatda)
  parameters      Json        // Filter va parametrlar: {startDate, endDate, groupBy, etc}

  // Hisobot ma'lumotlari (JSON formatda)
  data            Json        // Hisobot natijalari va statistika

  // Kim va qachon yaratgan
  generatedBy     String      // Foydalanuvchi ID
  generatedAt     DateTime    @default(now())  // Yaratilgan vaqt

  // Fayl ma'lumotlari (agar file sifatida saqlangan bo'lsa)
  fileUrl         String?     // Fayl saqlangan URL (cloud storage)
  fileSize        Int?        // Fayl hajmi (bytes)
  format          ReportFormat?  // PDF, EXCEL, CSV
  filename        String?     // Fayl nomi

  // Expiration (vaqtinchalik hisobotlar uchun)
  expiresAt       DateTime?   // Fayl o'chirilish vaqti (masalan: 7 kundan keyin)

  // Metadata
  metadata        Json?       // Qo'shimcha ma'lumotlar

  // Audit
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt

  // Munosabatlar
  generator       User        @relation(fields: [generatedBy], references: [id])

  // Indexlar
  @@index([type])              // Hisobot turi bo'yicha
  @@index([generatedAt])       // Sana bo'yicha
  @@index([generatedBy])       // Yaratuvchi bo'yicha
  @@index([type, generatedAt]) // Turi va sana kombinatsiyasi
}

// Hisobot turlari
enum ReportType {
  DAILY       // Kunlik hisobot
  WEEKLY      // Haftalik hisobot
  MONTHLY     // Oylik hisobot
  YEARLY      // Yillik hisobot
  CUSTOM      // Maxsus hisobot (custom date range)
  Z_REPORT    // Smena hisoboti (kassa Z-report)
  SHIFT       // Smena hisoboti
  SALES       // Sotuvlar hisoboti
  ATTENDANCE  // Davomat hisoboti
  ENTRY       // Kirish statistikasi
}

// Hisobot formatlari
enum ReportFormat {
  PDF         // PDF fayl
  EXCEL       // Excel (XLSX) fayl
  CSV         // CSV fayl
  JSON        // JSON format (API response)
}
```

### 4.3 Transaction Updates (Shift Integration)

```prisma
// Transaction modeliga qo'shimcha field
model Transaction {
  // ... existing fields ...

  shiftId         String?   // Qaysi smenada amalga oshgan (NULL bo'lishi mumkin)


  // Munosabat
  shift           Shift?    @relation(fields: [shiftId], references: [id])

  // Index
  @@index([shiftId])        // Smena bo'yicha qidiruv
}
```

### 4.4 User Updates (Shift Operator)

```prisma
// User modeliga qo'shimcha relation
model User {
  // ... existing fields ...

  // Smena munosabati
  shifts          Shift[]   @relation("ShiftOperator")
  reports         Report[]  // Yaratgan hisobotlari
}
```

---

## 5. REPORT GENERATION

### 5.1 Excel Report Structure

```typescript
// Excel hisobot tuzilmasi
interface ExcelReportStructure {
  workbook: {
    sheets: [
      {
        name: "Umumiy ma'lumot";
        sections: [
          {
            title: "Hisobot ma'lumotlari";
            data: {
              "Hisobot turi": "Kunlik savdo hisoboti";
              Sana: "5 Noyabr 2025";
              Yaratilgan: "5 Noyabr 2025, 14:30";
              Yaratuvchi: "Admin User";
            };
          },
          {
            title: "Umumiy statistika";
            data: {
              "Jami biletlar": "424 ta";
              "Jami summa": "19,600,000 so'm";
              Naqd: "11,750,000 so'm (59.9%)";
              Karta: "7,850,000 so'm (40.1%)";
              "O'rtacha narx": "46,226 so'm";
            };
          }
        ];
      },
      {
        name: "Bilet turlari";
        table: {
          headers: ["Bilet turi", "Soni", "Summa", "Naqd", "Karta", "%"];
          rows: [
            ["Kattalar", 245, 12250000, 8500000, 3750000, "62.5%"],
            ["Bolalar", 156, 3900000, 2800000, 1100000, "19.9%"],
            ["VIP", 23, 3450000, 450000, 3000000, "17.6%"]
          ];
          totals: ["JAMI", 424, 19600000, 11750000, 7850000, "100%"];
        };
        chart: {
          type: "pie";
          title: "Sotuvlar bilet turlari bo'yicha";
          position: "H2:O15";
        };
      },
      {
        name: "Soatlik taqsimot";
        table: {
          headers: ["Soat", "Biletlar", "Summa"];
          rows: [
            ["09:00-10:00", 23, 1150000],
            ["10:00-11:00", 45, 2250000]
            // ...
          ];
        };
        chart: {
          type: "column";
          title: "Soatlik savdo";
          position: "F2:M20";
        };
      },
      {
        name: "Tranzaksiyalar";
        table: {
          headers: [
            "Vaqt",
            "Bilet raqami",
            "Bilet turi",
            "Narx",
            "To'lov",
            "Operator"
          ];
          rows: [// All transactions];
          formatting: {
            dateFormat: "DD.MM.YYYY HH:mm";
            currencyFormat: "#,##0 so'm";
            freeze: { row: 1; col: 0 };
          };
        };
      }
    ];
    styling: {
      headerRow: {
        fill: "#4472C4";
        font: { bold: true; color: "#FFFFFF" };
      };
      dataRows: {
        alternateColor: "#F2F2F2";
      };
      totalsRow: {
        fill: "#E7E6E6";
        font: { bold: true };
      };
    };
  };
}
```

### 5.2 PDF Report Layout

```typescript
// PDF hisobot layouti
interface PDFReportLayout {
  header: {
    logo: "/assets/logo.png";
    company: "SmartEntry Pro";
    title: "KUNLIK SAVDO HISOBOTI";
    date: "5 Noyabr 2025";
  };
  sections: [
    {
      title: "UMUMIY MA'LUMOTLAR";
      content: [
        { label: "Sana"; value: "5 Noyabr 2025" },
        { label: "Yaratilgan"; value: "5 Noyabr 2025, 14:30" }
      ];
    },
    {
      title: "STATISTIKA";
      layout: "grid";
      metrics: [
        {
          icon: "ticket";
          label: "Jami biletlar";
          value: "424 ta";
          change: "+12%";
        },
        {
          icon: "money";
          label: "Jami summa";
          value: "19.6M so'm";
          change: "+8%";
        }
      ];
    },
    {
      title: "BILET TURLARI BO'YICHA";
      table: {
        // table data
      };
      chart: {
        type: "pie";
        // chart data
      };
    }
  ];
  footer: {
    pageNumbers: true;
    timestamp: true;
    signature: {
      label: "Mas'ul shaxs";
      line: true;
    };
  };
}
```

---

## 6. ERROR HANDLING

### 6.1 Custom Exceptions

```typescript
// exceptions/shift.exceptions.ts

export class ShiftAlreadyOpenException extends HttpException {
  constructor(existingShift: Shift) {
    super(
      {
        status: "error",
        error: {
          code: "SHIFT_ALREADY_OPEN",
          message: "Sizda allaqachon ochiq smena mavjud",
          details: {
            existingShift: {
              id: existingShift.id,
              shiftNumber: existingShift.shiftNumber,
              openedAt: existingShift.openedAt,
              duration: this.calculateDuration(existingShift.openedAt),
              currentBalance:
                existingShift.openingBalance + existingShift.totalSales,
            },
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }

  private calculateDuration(openedAt: Date): string {
    const now = new Date();
    const diff = now.getTime() - openedAt.getTime();
    const hours = Math.floor(diff / 3600000);
    const minutes = Math.floor((diff % 3600000) / 60000);
    return `${hours} soat ${minutes} daqiqa`;
  }
}

export class NoActiveShiftException extends HttpException {
  constructor(operatorId: string) {
    super(
      {
        status: "error",
        error: {
          code: "NO_ACTIVE_SHIFT",
          message: "Sizda ochiq smena yo'q. Avval smenani oching",
          details: {
            operatorId,
            action: "OPEN_SHIFT_REQUIRED",
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class ShiftVarianceException extends HttpException {
  constructor(variance: number, threshold: number) {
    const isOverage = variance > 0;
    const absVariance = Math.abs(variance);

    super(
      {
        status: "error",
        error: {
          code: "MAJOR_SHIFT_VARIANCE",
          message: `Katta farq aniqlandi: ${absVariance.toLocaleString()} so'm ${
            isOverage ? "ortiq" : "kam"
          }`,
          details: {
            variance,
            absVariance,
            threshold,
            type: isOverage ? "OVERAGE" : "SHORTAGE",
            requiresApproval: true,
            message: "Admin tasdiqini kutmoqda",
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.ACCEPTED
    ); // 202
  }
}

export class CashBreakdownMismatchException extends HttpException {
  constructor(declared: number, calculated: number, breakdown: any) {
    super(
      {
        status: "error",
        error: {
          code: "CASH_BREAKDOWN_MISMATCH",
          message: "Kupyuralar yig'indisi umumiy balansga mos kelmaydi",
          details: {
            declaredBalance: declared,
            calculatedFromBreakdown: calculated,
            difference: calculated - declared,
            breakdown,
          },
        },
        timestamp: new Date().toISOString(),
      },
      HttpStatus.BAD_REQUEST
    );
  }
}

export class ReportGenerationException extends HttpException {
  constructor(reportType: string, error: any) {
    super(
      {
        status: "error",
        error: {
          code: "REPORT_GENERATION_FAILED",
          message: "Hisobot yaratishda xatolik yuz berdi",
          details: {
            reportType,
            error: error.message,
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

### 7.1 Shift Service

```typescript
// shifts/shifts.service.ts
import { Injectable } from "@nestjs/common";
import { PrismaService } from "../prisma/prisma.service";
import { WebSocketGateway } from "../websocket/websocket.gateway";
import { ReportService } from "../reports/reports.service";

@Injectable()
export class ShiftsService {
  constructor(
    private prisma: PrismaService,
    private websocketGateway: WebSocketGateway,
    private reportService: ReportService,
    @Inject("REDIS_CLIENT") private redis: Redis
  ) {}

  async openShift(openShiftDto: OpenShiftDto, userId: string): Promise<Shift> {
    // Step 1: Check if operator already has open shift
    const existingShift = await this.prisma.shift.findFirst({
      where: {
        operatorId: userId,
        status: "OPEN",
      },
    });

    if (existingShift) {
      throw new ShiftAlreadyOpenException(existingShift);
    }

    // Step 2: Get previous shift for reference
    const previousShift = await this.prisma.shift.findFirst({
      where: { operatorId: userId },
      orderBy: { closedAt: "desc" },
    });

    // Step 3: Generate shift number
    const shiftNumber = await this.generateShiftNumber();

    // Step 4: Create shift
    const shift = await this.prisma.shift.create({
      data: {
        shiftNumber,
        operatorId: userId,
        status: "OPEN",
        openingBalance: openShiftDto.openingBalance,
        cashSales: 0,
        cardSales: 0,
        qrSales: 0,
        totalSales: 0,
        ticketsSold: 0,
        refundsCount: 0,
        refundsAmount: 0,
        openedAt: new Date(),
        notes: openShiftDto.notes,
      },
      include: {
        operator: {
          select: {
            id: true,
            firstName: true,
            lastName: true,
            username: true,
          },
        },
      },
    });

    // Step 5: Cache active shift
    await this.redis.setex(
      `operator:${userId}:active_shift`,
      86400, // 24 hours
      shift.id
    );

    // Step 6: Audit log
    await this.prisma.auditLog.create({
      data: {
        userId,
        action: "SHIFT_OPEN",
        module: "CASH",
        entityType: "Shift",
        entityId: shift.id,
        newValue: shift,
        ipAddress: "127.0.0.1", // TODO: Get from request
        status: "SUCCESS",
      },
    });

    // Step 7: WebSocket notification
    this.websocketGateway.broadcastShiftOpened(shift);

    return shift;
  }

  async closeShift(
    shiftId: string,
    closeShiftDto: CloseShiftDto,
    userId: string
  ): Promise<ShiftCloseResult> {
    // Step 1: Find shift
    const shift = await this.prisma.shift.findUnique({
      where: { id: shiftId },
      include: { operator: true },
    });

    if (!shift) {
      throw new NotFoundException("Smena topilmadi");
    }

    if (shift.operatorId !== userId) {
      throw new ForbiddenException("Bu smena sizga tegishli emas");
    }

    if (shift.status !== "OPEN") {
      throw new BadRequestException("Smena allaqachon yopilgan");
    }

    // Step 2: Validate cash breakdown (if provided)
    if (closeShiftDto.cashBreakdown) {
      const calculated = this.calculateCashFromBreakdown(
        closeShiftDto.cashBreakdown
      );

      if (calculated !== closeShiftDto.closingBalance) {
        throw new CashBreakdownMismatchException(
          closeShiftDto.closingBalance,
          calculated,
          closeShiftDto.cashBreakdown
        );
      }
    }

    // Step 3: Calculate expected balance
    const expectedBalance = this.calculateExpectedBalance(shift);

    // Step 4: Calculate variance
    const difference = closeShiftDto.closingBalance - expectedBalance;
    const absVariance = Math.abs(difference);

    // Step 5: Determine variance status
    let status: ShiftStatus = "CLOSED";
    let varianceStatus: string;

    if (difference === 0) {
      varianceStatus = "PERFECT_MATCH";
    } else if (absVariance <= 10000) {
      varianceStatus = "MINOR_VARIANCE";
    } else {
      varianceStatus = "MAJOR_VARIANCE";
      status = "PENDING"; // Requires admin approval
    }

    // Step 6: Update shift
    const updatedShift = await this.prisma.shift.update({
      where: { id: shiftId },
      data: {
        status,
        closingBalance: closeShiftDto.closingBalance,
        expectedBalance,
        difference,
        closedAt: new Date(),
        notes: closeShiftDto.notes
          ? `${shift.notes || ""}\n\nYopish: ${closeShiftDto.notes}`
          : shift.notes,
        metadata: {
          ...(shift.metadata as any),
          cashBreakdown: closeShiftDto.cashBreakdown,
          varianceStatus,
          closingNotes: closeShiftDto.notes,
        },
      },
    });

    // Step 7: Generate Z-Report
    const zReport = await this.reportService.generateZReport(updatedShift.id);

    // Step 8: Clear cache
    await this.redis.del(`operator:${userId}:active_shift`);

    // Step 9: Send notifications
    if (absVariance > 10000) {
      await this.sendVarianceAlert(updatedShift, difference);
    }

    // Step 10: WebSocket broadcast
    this.websocketGateway.broadcastShiftClosed(updatedShift);

    // Step 11: Audit log
    await this.prisma.auditLog.create({
      data: {
        userId,
        action: "SHIFT_CLOSE",
        module: "CASH",
        entityType: "Shift",
        entityId: shift.id,
        oldValue: shift,
        newValue: updatedShift,
        ipAddress: "127.0.0.1",
        status: "SUCCESS",
      },
    });

    return {
      shift: updatedShift,
      variance: {
        amount: difference,
        absAmount: absVariance,
        type: difference > 0 ? "OVERAGE" : "SHORTAGE",
        status: varianceStatus,
        requiresApproval: absVariance > 10000,
      },
      zReport,
    };
  }

  private async generateShiftNumber(): Promise<string> {
    const today = new Date();
    const dateStr = today.toISOString().split("T")[0].replace(/-/g, "");

    const count = await this.prisma.shift.count({
      where: {
        openedAt: {
          gte: new Date(today.setHours(0, 0, 0, 0)),
        },
      },
    });

    const sequence = (count + 1).toString().padStart(3, "0");
    return `SFT-${dateStr}-${sequence}`;
  }

  private calculateExpectedBalance(shift: Shift): number {
    return (
      shift.openingBalance.toNumber() +
      shift.cashSales.toNumber() -
      shift.refundsAmount.toNumber()
    );
  }

  private calculateCashFromBreakdown(breakdown: any): number {
    return (
      (breakdown["100000"] || 0) * 100000 +
      (breakdown["50000"] || 0) * 50000 +
      (breakdown["20000"] || 0) * 20000 +
      (breakdown["10000"] || 0) * 10000 +
      (breakdown["5000"] || 0) * 5000 +
      (breakdown["1000"] || 0) * 1000
    );
  }

  private async sendVarianceAlert(shift: Shift, variance: number) {
    // Send email to admin
    // Send SMS notification
    // Create alert in system
    await this.prisma.alert.create({
      data: {
        type: "MAJOR_CASH_VARIANCE",
        severity: "HIGH",
        source: "SHIFT",
        sourceId: shift.id,
        title: "Katta kassa farqi aniqlandi",
        message: `Smena ${shift.shiftNumber} da ${Math.abs(
          variance
        ).toLocaleString()} so'm farq`,
        isResolved: false,
      },
    });
  }

  async approveShiftVariance(
    shiftId: string,
    adminId: string,
    note?: string
  ): Promise<Shift> {
    const shift = await this.prisma.shift.findUnique({
      where: { id: shiftId },
    });

    if (shift.status !== "PENDING") {
      throw new BadRequestException("Bu smena tasdiqlashni kutmayapti");
    }

    return await this.prisma.shift.update({
      where: { id: shiftId },
      data: {
        status: "RECONCILED",
        reconciledAt: new Date(),
        reconciledBy: adminId,
        approvalNote: note,
      },
    });
  }
}
```

### 7.2 Report Service

```typescript
// reports/reports.service.ts
import { Injectable } from "@nestjs/common";
import { PrismaService } from "../prisma/prisma.service";
import * as ExcelJS from "exceljs";
import * as PDFDocument from "pdfkit";

@Injectable()
export class ReportsService {
  constructor(private prisma: PrismaService) {}

  async generateCashReport(query: CashReportQuery): Promise<CashReportData> {
    const startDate = new Date(
      query.startDate || new Date().setHours(0, 0, 0, 0)
    );
    const endDate = new Date(
      query.endDate || new Date().setHours(23, 59, 59, 999)
    );

    // Aggregate data by category
    const byCategory = await this.prisma.ticket.groupBy({
      by: ["categoryId"],
      where: {
        soldAt: { gte: startDate, lte: endDate },
        status: "SOLD",
      },
      _count: { id: true },
      _sum: { finalPrice: true },
      _avg: { finalPrice: true },
    });

    // Get category details
    const categories = await this.prisma.ticketCategory.findMany({
      where: {
        id: { in: byCategory.map((b) => b.categoryId) },
      },
    });

    // Build report data
    const categoryData = byCategory.map((item) => {
      const category = categories.find((c) => c.id === item.categoryId);
      return {
        categoryId: item.categoryId,
        categoryName: category.name,
        categoryType: category.type,
        ticketCount: item._count.id,
        totalAmount: item._sum.finalPrice.toNumber(),
        averagePrice: item._avg.finalPrice.toNumber(),
      };
    });

    // Calculate totals
    const summary = {
      totalTickets: categoryData.reduce(
        (sum, item) => sum + item.ticketCount,
        0
      ),
      totalAmount: categoryData.reduce(
        (sum, item) => sum + item.totalAmount,
        0
      ),
      averageTicketPrice:
        categoryData.reduce((sum, item) => sum + item.totalAmount, 0) /
        categoryData.reduce((sum, item) => sum + item.ticketCount, 0),
    };

    return {
      period: { start: startDate, end: endDate },
      summary,
      byCategory: categoryData,
      generatedAt: new Date(),
    };
  }

  async exportToExcel(reportData: CashReportData): Promise<Buffer> {
    const workbook = new ExcelJS.Workbook();

    // Sheet 1: Summary
    const summarySheet = workbook.addWorksheet("Umumiy ma'lumot");

    summarySheet.addRow(["KASSA HISOBOTI"]);
    summarySheet.addRow([]);
    summarySheet.addRow([
      "Sana oralig'i:",
      `${reportData.period.start.toLocaleDateString()} - ${reportData.period.end.toLocaleDateString()}`,
    ]);
    summarySheet.addRow([
      "Yaratilgan:",
      reportData.generatedAt.toLocaleString(),
    ]);
    summarySheet.addRow([]);
    summarySheet.addRow(["UMUMIY STATISTIKA"]);
    summarySheet.addRow(["Jami biletlar:", reportData.summary.totalTickets]);
    summarySheet.addRow(["Jami summa:", reportData.summary.totalAmount]);
    summarySheet.addRow([
      "O'rtacha narx:",
      Math.round(reportData.summary.averageTicketPrice),
    ]);

    // Apply styling
    summarySheet.getCell("A1").font = { size: 16, bold: true };
    summarySheet.getCell("A6").font = { size: 14, bold: true };

    // Sheet 2: By Category
    const categorySheet = workbook.addWorksheet("Bilet turlari");

    categorySheet.addRow(["Bilet turi", "Soni", "Summa", "O'rtacha narx", "%"]);

    reportData.byCategory.forEach((item) => {
      const percentage =
        (item.totalAmount / reportData.summary.totalAmount) * 100;
      categorySheet.addRow([
        item.categoryName,
        item.ticketCount,
        item.totalAmount,
        Math.round(item.averagePrice),
        percentage.toFixed(1) + "%",
      ]);
    });

    // Add totals row
    categorySheet.addRow([
      "JAMI",
      reportData.summary.totalTickets,
      reportData.summary.totalAmount,
      Math.round(reportData.summary.averageTicketPrice),
      "100%",
    ]);

    // Style header row
    const headerRow = categorySheet.getRow(1);
    headerRow.font = { bold: true, color: { argb: "FFFFFFFF" } };
    headerRow.fill = {
      type: "pattern",
      pattern: "solid",
      fgColor: { argb: "FF4472C4" },
    };

    // Auto-width columns
    categorySheet.columns.forEach((column) => {
      column.width = 15;
    });

    return await workbook.xlsx.writeBuffer();
  }

  async generateZReport(shiftId: string): Promise<Report> {
    const shift = await this.prisma.shift.findUnique({
      where: { id: shiftId },
      include: {
        operator: true,
        tickets: {
          include: { category: true },
        },
        transactions: true,
      },
    });

    // Generate PDF
    const pdfBuffer = await this.generateZReportPDF(shift);

    // Save to storage
    const filename = `z-report-${shift.shiftNumber}.pdf`;
    const fileUrl = await this.uploadToStorage(pdfBuffer, filename);

    // Create report record
    return await this.prisma.report.create({
      data: {
        type: "Z_REPORT",
        name: `Z-Report: ${shift.shiftNumber}`,
        parameters: { shiftId },
        data: this.buildZReportData(shift),
        generatedBy: shift.operatorId,
        fileUrl,
        fileSize: pdfBuffer.length,
        format: "PDF",
        filename,
      },
    });
  }

  private buildZReportData(shift: any): any {
    return {
      shift: {
        number: shift.shiftNumber,
        operator: `${shift.operator.firstName} ${shift.operator.lastName}`,
        openedAt: shift.openedAt,
        closedAt: shift.closedAt,
        duration: this.calculateDuration(shift.openedAt, shift.closedAt),
      },
      balance: {
        opening: shift.openingBalance.toNumber(),
        closing: shift.closingBalance?.toNumber(),
        expected: shift.expectedBalance?.toNumber(),
        difference: shift.difference?.toNumber(),
      },
      sales: {
        totalTickets: shift.ticketsSold,
        totalAmount: shift.totalSales.toNumber(),
        cash: shift.cashSales.toNumber(),
        card: shift.cardSales.toNumber(),
        qr: shift.qrSales.toNumber(),
      },
      refunds: {
        count: shift.refundsCount,
        amount: shift.refundsAmount.toNumber(),
      },
    };
  }

  private calculateDuration(start: Date, end: Date): string {
    const diff = end.getTime() - start.getTime();
    const hours = Math.floor(diff / 3600000);
    const minutes = Math.floor((diff % 3600000) / 60000);
    return `${hours}:${minutes.toString().padStart(2, "0")}`;
  }
}
```

---

## 8. TESTING

### 8.1 Unit Tests

```typescript
describe("ShiftsService", () => {
  let service: ShiftsService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [ShiftsService, PrismaService, ReportService],
    }).compile();

    service = module.get<ShiftsService>(ShiftsService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  describe("openShift", () => {
    it("should open new shift successfully", async () => {
      jest.spyOn(prisma.shift, "findFirst").mockResolvedValue(null);
      jest.spyOn(prisma.shift, "count").mockResolvedValue(0);

      const result = await service.openShift(
        { openingBalance: 500000 },
        "user-id"
      );

      expect(result).toBeDefined();
      expect(result.shiftNumber).toMatch(/SFT-\d{8}-\d{3}/);
      expect(result.status).toBe("OPEN");
    });

    it("should throw error if shift already open", async () => {
      const existingShift = { id: "shift-id", status: "OPEN" };
      jest
        .spyOn(prisma.shift, "findFirst")
        .mockResolvedValue(existingShift as any);

      await expect(
        service.openShift({ openingBalance: 500000 }, "user-id")
      ).rejects.toThrow(ShiftAlreadyOpenException);
    });
  });

  describe("closeShift", () => {
    it("should close shift with perfect balance", async () => {
      const shift = {
        id: "shift-id",
        openingBalance: 500000,
        cashSales: 2450000,
        refundsAmount: 0,
      };

      jest.spyOn(prisma.shift, "findUnique").mockResolvedValue(shift as any);

      const result = await service.closeShift(
        "shift-id",
        { closingBalance: 2950000 },
        "user-id"
      );

      expect(result.variance.status).toBe("PERFECT_MATCH");
      expect(result.shift.status).toBe("CLOSED");
    });

    it("should require approval for major variance", async () => {
      const shift = {
        id: "shift-id",
        openingBalance: 500000,
        cashSales: 2450000,
        refundsAmount: 0,
      };

      jest.spyOn(prisma.shift, "findUnique").mockResolvedValue(shift as any);

      const result = await service.closeShift(
        "shift-id",
        { closingBalance: 3000000 }, // 50k difference
        "user-id"
      );

      expect(result.variance.requiresApproval).toBe(true);
      expect(result.shift.status).toBe("PENDING");
    });
  });
});
```

---

## 9. PERFORMANCE & OPTIMIZATION

### 9.1 Database Indexes

```sql
-- Critical indexes for shift and report operations
CREATE INDEX idx_shift_operator_status ON "Shift"("operatorId", "status");
CREATE INDEX idx_shift_opened_at ON "Shift"("openedAt" DESC);
CREATE INDEX idx_shift_number ON "Shift"("shiftNumber");

CREATE INDEX idx_report_type_generated ON "Report"("type", "generatedAt" DESC);
CREATE INDEX idx_report_generated_by ON "Report"("generatedBy");

CREATE INDEX idx_ticket_sold_at ON "Ticket"("soldAt");
CREATE INDEX idx_ticket_category_sold ON "Ticket"("categoryId", "soldAt");
```

### 9.2 Caching Strategy

```typescript
// Cache frequently accessed data
class CacheService {
  // Cache active shift (24 hours)
  async cacheActiveShift(userId: string, shiftId: string) {
    await redis.setex(`operator:${userId}:active_shift`, 86400, shiftId);
  }

  // Cache daily statistics (5 minutes)
  async cacheDailyStats(date: string, stats: any) {
    await redis.setex(`stats:daily:${date}`, 300, JSON.stringify(stats));
  }
}
```

---

## 10. DEPLOYMENT CHECKLIST

- [ ] Database schema migrated
- [ ] Indexes created
- [ ] Redis configured
- [ ] File storage (S3/Azure) configured
- [ ] Excel/PDF libraries installed
- [ ] Fiscal integration tested
- [ ] Email/SMS services configured
- [ ] Report templates created
- [ ] Backup strategy implemented
- [ ] Monitoring enabled
- [ ] Load testing completed

---

**End of RFC-004**# SMARTENTRY PRO - RFC-004: CASH REGISTER OPERATIONS

**RFC Number:** RFC-004  
**Title:** Cash Register and Shift Management System  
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
5. [REPORT GENERATION](#5-report-generation)
6. [ERROR HANDLING](#6-error-handling)
7. [IMPLEMENTATION](#7-implementation)
8. [TESTING](#8-testing)

---

#### **POST** `/api/v1/shifts/open`

**Description:**  
Yangi smena ochish.

**Headers:**

```http
Authorization: Bearer {accessToken}
```

**Request Body:**

```typescript
interface OpenShiftDto {
  openingBalance: number; // Required, >= 0
  notes?: string; // Optional, max 500 chars
}
```

**Example Request:**

```json
{
  "openingBalance": 500000,
  "notes": "Kechagi qoldiq + 200k qo'shimcha"
}
```

**Success Response (201 Created):**

```json
{
  "status": "success",
  "data": {
    "shift": {
      "id": "850e8400-e29b-41d4-a716-446655440300",
      "shiftNumber": "SFT-20251105-001",
      "operator": {
        "id": "450e8400-e29b-41d4-a716-446655440400",
        "name": "Madina Karimova",
        "username": "madina.k"
      },
      "status": "OPEN",
      "openingBalance": 500000,
      "cashSales": 0,
      "cardSales": 0,
      "qrSales": 0,
      "totalSales": 0,
      "ticketsSold": 0,
      "refundsCount": 0,
      "refundsAmount": 0,
      "openedAt": "2025-11-05T09:00:00.000Z"
    },
    "previousShift": {
      "shiftNumber": "SFT-20251104-003",
      "closedAt": "2025-11-04T18:00:00.000Z",
      "closingBalance": 485000
    }
  },
  "message": "Smena muvaffaqiyatli ochildi",
  "timestamp": "2025-11-05T09:00:00.123Z"
}
```

**Error Response (400 Bad Request) - Already Has Open Shift:**

```json
{
  "status": "error",
  "error": {
    "code": "SHIFT_ALREADY_OPEN",
    "message": "Sizda allaqachon ochiq smena mavjud",
    "details": {
      "existingShift": {
        "id": "850e8400-e29b-41d4-a716-446655440299",
        "shiftNumber": "SFT-20251105-001",
        "openedAt": "2025-11-05T06:00:00.000Z",
        "duration": "3 hours 15 minutes",
        "currentBalance": 1250000,
        "ticketsSold": 45
      },
      "actions": [
        {
          "action": "CONTINUE",
          "label": "Mavjud smena bilan davom etish"
        },
        {
          "action": "CLOSE_AND_OPEN",
          "label": "Oldingi smenani yopib, yangisini ochish"
        }
      ]
    }
  },
  "timestamp": "2025-11-05T09:15:00.000Z"
}
```
