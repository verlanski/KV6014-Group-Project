# Rose Screening – KV6014 Group Project

A web app for booking cervical screening appointments. Patients can register, log in and book a time slot. Admins can manage time slots, bookings and promotion campaigns.

**Built with:** React + Vite (frontend), Node.js + Express (backend), Supabase (database and login).

To run it locally, see **[README_HOW_TO_RUN.md](README_HOW_TO_RUN.md)**.

## API architecture

```
React frontend (localhost:5173)
        │  HTTP requests + login token
        ▼
Express API (localhost:3000)
        │
        ▼
Supabase (database + authentication)
```

The backend in `src/backend` is split into layers:

| Layer | Folder | Job |
|-------|--------|-----|
| Routes | `routes/` | Map each URL to a controller |
| Middleware | `middleware/` | Check the login token, and check for the admin role |
| Controllers | `controllers/` | Read the request and send the response |
| Services | `services/` | Business logic and database queries |
| Config | `config/` | Supabase connections |

When a user logs in, the API returns a token. The frontend sends it with every protected request in the header `Authorization: Bearer <token>`.

## Endpoints

### General
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/health` | Public | Check the API and database are working |

### Authentication
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Create an account |
| POST | `/api/auth/login` | Public | Log in and get a token |
| GET | `/api/auth/me` | Logged in | Get the current user's profile |

### Booking
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/booking/slots` | Public | List available time slots |
| GET | `/api/booking/my-appointment` | Logged in | Get your booking |
| POST | `/api/booking/appointments` | Logged in | Book a slot |
| DELETE | `/api/booking/my-appointment` | Logged in | Cancel your booking |

### Admin
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/admin/appointments` | Admin | List all appointments |
| GET | `/api/admin/appointments/booked` | Admin | List booked appointments |
| GET | `/api/admin/appointments/:id` | Admin | Get one appointment |
| PATCH | `/api/admin/appointments/:id/status` | Admin | Update an appointment's status |
| PATCH | `/api/admin/appointments/:id/reschedule` | Admin | Reschedule an appointment |
| GET | `/api/admin/slots` | Admin | List all time slots |
| GET | `/api/admin/slots/:id` | Admin | Get one time slot |
| POST | `/api/admin/slots` | Admin | Create a time slot |
| PATCH | `/api/admin/slots/:id` | Admin | Update a time slot |
| DELETE | `/api/admin/slots/:id` | Admin | Delete a time slot |
| POST | `/api/admin/campaigns` | Admin | Add a promotion campaign |

## Links

### GitHub Repo
https://github.com/verlanski/KV6014-Group-Project
### Deployed URL
https://kv-6014-group-project.vercel.app/

