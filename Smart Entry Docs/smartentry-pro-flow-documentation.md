# SMARTENTRY PRO TIZIMI ISH JARAYONLARI (FLOW)

## 1. TIZIMGA KIRISH FLOW

### 1.1 Foydalanuvchi autentifikatsiyasi
```
[START] → [Login sahifasi]
    ↓
[Login/Parol kiritish]
    ↓
[JWT token olish] ← [Server validatsiya]
    ↓
[Rol aniqlash] → [Admin/Operator/Texnik]
    ↓
[Dashboard redirect] → [Rollga mos interfeys]
    ↓
[Session boshlash] → [END]
```

## 2. BILET SOTISH FLOW

### 2.1 Oddiy bilet sotish jarayoni
```
[START] → [Kassa moduli ochish]
    ↓
[Bilet turini tanlash - Array[Bilet turi, Miqdorni kiritish, Narxi]
    ↓
[Narx avtomatik hisoblash]
    ↓
[To'lov usulini tanlash]:
    → [Naqd pul]
    → [Bank kartasi] 
    ↓
[To'lovni qabul qilish]
    ↓
    - Fiskal chek
[QR kod generatsiya] ← [Fiskal chek ma'lumotlari asosida bazaga yozish]
    ↓
[Chek chiqarish]:
    - QR kodli bilet 
    - Bilet amal qilish muddati
    - Bekor qilish muddati
    ↓
[Tranzaksiya yakunlash] → [END]
```

### 2.3 Bilet bekor qilish flow
```
[Bekor qilish so'rovi] → [Bilet ID kiritish]
    ↓
[Bilet holati tekshirish]:
    - Foydalanilgan/Foydalanilmagan
    - Bekor qilish muddati
    ↓
[Bekor qilish sababi]
    - To'lov turi(Naqd/Plastik)
    ↓
[Status yangilash] → [Bekor qilingan]
    ↓
[Moliyaviy qaytarish] → [END]
```

## 3. KIRISH NAZORATI FLOW

### 3.1 QR kod orqali kirish
```
[Mijoz turniketga yaqinlashadi]
    ↓
[QR kodni skanerlash] → [0.5 soniya]
    ↓
[Ma'lumotlar bazasidan tekshirish]:
    - Bilet haqiqiyligi
    - Amal qilish muddati
    - Takroriy foydalanish
    ↓
[Validatsiya natijasi]:
    → [✓ Muvaffaqiyatli]:
        - Yashil chiroq
        - Turniket ochiladi
        - Kirish qayd etiladi
        - Counter +1
    → [✗ Muvaffaqiyatsiz]:
        - Qizil chiroq
        - Xato ovozi
        - Sabab ko'rsatiladi
        - Hodisa logga yoziladi
    ↓
[Statistika yangilanadi] → [END]
```

### 3.2 FaceID orqali xodim kirishi
```
[Xodim kameraga qaradi]
    ↓
[Yuz tasviri olish] → [1-2 soniya]
    ↓
[AI yuz tanish algoritmi]:
    - Feature extraction
    - Database matching
    - Confidence score (>95%)
    ↓
[Identifikatsiya]:
    → [Tanildi]:
        - Xodim ma'lumotlari
        - Kirish vaqti qayd
        - Turniket ochiladi
        - "Xayrli tong, [Ism]" 
    → [Tanilmadi]:
        - Qayta urinish
        - 3 urinishdan so'ng
        - Xavfsizlik xabardor
    ↓
[Davomat yangilanadi] → [END]
```

## 4. KASSA OPERATSIYALARI FLOW

### 4.3 Kassa hisobotini olish flow
```
[Tasodifiy vaqtda (default => bugun),Bilet turlari kesimida, harbir bilet kesimida]
    ↓    ↓
[Belgilangan vaqtdagi sotilgan biletlarni ro'yhatini chiqarish]
[Excelga export qilish]
 → [END]
```

## 5. MONITORING FLOW

### 5.1 Real-time monitoring (OXIRDA)
```
[Dashboard yuklash]
    ↓
[WebSocket ulanish] ← [Server push events]
    ↓
[Har 1 soniyada yangilanadi]:
    - Aktiv turniketlar
    - Joriy kirishlar
    - Kutilmagan hodisalar
    - Kassa holati
    ↓
[Vizual yangilanish]:
    - Grafiklar
    - Raqamlar
    - Status indikatorlar
    ↓
[Alert bo'lsa] → [Bildirishnoma] → [END]
```

### 5.2 Xatoliklar monitoring
```
[Xatolik yuz berdi] → [Error handler]
    ↓
[Xatolik kategoriyasi]:
    → [Kritik]: 
        - SMS admin
        - Email yuborish
        - Ovozli qo'ng'iroq
    → [O'rtacha]:
        - Dashboard ogohlantirish
        - Log yozish
    → [Past]:
        - Faqat log
    ↓
[Texnik xodim oladi]
    ↓
[Tuzatish choralari] → [END]
```

