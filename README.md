# CareerTrack

A Next.js job application tracker with MongoDB, JWT authentication and per-user application records.

## Requirements
- Node.js 20.9 or newer
- MongoDB Atlas or a local MongoDB server

## Setup
1. Extract the project and open the `apply-tracker` directory.
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env.local`.
4. Set `DB_CONNECTION_URL` to your MongoDB connection string.
5. Set `JWT_SECRET` to a long, random secret (at least 32 characters recommended).
6. Start the development server: `npm run dev`
7. Open http://localhost:3000 and register an account.

## Commands
- `npm run dev` - development server
- `npm run build` - production build
- `npm run start` - production server
- `npm run lint` - ESLint

## Security notes
- Never commit `.env.local`.
- Registration creates standard user accounts only. Do not assign admin privileges from public registration.
- Application API endpoints are scoped to the authenticated user's ID.
