# Role Based Authentication System

A comprehensive role-based authentication and management system built with Node.js, Express, and MongoDB.

## 🌐 Deployment

Link here:- https://pr-auth-role.onrender.com


## 🌟 Features

### Authentication
- Secure user registration and login
- JWT-based authentication
- Role-based access control (Admin, Manager, Employee)
- Protected routes based on user roles
- Password hashing with bcrypt

### Admin Features
- Dashboard with analytics
- Manager and employee management
- Add/Edit/Delete users
- View all user statistics

### Manager Features
- Team management dashboard
- Employee management (Add/Edit/Delete)
- Task assignment and tracking
- Task status monitoring
- View employee performance

### Employee Features
- Personal dashboard
- View assigned tasks
- Update task status
- Add comments to tasks
- Profile management

### General Features
- Profile management for all users
- Profile picture upload
- Responsive design
- Flash messages for user feedback
- Session management

## 👑 Admin Account Details

For first-time setup, register as a manager and the system will automatically create an admin account. After that, admin registration will be disabled.

Default Admin Credentials (after first manager registration):
- Email: samshaikh1192@gmail.com
- Password: 1002

Note: Keep these credentials secure and change the password after first login.

## 🛠️ Technologies Used

### Backend
- Node.js
- Express.js
- MongoDB (Database)
- Mongoose (ODM)
- JWT (Authentication)
- Bcrypt (Password Hashing)

### Frontend
- EJS (Template Engine)
- Bootstrap 5
- SweetAlert
- DataTables
- Chart.js

### Additional Tools
- Multer (File Upload)
- Cookie-Parser
- Express-Session
- Connect-Flash

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- Git

### Installation

1. Clone the repository
```bash
git clone [repository-url]
cd PR-Auth_Role
```

2. Install dependencies
```bash
npm install
```

3. Create .env file in root directory and add:
```env
PORT=7862
MONGODB_URL=mongodb://localhost:27017/your-database-name
PRIVATE_KEY=your-jwt-secret-key
SECRET_KEY=your-session-secret-key
```

4. Start the application
```bash
npm start
```

## 🔐 Role Hierarchy

1. Admin
   - Full system access
   - Manage all users
   - View system analytics

2. Manager
   - Manage team members
   - Assign and track tasks
   - View team analytics

3. Employee
   - View and update assigned tasks
   - Manage personal profile
   - Add task comments

## 📝 Environment Variables

Required environment variables:
```env
PORT=7862
MONGODB_URL=your-mongodb-connection-string
PRIVATE_KEY=your-jwt-secret
SECRET_KEY=your-session-secret
```

## 🔄 Updates and Maintenance

- Regular security updates
- Database backups
- Performance monitoring
- Bug fixes and feature updates

## ⚠️ Important Notes

1. First manager registration becomes admin
2. Only admin can create new managers
3. Regular users can register as employees
4. Keep environment variables secure
5. Regular password changes recommended