### 5.3 Performance monitoring
```
[Har 5 daqiqada]
    ↓
[Metrikalar yig'ish]:
    - CPU usage
    - RAM usage
    - Disk space
    - Network latency
    - Database response time
    ↓
[Threshold tekshiruvi]
    ↓
[Alert generatsiya agar kerak]
    ↓
[Auto-scaling trigger] → [END]
```

## 6. HISOBOT GENERATSIYA FLOW

### 6.1 Kunlik hisobot
```
[22:00 avtomatik start - binoning ish vaqtidan kelib chiqib] 
    ↓
[Ma'lumotlar yig'ish]:
    - Sotilgan biletlar
    - Kirishlar soni
    - Moliyaviy ko'rsatkichlar
    - Xodimlar davomati
    ↓
[Agregatsiya va hisoblash]
    ↓
[Template qo'llash]
    ↓
[PDF/Excel generatsiya]
    ↓
[Email yuborish]:
    - Direktor
    - Buxgalteriya
    - Administrator
    ↓
[Arxivlash] → [END]
```

### 6.2 Custom hisobot yaratish
```
[Hisobot turi tanlash]
    ↓
[Parametrlar kiritish]:
    - Sanalar oralig'i
    - Ko'rsatkichlar
    - Guruplash
    - Saralash
    ↓
[SQL query bajarish]
    ↓
[Ma'lumotlarni formatlash]
    ↓
[Vizualizatsiya]:
    - Jadvallar
    - Grafiklar
    - Diagrammalar
    ↓
[Export options]:
    - PDF
    - Excel
    - CSV
    - XLSX
    ↓
[Saqlash/Yuborish] → [END]
```

### 6.3 Oylik/Yillik hisobotlar
```
[Oy/Yil tugashi]
    ↓
[Comprehensive data collection]:
    - Barcha kunlik hisobotlar
    - Trend analysis
    - YoY/MoM comparison
    ↓
[KPI hisoblash]:
    - Daromad o'sishi (Revenue growth)
    - Tashrif buyuruvchilar statistikasi (Visitor statistics)
    - Eng gavjum vaqtlarni tahlil qilish (Peak hours analysis)
    - Xodimlar samaradorligi (Staff productivity)
    ↓
[Executive summary yaratish]
    ↓
[Presentation tayyorlash]
    ↓
[Board meeting uchun saqlash] → [END]
```

## 7. TURNIKET BOSHQARUV FLOW

### 7.1 Turniket sozlash
```
[Yangi turniket qo'shish]
    ↓
[IP/Port konfiguratsiya]
    ↓
[Connection test]
    ↓
[Turniket parametrlari]:
    - Kirish/Chiqish
    - Ochilish vaqti
    - Ovoz signallari
    - LED sozlamalari
    ↓
[Test rejimi]:
    - QR test
    - Mexanik test
    ↓
[Faollashtirish] → [END]
```

### 7.3 Turniket maintenance flow
```
[Rejalashtirilgan texnik xizmat]
    ↓
[Turniket bloklash]
    ↓
[Diagnostika testlari]:
    - Mexanik qismlar
    - Sensorlar
    - LED/Audio
    ↓
[Tozalash va moylash]
    ↓
[Qayta kalibrovka]
    ↓
[Test mode ishga tushirish]
    ↓
[Faollashtirish] → [END]
```

<!-- ## 8. MA'LUMOTLAR SINXRONIZATSIYA FLOW(Dilmurodo yo'q dab aytdi)

### 8.1 Online/Offline rejim
```
[Internet uzilishi aniqlandi]
    ↓
[Offline rejimga o'tish]:
    - Local database
    - Cache ma'lumotlar
    - Limited funksiyalar
    ↓
[Offline ishlash]:
    - Bilet sotish davom
    - Kirish qayd qilish
    - Queue da saqlash
    ↓
[Internet qayta ulandi]
    ↓
[Sinxronizatsiya boshlash]:
    - Queue bo'shatish
    - Conflict resolution
    - Ma'lumotlar merge
    ↓
[Tasdiqlash]
    ↓
[Normal rejim] → [END]
```

### 8.2 Backup flow (Xudoshukur , Zarifboy)
```
[00:00 har kuni]
    ↓
[Full backup boshlash]:
    - Database dump
    - Files backup
    - Configuration
    ↓
[Compression]
    ↓
[Upload to cloud]:
    - Primary storage
    - Secondary mirror
    ↓
[Verification]
    ↓
[Old backup o'chirish] (30 kundan eski)
    ↓
[Report generatsiya] → [END]
``` -->

## 9. INTEGRATSIYA FLOW

### RFC: Integratsiya modulini texnik loyihalash

> [!IMPORTANT]
> **RFC Maqsadi:** SmartEntry Pro tizimining barcha tashqi tizimlar bilan integratsiya jarayonlarini standartlashtirish va ishonchli ma'lumot almashinuvini ta'minlash.

---

