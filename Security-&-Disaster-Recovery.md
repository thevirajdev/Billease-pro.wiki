# 🔐 Security & Disaster Recovery

### 1. Multi-Tenant Data Isolation
* Every business account is assigned a unique `OwnerId`.
* All database queries, cloud sync routines, and local caches are strictly scoped to the authenticated user's `OwnerId`.
* Multiple users sharing the same hardware or cloud instance cannot access each other's data.

### 2. Cryptographic Security
* User passwords are protected using industry-standard **PBKDF2** hashing with unique per-user cryptographic salts.
* Plaintext passwords are never stored or transmitted.

### 3. Disaster Recovery & Cloud Restore
* **Cloud Restore:** When setting up a new PC, log in with your credentials and select **Restore from Cloud**. The entire historical ledger, stock master, and invoices will sync to the new PC.
* **Local Backups (`.bak`):** Press `Ctrl + Shift + B` anytime to take an encrypted, portable local database snapshot.
* **Recycle Bin:** Deleted records are moved to an audit-logged Recycle Bin where they can be reviewed and restored with 1 click.