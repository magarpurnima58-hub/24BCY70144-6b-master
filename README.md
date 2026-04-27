# Express API Project

A modern Node.js Express API with CORS support and best practices.

## Prerequisites

- Node.js (v16 or higher)
- npm or pnpm package manager

## Installation

Install dependencies:

```bash
npm install
```

Or with pnpm:

```bash
pnpm install
```

## Scripts

- `npm run dev` - Start development server with nodemon (auto-reload on file changes)
- `npm start` - Start production server

## Environment Variables

Copy `.env.example` to `.env` and adjust values as needed:

```bash
PORT=5000
NODE_ENV=development
```

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Server health check

## Development

The project uses:
- **Express.js** - Web framework
- **CORS** - Cross-origin resource sharing
- **Nodemon** - Auto-reload in development

## Testing API

Use Postman or curl to test endpoints:

```bash
curl http://localhost:5000
curl http://localhost:5000/api/health
```

## Project Structure

```
├── index.js              # Main application file
├── package.json          # Dependencies and scripts
├── .env.example          # Environment variables template
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

## Resources

- [Promises](https://github.com/cu-fs1/promises)
- [MVC Architecture](https://github.com/cu-fs1/mvc)
- [Redis](https://github.com/cu-fs1/redis)
