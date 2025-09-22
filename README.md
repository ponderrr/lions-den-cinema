# Lions Den Cinema

A full-stack cinema management system built as an academic project for CMPS 383 - Information Systems at Southeastern Louisiana University. This monorepo includes a backend API, web application, and mobile app for managing movie reservations, concessions, and theater operations.

## Project Overview

Lions Den Cinema is a comprehensive cinema management platform that allows users to:

- Browse movies and showtimes
- Make reservations and select seats
- Order concessions
- Manage user accounts and preferences

The system was developed as a student project to demonstrate skills in full-stack development, including API design, web and mobile application development, and database management.

## Tech Stack

- **Backend (API)**: ASP.NET Core Web API (.NET 9)
- **Web Application**: React with Vite
- **Mobile Application**: React Native with Expo
- **Database**: Entity Framework Core with SQL Server
- **Additional Tools**: TypeScript, JWT Authentication, QR Code Generation

## Repository Structure

```
lions-den-cinema/
├── api/          # ASP.NET Core Web API backend
├── web/          # React + Vite web application
└── mobile/       # Expo + React Native mobile app
```

## Setup Instructions

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Node.js](https://nodejs.org/) (LTS version recommended)
- [Expo CLI](https://expo.dev/tools) (for mobile development)

### API Setup

1. Navigate to the `api` directory:

   ```bash
   cd api
   ```

2. Restore dependencies:

   ```bash
   dotnet restore
   ```

3. Update the database (ensure your connection string is configured in `appsettings.json`):

   ```bash
   dotnet ef database update
   ```

4. Run the API:
   ```bash
   dotnet run
   ```

The API will be available at `https://localhost:5001` (or the port specified in your configuration).

### Web Application Setup

1. Navigate to the `web` directory:

   ```bash
   cd web
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The web app will be available at `http://localhost:5173` (or the port shown in the terminal).

### Mobile Application Setup

1. Navigate to the `mobile` directory:

   ```bash
   cd mobile
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the Expo development server:
   ```bash
   npx expo start
   ```

You can then scan the QR code with the Expo Go app on your mobile device or run on a simulator/emulator.

## Academic Context

This project was developed as part of the CMPS 383 course at Southeastern Louisiana University. It serves as a demonstration of information systems concepts and full-stack development practices. While functional, it is not intended for production use and may contain simplifications or limitations typical of academic projects.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Credits

Developed by students of Southeastern Louisiana University for CMPS 383 - Information Systems.
