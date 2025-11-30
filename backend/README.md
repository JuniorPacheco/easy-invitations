# Easy Invitations Backend

Backend API for Easy Invitations application built with Node.js, Express, TypeScript, and Prisma.

## Prerequisites

- Node.js 18+
- Docker and Docker Compose (for PostgreSQL)

## Setup

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Start PostgreSQL with Docker:**

   ```bash
   docker-compose up -d
   ```

3. **Create `.env` file:**

   ```bash
   cp .env.example .env
   ```

   The default DATABASE_URL should work with the docker-compose setup:

   ```
   DATABASE_URL="postgresql://user:password@localhost:5432/easy_invitations?schema=public"
   ```

4. **Generate Prisma Client:**

   ```bash
   npm run prisma:generate
   ```

5. **Run database migrations:**

   ```bash
   npm run prisma:migrate
   ```

6. **Start development server:**
   ```bash
   npm run dev
   ```

The server will be running on `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run prisma:generate` - Generate Prisma Client
- `npm run prisma:migrate` - Run database migrations
- `npm run prisma:studio` - Open Prisma Studio (database GUI)

## API Routes

- `GET /api` - Health check endpoint (returns "ok")
