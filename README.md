# FashionSwap

FashionSwap is a full-stack marketplace application with separate backend and frontend projects.

## Repository structure

- `FashionSwap-backend/`: Express + TypeScript backend with Mongoose, JWT authentication, and Jest tests.
- `FashionSwap-frontend/`: Next.js frontend application with Tailwind CSS.

## Running locally

### Backend

```bash
cd FashionSwap-backend
npm ci
npm run lint
npm run build
npm test -- --runInBand
```

The backend uses MongoDB. For local development, run MongoDB before starting the backend.

### Frontend

```bash
cd FashionSwap-frontend
npm ci
npm run dev
```

