# COMP3123 Assignment II — Backend extension

This branch is the **Assignment 2 backend**, based on the student's Assignment 1 submission. Original `main` is intentionally unchanged.

## Assignment II additions

- `profile_picture` stored in MongoDB as a validated Base64 image data URL
- Browser-selected JPG/PNG/WebP photo (up to 500 KB) is accepted by create/update employee endpoints
- CORS origins configured via `FRONTEND_ORIGINS`
- JSON request size raised to 1 MB for photos
- Dockerfile and .dockerignore for local Compose deployment
- All previous authentication, JWT, CRUD, authorization and validation endpoints remain

## Docker Compose

Download this branch as `backend/` and extract the separately provided React frontend as `frontend/`, then use the parent `docker-compose.yml`.

```bash
docker compose up --build -d
```

Frontend: http://localhost:8080
Backend health: http://localhost:3000/health

Use `docker compose down` to stop without deleting data.
Use `docker compose down -v` only if you intend to delete MongoDB data.

## Local development

```bash
npm install
cp .env.example .env
npm start
```

Edit `.env` with a MongoDB URI and unique JWT secret. Do not commit credentials.

API base routes:
- POST /api/v1/user/signup
- POST /api/v1/user/login
- GET, POST /api/v1/emp/employees
- GET, PUT /api/v1/emp/employees/:eid
- DELETE /api/v1/emp/employees?eid=...

The photo field is `profile_picture`: empty string or a validated `data:image/{png|jpeg|webp};base64,...` URL.

## Important

Frontend uses a same-origin Nginx reverse proxy in Docker and Vite proxy in local development. Upload an image via the React file chooser. It is encoded in the browser and persisted with the employee record.

This branch is not a substitute for the professor's requested screenshots and frontend repository.
