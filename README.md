# Foremade Web App

An e-commerce marketplace built with React and Vite.

## Features
- Modern React frontend
- Fast development with Vite
- Supports Fast Refresh via Babel or SWC

## Vite React Plugins
This project uses one of the official Vite React plugins:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) – Uses Babel for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) – Uses SWC for Fast Refresh (faster alternative)

## ESLint Configuration
For production applications, we recommend adding TypeScript with type-aware lint rules.

Check the official [React + TypeScript Vite template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) to see how to integrate:
- TypeScript
- [`typescript-eslint`](https://typescript-eslint.io)

## Getting Started
```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build