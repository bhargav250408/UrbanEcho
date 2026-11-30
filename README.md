# UrbanEcho — Full-stack Civic Complaint Website

## Run locally
Requirements: Node.js 18+ and npm.

**Backend terminal**
```bash
cd server
npm install
# Copy .env.example to .env (PowerShell: Copy-Item .env.example .env)
npm run dev
```
API: http://localhost:5000. SQLite database is created automatically at `server/data/urbanecho.sqlite`.

**Frontend terminal**
```bash
cd client
npm install
npm run dev
```
Open the Vite URL shown in the terminal (usually http://localhost:5173).

## Admin demo login
Username: `admin`
Password: `UrbanEcho@123`

Change the credentials and JWT_SECRET in `server/.env` before any deployment.

## Included working modules
- Citizen complaint journey: describe, review, locate, confirm and register
- Browser voice recognition and text-to-speech where supported
- English, Telugu, Hindi, Tamil and Kannada language selector
- Issue categories and priority
- Browser geolocation and interactive OpenStreetMap pin selection
- Optional image upload
- Unique complaint ID returned only after API/database success
- Persistent SQLite database
- Complaint tracking by reference ID
- Admin login, dashboard metrics, complaint filtering and status updates
- Citizen-facing admin notes on complaint tracking

## Honest prototype limits
Speech recognition depends on browser/device support. The classifier is a local rule-based demo, not Gemini. Indic-language and code-switched speech quality varies. This is not connected to municipal systems; status changes are made by the demo admin. For public deployment, use HTTPS, change demo secrets, add stronger account management, backups, privacy controls, and integrate an approved speech/AI provider and municipal workflow.
