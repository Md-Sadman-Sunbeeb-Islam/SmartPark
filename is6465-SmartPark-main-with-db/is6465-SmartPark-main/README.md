# is6465-SmartPark
Midterm submission guide
- CRUD php files are organized under lot-management and reservation-management folders 
- design files are located under assignment-files/design-documents (wireframes, use case documents, and activity diagrams under their respective folders) 
- reflection.md is located under assignment-files and contains the required group reflection 
- SmartPark Project Proposal.pdf is just our proposal from the first assignment for reference (located under assignment-files)



Midterm Project Requirements and Rubric 

INSTRUCTIONS:

DESIGN: Prepare the following for two use case CRUD sets in your proposal (10 PTS):
Watch the Systems Analysis and Design Video in Module 1
Use case model
Use case document for each use case
Use case activity diagram for each use case
Wire frame diagram(s) for each use case. Note that some use case may have more than one wire frames.
ERD 
CODING: Code the following in HTML/CSS but saved as PHP pages (8 PTS):
Home page (1 PTS) Note: this is usually not a use case unless you plan to connect this to the DB in your final project submission.
Login page (1 PTS)
2 sets of CRUD use cases such as add, view, update and delete user (6 PTS). For this assignment, the delete can be just a button on the view user page.
REFLECTION: How do you use ethics and critical thinking in developing front end pages for your application? (2 PTS)
No integration with database.
Organize your files in folders under DB, security, images and other functional areas for your project.

Rubric criteria 
- Basic Pages (code in HTML/CSS saved as PHP pages)
- 1. Use case model 2. Use case document for each use case 3. Use case activity diagram for each use case 4. Wire frame diagram(s) for each use case. Note that some use case may have more than one wire frames. 5. ERD
- How do you use ethics and critical thinking in developing front end pages for your application?

## Security & Authorization

### Database setup

1. Load `security/users.sql` first. The users table supplies `users.UserID`, which
   the teammate's database schema may reference with foreign keys.
2. Load the teammate's database schema after the users table exists.
3. Configure the teammate-owned `db/connection.php` to create `$pdo`. For local
   testing only, use the temporary PDO connection example below; do not commit
   this file or any local database credentials.

The users table stores a bcrypt password hash and a database-controlled role.
Test accounts are:

| Username | Password | Role |
| --- | --- | --- |
| `bsmith` | `mysecret` | `manager` (Lot Manager) |
| `pjones` | `acrobat` | `driver` |

Roles are assigned by the database and cannot be selected on the login form.
Sessions expire after 30 minutes without activity. Login forms use CSRF
protection, and session cookies are HTTP-only with `SameSite=Lax`.

### Page access

| Access | Pages |
| --- | --- |
| Public | `home.php`, `login.php` |
| Any logged-in user | `lot-management/lot-list.php`, `lot-management/lot-details.php`, `reservation-management/reservations.php`, `reservation-management/reservation-details.php` |
| Manager only | `lot-management/lot-add.php`, `lot-management/lot-update.php`, `lot-management/lot-delete.php` |
| Driver only | `reservation-management/create-reservation.php`, `confirm-reservation.php`, `reservation-confirmation.php`, `reservation-summary.php`, `edit-reservation.php`, `edit-reservation-summary.php`, `update-reservation.php`, `cancel-reservation.php`, `process-cancellation.php`, `cancellation-confirmation.php` |
| Not directly browsable | `lot-management/lot-data.php`, `reservation-management/reservation-data.php`, `reservation-management/reservation-form-fields.php`, `reservation-management/reservation-summary-card.php` |

When reservations move to the database, drivers must only see, edit, or cancel
rows whose `UserID` matches their account; managers may see all rows.

### Temporary local connection example

Create `db/connection.php` locally (the teammate owns this file; do not commit
your temporary version). Replace the local database name and credentials as
needed:

```php
<?php
$pdo = new PDO(
    'mysql:host=127.0.0.1;dbname=smartpark;charset=utf8mb4',
    'smartpark_user',
    'local-development-password',
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ]
);
```

In a Codespace with Docker available, a local MySQL server can be started with
the official MySQL image. Choose a new local root password before starting it:

