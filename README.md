# PawRescue

Stray animal reporting and adoption platform — matches the Sightings Board /
Report Stray / Adoption Center layout you prototyped.

**Stack:** Spring Boot 3 + MySQL (backend) · Angular 18 (frontend) · JWT auth

```
pawrescue/
├── backend/     Spring Boot REST API
└── frontend/    Angular app
```

---

## 1. Backend setup (Spring Boot + MySQL)

**Requirements:** Java 17+, Maven, MySQL running locally.

1. Create the database (or let it auto-create — see below):
   ```sql
   CREATE DATABASE pawrescue;
   ```

2. Edit `backend/src/main/resources/application.yml` and set your MySQL
   username/password (defaults to `root` / `root`):
   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/pawrescue?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
       username: root
       password: root
   ```
   `createDatabaseIfNotExist=true` means step 1 is optional — Spring will
   create the schema on first run. Tables are created/updated automatically
   via `ddl-auto: update`.

3. Run it:
   ```bash
   cd backend
   mvn spring-boot:run
   ```
   The API starts on **http://localhost:8080**.

### Key endpoints

| Method | Path                          | Auth       | Purpose                               |
|--------|-------------------------------|------------|----------------------------------------|
| POST   | `/api/auth/register`          | public     | Create an account                      |
| POST   | `/api/auth/login`             | public     | Get a JWT                              |
| GET    | `/api/animals`                | public     | List/search/filter sightings           |
| POST   | `/api/animals`                | public     | Report a stray                         |
| PUT    | `/api/animals/{id}/status`    | JWT        | Update status (Spotted/Safe/etc.)      |
| GET    | `/api/stats`                  | public     | Dashboard stat totals                  |
| POST   | `/api/adoptions`              | public     | Submit an adoption application         |
| GET    | `/api/adoptions`               | JWT        | List applications (admin review)       |
| PUT    | `/api/adoptions/{id}/approve` | JWT        | Approve → animal auto-marked Adopted   |
| PUT    | `/api/adoptions/{id}/decline` | JWT        | Decline application                    |

Register a user first (e.g. via `curl` or Postman) to log into the Adoption
Center screen:
```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","email":"admin@pawrescue.com","password":"password123"}'
```

### Who can approve adoptions?

Only the **shelter admin account** — not applicants themselves. Public
registration (`/api/auth/register`) always creates a `USER`, which can apply
to adopt but cannot see or act on the review dashboard.

A single `ADMIN` account is auto-seeded the first time the backend starts,
using the credentials in `application.yml`:
```yaml
app:
  admin:
    username: admin
    email: admin@pawrescue.com
    password: ChangeMe123!
```
**Change that password before deploying anywhere real.** Log in with these
credentials on the `/login` page to reach the Adoption Center and the
per-animal status dropdown on the Sightings Board — both are admin-only.

---

## 2. Frontend setup (Angular)

**Requirements:** Node.js 18+, npm.

```bash
cd frontend
npm install
npm start
```
Opens on **http://localhost:4200** and talks to the backend at
`http://localhost:8080/api` (see `src/environments/environment.ts`).

### Pages
- **Sightings Board** (`/`) — stat cards + searchable/filterable grid of all
  reported animals.
- **Report Stray** (`/report`) — public form to log a new sighting.
- **Adoption Center** (`/adoptions`) — requires login; approve/decline
  applications, auto-transitions the animal to "Adopted" on approval.
- **Login/Register** (`/login`).

---

## Notes / next steps
- Image uploads aren't wired up yet — the report form takes an optional
  image URL. Swap in file upload + storage (S3, local disk) when ready.
- Only one role (`USER`) is created on registration; promote a user to
  `ADMIN` directly in the `users` table if you want role-based restrictions
  beyond "logged in."
- CORS is locked to `http://localhost:4200` in `application.yml` — update
  `app.cors.allowed-origins` for other environments.