#### 9.1 To'lov tizimlari integratsiyasi

**Qo'llab-quvvatlanadigan platformalar:**
- ✅ Payme (Prioritet #1)
- ✅ Click (Prioritet #1)  
- ⚡ Uzcard (Prioritet #2)
- ⚡ Apelsin (Prioritet #2)

##### 9.1.1 Payme to'lov flow

```
[START] → [Kassa: Bilet tanlash]
    ↓
[Narx hisoblash] → [50,000 so'm]
    ↓
[To'lov usuli tanlash] → [Payme]
    ↓
[Order yaratish]:
    - Order ID: ORD-20251119-001
    - Amount: 50,000 so'm
    - Status: PENDING
    - Created: [timestamp]
    ↓
[Payme API Request]:
    POST https://checkout.paycom.uz/api
    Headers:
        - X-Auth: {merchant_id}:{signature}
    Body:
        - method: "CreateTransaction"
        - amount: 5000000 (tiyin)
        - account.order_id: "ORD-20251119-001"
        - time: [timestamp]
    ↓
[Payme Response]:
    - transaction_id: "63a1b2c3d4e5f678"
    - create_time: [timestamp]
    - state: 1 (created)
    ↓
[Redirect mijozni]:
    URL: https://checkout.paycom.uz/pay?id=63a1b2c3d4e5f678
    ↓
[Mijoz to'lov sahifasida]:
    - Karta raqamini kiritish
    - SMS kod tasdiqlash
    - To'lovni amalga oshirish
    ↓
[Payme Callback → SmartEntry]:
    POST /api/v1/webhooks/payme
    Headers:
        - X-Auth: {signature}
    Body:
        - method: "PerformTransaction"
        - id: "63a1b2c3d4e5f678"
        - params.account.order_id: "ORD-20251119-001"
    ↓
[Signature tekshirish]:
    Expected: HMAC-SHA256(body + secret_key)
    Received: [signature from header]
    ↓
[Signature valid?]
    → [❌ NO]: Return error -1 (Invalid signature)
    → [✅ YES]: Continue ↓
    ↓
[Database'dan order topish]:
    SELECT * FROM orders WHERE id = 'ORD-20251119-001'
    ↓
[Order mavjudmi?]
    → [❌ NO]: Return error -31001 (Order not found)
    → [✅ YES]: Continue ↓
    ↓
[To'lov allaqachon bajarilganmi?]
    → [✅ YES]: Return success (Idempotency)
    → [❌ NO]: Continue ↓
    ↓
[Transaction yaratish]:
    INSERT INTO transactions:
        - payme_transaction_id: "63a1b2c3d4e5f678"
        - order_id: "ORD-20251119-001"
        - amount: 50000
        - state: PROCESSING
        - create_time: [timestamp]
    ↓
[Payme'ga javob]:
    {
        "result": {
            "transaction": "63a1b2c3d4e5f678",
            "state": 1,
            "create_time": [timestamp]
        }
    }
    ↓
[Payme ikkinchi callback - PerformTransaction]:
    ↓
[Transaction statusni yangilash]:
    UPDATE transactions
    SET state = 'COMPLETED',
        perform_time = [timestamp]
    WHERE payme_transaction_id = "63a1b2c3d4e5f678"
    ↓
[Order statusni yangilash]:
    UPDATE orders
    SET status = 'PAID',
        paid_at = [timestamp]
    WHERE id = 'ORD-20251119-001'
    ↓
[Bilet aktivlashtirish]:
    - QR kod generatsiya
    - Bilet raqami: TKT-20251119-001
    - Status: ACTIVE
    - Valid until: [created + 1 day]
    ↓
[Fiskal chek chiqarish]:
    - OFD ga yuborish
    - Fiscal ID olish
    - QR kod bilan birlashtirish
    ↓
[Mijozga bildirishnoma]:
    SMS: "Sizning biletingiz muvaffaqiyatli sotib olindi. ID: TKT-20251119-001"
    Email: [PDF bilet + QR kod]
    ↓
[Biletni chop etish]:
    - QR kod
    - Bilet ma'lumotlari
    - Amal qilish muddati
    ↓
[END] → [Mijoz biletni oladi]
```

##### 9.1.2 Click to'lov flow

```
[START] → [Kassa: Bilet tanlash]
    ↓
[To'lov usuli] → [Click]
    ↓
[Click Prepare API]:
    POST https://api.click.uz/v2/merchant/prepare
    Body:
        - service_id: [service_id]
        - merchant_id: [merchant_id]
        - amount: 50000
        - transaction_param: "ORD-20251119-002"
        - return_url: "https://smartentry.uz/payment/success"
    ↓
[Click Response]:
    - click_trans_id: "123456789"
    - payment_url: "https://my.click.uz/services/pay?id=123456789"
    ↓
[Redirect to Click]
    ↓
[Mijoz to'lovni amalga oshiradi]
    ↓
[Click Callback #1 - Prepare]:
    POST /api/v1/webhooks/click
    Body:
        - click_trans_id: "123456789"
        - service_id: [service_id]
        - merchant_trans_id: "ORD-20251119-002"
        - amount: 50000
        - action: 0 (prepare)
        - sign_time: [timestamp]
        - sign_string: [md5 hash]
    ↓
[Sign tekshirish]:
    Expected: MD5(click_trans_id + service_id + secret_key + merchant_trans_id + amount + action + sign_time)
    ↓
[Order tekshirish]:
    - Order mavjudligini tekshirish
    - Amount to'g'riligini tekshirish
    - Order allaqachon to'lanmaganligini tekshirish
    ↓
[Javob berish]:
    {
        "click_trans_id": "123456789",
        "merchant_trans_id": "ORD-20251119-002",
        "merchant_prepare_id": "PREP-001",
        "error": 0,
        "error_note": "Success"
    }
    ↓
[Click Callback #2 - Complete]:
    POST /api/v1/webhooks/click
    Body:
        - action: 1 (complete)
        - ...
    ↓
[Transaction yakunlash]:
    - Order status → PAID
    - Bilet aktivlashtirish
    - QR kod generatsiya
    - Fiskal chek
    ↓
[Javob]:
    {
        "click_trans_id": "123456789",
        "merchant_trans_id": "ORD-20251119-002",
        "merchant_confirm_id": "CONF-001",
        "error": 0,
        "error_note": "Success"
    }
    ↓
[END]
```

##### 9.1.3 Umumiy to'lov xavfsizligi flow

```
[To'lov so'rovi keldi]
    ↓
[1. Signature verification]:
    - HMAC-SHA256 (Payme)
    - MD5 (Click)
    - Verify timestamp (max 5 min difference)
    ↓
[Signature valid?]
    → [❌ NO]: Log + Return 401 + Alert admin
    → [✅ YES]: Continue
    ↓
[2. Idempotency check]:
    Redis key: "payment:idempotency:{transaction_id}"
    TTL: 24 hours
    ↓
[Already processed?]
    → [✅ YES]: Return cached response
    → [❌ NO]: Continue
    ↓
[3. Rate limiting]:
    Redis key: "payment:ratelimit:{ip}:{minute}"
    Limit: 10 requests per minute
    ↓
[Rate limit exceeded?]
    → [✅ YES]: Return 429 Too Many Requests
    → [❌ NO]: Continue
    ↓
[4. Data validation]:
    - Amount > 0
    - Order ID format valid
    - Order exists in DB
    - Order not already paid
    ↓
[All valid?]
    → [❌ NO]: Log + Return error
    → [✅ YES]: Process payment
    ↓
[5. Database transaction]:
    BEGIN TRANSACTION
        - Lock order row (SELECT FOR UPDATE)
        - Check status again
        - Update transaction
        - Update order
        - Generate ticket
    COMMIT
    ↓
[6. Cache result]:
    Redis: Save response for idempotency
    ↓
[7. Background tasks]:
    Queue:
        - Send SMS
        - Send Email
        - Log to analytics
        - Update statistics
    ↓
[END]
```

---

#### 9.2 SMS va Email integratsiyasi

##### 9.2.1 SMS yuborish flow (Eskiz.uz)

```
[Trigger event]:
    - Bilet sotildi
    - To'lov muvaffaqiyatli
    - Kirish rad etildi
    - Xodim kechikdi
    ↓
[SMS template tanlash]:
    Type: TICKET_PURCHASED
    Template: "SmartEntry: Biletingiz #{ticket_id} tayyor. QR kodni saqlang."
    ↓
[Template'ni to'ldirish]:
    Variables:
        - {ticket_id}: "TKT-20251119-001"
        - {customer_name}: "Alisher"
    Result: "SmartEntry: Biletingiz #TKT-20251119-001 tayyor..."
    ↓
[Phone raqamni formatlash]:
    Input: "998901234567"
    Output: "+998901234567"
    ↓
[Eskiz authentication]:
    POST https://notify.eskiz.uz/api/auth/login
    Body:
        - email: [eskiz_email]
        - password: [eskiz_password]
    Response:
        - token: "eyJhbGci..."
    ↓
[Token cache]:
    Redis: "eskiz:token" → "eyJhbGci..."
    TTL: 29 days
    ↓
[SMS yuborish]:
    POST https://notify.eskiz.uz/api/message/sms/send
    Headers:
        - Authorization: "Bearer eyJhbGci..."
    Body:
        - mobile_phone: "+998901234567"
        - message: "SmartEntry: Biletingiz..."
        - from: "4546"
    ↓
[Response]:
    {
        "status": "success",
        "message_id": "msg_12345",
        "status_id": 1
    }
    ↓
[Database'ga yozish]:
    INSERT INTO sms_logs:
        - message_id: "msg_12345"
        - phone: "+998901234567"
        - message: "..."
        - status: "SENT"
        - provider: "ESKIZ"
        - sent_at: [timestamp]
    ↓
[Fallback check]:
    Agar Eskiz ishlamasa → Playmobile'ga o'tish
    ↓
[Delivery status check] (background task):
    GET https://notify.eskiz.uz/api/message/sms/status/{msg_12345}
    Every 30 seconds, max 5 attempts
    ↓
[Update status]:
    UPDATE sms_logs
    SET status = 'DELIVERED' / 'FAILED'
    WHERE message_id = 'msg_12345'
    ↓
[END]
```

##### 9.2.2 Email yuborish flow

```
[Email trigger]:
    - Bilet sotildi
    - Kunlik hisobot
    - Xatolik yuz berdi
    ↓
[Email type aniqlash]:
    Type: TICKET_WITH_QR
    ↓
[Template yuklash]:
    File: templates/email/ticket-purchased.html
    ↓
[QR kod generatsiya]:
    Data: "TKT-20251119-001|50000|2025-11-20"
    Format: PNG, 300x300px
    Buffer: [...binary data...]
    ↓
[PDF bilet yaratish]:
    - Template: ticket-template.pdf
    - Data: {ticket_id, customer, amount, qr_code}
    - Result: Buffer
    ↓
[Email content tayyorlash]:
    To: "customer@example.com"
    From: "noreply@smartentry.uz"
    Subject: "Sizning biletingiz - SmartEntry Pro"
    HTML: [rendered template]
    Attachments:
        - qr-code.png (inline, cid:qrcode)
        - ticket-TKT-20251119-001.pdf
    ↓
[SMTP yuborish]:
    Host: smtp.gmail.com
    Port: 587
    TLS: true
    Auth: [username, password]
    ↓
[Send email]:
    SMTP MAIL FROM
    SMTP RCPT TO
    SMTP DATA
    ↓
[Response]:
    250 OK: Message accepted
    ↓
[Log email]:
    INSERT INTO email_logs:
        - to: "customer@example.com"
        - subject: "..."
        - status: "SENT"
        - sent_at: [timestamp]
        - message_id: "msg_abc123"
    ↓
[END]
```

---

#### 9.3 Buxgalteriya (1C) integratsiyasi

```
[Scheduled task: Har kuni 22:00]
    ↓
[Ma'lumotlar to'plash]:
    SELECT 
        id, created_at, customer_name,
        amount, payment_method, items
    FROM sales
    WHERE DATE(created_at) = CURRENT_DATE
    AND status = 'COMPLETED'
    ↓
[Results]:
    - 150 ta savdo operatsiyasi
    - Jami summa: 7,500,000 so'm
    - 100 ta naqd, 50 ta plastik
    ↓
[1C formatiga konvertatsiya]:
    XML Format (1C:УТ standart):
    <?xml version="1.0" encoding="UTF-8"?>
    <КоммерческаяИнформация>
        <Документ>
            <Номер>ORD-20251119-001</Номер>
            <Дата>2025-11-19</Дата>
            <Контрагент>Наличный покупатель</Контрагент>
            <Сумма>50000</Сумма>
            <СпособОплаты>Наличные</СпособОплаты>
            <Товары>
                <Товар>
                    <Наименование>Билет взрослый</Наименование>
                    <Количество>2</Количество>
                    <Цена>25000</Цена>
                    <Сумма>50000</Сумма>
                </Товар>
            </Товары>
        </Документ>
    </КоммерческаяИнформация>
    ↓
[1C ga yuborish]:
    POST http://1c-server:8080/accounting/import/sales
    Headers:
        - Authorization: Basic [base64(username:password)]
        - Content-Type: application/xml
    Body: [XML data]
    ↓
[1C Response]:
    {
        "success": true,
        "imported": 150,
        "failed": 0,
        "errors": []
    }
    ↓
[Log integratsiya]:
    INSERT INTO integration_logs:
        - service: "1C"
        - type: "SALES_EXPORT"
        - records_count: 150
        - status: "SUCCESS"
        - exported_at: [timestamp]
    ↓
[Admin'ga bildirishnoma]:
    Email: "1C ga 150 ta savdo muvaffaqiyatli eksport qilindi"
    ↓
[END]
```

---

#### 9.4 Fiskal qurilmalar (OFD) integratsiyasi

```
[Bilet sotilganda]
    ↓
[To'lov muvaffaqiyatli]
    ↓
[Fiskal chek ma'lumotlarini tayyorlash]:
    Data:
        - STIR: 123456789
        - Terminal ID: TERM-001
        - Kassir: "Alisher Karimov"
        - Vaqt: 2025-11-19 15:30:00
        - Tovarlar:
            * Kattalar bileti x2 = 50,000 so'm
        - NDS (12%): 5,357 so'm
        - Jami: 50,000 so'm
        - To'lov turi: Plastik karta
    ↓
[OFD API ga yuborish]:
    POST https://ofd.soliq.uz/api/v1/fiscal/receipt
    Headers:
        - X-API-Key: [ofd_api_key]
        - Content-Type: application/json
    Body:
        {
            "tin": "123456789",
            "terminalId": "TERM-001",
            "cashier": "Alisher Karimov",
            "items": [...],
            "totalAmount": 50000,
            "paymentType": 1
        }
    ↓
[OFD Response]:
    {
        "success": true,
        "fiscalId": "FD-20251119-123456",
        "fiscalSign": "1234567890",
        "qrCode": "https://ofd.uz/check?id=FD-20251119-123456",
        "receiptUrl": "https://ofd.uz/receipt/FD-20251119-123456"
    }
    ↓
[Fiskal ma'lumotlarni saqlash]:
    UPDATE sales
    SET fiscal_id = 'FD-20251119-123456',
        fiscal_sign = '1234567890',
        fiscal_qr = 'https://ofd.uz/check...'
    WHERE id = 'ORD-20251119-001'
    ↓
[Bilet QR kod bilan birlashtirish]:
    Bilet QR: "TKT-20251119-001"
    Fiskal QR: "https://ofd.uz/check?id=FD-20251119-123456"
    ↓
[Chek chop etish]:
    Printer'ga yuborish:
        - Bilet QR kodi
        - Fiskal chek QR kodi
        - Barcha ma'lumotlar
    ↓
[END]
```

---

#### 9.5 Integratsiya xatoliklarini boshqarish

##### 9.5.1 Circuit Breaker pattern

```
[External service call]
    ↓
[Circuit state tekshirish]:
    States: CLOSED | OPEN | HALF_OPEN
    ↓
[State = CLOSED?]:
    Normal holatda ishlaydi
    ↓
[Service call]
    ↓
[Success?]
    → [✅ YES]: 
        - Reset failure counter
        - Return result
    → [❌ NO]:
        - Increment failure counter
        - Counter >= 5?
            → [✅ YES]: Circuit → OPEN
            → [❌ NO]: Continue
    ↓
[State = OPEN?]:
    Service ishlamayapti
    ↓
[Timeout tugadimi?] (60 seconds)
    → [❌ NO]: Return error immediately
    → [✅ YES]: Circuit → HALF_OPEN
    ↓
[State = HALF_OPEN?]:
    Test rejimi
    ↓
[Test service call]
    ↓
[Success?]
    → [✅ YES]: Circuit → CLOSED
    → [❌ NO]: Circuit → OPEN
```

##### 9.5.2 Retry strategiyasi (Exponential Backoff)

```
[Service call failed]
    ↓
[Retry soni < 3?]
    → [❌ NO]: Throw error
    → [✅ YES]: Continue
    ↓
[Retry delay hisoblash]:
    Attempt 1: 1000ms * 2^0 = 1 second
    Attempt 2: 1000ms * 2^1 = 2 seconds  
    Attempt 3: 1000ms * 2^2 = 4 seconds
    ↓
[Wait delay]
    ↓
[Retry service call]
    ↓
[Success?]
    → [✅ YES]: Return result
    → [❌ NO]: Increment retry + Repeat
```

##### 9.5.3 Fallback mexanizmi

```
[Primary service (Eskiz SMS)]
    ↓
[Call failed]
    ↓
[Error type?]:
    - Network error → Use fallback
    - Invalid data → Don't fallback
    - Auth error → Don't fallback
    - Timeout → Use fallback
    ↓
[Switch to fallback]:
    Playmobile SMS
    ↓
[Try fallback service]
    ↓
[Success?]
    → [✅ YES]: 
        - Log: Used fallback
        - Alert admin
        - Return result
    → [❌ NO]:
        - Log both failures
        - Alert admin (CRITICAL)
        - Return error
```

---

#### 9.6 Monitoring va Health Checks

```
[Health check endpoint: /health]
Every 30 seconds
    ↓
[Check all integrations]:
    ┌─────────────────────────────────┐
    │ 1. Database                     │
    │    SELECT 1                     │
    │    Latency: 5ms ✅              │
    ├─────────────────────────────────┤
    │ 2. Redis                        │
    │    PING                         │
    │    Latency: 2ms ✅              │
    ├─────────────────────────────────┤
    │ 3. Payme                        │
    │    GET /api/status              │
    │    Latency: 150ms ✅            │
    ├─────────────────────────────────┤
    │ 4. Click                        │
    │    GET /api/ping                │
    │    Latency: 200ms ✅            │
    ├─────────────────────────────────┤
    │ 5. Eskiz SMS                    │
    │    GET /api/user/get-limit      │
    │    Balance: 10,000 ✅           │
    ├─────────────────────────────────┤
    │ 6. Email SMTP                   │
    │    SMTP NOOP                    │
    │    Status: OK ✅                │
    ├─────────────────────────────────┤
    │ 7. 1C Server                    │
    │    GET /health                  │
    │    Status: OK ✅                │
    ├─────────────────────────────────┤
    │ 8. OFD Service                  │
    │    GET /api/status              │
    │    Status: OK ✅                │
    └─────────────────────────────────┘
    ↓
[All services healthy?]
    → [✅ YES]: Return 200 OK
    → [❌ NO]: Return 503 Service Unavailable
    ↓
[Store health metrics]:
    Prometheus metrics:
        - integration_health{service="payme"} = 1
        - integration_latency{service="payme"} = 150
    ↓
[Alert if unhealthy]:
    If any service down > 5 minutes:
        - SMS to admin
        - Email to admin
        - Dashboard alert
    ↓
[END]
```

---

#### 9.7 Integratsiya bazasi (Database schema)

```sql
-- Payment transactions table
CREATE TABLE payment_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id VARCHAR(50) NOT NULL,
    provider VARCHAR(20) NOT NULL, -- 'payme', 'click', 'uzcard'
    provider_transaction_id VARCHAR(100) UNIQUE,
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'UZS',
    status VARCHAR(20) NOT NULL, -- 'pending', 'processing', 'completed', 'failed', 'cancelled'
    
    -- Payme specific
    payme_time BIGINT,
    payme_state INTEGER,
    
    -- Click specific  
    click_trans_id VARCHAR(50),
    click_paydoc_id VARCHAR(50),
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP,
    
    -- Idempotency
    idempotency_key VARCHAR(100) UNIQUE,
    
    -- Metadata
    metadata JSONB,
    
    FOREIGN KEY (order_id) REFERENCES orders(id)
);

-- SMS logs table
CREATE TABLE sms_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    provider VARCHAR(20) NOT NULL, -- 'eskiz', 'playmobile'
    message_id VARCHAR(100),
    status VARCHAR(20) NOT NULL, -- 'sent', 'delivered', 'failed'
    error_message TEXT,
    sent_at TIMESTAMP DEFAULT NOW(),
    delivered_at TIMESTAMP,
    
    -- Reference
    reference_type VARCHAR(50), -- 'ticket', 'order', 'employee'
    reference_id VARCHAR(100),
    
    -- Metadata
    metadata JSONB
);

-- Email logs table  
CREATE TABLE email_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    to_email VARCHAR(255) NOT NULL,
    from_email VARCHAR(255) NOT NULL,
    subject VARCHAR(500) NOT NULL,
    body TEXT,
    status VARCHAR(20) NOT NULL,
    message_id VARCHAR(100),
    sent_at TIMESTAMP DEFAULT NOW(),
    
    -- Attachments
    has_attachments BOOLEAN DEFAULT FALSE,
    attachment_names TEXT[],
    
    -- Reference
    reference_type VARCHAR(50),
    reference_id VARCHAR(100),
    
    metadata JSONB
);

-- Integration logs table
CREATE TABLE integration_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service VARCHAR(50) NOT NULL, -- '1c', 'ofd', 'payme', etc.
    operation_type VARCHAR(50) NOT NULL, -- 'export', 'import', 'sync'
    status VARCHAR(20) NOT NULL, -- 'success', 'failed', 'partial'
    records_count INTEGER,
    error_message TEXT,
    request_data JSONB,
    response_data JSONB,
    duration_ms INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Fiscal receipts table
CREATE TABLE fiscal_receipts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sale_id VARCHAR(50) NOT NULL,
    fiscal_id VARCHAR(100) NOT NULL UNIQUE,
    fiscal_sign VARCHAR(100) NOT NULL,
    receipt_url TEXT,
    qr_code_url TEXT,
    tin VARCHAR(20) NOT NULL,
    terminal_id VARCHAR(50) NOT NULL,
    cashier_name VARCHAR(100) NOT NULL,
    total_amount DECIMAL(15,2) NOT NULL,
    vat_amount DECIMAL(15,2),
    items JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    sent_to_ofd_at TIMESTAMP,
    
    FOREIGN KEY (sale_id) REFERENCES sales(id)
);

-- Indexes for performance
CREATE INDEX idx_payment_transactions_order_id ON payment_transactions(order_id);
CREATE INDEX idx_payment_transactions_provider_tx_id ON payment_transactions(provider_transaction_id);
CREATE INDEX idx_payment_transactions_status ON payment_transactions(status);
CREATE INDEX idx_sms_logs_phone ON sms_logs(phone);
CREATE INDEX idx_sms_logs_sent_at ON sms_logs(sent_at);
CREATE INDEX idx_email_logs_to_email ON email_logs(to_email);
CREATE INDEX idx_integration_logs_service ON integration_logs(service);
CREATE INDEX idx_fiscal_receipts_sale_id ON fiscal_receipts(sale_id);
```

---

> [!NOTE]
> **Muhim eslatmalar:**
> 
> 1. **Signature verification** - Barcha webhook'larda majburiy
> 2. **Idempotency** - Qayta yuborilgan so'rovlar xavfsiz qayta ishlanadi
> 3. **Rate limiting** - API abuse'dan himoya
> 4. **Circuit breaker** - Tashqi xizmat ishlamasa avtomatik o'chirish
> 5. **Retry logic** - Vaqtinchalik xatoliklarda avtomatik qayta urinish
> 6. **Fallback** - Asosiy xizmat ishlamasa muqobil variantga o'tish
> 7. **Monitoring** - Barcha integratsiyalar real-time monitoring qilinadi

---

> [!WARNING]
> **Xavfsizlik talablari:**
>
> - ❌ Hech qachon API kalitlarni kodga yozmang
> - ❌ Signature tekshirmasdan webhook'ni qabul qilmang
> - ❌ Error message'larda sensitive ma'lumot ko'rsatmang
> - ✅ Barcha ma'lumotlarni encrypt qiling
> - ✅ HTTPS majburiy (production'da)
> - ✅ Rate limiting har bir endpoint'da bo'lishi kerak

## 10. XAVFSIZLIK FLOW

### 10.1 Shubhali faoliyat aniqlash
```
[Har bir harakat]
    ↓
[Pattern analysis]:
    - Ko'p marta xato login
    - Unusual vaqtda kirish
    - Ko'p bilet sotish
    ↓
[Risk score hisoblash]
    ↓
[Threshold tekshiruvi]:
    → [Yuqori risk]:
        - Account block
        - Admin alert
        - Investigation
    → [O'rta risk]:
        - Extra verification
        - Log monitoring
    → [Past risk]:
        - Continue normal
    ↓
[Audit trail] → [END]
```

### 10.2 Session boshqaruvi
```
[User login]
    ↓
[Session yaratish]:
    - Unique session ID
    - IP address bind
    ↓
[Activity monitoring]
    ↓
[Idle check har 1 daqiqa]:
    → [15 daqiqa harakatsiz]:
        - Warning modal
    → [20 daqiqa harakatsiz]:
        - Auto logout
    ↓
[Session destroy]
    ↓
[Login sahifaga redirect] → [END]
```

### 10.3 Audit log flow
```
[Har qanday muhim harakat]
    ↓
[Log entry yaratish]:
    - User ID
    - Action type
    - Timestamp
    - IP address
    - Old/New values
    ↓
[Database yozish]
    ↓
[Compliance check]:
    - GDPR
    - Local regulations
    ↓
[Long-term arxiv] → [END]
```

## 11. XODIMLAR BOSHQARUVI FLOW

### 11.1 Yangi xodim qo'shish
```
[HR so'rovi]
    ↓
[Xodim ma'lumotlari kiritish]:
    - FIO
    - Lavozim
    - Bo'lim
    - Ish grafigi
    - Rasm
    ↓
[FaceID ro'yxatdan o'tkazish]:
    - 5 ta surat olish
    - Turli burchaklar
    - Model training
    ↓
[Tizim huquqlari belgilash]
    ↓
[Aktivatsiya] → [END]
```

### 11.2 Davomat monitoring
```
[Xodim kirishi/chiqishi]
    ↓
[Vaqt qayd etish]
    ↓
[Ish soatlari hisoblash]:
    - Normal soatlar
    - Overtime
    - Kechikish
    - Erta ketish
    ↓
[Maosh hisoblash uchun export]
    ↓
[HR hisoboti] → [END]
```

## 12. ANALITIKA VA PROGNOZ FLOW

### 13.1 Trend analysis
```
[Historical data]
    ↓
[Time series analysis]:
    - Daily patterns
    - Weekly patterns
    - Seasonal trends
    ↓
[Anomaly detection]
    ↓
[Visualization]:
    - Line charts
    - Heat maps
    - Correlation matrix
    ↓
[Insights generation]
    ↓
[Recommendations] → [END]
```

## 13. MAINTENANCE VA UPGRADE FLOW

### 15.1 Sistema yangilash
```
[Update available]
    ↓
[Maintenance mode announcement]:
    - 24 soat oldin
    - 1 soat oldin
    ↓
[Backup creation]
    ↓
[Maintenance mode ON]
    ↓
[Update installation]:
    - Database migration
    - Code deployment
    - Config update
    ↓
[Testing]:
    - Smoke tests
    - Integration tests
    ↓
[Go live]
    ↓
[Monitoring] → [END]
```

## XULOSA

Ushbu flow diagrammalar SmartEntry Pro tizimining barcha asosiy jarayonlarini qamrab oladi. Har bir jarayon:
- **Optimallashtirilgan** - minimal qadamlar bilan maksimal natija
- **Xavfsiz** - har bir qadamda tekshiruv va validatsiya
- **Kengaytirilishi mumkin** - yangi funksiyalar qo'shish oson
- **Real-time** - tezkor javob berish vaqti
- **User-friendly** - oddiy va tushunarli interfeys

Tizim 24/7 rejimda ishlashga mo'ljallangan va yuqori yuklamalarga bardosh bera oladi.

---

**Versiya:** 1.0  
**Oxirgi yangilanish:** 2025-yil  
**Muallif:** Mbos-Union Team