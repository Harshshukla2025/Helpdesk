# 🎫 Campus Helpdesk

A full-stack ticketing system designed to manage student support requests through a role-based access system.

## 🚀 Features

- User Registration & Login
- Secure Authentication (JWT)
- Role-Based Access (Student, Staff, Admin)
- Create and Manage Tickets
- Ticket Comments
- Update Ticket Status
- Admin User Management

## 🛠️ Tech Stack

- **Frontend:** React.js, Vite, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB, Mongoose
- **Authentication:** JWT, bcrypt

## 👥 User Roles

| Feature | Student | Staff | Admin |
|---|---|---|---|
| Raise Tickets | ✅ | ✅ | ✅ |
| View Tickets | Own | All | All |
| Add Comments | Own | All | All |
| Change Status | ❌ | ✅ | ✅ |
| Delete Tickets | ❌ | ❌ | ✅ |
| Manage Users | ❌ | ❌ | ✅ |

## 📁 Project Structure

- `client/` – Frontend application
- `server/` – Backend application

## 🔮 Future Improvements

- Ticket Search
- Pagination
- Email Notifications
- Ticket Assignment
- Dashboard Analytics
