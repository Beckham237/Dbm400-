
# DBM 400 - Practical Report

## Assigned Role
Network Authentication and OS Mapping Lead (Step 1.1)

## 1. Objective

The objective of this task is to configure PostgreSQL network authentication and operating-system identity mapping. It also involves checking SSL certificates, reloading PostgreSQL configuration, and testing local peer authentication.

## 2. Working Environment

- Operating System: Ubuntu Linux
- Database Management System: PostgreSQL 16
- Project Database: proj1_health
- Configuration Files: pg_ident.conf and pg_hba.conf

## 3. Tasks and Implementation

### A. Configuration of pg_ident.conf

The pg_ident.conf file is used to map operating-system usernames to PostgreSQL database usernames.

An identity mapping named dbm_peer_map is used to associate the operating-system user postgres with the PostgreSQL user postgres. This supports local peer authentication.

### B. Configuration of pg_hba.conf

The pg_hba.conf file controls how clients authenticate when connecting to PostgreSQL.

Authentication rules are configured to support local peer authentication and secure SSL connections. The rules determine which users and databases can connect and which authentication methods are permitted.

### C. SSL Certificate Verification

SSL is used to protect communication between PostgreSQL and its clients.

The SSL configuration is checked using PostgreSQL commands. Certificate information, certificate validity dates, issuer, subject, and private-key permissions are also inspected.

Certificate verification depends on the correct certificate and CA file paths being available.

### D. PostgreSQL Configuration Reload

After making configuration changes, PostgreSQL is instructed to reload its configuration using the pg_reload_conf() function.

This allows PostgreSQL to read the updated authentication settings without requiring a complete server restart.

### E. Local Peer Login

Local peer authentication allows a Linux operating-system user to connect to PostgreSQL when the configured identity mapping and database authentication rules permit it.

The local login test uses the postgres operating-system account to connect to the PostgreSQL database.

## 4. Verification and Testing

The following checks are included in the verification process:

1. Check the installed PostgreSQL version.
2. Inspect the pg_ident.conf identity mappings.
3. Inspect the pg_hba.conf authentication rules.
4. Check whether SSL is enabled.
5. Inspect SSL certificate details and permissions.
6. Reload the PostgreSQL configuration.
7. Test local peer authentication.

The actual command outputs and screenshots must be collected from the PostgreSQL server before the tests can be reported as successful.

## 5. Importance of the Configuration

- Improves database access control.
- Supports authentication between operating-system users and PostgreSQL users.
- Helps protect database communication through SSL.
- Allows configuration changes to be reloaded.
- Provides a way to verify local database authentication.

## 6. Conclusion

This practical task focuses on PostgreSQL network authentication, operating-system identity mapping, SSL certificate verification, and local peer authentication.

The configuration files and verification commands provide the foundation for implementing and checking these security settings. Final test results must be confirmed on the actual PostgreSQL server and supported with screenshots.