```bash
docker run --name smartpark-mysql --detach \
  --env MYSQL_ROOT_PASSWORD='choose-a-local-password' \
  --env MYSQL_DATABASE=smartpark \
  --env MYSQL_USER=smartpark_user \
  --env MYSQL_PASSWORD=local-development-password \
  --publish 127.0.0.1:3306:3306 \
  mysql:8.4
```

Wait for MySQL to finish initializing, then load the users table with:

```bash
docker exec -i smartpark-mysql sh -c \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" smartpark' < security/users.sql
```

Install/enable the PHP `pdo_mysql` extension if `php -m` does not list it. The
temporary connection example can then use host `127.0.0.1`, database `smartpark`,
user `smartpark_user`, and the local password you configured.

## Database setup

The database has six tables: `users` (from `security/users.sql`) plus
`parking_lots`, `vehicles`, `reservations`, `payments`, and `notifications`
(from `db/schema.sql`). Load the files in this order:

1. `security/users.sql` – users table and the `bsmith` / `pjones` test accounts
2. `db/schema.sql` – the other five tables, foreign keys, and delete rules
3. `db/seed.sql` – sample data (about 20 rows per table)

With the MySQL container from the Security & Authorization section running:

```bash
docker exec -i smartpark-mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" smartpark' < security/users.sql
docker exec -i smartpark-mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" smartpark' < db/schema.sql
docker exec -i smartpark-mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" smartpark' < db/seed.sql
```

`db/schema.sql` can be rerun safely (`CREATE TABLE IF NOT EXISTS`).
`db/seed.sql` can also be rerun: it clears the five application tables and its
18 sample users, then reloads them, so only rerun it on a development database.
`security/users.sql` should only be loaded once.

`db/connection.php` creates `$pdo` and is now part of the repo, replacing the
temporary example above. It defaults to the local Codespace container (host
`127.0.0.1`, database `smartpark`, user `smartpark_user`, password
`local-development-password`). Those values are for local development only; to
point at another database, set `SMARTPARK_DB_HOST`, `SMARTPARK_DB_PORT`,
`SMARTPARK_DB_NAME`, `SMARTPARK_DB_USER`, and `SMARTPARK_DB_PASSWORD`.

### Sample logins

| Username | Password | Role |
| --- | --- | --- |
| `bsmith` | `mysecret` | Lot Manager |
| `pjones` | `acrobat` | Driver |
| `mrivera`, `kchen`, `dpatel` | `Password123` | Lot Manager |
| `ajohnson`, `bnguyen`, `cwilliams`, `dgarcia`, `ethompson`, `fanderson`, `glee`, `hmartin`, `iwhite`, `jharris`, `kclark`, `llewis`, `mwalker`, `nyoung`, `oking` | `Password123` | Driver |

### Delete rules

- A user, parking lot, or vehicle that still has reservations cannot be deleted
  (`ON DELETE RESTRICT`). A manager who still manages a lot cannot be deleted.
- Deleting a reservation also deletes its payments and notifications
  (`ON DELETE CASCADE`).
- Deleting a user with no reservations also deletes that user's vehicles.

### Quick check

```sql
SELECT 'users' AS t, COUNT(*) FROM users
UNION ALL SELECT 'parking_lots', COUNT(*) FROM parking_lots
UNION ALL SELECT 'vehicles', COUNT(*) FROM vehicles
UNION ALL SELECT 'reservations', COUNT(*) FROM reservations
UNION ALL SELECT 'payments', COUNT(*) FROM payments
UNION ALL SELECT 'notifications', COUNT(*) FROM notifications;

SELECT r.ReservationID, u.Username, l.Name AS Lot, v.LicensePlate,
       r.ReservationDate, r.StartTime, r.EndTime, r.Status, r.TotalCost
FROM reservations r
JOIN users u        ON u.UserID = r.UserID
JOIN parking_lots l ON l.LotID = r.LotID
JOIN vehicles v     ON v.VehicleID = r.VehicleID
ORDER BY r.ReservationDate;
```

Expected counts: 20 users, 20 parking lots, 20 vehicles, 30 reservations,
25 payments, 22 notifications. The JOIN returns all 30 reservations.
