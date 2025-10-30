<div align="center">

# 🎬 Lions Den Cinema

**A full-stack cinema management platform for browsing movies, booking seats, and ordering concessions**

![Backend: .NET 9](https://img.shields.io/badge/Backend-.NET%209-8B5CF6?style=for-the-badge&logo=dotnet&logoColor=white)
![Web: React 19](https://img.shields.io/badge/Web-React%2019-00D9FF?style=for-the-badge&logo=react&logoColor=black)
![Mobile: Expo](https://img.shields.io/badge/Mobile-Expo-000000?style=for-the-badge&logo=expo&logoColor=white)
![Database: SQL Server](https://img.shields.io/badge/Database-SQL%20Server-FF006E?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)

<br/>

---

</div>

<br/>

## Quick Links

[Getting Started](#getting-started) • [Architecture](#architecture) • [API Documentation](#api-documentation)

<br/>

## 📋 About

Lions Den Cinema is a comprehensive full-stack cinema management system that enables users to browse movies, view showtimes, select seats, make reservations, and purchase concessions all in one seamless experience. Built as a monorepo with separate applications for web and mobile platforms, the system provides role-based access control, real-time seat availability management, and generates QR code tickets for easy check-in.

<br/>

## ✨ Key Features

- **🎟️ Seat Reservation System** - Interactive theater seating maps with real-time availability tracking
- **🎬 Movie Management** - Browse films with detailed information, showtimes, and ratings
- **🍿 Concessions Ordering** - Complete food and beverage ordering system with category management
- **📱 Cross-Platform Support** - Responsive web application and native mobile app (iOS & Android)
- **🔐 Authentication & Authorization** - Secure JWT-based authentication with role-based access control
- **🎫 QR Code Tickets** - Automated ticket generation with QR codes for quick entry

<br/>

---

## 🛠️ Tech Stack

<div align="center">

### **Languages**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

<br/>

### **Frontend**
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white)

<br/>

### **Backend**
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity%20Framework-FF3333?style=for-the-badge&logo=nuget&logoColor=white)
![ASP.NET Identity](https://img.shields.io/badge/ASP.NET%20Identity-239120?style=for-the-badge&logo=c-sharp&logoColor=white)

<br/>

### **Database**
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/EF%20Core-FF3333?style=for-the-badge&logo=nuget&logoColor=white)

<br/>

### **Tools & Libraries**
![QRCoder](https://img.shields.io/badge/QR%20Code-000000?style=for-the-badge&logo=qr-code&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white)
![Swiper](https://img.shields.io/badge/Swiper-6332F6?style=for-the-badge&logo=swiper&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

</div>

<br/>

---

## 🏗️ Architecture

Lions Den Cinema is built as a **monorepo** containing three distinct applications that share a common backend API:

- **`api/`** - ASP.NET Core 9 Web API providing RESTful endpoints for movies, reservations, seats, theaters, showtimes, concessions, payments, and authentication
- **`web/`** - React + Vite single-page application for desktop and tablet users
- **`mobile/`** - React Native Expo application with native iOS and Android support

The system implements a **layered architecture** with clear separation of concerns: Controllers handle HTTP requests, Services contain business logic, and the Data layer uses Entity Framework Core for database operations. All applications communicate with the centralized API server.

<br/>

---

 

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **[.NET 9 SDK](https://dotnet.microsoft.com/download)** - Latest version required
- **[Node.js](https://nodejs.org/)** - LTS version (18.x or higher) recommended
- **[SQL Server](https://www.microsoft.com/sql-server)** - Local installation or SQL Server Express
- **[Expo CLI](https://docs.expo.dev/get-started/installation/)** - For mobile development (optional)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-repo/lions-den-cinema.git
   cd lions-den-cinema
   ```

2. **Configure the database connection**

   - Navigate to `api/appsettings.json`
   - Update the connection string to match your SQL Server instance:
   ```json
   "ConnectionStrings": {
     "DataContext": "Server=(localdb)\\mssqllocaldb;Database=LionsDenCinemaDb;Trusted_Connection=true;"
   }
   ```

### Running the Application

#### **API Server**

```bash
cd api
dotnet restore
dotnet ef database update
dotnet run
```

The API will be available at `https://localhost:5001` and will automatically seed sample data on first launch.

#### **Web Application**

```bash
cd web
npm install
npm run dev
```

The web app will be available at `http://localhost:5173`

#### **Mobile Application**

```bash
cd mobile
npm install
npx expo start
```

Scan the QR code with the Expo Go app on your device or press `i` for iOS simulator / `a` for Android emulator.

<br/>

---

## 📚 API Documentation

The API provides RESTful endpoints for all core functionality:

### **Authentication**
- `POST /api/authentication/login` - User login
- `POST /api/authentication/register` - User registration (admin only)
- `GET /api/authentication/me` - Get current user
- `POST /api/authentication/logout` - User logout

### **Movies**
- `GET /api/movies` - Get all movies
- `GET /api/movies/{id}` - Get movie by ID
- `POST /api/movies` - Create movie (admin only)
- `PUT /api/movies/{id}` - Update movie (admin only)
- `DELETE /api/movies/{id}` - Delete movie (admin only)

### **Reservations**
- `POST /api/reservations` - Create reservation
- `GET /api/reservations/{id}` - Get reservation details
- `GET /api/reservations/user/{userId}` - Get user's reservations
- `GET /api/reservations/{id}/ticket` - Generate QR ticket
- `PUT /api/reservations/{id}/pay` - Mark reservation as paid
- `DELETE /api/reservations/{id}` - Cancel reservation

### **Additional Endpoints**
- **Seats** - Theater and seat management
- **Showtimes** - Movie showtime scheduling
- **Theaters** - Theater and screen information
- **Concessions** - Food items, categories, and orders
- **Payments** - Payment processing integration

All endpoints require authentication unless noted otherwise. Admin-only operations are protected with role-based authorization.

<br/>

---

## 📁 Project Structure

```
lions-den-cinema/
├── api/                          # Backend API
│   ├── Controllers/             # API endpoints
│   ├── Features/                # Feature modules
│   │   ├── Movies/             # Movie entities & DTOs
│   │   ├── Reservations/       # Reservation logic
│   │   ├── Theaters/           # Theater & seat management
│   │   ├── Concessions/        # Food ordering system
│   │   └── Users/              # Authentication & authorization
│   ├── Data/                    # Database context & seeding
│   ├── Migrations/              # EF Core migrations
│   └── Services/                # Business logic services
├── web/                         # React web application
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # Route pages
│   │   ├── services/            # API integration
│   │   ├── types/               # TypeScript types
│   │   └── contexts/            # React contexts
│   └── public/                  # Static assets
└── mobile/                      # React Native mobile app
    ├── app/                     # Expo Router pages
    ├── components/              # React Native components
    ├── services/                # API clients
    ├── types/                   # TypeScript definitions
    └── constants/               # App configuration
```

<br/>

---

 

## 👥 Credits

Developed by students of **Southeastern Louisiana University** for **CMPS 383 - Information Systems**.

<br/>

<div align="center">

**Made with ❤️ by the Lions Den Cinema Team**

</div>
