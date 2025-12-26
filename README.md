# Baxt Bug Plast - Worker & Sales Management

A premium accounting and sales management system designed for small businesses.

## Key Features
- **Dashboard**: Real-time financial metrics and top product analytics.
- **Worker Management**: Track productivity, wages, and advance payments.
- **Sales Tracking**: Record daily sales with support for credit/debt transactions.
- **Debt Management**: Detailed debtors list with partial payment support.
- **Monthly Reset**: Automatic countdown timer that exports data and resets for the new month.
- **Excel Export**: Localized reports compatible with Excel and WPS Office.

## How to Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)

### Installation
1. Extract the project files.
2. Open a terminal in the project directory.
3. Install dependencies:
   ```bash
   npm install
   ```

### Development Mode
To run the app in development mode with hot-reload:
```bash
npm run dev
```
The app will be available at `http://localhost:5173` (or similar).

### Production Build
To create a optimized production build:
```bash
npm run build
```
The output will be in the `dist` folder. You can serve this folder using any static web server.

## Data Persistence
This application uses **LocalStorage** to store all data directly in your browser. 
- **No Internet Required**: Once loaded, the app works entirely offline.
- **Backup**: Use the "Export Excel" feature regularly to keep backups of your data.
- **Browser Specific**: Data is stored per browser. If you switch browsers or clear your browser data, the information will be lost.

## Portability
The app is designed to be fully portable. You can host the `dist` folder on any static hosting service (like GitHub Pages, Netlify, or Vercel) or even run it from a local folder.
