# Invoice and Billing System

Independent MERN application with JWT authentication, rotating refresh tokens, role-based authorization, Mongoose models, REST CRUD, search/filter/pagination, notifications, tests, seed data and CI.

## Roles
- Admin
- Accountant
- Customer

## Models
User, Notification, RefreshToken, Customer, Item, Invoice, InvoiceLine, Payment.

## Start
Copy `server/.env.example` to `server/.env`, run `npm install` in server and client, then `npm run dev` in both.
