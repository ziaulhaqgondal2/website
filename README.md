# Business ERP & Accounting Pro

A runnable PHP 8.3 / MySQL 8 ERP foundation for Windows XAMPP. This release implements secure authentication, RBAC foundations, dashboard, master data, chart of accounts, double-entry journal posting, trial balance, and audit logging. Sales, purchasing, stock, cash/bank and statutory financial statements are scaffolded in the schema/roadmap but are **not represented as completed** until their workflows and tests are delivered.

## Requirements
- PHP 8.3+ with `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`
- MySQL 8+
- Composer (for PHPUnit)
- Windows XAMPP or equivalent Apache/PHP/MySQL environment

## Windows XAMPP setup
1. Copy this folder to `C:\xampp\htdocs\business-erp-accounting-pro`.
2. Start Apache and MySQL in XAMPP.
3. In phpMyAdmin create database `business_erp` using `utf8mb4`.
4. Copy `.env.example` to `.env` and set database credentials and a long `APP_KEY`.
5. From PowerShell in the project folder run:
   ```powershell
   php bin/migrate.php
   php bin/seed.php
   composer install
   ```
6. Open `http://localhost/business-erp-accounting-pro/public`.
7. Initial login: `admin@example.com` / `ChangeMe!2026` (change immediately after first login).

For a safer local Apache setup, point the virtual host document root directly to this project's `public` directory. Never expose `.env`, `storage`, `database`, or `app` to the web.

## Implemented in this release
- PDO connection using prepared statements and exception mode
- Environment configuration
- MVC-style front controller and router
- CSRF protection on POST forms
- Session hardening and password hashing
- Login/logout and permission checks
- User, role and permission schema
- Dashboard summary
- Customer, supplier and product master records (basic create/list)
- Chart of accounts
- Double-entry journal vouchers with balance validation and posting
- Trial balance report
- Audit log for journal posting
- Database migration and seed scripts

## Not yet implemented (planned)
- Sales quotation/invoice/returns and customer receipt workflow
- Purchase orders/bills/returns and supplier payment workflow
- Inventory movements, multi-warehouse transfers, costing and valuation
- Cash/bank reconciliation and cheque management
- Expense voucher workflow
- Automated accounting integration from sales, purchases, inventory and expenses
- Full general ledger, customer/supplier aging, day book and cash book filters
- P&L and balance sheet with closing rules
- PDF/Excel exports, barcode, scheduled backups, multi-company/branch UI
- Complete automated feature and browser test coverage

Do not use this release as a production accounting system until the remaining workflows, migration review, security review, backups, and reconciliation tests are completed.

## Commands
```powershell
php bin/migrate.php
php bin/seed.php
vendor/bin/phpunit
```

## Security notes
- Change the seeded password immediately.
- Use HTTPS outside localhost; configure secure cookies.
- Set a unique random APP_KEY and restrict filesystem permissions.
- Use least-privilege MySQL credentials; do not use root in production.
- Back up and test restores before importing real business data.
- All posted journal lines are immutable through the application; corrections should be recorded as reversing journals.
