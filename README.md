# PostgreSQL Advanced Scalability and Disaster Recovery Assignment

## Student Information

- **Name:** Hafsa Wadhir Issa
- **Course:** Database Systems
- **Registration Number:** S110/P2136/25

## Introduction

This assignment explores advanced PostgreSQL database concepts, including flexible data storage, query optimization, multi-tenant architecture, safe database migrations, and disaster recovery strategies.

## Questions and Answers

### 1. How should fixed order fields and highly variable product attributes be stored?

**Answer:** Use typed columns for common fields plus a JSONB column with a GIN index for variable attributes.

**Explanation:** Regular columns store fixed information, while JSONB stores flexible product attributes such as clothing sizes and electronic specifications. A GIN index improves searching within JSONB data.

### 2. What is the first optimization step when EXPLAIN ANALYZE shows a Seq Scan?

**Answer:** Add an index matching the WHERE/ORDER BY and confirm statistics are current.

**Explanation:** A suitable index helps PostgreSQL find and sort the required records efficiently instead of scanning the entire table.

### 3. Which multi-tenant design generally scales best for a SaaS product?

**Answer:** Shared tables with tenant_id and Row-Level Security (RLS), with tenant_id leading every index.

**Explanation:** This approach allows multiple tenants to share database tables while keeping their data separated through security policies. Indexes beginning with tenant_id improve query performance.

### 4. How can a NOT NULL column be added safely to a 500-million-row table?

**Answer:** Add it as nullable, backfill in batches, set a default, then add the NOT NULL constraint with validation in the background.

**Explanation:** This approach minimizes long table locks and reduces disruption to applications during database updates.

### 5. Which architecture meets RPO under 1 minute and RTO under 5 minutes?

**Answer:** Low-lag or synchronous streaming replication for RPO, automated failover such as Patroni for RTO, and WAL archiving as a safety net.

**Explanation:**
- **RPO (Recovery Point Objective):** Defines the maximum acceptable data loss.
- **RTO (Recovery Time Objective):** Defines the maximum acceptable recovery time.
- **Streaming replication:** Keeps a standby database updated with changes from the primary database.
- **Automated failover:** Helps restore database service quickly if the primary server fails.
- **WAL archiving:** Provides additional protection and supports point-in-time recovery.

## Conclusion

PostgreSQL provides powerful tools for building scalable, secure, and reliable database systems. Using JSONB, appropriate indexes, Row-Level Security, safe migrations, replication, and automated failover helps improve database performance and availability.
