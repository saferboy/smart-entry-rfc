# RFC: Maintenance va Upgrade Flow

**Maqsad:** SmartEntry Pro tizimining barqaror ishlashini ta'minlash, yangilanishlarni xavfsiz amalga oshirish va tizimni minimal downtime bilan saqlash.

**Sana:** 2025-11-20  
**Versiya:** 1.0  
**Muallif:** Mbos-Union Team

---

## Mundarija

1. [Sistema yangilash flow](#131-sistema-yangilash-flow)
2. [Database migration flow](#132-database-migration-flow)
3. [Backup va restore flow](#133-backup-va-restore-flow)
4. [Rollback strategiyasi](#134-rollback-strategiyasi)
5. [Zero-downtime deployment](#135-zero-downtime-deployment)
6. [Health check va monitoring](#136-health-check-va-monitoring)
7. [Disaster recovery](#137-disaster-recovery)
8. [Performance optimization](#138-performance-optimization)
9. [Scheduled maintenance](#139-scheduled-maintenance)
10. [Database schema](#1310-database-schema)

---

## 13.1 Sistema yangilash flow

### 13.1.1 Update planning va tayyorgarlik

```
[Yangi versiya tayyor]
    ↓
[Release notes tayyorlash]:
    - Yangi funksiyalar
    - Bug fixes
    - Breaking changes
    - Migration qadamlari
    ↓
[Maintenance oynasini rejalashtirish]:
    Optimal vaqt: Tungi soat 02:00-04:00
    Hafta kunlari: Dushanba-Seshanba
    ↓
[Stakeholder'larga xabar berish]:
    Timeline:
        - 7 kun oldin: Email announcement
        - 3 kun oldin: Dashboard banner
        - 1 kun oldin: SMS/Email reminder
        - 2 soat oldin: Final warning
    ↓
[Pre-deployment checklist]:
    ✅ Backup strategiyasi tasdiqlangan
    ✅ Rollback plan tayyor
    ✅ Test environment'da muvaffaqiyatli test qilingan
    ✅ Database migration script'lari tekshirilgan
    ✅ Team a'zolari tayyor (on-call)
    ✅ Monitoring tools sozlangan
    ↓
[Deployment tayyor] → [13.1.2 ga o'tish]
```

### 13.1.2 Deployment jarayoni

```
[Deployment boshlash]
    ↓
[1. Maintenance mode yoqish]:
    POST /api/admin/maintenance/enable
    Response:
        {
            "status": "enabled",
            "message": "Sistema texnik ishlar olib borilmoqda",
            "estimated_duration": "30 minutes"
        }
    ↓
[Foydalanuvchilarga ko'rsatiladi]:
    ┌─────────────────────────────────────┐
    │  🔧 Texnik ishlar                   │
    │                                     │
    │  Tizim hozir yangilanmoqda.        │
    │  Taxminiy vaqt: 30 daqiqa          │
    │                                     │
    │  Iltimos, keyinroq qayta urinib    │
    │  ko'ring.                           │
    └─────────────────────────────────────┘
    ↓
[2. Active session'larni to'xtatish]:
    - Barcha active user'larga 5 daqiqa warning
    - Graceful shutdown (save state)
    - Force disconnect after timeout
    ↓
[3. Database backup]:
    pg_dump smartentry_pro > backup_$(date +%Y%m%d_%H%M%S).sql
    Backup size: ~2.5 GB
    Duration: ~3 minutes
    ↓
[Backup verification]:
    - File integrity check (MD5)
    - Size validation
    - Test restore (sample data)
    ↓
[4. Code deployment]:
    Method: Blue-Green deployment
    
    [Current: Blue (v1.5.0)]
        ↓
    [Deploy: Green (v1.6.0)]:
        - Git pull latest code
        - npm install dependencies
        - Build production bundle
        - Copy static assets
    ↓
[5. Database migration]:
    npm run migrate:up
    
    Migrations to apply:
        ✅ 001_add_maintenance_logs_table.sql
        ✅ 002_add_version_column.sql
        ✅ 003_update_indexes.sql
    
    Duration: ~2 minutes
    ↓
[6. Configuration update]:
    - Environment variables
    - Feature flags
    - API endpoints
    - Cache invalidation
    ↓
[7. Smoke tests]:
    Test suite:
        ✅ Database connection
        ✅ Redis connection
        ✅ API health check
        ✅ Critical endpoints
        ✅ Payment integration
        ✅ Authentication flow
    
    All tests passed: ✅
    ↓
[8. Traffic switch]:
    Load balancer: Blue → Green
    
    [Blue (v1.5.0)] ← 100% traffic
    [Green (v1.6.0)] ← 0% traffic
        ↓
    [Blue (v1.5.0)] ← 50% traffic
    [Green (v1.6.0)] ← 50% traffic
        ↓
    [Blue (v1.5.0)] ← 0% traffic
    [Green (v1.6.0)] ← 100% traffic
    ↓
[9. Monitoring]:
    Watch for 15 minutes:
        - Error rate
        - Response time
        - CPU/Memory usage
        - Database queries
        - User complaints
    ↓
[All metrics normal?]
    → [✅ YES]: Continue
    → [❌ NO]: Rollback (13.4 ga o'tish)
    ↓
[10. Maintenance mode o'chirish]:
    POST /api/admin/maintenance/disable
    ↓
[11. Post-deployment]:
    - Send success notification
    - Update documentation
    - Archive old version
    - Clean up temporary files
    ↓
[Deployment muvaffaqiyatli] → [END]
```

---

## 13.2 Database migration flow

### 13.2.1 Migration yaratish

```
[Schema o'zgarishi kerak]
    ↓
[Migration file yaratish]:
    Filename: 001_add_loyalty_program.sql
    
    -- UP migration
    CREATE TABLE loyalty_points (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        customer_id UUID NOT NULL,
        points INTEGER DEFAULT 0,
        tier VARCHAR(20) DEFAULT 'bronze',
        created_at TIMESTAMP DEFAULT NOW(),
        updated_at TIMESTAMP DEFAULT NOW(),
        
        FOREIGN KEY (customer_id) REFERENCES customers(id)
    );
    
    CREATE INDEX idx_loyalty_customer ON loyalty_points(customer_id);
    
    -- DOWN migration (rollback)
    DROP TABLE IF EXISTS loyalty_points;
    ↓
[Migration test (local)]:
    1. Apply migration: npm run migrate:up
    2. Test application
    3. Rollback: npm run migrate:down
    4. Verify rollback successful
    ↓
[Code review]:
    Checklist:
        ✅ Migration is idempotent
        ✅ Has both UP and DOWN
        ✅ No data loss
        ✅ Indexes added for performance
        ✅ Foreign keys validated
    ↓
[Staging test]:
    - Apply on staging DB
    - Run integration tests
    - Performance test
    - Rollback test
    ↓
[Production ready] → [13.2.2 ga o'tish]
```

### 13.2.2 Migration qo'llash (Production)

```
[Production migration]
    ↓
[1. Pre-migration backup]:
    Full database backup
    ↓
[2. Migration lock]:
    Redis: SET migration:lock 1 EX 3600
    Prevents concurrent migrations
    ↓
[3. Dry run]:
    BEGIN;
        -- Run migration
        -- Check results
    ROLLBACK;
    ↓
[Dry run successful?]
    → [❌ NO]: 
        - Investigate issue
        - Fix migration
        - Retry
    → [✅ YES]: Continue
    ↓
[4. Apply migration]:
    BEGIN;
        -- Migration SQL
        
        -- Log migration
        INSERT INTO schema_migrations (
            version,
            name,
            applied_at
        ) VALUES (
            '001',
            'add_loyalty_program',
            NOW()
        );
    COMMIT;
    ↓
[5. Verify migration]:
    - Table exists
    - Columns correct
    - Indexes created
    - Data integrity
    ↓
[6. Application compatibility check]:
    - Old code compatible? (for zero-downtime)
    - New code works?
    ↓
[7. Release lock]:
    Redis: DEL migration:lock
    ↓
[Migration complete] → [END]
```

---

## 13.3 Backup va restore flow

### 13.3.1 Automated backup

```
[Scheduled: Har kuni 03:00]
    ↓
[1. Backup type aniqlash]:
    Types:
        - Full backup (Yakshanba)
        - Incremental backup (Boshqa kunlar)
    ↓
[2. Pre-backup checks]:
    - Disk space: 50GB+ available ✅
    - Database size: 2.5GB
    - Estimated backup size: 800MB (compressed)
    ↓
[3. Database backup]:
    Full backup:
        pg_dump -Fc smartentry_pro > \
            /backups/full_$(date +%Y%m%d).dump
    
    Incremental:
        pg_dump -Fc --incremental \
            --since-backup=last_full \
            smartentry_pro > \
            /backups/incr_$(date +%Y%m%d).dump
    ↓
[4. Files backup]:
    Directories:
        - /uploads/tickets/
        - /uploads/qrcodes/
        - /uploads/receipts/
        - /config/
    
    tar -czf /backups/files_$(date +%Y%m%d).tar.gz \
        /uploads /config
    ↓
[5. Compression]:
    gzip -9 backup_file.dump
    Original: 2.5GB → Compressed: 800MB
    Compression ratio: 68%
    ↓
[6. Encryption]:
    gpg --encrypt --recipient admin@smartentry.uz \
        backup_file.dump.gz
    ↓
[7. Upload to cloud]:
    Destinations:
        - AWS S3: s3://smartentry-backups/
        - Local NAS: /mnt/nas/backups/
        - Offsite: rsync to remote server
    
    aws s3 cp backup_file.dump.gz.gpg \
        s3://smartentry-backups/$(date +%Y/%m/%d)/
    ↓
[8. Verify backup]:
    - File integrity (MD5 checksum)
    - Size validation
    - Test restore (sample)
    ↓
[9. Cleanup old backups]:
    Retention policy:
        - Daily backups: 7 kun
        - Weekly backups: 4 hafta
        - Monthly backups: 12 oy
        - Yearly backups: 5 yil
    
    find /backups -name "daily_*" -mtime +7 -delete
    ↓
[10. Backup report]:
    Email to admin:
        Subject: "✅ Backup muvaffaqiyatli - 2025-11-20"
        
        Backup details:
        - Type: Full
        - Size: 800MB
        - Duration: 5 minutes
        - Location: S3 + NAS
        - Status: SUCCESS
    ↓
[11. Log backup]:
    INSERT INTO backup_logs (
        type, size, duration, status, location
    ) VALUES (
        'full', 800, 300, 'success', 's3+nas'
    );
    ↓
[END]
```

### 13.3.2 Restore jarayoni

```
[Restore kerak (disaster scenario)]
    ↓
[1. Incident assessment]:
    Problem:
        - Data corruption
        - Accidental deletion
        - Hardware failure
        - Ransomware attack
    
    Severity: CRITICAL
    ↓
[2. Restore point aniqlash]:
    Available backups:
        - 2025-11-20 03:00 (Full) ← Select this
        - 2025-11-19 03:00 (Incremental)
        - 2025-11-18 03:00 (Incremental)
    
    Data loss: ~6 soat
    ↓
[3. Maintenance mode]:
    Enable maintenance mode
    Notify all users
    ↓
[4. Download backup]:
    aws s3 cp \
        s3://smartentry-backups/2025/11/20/full.dump.gz.gpg \
        /tmp/restore/
    
    Download size: 800MB
    Duration: ~2 minutes
    ↓
[5. Decrypt backup]:
    gpg --decrypt full.dump.gz.gpg > full.dump.gz
    ↓
[6. Decompress]:
    gunzip full.dump.gz
    Result: full.dump (2.5GB)
    ↓
[7. Verify backup integrity]:
    md5sum full.dump
    Compare with stored checksum
    ↓
[Integrity OK?]
    → [❌ NO]: 
        - Try previous backup
        - Alert team
    → [✅ YES]: Continue
    ↓
[8. Stop application]:
    systemctl stop smartentry-api
    systemctl stop smartentry-worker
    ↓
[9. Drop current database]:
    ⚠️ CRITICAL STEP
    
    -- Terminate connections
    SELECT pg_terminate_backend(pid)
    FROM pg_stat_activity
    WHERE datname = 'smartentry_pro';
    
    -- Drop database
    DROP DATABASE smartentry_pro;
    ↓
[10. Create fresh database]:
    CREATE DATABASE smartentry_pro
        OWNER = smartentry_user
        ENCODING = 'UTF8';
    ↓
[11. Restore backup]:
    pg_restore -d smartentry_pro \
        --verbose \
        --no-owner \
        --no-acl \
        /tmp/restore/full.dump
    
    Duration: ~10 minutes
    ↓
[12. Restore files]:
    tar -xzf files_20251120.tar.gz -C /
    
    Restored:
        - 50,000 ticket files
        - 50,000 QR codes
        - 10,000 receipts
    ↓
[13. Verify restore]:
    Checks:
        ✅ Table count matches
        ✅ Row counts correct
        ✅ Indexes rebuilt
        ✅ Foreign keys valid
        ✅ Files accessible
    
    SELECT COUNT(*) FROM customers; -- 10,000 ✅
    SELECT COUNT(*) FROM tickets;   -- 50,000 ✅
    SELECT COUNT(*) FROM sales;     -- 45,000 ✅
    ↓
[14. Start application]:
    systemctl start smartentry-api
    systemctl start smartentry-worker
    ↓
[15. Smoke tests]:
    - Login test
    - Ticket purchase test
    - Payment test
    - QR scan test
    ↓
[All tests passed?]
    → [❌ NO]: Investigate and fix
    → [✅ YES]: Continue
    ↓
[16. Disable maintenance mode]:
    System back online
    ↓
[17. Post-restore tasks]:
    - Notify users
    - Document incident
    - Update runbook
    - Schedule post-mortem
    ↓
[18. Data reconciliation]:
    Lost data (6 hours):
        - 150 ticket sales
        - 7,500,000 so'm revenue
    
    Action:
        - Contact customers
        - Reprocess transactions
        - Compensate if needed
    ↓
[Restore complete] → [END]
```

---

## 13.4 Rollback strategiyasi

### 13.4.1 Deployment rollback

```
[Deployment muammosi aniqlandi]
    ↓
[1. Incident severity]:
    Levels:
        - P0: Complete outage → Immediate rollback
        - P1: Major features broken → Quick rollback
        - P2: Minor issues → Evaluate options
        - P3: Cosmetic → Fix forward
    
    Current: P0 (Complete outage)
    ↓
[2. Rollback decision]:
    Decision maker: Tech Lead / CTO
    Time: < 5 minutes
    ↓
[3. Announce rollback]:
    Slack: "@channel Rollback boshlandi - v1.6.0 → v1.5.0"
    ↓
[4. Traffic switch]:
    Load balancer:
        Green (v1.6.0) ← 100% traffic
            ↓
        Green (v1.6.0) ← 50% traffic
        Blue (v1.5.0) ← 50% traffic
            ↓
        Green (v1.6.0) ← 0% traffic
        Blue (v1.5.0) ← 100% traffic
    
    Duration: 30 seconds
    ↓
[5. Monitor metrics]:
    Watch for 5 minutes:
        ✅ Error rate: 0.1% (normal)
        ✅ Response time: 150ms (normal)
        ✅ Active users: 500 (stable)
    ↓
[Metrics normal?]
    → [✅ YES]: Rollback successful
    → [❌ NO]: Deeper issue, investigate
    ↓
[6. Database rollback (if needed)]:
    → [13.4.2 ga o'tish]
    ↓
[7. Post-rollback]:
    - Disable Green environment
    - Preserve logs for analysis
    - Schedule post-mortem
    ↓
[8. Root cause analysis]:
    - What went wrong?
    - Why wasn't it caught in testing?
    - How to prevent in future?
    ↓
[9. Fix and redeploy]:
    - Fix issues
    - Test thoroughly
    - Schedule new deployment
    ↓
[END]
```

### 13.4.2 Database migration rollback

```
[Migration muammosi]
    ↓
[1. Stop application]:
    Prevent data corruption
    ↓
[2. Check migration status]:
    SELECT * FROM schema_migrations
    ORDER BY applied_at DESC
    LIMIT 1;
    
    Result:
        version: 001
        name: add_loyalty_program
        applied_at: 2025-11-20 03:15:00
    ↓
[3. Run DOWN migration]:
    BEGIN;
        -- Rollback script
        DROP TABLE IF EXISTS loyalty_points;
        
        -- Remove from migrations log
        DELETE FROM schema_migrations
        WHERE version = '001';
    COMMIT;
    ↓
[4. Verify rollback]:
    - Table dropped
    - Indexes removed
    - No orphaned data
    ↓
[5. Restore from backup (if needed)]:
    If rollback script failed:
        → [13.3.2 Restore flow]
    ↓
[6. Restart application]:
    Old version (compatible with old schema)
    ↓
[7. Verify system]:
    - Application works
    - No errors
    - Users can access
    ↓
[END]
```

---

## 13.5 Zero-downtime deployment

### 13.5.1 Blue-Green deployment

```
[Zero-downtime deployment kerak]
    ↓
[Architecture]:
    ┌─────────────────────────────────────┐
    │     Load Balancer (Nginx)           │
    └─────────────┬───────────────────────┘
                  │
         ┌────────┴────────┐
         │                 │
    ┌────▼─────┐     ┌────▼─────┐
    │  Blue    │     │  Green   │
    │ (v1.5.0) │     │ (v1.6.0) │
    │          │     │          │
    │ Active   │     │ Standby  │
    └────┬─────┘     └────┬─────┘
         │                │
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │    Database     │
         │   (Shared)      │
         └─────────────────┘
    ↓
[Deployment qadamlari]:
    
    [1. Green environment tayyorlash]:
        - Deploy new code (v1.6.0)
        - Install dependencies
        - Build assets
        - Configure environment
    ↓
    [2. Database migration (backward compatible)]:
        -- Add new column (nullable)
        ALTER TABLE customers
        ADD COLUMN loyalty_tier VARCHAR(20);
        
        -- Old code still works (ignores new column)
        -- New code uses new column
    ↓
    [3. Green environment test]:
        Internal testing:
            - Health check
            - Smoke tests
            - Integration tests
    ↓
    [4. Canary release]:
        Traffic distribution:
            Blue: 95%
            Green: 5%
        
        Monitor for 10 minutes
    ↓
    [Canary successful?]
        → [❌ NO]: Rollback instantly
        → [✅ YES]: Continue
    ↓
    [5. Gradual traffic shift]:
        Blue: 95% → 75% → 50% → 25% → 0%
        Green: 5% → 25% → 50% → 75% → 100%
        
        Each step: 5 minutes monitoring
    ↓
    [6. Blue environment deactivate]:
        Keep for 24 hours (quick rollback)
        Then decommission
    ↓
    [7. Cleanup old data (if needed)]:
        -- After 1 week, if no rollback
        ALTER TABLE customers
        DROP COLUMN old_column;
    ↓
[Zero-downtime deployment complete] → [END]
```

### 13.5.2 Database schema evolution

```
[Schema o'zgarishi (zero-downtime)]
    ↓
[Strategy: Expand-Contract pattern]
    
    ┌─────────────────────────────────────┐
    │ Phase 1: EXPAND (Add new)           │
    └─────────────────────────────────────┘
    ↓
[1. Add new column/table]:
    -- Nullable, default value
    ALTER TABLE customers
    ADD COLUMN email_verified BOOLEAN DEFAULT FALSE;
    
    -- Old code: ignores new column
    -- New code: uses new column
    ↓
[2. Deploy new code]:
    Blue-Green deployment
    New code writes to both old and new
    ↓
[3. Backfill data]:
    -- Background job
    UPDATE customers
    SET email_verified = (email IS NOT NULL)
    WHERE email_verified IS NULL;
    
    Process: 1000 rows/second
    Total: 10,000 customers
    Duration: ~10 seconds
    ↓
    ┌─────────────────────────────────────┐
    │ Phase 2: MIGRATE (Dual write)       │
    └─────────────────────────────────────┘
    ↓
[4. Verify data consistency]:
    -- Check all rows migrated
    SELECT COUNT(*) FROM customers
    WHERE email_verified IS NULL;
    
    Result: 0 ✅
    ↓
    ┌─────────────────────────────────────┐
    │ Phase 3: CONTRACT (Remove old)      │
    └─────────────────────────────────────┘
    ↓
[5. Stop using old column]:
    Deploy code that only uses new column
    ↓
[6. Wait period]:
    Wait 1 week (safety buffer)
    Monitor for issues
    ↓
[7. Remove old column]:
    ALTER TABLE customers
    DROP COLUMN old_email_field;
    ↓
[Schema evolution complete] → [END]
```

---

## 13.6 Health check va monitoring

### 13.6.1 Application health check

```
[Health check endpoint: /health]
Every 30 seconds
    ↓
[1. Basic checks]:
    ┌─────────────────────────────────────┐
    │ Application Status                  │
    ├─────────────────────────────────────┤
    │ ✅ API Server: Running              │
    │ ✅ Worker Processes: 4/4 active     │
    │ ✅ Uptime: 15 days 6 hours          │
    │ ✅ Memory: 2.1GB / 8GB (26%)        │
    │ ✅ CPU: 15%                         │
    │ ✅ Disk: 45GB / 100GB (45%)         │
    └─────────────────────────────────────┘
    ↓
[2. Database health]:
    -- Connection test
    SELECT 1;
    
    -- Active connections
    SELECT COUNT(*) FROM pg_stat_activity;
    Result: 25 / 100 ✅
    
    -- Slow queries
    SELECT COUNT(*) FROM pg_stat_activity
    WHERE state = 'active'
    AND now() - query_start > interval '5 seconds';
    Result: 0 ✅
    
    -- Database size
    SELECT pg_database_size('smartentry_pro');
    Result: 2.5GB ✅
    ↓
[3. Redis health]:
    PING
    Response: PONG ✅
    
    INFO memory
    used_memory: 150MB / 512MB ✅
    
    INFO stats
    connected_clients: 50 ✅
    ↓
[4. External services]:
    ┌─────────────────────────────────────┐
    │ Integration Health                  │
    ├─────────────────────────────────────┤
    │ ✅ Payme API: 200 OK (120ms)        │
    │ ✅ Click API: 200 OK (150ms)        │
    │ ✅ Eskiz SMS: 200 OK (180ms)        │
    │ ⚠️  1C Server: Timeout (5000ms)     │
    │ ✅ OFD Service: 200 OK (100ms)      │
    └─────────────────────────────────────┘
    ↓
[5. Business metrics]:
    -- Active sessions
    SELECT COUNT(*) FROM sessions
    WHERE expires_at > NOW();
    Result: 150 ✅
    
    -- Today's sales
    SELECT COUNT(*), SUM(amount)
    FROM sales
    WHERE DATE(created_at) = CURRENT_DATE;
    Result: 120 sales, 6,000,000 so'm ✅
    
    -- Failed payments (last hour)
    SELECT COUNT(*) FROM payment_transactions
    WHERE status = 'failed'
    AND created_at > NOW() - INTERVAL '1 hour';
    Result: 2 ✅ (acceptable)
    ↓
[6. Generate health report]:
    {
        "status": "healthy",
        "timestamp": "2025-11-20T11:15:43Z",
        "uptime": 1317600,
        "version": "1.6.0",
        "checks": {
            "database": "healthy",
            "redis": "healthy",
            "api": "healthy",
            "integrations": "degraded" // 1C timeout
        },
        "metrics": {
            "active_users": 150,
            "today_sales": 120,
            "response_time_p95": 250
        }
    }
    ↓
[Overall status]:
    → [All healthy]: Return 200 OK
    → [Degraded]: Return 200 OK (with warnings)
    → [Unhealthy]: Return 503 Service Unavailable
    ↓
[7. Alert if needed]:
    If degraded/unhealthy:
        - Slack notification
        - PagerDuty alert
        - SMS to on-call engineer
    ↓
[8. Store metrics]:
    Prometheus:
        health_check_status{service="api"} = 1
        health_check_duration_ms = 45
    
    InfluxDB:
        INSERT health_metrics
        VALUES (timestamp, status, details)
    ↓
[END]
```

### 13.6.2 Performance monitoring

```
[Real-time monitoring]
    ↓
[1. Request metrics]:
    Prometheus metrics:
        http_requests_total{method="POST", endpoint="/api/tickets/purchase"}
        http_request_duration_seconds{endpoint="/api/tickets/purchase", quantile="0.95"}
    
    Current values:
        Total requests: 1,250,000
        P50 latency: 120ms
        P95 latency: 350ms
        P99 latency: 800ms
    ↓
[2. Error tracking]:
    Sentry integration:
        - Capture exceptions
        - Stack traces
        - User context
        - Breadcrumbs
    
    Last 24 hours:
        Total errors: 45
        Unique errors: 8
        Most common: "Payment timeout" (15 occurrences)
    ↓
[3. Database query monitoring]:
    pg_stat_statements:
        SELECT query, calls, total_time, mean_time
        FROM pg_stat_statements
        ORDER BY total_time DESC
        LIMIT 10;
    
    Slow queries:
        1. SELECT * FROM tickets WHERE... (avg: 850ms) ⚠️
        2. UPDATE sales SET... (avg: 120ms) ✅
    ↓
[4. Resource monitoring]:
    Grafana dashboards:
        - CPU usage over time
        - Memory usage
        - Disk I/O
        - Network traffic
        - Database connections
    
    Alerts:
        ⚠️ CPU > 80% for 5 minutes
        ⚠️ Memory > 90%
        ⚠️ Disk > 85%
    ↓
[5. Business metrics]:
    Custom metrics:
        - Tickets sold per hour
        - Revenue per hour
        - Average transaction value
        - Customer satisfaction score
        - Failed payment rate
    
    Real-time dashboard:
        Today: 120 tickets, 6M so'm
        This hour: 8 tickets, 400K so'm
        Failed payments: 1.5% ✅
    ↓
[6. Log aggregation]:
    ELK Stack (Elasticsearch, Logstash, Kibana):
        - Centralized logs
        - Full-text search
        - Log patterns
        - Anomaly detection
    
    Query example:
        level:ERROR AND service:api
        Last 1 hour: 5 errors
    ↓
[7. Alerting rules]:
    AlertManager rules:
        - Error rate > 1% for 5 min → Slack
        - Response time P95 > 1s → PagerDuty
        - Database connections > 90 → Email
        - Disk usage > 85% → SMS
    ↓
[8. On-call rotation]:
    PagerDuty schedule:
        Week 1: Engineer A
        Week 2: Engineer B
        Week 3: Engineer C
    
    Escalation:
        1. On-call engineer (5 min)
        2. Team lead (10 min)
        3. CTO (15 min)
    ↓
[END]
```

---

## 13.7 Disaster recovery

### 13.7.1 Disaster recovery plan

```
[Disaster scenario]
    ↓
[1. Disaster types]:
    Scenarios:
        - Data center outage
        - Hardware failure
        - Ransomware attack
        - Natural disaster
        - Human error (mass deletion)
        - Database corruption
    ↓
[2. Impact assessment]:
    RTO (Recovery Time Objective): 4 hours
    RPO (Recovery Point Objective): 1 hour
    
    Meaning:
        - System must be back in 4 hours
        - Max data loss: 1 hour
    ↓
[3. Disaster declaration]:
    Criteria:
        - Complete system outage > 30 min
        - Data corruption detected
        - Security breach confirmed
    
    Authority: CTO / CEO
    ↓
[4. Activate DR team]:
    Team members:
        - DR Coordinator (Tech Lead)
        - Database Admin
        - DevOps Engineer
        - Security Engineer
        - Communication Manager
    
    Communication:
        - Emergency Slack channel
        - Conference call bridge
        - Status page update
    ↓
[5. Failover to DR site]:
    Primary: Tashkent Data Center
    DR: AWS Cloud (Standby)
    
    [Tashkent DC] ❌ Offline
        ↓
    [DNS update]:
        smartentry.uz → AWS IP
        TTL: 60 seconds
        Propagation: ~5 minutes
        ↓
    [AWS environment]:
        - Auto-scaling group: Scale up
        - Database: Promote read replica
        - Load balancer: Activate
    ↓
[6. Restore from backup]:
    Latest backup:
        - Time: 03:00 (8 hours ago)
        - Location: S3
        - Size: 800MB
    
    Restore process:
        → [13.3.2 Restore flow]
    
    Duration: ~15 minutes
    ↓
[7. Data reconciliation]:
    Lost data (8 hours):
        - 80 ticket sales
        - 4,000,000 so'm revenue
    
    Recovery options:
        - Payment gateway logs
        - Customer emails/SMS
        - Manual reprocessing
    ↓
[8. Verification]:
    Checklist:
        ✅ Application accessible
        ✅ Database online
        ✅ All services running
        ✅ Integrations working
        ✅ No data corruption
    ↓
[9. Go live]:
    - Update status page
    - Notify customers
    - Monitor closely
    ↓
[10. Post-incident]:
    - Document timeline
    - Root cause analysis
    - Update DR plan
    - Schedule post-mortem
    - Implement improvements
    ↓
[DR complete] → [END]
```

### 13.7.2 Backup verification test

```
[Monthly DR drill]
    ↓
[1. Schedule test]:
    Frequency: Monthly
    Day: Last Sunday
    Time: 02:00
    Duration: 2 hours
    ↓
[2. Test scenario]:
    Simulate: Complete database loss
    ↓
[3. Create test environment]:
    Separate from production
    ↓
[4. Restore latest backup]:
    → [13.3.2 Restore flow]
    ↓
[5. Verify data integrity]:
    Checks:
        ✅ Row counts match
        ✅ Relationships intact
        ✅ Files accessible
        ✅ No corruption
    ↓
[6. Application test]:
    Test suite:
        ✅ User login
        ✅ Ticket purchase
        ✅ Payment processing
        ✅ QR scanning
        ✅ Reports generation
    ↓
[7. Performance test]:
    Load test:
        - 100 concurrent users
        - 1000 requests
        - Response time < 500ms
    ↓
[8. Document results]:
    Report:
        - Restore time: 12 minutes ✅
        - Data integrity: 100% ✅
        - All tests passed: ✅
        - Issues found: None
    ↓
[9. Update DR plan]:
    If issues found:
        - Fix backup process
        - Update procedures
        - Retest
    ↓
[10. Cleanup test environment]:
    Delete test resources
    ↓
[END]
```

---

## 13.8 Performance optimization

### 13.8.1 Database optimization

```
[Performance degradation aniqlandi]
    ↓
[1. Identify slow queries]:
    SELECT query, calls, total_time, mean_time,
           rows, 100.0 * shared_blks_hit /
           nullif(shared_blks_hit + shared_blks_read, 0) AS cache_hit_ratio
    FROM pg_stat_statements
    WHERE mean_time > 100
    ORDER BY total_time DESC
    LIMIT 20;
    
    Results:
        Query: SELECT * FROM tickets WHERE customer_id = ?
        Calls: 50,000
        Mean time: 850ms ⚠️
        Cache hit: 45% ⚠️
    ↓
[2. Analyze query]:
    EXPLAIN ANALYZE
    SELECT * FROM tickets
    WHERE customer_id = 'cust_123';
    
    Result:
        Seq Scan on tickets (cost=0..1500 rows=50000)
        Planning time: 0.5ms
        Execution time: 850ms
    
    Problem: Missing index! ❌
    ↓
[3. Add index]:
    CREATE INDEX CONCURRENTLY idx_tickets_customer_id
    ON tickets(customer_id);
    
    -- CONCURRENTLY: No table lock
    Duration: ~2 minutes
    ↓
[4. Verify improvement]:
    EXPLAIN ANALYZE
    SELECT * FROM tickets
    WHERE customer_id = 'cust_123';
    
    Result:
        Index Scan using idx_tickets_customer_id
        Planning time: 0.3ms
        Execution time: 15ms ✅
    
    Improvement: 850ms → 15ms (98% faster!)
    ↓
[5. Update statistics]:
    ANALYZE tickets;
    
    -- Helps query planner
    ↓
[6. Vacuum database]:
    VACUUM ANALYZE tickets;
    
    -- Reclaim space
    -- Update statistics
    ↓
[7. Monitor impact]:
    Watch for 24 hours:
        ✅ Query time improved
        ✅ CPU usage decreased
        ✅ User complaints stopped
    ↓
[END]
```

### 13.8.2 Caching strategy

```
[Implement caching]
    ↓
[1. Identify cacheable data]:
    Candidates:
        ✅ Ticket types (rarely change)
        ✅ Pricing rules (daily update)
        ✅ User sessions (frequently accessed)
        ❌ Real-time sales (always fresh)
        ❌ Payment status (critical accuracy)
    ↓
[2. Cache layers]:
    
    [Application Layer]:
        In-memory cache (Node.js):
            const cache = new Map();
            TTL: 5 minutes
            Size: 100MB
    
    [Redis Layer]:
        Distributed cache:
            Key: "ticket_types:all"
            TTL: 1 hour
            Size: 512MB
    
    [CDN Layer]:
        Static assets:
            Images, CSS, JS
            TTL: 1 day
            Global distribution
    ↓
[3. Cache implementation]:
    
    // Ticket types caching
    async function getTicketTypes() {
        // 1. Check app cache
        let types = appCache.get('ticket_types');
        if (types) return types;
        
        // 2. Check Redis
        types = await redis.get('ticket_types:all');
        if (types) {
            appCache.set('ticket_types', types);
            return JSON.parse(types);
        }
        
        // 3. Query database
        types = await db.query('SELECT * FROM ticket_types');
        
        // 4. Cache results
        await redis.setex(
            'ticket_types:all',
            3600, // 1 hour
            JSON.stringify(types)
        );
        appCache.set('ticket_types', types);
        
        return types;
    }
    ↓
[4. Cache invalidation]:
    
    // When ticket type updated
    async function updateTicketType(id, data) {
        // 1. Update database
        await db.query('UPDATE ticket_types SET ... WHERE id = ?', [id, data]);
        
        // 2. Invalidate cache
        await redis.del('ticket_types:all');
        appCache.delete('ticket_types');
        
        // 3. Publish event (for other servers)
        await redis.publish('cache:invalidate', 'ticket_types');
    }
    ↓
[5. Cache warming]:
    
    // On application startup
    async function warmCache() {
        console.log('Warming cache...');
        
        // Preload frequently accessed data
        await getTicketTypes();
        await getPricingRules();
        await getSystemConfig();
        
        console.log('Cache warmed ✅');
    }
    ↓
[6. Monitor cache performance]:
    
    Metrics:
        - Cache hit rate: 85% ✅
        - Cache miss rate: 15%
        - Average response time: 50ms (was 200ms)
        - Database queries: -60% ✅
    
    Redis INFO:
        used_memory: 150MB / 512MB
        keyspace_hits: 10,000
        keyspace_misses: 1,500
        hit_rate: 87% ✅
    ↓
[END]
```

---

## 13.9 Scheduled maintenance

### 13.9.1 Routine maintenance tasks

```
[Scheduled maintenance calendar]
    ↓
[Daily tasks (03:00)]:
    ┌─────────────────────────────────────┐
    │ 1. Database backup                  │
    │    Duration: 5 min                  │
    │    → [13.3.1 Backup flow]           │
    ├─────────────────────────────────────┤
    │ 2. Log rotation                     │
    │    - Archive old logs               │
    │    - Compress and upload to S3      │
    │    - Delete logs > 30 days          │
    │    Duration: 2 min                  │
    ├─────────────────────────────────────┤
    │ 3. Cleanup expired sessions         │
    │    DELETE FROM sessions             │
    │    WHERE expires_at < NOW();        │
    │    Duration: 30 sec                 │
    ├─────────────────────────────────────┤
    │ 4. Update statistics                │
    │    ANALYZE;                         │
    │    Duration: 1 min                  │
    └─────────────────────────────────────┘
    ↓
[Weekly tasks (Yakshanba 02:00)]:
    ┌─────────────────────────────────────┐
    │ 1. Full database backup             │
    │    Duration: 10 min                 │
    ├─────────────────────────────────────┤
    │ 2. Database vacuum                  │
    │    VACUUM FULL ANALYZE;             │
    │    Duration: 30 min                 │
    ├─────────────────────────────────────┤
    │ 3. Index rebuild                    │
    │    REINDEX DATABASE smartentry_pro; │
    │    Duration: 15 min                 │
    ├─────────────────────────────────────┤
    │ 4. Security scan                    │
    │    - Dependency vulnerabilities     │
    │    - Code security scan             │
    │    Duration: 10 min                 │
    ├─────────────────────────────────────┤
    │ 5. Performance report               │
    │    - Slow queries                   │
    │    - Resource usage                 │
    │    - Error summary                  │
    │    Duration: 5 min                  │
    └─────────────────────────────────────┘
    ↓
[Monthly tasks (1-kunida 01:00)]:
    ┌─────────────────────────────────────┐
    │ 1. DR drill test                    │
    │    → [13.7.2 DR test]               │
    │    Duration: 2 hours                │
    ├─────────────────────────────────────┤
    │ 2. Archive old data                 │
    │    - Sales > 1 year → Archive DB    │
    │    - Logs > 3 months → S3 Glacier   │
    │    Duration: 1 hour                 │
    ├─────────────────────────────────────┤
    │ 3. Certificate renewal check        │
    │    - SSL certificates               │
    │    - API keys expiration            │
    │    Duration: 15 min                 │
    ├─────────────────────────────────────┤
    │ 4. Dependency updates               │
    │    - npm audit                      │
    │    - Update packages                │
    │    - Test                           │
    │    Duration: 2 hours                │
    ├─────────────────────────────────────┤
    │ 5. Capacity planning                │
    │    - Storage forecast               │
    │    - Traffic trends                 │
    │    - Resource scaling plan          │
    │    Duration: 1 hour                 │
    └─────────────────────────────────────┘
    ↓
[Quarterly tasks]:
    ┌─────────────────────────────────────┐
    │ 1. Major version upgrade            │
    │    - Database (PostgreSQL)          │
    │    - Node.js                        │
    │    - Redis                          │
    │    Duration: 4 hours                │
    ├─────────────────────────────────────┤
    │ 2. Security audit                   │
    │    - Penetration testing            │
    │    - Code review                    │
    │    - Compliance check               │
    │    Duration: 1 week                 │
    ├─────────────────────────────────────┤
    │ 3. Performance tuning               │
    │    - Database optimization          │
    │    - Query optimization             │
    │    - Infrastructure review          │
    │    Duration: 3 days                 │
    └─────────────────────────────────────┘
    ↓
[Maintenance log]:
    INSERT INTO maintenance_logs (
        task_name,
        scheduled_at,
        started_at,
        completed_at,
        status,
        duration_seconds,
        notes
    ) VALUES (
        'Daily backup',
        '2025-11-20 03:00:00',
        '2025-11-20 03:00:05',
        '2025-11-20 03:05:12',
        'success',
        307,
        'Backup size: 800MB, uploaded to S3'
    );
    ↓
[END]
```

---

## 13.10 Database schema

### 13.10.1 Maintenance tables

```sql
-- Maintenance logs
CREATE TABLE maintenance_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_name VARCHAR(100) NOT NULL,
    task_type VARCHAR(50) NOT NULL, -- 'backup', 'migration', 'deployment', 'optimization'
    scheduled_at TIMESTAMP,
    started_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    status VARCHAR(20) NOT NULL, -- 'running', 'success', 'failed', 'cancelled'
    duration_seconds INTEGER,
    performed_by VARCHAR(100), -- 'system', 'admin@example.com'
    notes TEXT,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Backup logs
CREATE TABLE backup_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    backup_type VARCHAR(20) NOT NULL, -- 'full', 'incremental', 'differential'
    backup_location VARCHAR(500) NOT NULL, -- 's3://bucket/path', '/mnt/nas/backup'
    file_name VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    compression_ratio DECIMAL(5,2), -- 0.68 = 68% compression
    encryption_enabled BOOLEAN DEFAULT TRUE,
    checksum_md5 VARCHAR(32),
    checksum_sha256 VARCHAR(64),
    status VARCHAR(20) NOT NULL, -- 'in_progress', 'completed', 'failed', 'verified'
    started_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    duration_seconds INTEGER,
    verified_at TIMESTAMP,
    retention_until DATE, -- Auto-delete after this date
    metadata JSONB,
    error_message TEXT
);

-- Deployment logs
CREATE TABLE deployment_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_from VARCHAR(20),
    version_to VARCHAR(20) NOT NULL,
    deployment_type VARCHAR(30) NOT NULL, -- 'blue_green', 'rolling', 'canary'
    environment VARCHAR(20) NOT NULL, -- 'production', 'staging', 'development'
    status VARCHAR(20) NOT NULL, -- 'in_progress', 'success', 'failed', 'rolled_back'
    deployed_by VARCHAR(100) NOT NULL,
    started_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    duration_seconds INTEGER,
    rollback_at TIMESTAMP,
    rollback_reason TEXT,
    
    -- Deployment details
    git_commit_hash VARCHAR(40),
    git_branch VARCHAR(100),
    release_notes TEXT,
    
    -- Metrics
    downtime_seconds INTEGER DEFAULT 0,
    affected_users INTEGER,
    error_count INTEGER DEFAULT 0,
    
    metadata JSONB
);

-- Schema migrations
CREATE TABLE schema_migrations (
    id SERIAL PRIMARY KEY,
    version VARCHAR(20) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    applied_at TIMESTAMP NOT NULL DEFAULT NOW(),
    applied_by VARCHAR(100) NOT NULL,
    execution_time_ms INTEGER,
    checksum VARCHAR(64), -- Verify migration file hasn't changed
    rollback_available BOOLEAN DEFAULT TRUE,
    rolled_back_at TIMESTAMP,
    notes TEXT
);

-- System health logs
CREATE TABLE system_health_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    check_timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    overall_status VARCHAR(20) NOT NULL, -- 'healthy', 'degraded', 'unhealthy'
    
    -- Component statuses
    database_status VARCHAR(20),
    database_latency_ms INTEGER,
    redis_status VARCHAR(20),
    redis_latency_ms INTEGER,
    api_status VARCHAR(20),
    api_latency_ms INTEGER,
    
    -- Resource metrics
    cpu_usage_percent DECIMAL(5,2),
    memory_usage_percent DECIMAL(5,2),
    disk_usage_percent DECIMAL(5,2),
    
    -- Business metrics
    active_users INTEGER,
    requests_per_minute INTEGER,
    error_rate_percent DECIMAL(5,2),
    
    -- Integration statuses
    integrations_status JSONB, -- {"payme": "healthy", "click": "degraded", ...}
    
    metadata JSONB
);

-- Performance metrics
CREATE TABLE performance_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    metric_timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    metric_type VARCHAR(50) NOT NULL, -- 'response_time', 'throughput', 'error_rate'
    endpoint VARCHAR(200),
    
    -- Response time metrics (milliseconds)
    response_time_p50 INTEGER,
    response_time_p95 INTEGER,
    response_time_p99 INTEGER,
    response_time_max INTEGER,
    
    -- Throughput metrics
    requests_per_second DECIMAL(10,2),
    
    -- Error metrics
    total_requests INTEGER,
    successful_requests INTEGER,
    failed_requests INTEGER,
    error_rate_percent DECIMAL(5,2),
    
    -- Database metrics
    db_query_count INTEGER,
    db_query_time_ms INTEGER,
    db_connection_count INTEGER,
    
    metadata JSONB
);

-- Incident logs
CREATE TABLE incident_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id VARCHAR(50) UNIQUE NOT NULL, -- 'INC-20251120-001'
    severity VARCHAR(20) NOT NULL, -- 'P0', 'P1', 'P2', 'P3'
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'open', 'investigating', 'resolved', 'closed'
    
    -- Timeline
    detected_at TIMESTAMP NOT NULL DEFAULT NOW(),
    acknowledged_at TIMESTAMP,
    resolved_at TIMESTAMP,
    closed_at TIMESTAMP,
    
    -- Impact
    affected_users INTEGER,
    affected_services TEXT[], -- ['api', 'payment', 'qr_scanner']
    downtime_minutes INTEGER,
    revenue_impact DECIMAL(15,2),
    
    -- Response
    on_call_engineer VARCHAR(100),
    incident_commander VARCHAR(100),
    resolution_summary TEXT,
    root_cause TEXT,
    preventive_measures TEXT,
    
    -- Post-mortem
    post_mortem_url VARCHAR(500),
    lessons_learned TEXT,
    
    metadata JSONB
);

-- Indexes for performance
CREATE INDEX idx_maintenance_logs_task_type ON maintenance_logs(task_type);
CREATE INDEX idx_maintenance_logs_status ON maintenance_logs(status);
CREATE INDEX idx_maintenance_logs_started_at ON maintenance_logs(started_at);

CREATE INDEX idx_backup_logs_backup_type ON backup_logs(backup_type);
CREATE INDEX idx_backup_logs_status ON backup_logs(status);
CREATE INDEX idx_backup_logs_started_at ON backup_logs(started_at);
CREATE INDEX idx_backup_logs_retention ON backup_logs(retention_until);

CREATE INDEX idx_deployment_logs_version_to ON deployment_logs(version_to);
CREATE INDEX idx_deployment_logs_environment ON deployment_logs(environment);
CREATE INDEX idx_deployment_logs_status ON deployment_logs(status);
CREATE INDEX idx_deployment_logs_started_at ON deployment_logs(started_at);

CREATE INDEX idx_schema_migrations_version ON schema_migrations(version);

CREATE INDEX idx_health_logs_timestamp ON system_health_logs(check_timestamp);
CREATE INDEX idx_health_logs_status ON system_health_logs(overall_status);

CREATE INDEX idx_performance_metrics_timestamp ON performance_metrics(metric_timestamp);
CREATE INDEX idx_performance_metrics_type ON performance_metrics(metric_type);
CREATE INDEX idx_performance_metrics_endpoint ON performance_metrics(endpoint);

CREATE INDEX idx_incident_logs_severity ON incident_logs(severity);
CREATE INDEX idx_incident_logs_status ON incident_logs(status);
CREATE INDEX idx_incident_logs_detected_at ON incident_logs(detected_at);

-- Partitioning for large tables (optional, for high-volume systems)
-- Partition system_health_logs by month
CREATE TABLE system_health_logs_2025_11 PARTITION OF system_health_logs
    FOR VALUES FROM ('2025-11-01') TO ('2025-12-01');

-- Auto-cleanup old data (using pg_cron extension)
-- DELETE old health logs after 90 days
SELECT cron.schedule('cleanup-health-logs', '0 4 * * *', $$
    DELETE FROM system_health_logs
    WHERE check_timestamp < NOW() - INTERVAL '90 days'
$$);

-- DELETE old performance metrics after 30 days
SELECT cron.schedule('cleanup-performance-metrics', '0 4 * * *', $$
    DELETE FROM performance_metrics
    WHERE metric_timestamp < NOW() - INTERVAL '30 days'
$$);
```

---

## Xulosa

Ushbu RFC hujjati SmartEntry Pro tizimining **Maintenance va Upgrade** jarayonlarini to'liq qamrab oladi:

### ✅ Asosiy yo'nalishlar:

1. **Sistema yangilash** - Zero-downtime deployment, Blue-Green strategiya
2. **Database migration** - Xavfsiz va qaytarib bo'ladigan migratsiyalar
3. **Backup va restore** - Avtomatik backup, tezkor restore
4. **Rollback** - Muammoli deployment'larni tezda qaytarish
5. **Monitoring** - Real-time health check va performance tracking
6. **Disaster recovery** - To'liq tizimni tiklash rejasi
7. **Performance optimization** - Database va cache optimizatsiyasi
8. **Scheduled maintenance** - Muntazam texnik xizmat ko'rsatish

### 🎯 Asosiy ko'rsatkichlar:

- **RTO (Recovery Time Objective)**: 4 soat
- **RPO (Recovery Point Objective)**: 1 soat
- **Deployment downtime**: 0 daqiqa (zero-downtime)
- **Backup frequency**: Har kuni
- **Health check interval**: 30 soniya

### 🔒 Xavfsizlik va ishonchlilik:

- ✅ Avtomatik backup va verification
- ✅ Rollback strategiyasi har bir deployment uchun
- ✅ Real-time monitoring va alerting
- ✅ Disaster recovery plan va muntazam testlar
- ✅ Incident management va post-mortem

---

> [!IMPORTANT]
> **Muhim eslatmalar:**
> 
> 1. **Zero-downtime** - Barcha deployment'lar foydalanuvchilarga ta'sir qilmasdan amalga oshiriladi
> 2. **Backward compatibility** - Database migration'lar eski kod bilan ham ishlashi kerak
> 3. **Monitoring** - Har bir o'zgarishdan keyin 24 soat monitoring qilish majburiy
> 4. **Backup verification** - Backup'larni muntazam test qilish kerak
> 5. **Documentation** - Har bir deployment va incident hujjatlashtirilishi shart

---

> [!WARNING]
> **Xavfsizlik talablari:**
>
> - ❌ Production'da to'g'ridan-to'g'ri migration qo'llamang (avval staging'da test qiling)
> - ❌ Backup'siz hech qanday katta o'zgarish qilmang
> - ❌ Rollback plan'siz deployment qilmang
> - ✅ Har doim maintenance window'da ishlang
> - ✅ Team a'zolarini oldindan xabardor qiling
> - ✅ Monitoring tool'larni deployment vaqtida kuzatib turing

---

**Versiya:** 1.0  
**Oxirgi yangilanish:** 2025-11-20  
**Muallif:** Mbos-Union Team
