# TrustMed Backend

NestJS backend server for the TrustMed application with authentication, user management, and role-based access control.

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Database setup (see [DATABASE_SETUP.md](./DATABASE_SETUP.md))

## Installation

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Setup environment variables**
   ```bash
   cp .env.example .env
   ```
   Configure your `.env` file with necessary database, JWT credentials, and PORT settings.

3. **Setup database**
   ```bash
   npm run seed
   ```
   This will initialize the database with seed data.

## Running the Application

### Development Mode
```bash
npm run start:dev
```
The application will start in watch mode on the configured port (default: `http://localhost:4000`).

### Production Mode
```bash
npm run build
npm run start:prod
```

### Debug Mode
```bash
npm run start:debug
```

## Testing

### Run Unit Tests
```bash
npm test
```

### Run Tests in Watch Mode
```bash
npm run test:watch
```

### Run Tests with Coverage
```bash
npm run test:cov
```

### Run End-to-End Tests
```bash
npm run test:e2e
```

## Health Check

Once the application is running, check the health endpoint:

```bash
curl http://localhost:4000/health
```

Or set a custom port in `.env`:
```
PORT=3000
```

Then access: `http://localhost:3000/health`

Expected response:
```json
{
  "status": "ok"
}
```

## Database Management

### Seed Database
```bash
npm run seed
```

### Clean Roles
```bash
npm run clean-roles
```

### Clear Database
```bash
npm run clear-db
```

## Code Quality

### Linting
```bash
npm run lint
```

### Format Code
```bash
npm run format
```

## Authentication

For API authentication details, see [AUTHENTICATION.md](./AUTHENTICATION.md)

## Project Structure

```
src/
├── auth/              # Authentication module
├── users/             # User management
├── roles/             # Role-based access control
├── health/            # Health check endpoint
├── database/          # Database configuration and seeding
└── main.ts            # Application entry point
```

## Contributing

- Follow the code style guidelines with `npm run lint`
- Write tests for new features
- Ensure all tests pass before submitting PR
