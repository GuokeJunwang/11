# Project 11

A Node.js/JavaScript project.

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

### Usage

**Development mode** (with auto-reload):
```bash
npm run dev
```

**Production mode**:
```bash
npm start
```

### Available Scripts

- `npm start` - Run the application
- `npm run dev` - Run in development mode with nodemon
- `npm test` - Run tests with Jest
- `npm run lint` - Run ESLint to check code style
- `npm run format` - Format code with Prettier

## Project Structure

```
.
├── index.js           # Main entry point
├── package.json       # Project dependencies and scripts
├── .gitignore         # Git ignore rules
├── .eslintrc.json     # ESLint configuration
├── .prettierrc.json   # Prettier configuration
├── .env.example       # Environment variables template
└── README.md          # This file
```

## Dependencies

### Development Dependencies
- **nodemon** - Auto-reload server during development
- **eslint** - JavaScript linting
- **prettier** - Code formatter
- **jest** - Testing framework

## License

MIT
