# Admin Panel and Head of Department Panel

A comprehensive MERN stack application for managing administrative tasks, department heads, employees, and projects.

## Features

### Admin Panel
- **Dashboard Overview**: View statistics for total heads, projects, and project statuses
- **Manage Heads**: View all department heads and their departments
- **Add Heads**: Create new heads of department with email, password, and department
- **View Projects**: Monitor all projects across all departments

### Head of Department Panel
- **Dashboard Overview**: View department-specific statistics
- **Manage Employees**: Add, edit, and delete project employees with:
  - Name
  - Email
  - Phone
  - Employee ID
- **Manage Projects**: Create and manage projects with:
  - Project name and description
  - Start and end dates
  - Working status (pending, in-progress, completed, on-hold)
  - Employee assignments
  - Project updates and deletions

## Technology Stack

- **Backend**: Node.js, Express.js, MongoDB, Mongoose
- **Frontend**: React.js, React Bootstrap, React Router
- **Authentication**: JWT (JSON Web Tokens)
- **Database**: MongoDB
- **Styling**: Bootstrap 5

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn package manager

## Installation

### 1. Clone the repository
```bash
git clone <repository-url>
cd admin-panel-mern
```

### 2. Install all dependencies (backend + frontend)
```bash
npm run install-all
```

### 3. Environment Configuration
Create a `config.env` file in the `backend` directory:
```env
MONGODB_URI=mongodb://localhost:27017/admin-panel
JWT_SECRET=your_jwt_secret_key_here
PORT=5000
```

### 4. Start MongoDB
Make sure MongoDB is running on your system or update the MONGODB_URI in the config.env file to point to your MongoDB instance.

### 5. Setup Database & Admin User
```bash
npm run setup
```

### 6. Run the application

#### Development mode (both frontend and backend):
```bash
npm run dev
```

#### Or run separately:

**Backend only:**
```bash
npm run backend
```

**Frontend only:**
```bash
npm run frontend
```

**Production backend:**
```bash
npm run backend-start
```

## Usage

### Initial Setup

1. **Start the application** - The app will run on:
   - Backend: http://localhost:5000
   - Frontend: http://localhost:3000

2. **Default Admin Credentials**:
   - **Email**: admin@admin.com
   - **Password**: admin123

3. **Login as Admin** - Use the admin credentials to log in

4. **Add Department Heads** - Use the admin panel to add heads of department

5. **Login as Head** - Department heads can then log in and manage their departments

### User Roles

- **Admin**: Can view all data, add department heads, monitor all projects
- **Head of Department**: Can manage employees and projects within their department

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - Register new head (admin only)

### Admin Routes
- `GET /api/admin/dashboard` - Admin dashboard statistics
- `GET /api/admin/heads` - Get all department heads
- `GET /api/admin/projects` - Get all projects

### Head Routes
- `GET /api/head/dashboard` - Head dashboard statistics
- `GET /api/head/employees` - Get department employees
- `GET /api/head/projects` - Get department projects

### Employee Management
- `POST /api/employees` - Add new employee
- `GET /api/employees/:id` - Get employee by ID
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee

### Project Management
- `POST /api/projects` - Create new project
- `GET /api/projects/:id` - Get project by ID
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project
- `POST /api/projects/:id/assign-employee` - Assign employee to project
- `DELETE /api/projects/:id/remove-employee/:employeeId` - Remove employee from project

## Project Structure

```
admin-panel-mern/
├── backend/                 # Node.js/Express backend
│   ├── models/             # MongoDB models
│   ├── routes/             # API routes
│   ├── middleware/         # Authentication middleware
│   ├── server.js           # Express server
│   ├── setup.js            # Database setup script
│   ├── config.env          # Environment variables
│   └── package.json        # Backend dependencies
├── frontend/                # React frontend
│   ├── public/             # Static files
│   ├── src/                # React source code
│   │   ├── components/     # React components
│   │   │   ├── admin/      # Admin panel components
│   │   │   ├── head/       # Head of dept components
│   │   │   ├── auth/       # Authentication components
│   │   │   └── common/     # Shared components
│   │   ├── contexts/       # React contexts
│   │   └── App.js          # Main app component
│   └── package.json        # Frontend dependencies
├── package.json             # Root package.json with scripts
└── README.md               # Project documentation
```

## Development Workflow

### Backend Development
```bash
cd backend
npm run dev
```

### Frontend Development
```bash
cd frontend
npm start
```

### Full Stack Development
```bash
# From root directory
npm run dev
```

## Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control
- Input validation and sanitization
- Protected API endpoints

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please open an issue in the repository.
