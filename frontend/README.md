# Lankan Rides frontend

Multi-page frontend built with Nuxt 4, Vue 3, TypeScript, and Tailwind CSS 4. Booking requests are sent to the back-office API.

## Open and run

Start the back-office API in one PowerShell terminal:

```powershell
Set-Location 'D:\Projects\fast-travel-backoffice'
$env:PORT = '5000'
npm start
```

In a second terminal, start the Lankan Rides frontend:

```powershell
Set-Location 'D:\Projects\Lankan-Rides\frontend'
Copy-Item .env.example .env
npm install
npm run dev
```

Open `http://localhost:3000/booking`. The frontend sends bookings to `http://localhost:5000/api/bookings`; the back-office API stores them in its configured database. The back-office server's default CORS allowlist already includes `http://localhost:3000`. If `ALLOWED_ORIGINS` is set in the back-office `.env`, make sure it also includes that origin.

The website repository also has a separate `backend` folder. Do not start that backend for this integration; it stores bookings separately from the back-office.

## Pages

- `/` home
- `/services` services
- `/destinations` destinations
- `/fleet` fleet
- `/about` about
- `/booking` booking form

The shared navigation and footer are in `app/layouts/default.vue`. The back-office API base is configured in `.env` and used through `nuxt.config.ts` and `app/composables/useApi.ts`.
