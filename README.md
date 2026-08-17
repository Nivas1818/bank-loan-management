# Bank Loan Management System

A simple, beginner-friendly React (JSX) project for managing bank loan
applications. No backend required — all data is stored in the browser's
Local Storage.

## Tech Used
- React 18 (JSX only, no TypeScript)
- React Router DOM (routing)
- Bootstrap 5 (styling)
- React Icons (icons)
- Vite (build tool / dev server)

## How to Run

```bash
npm install
npm run dev
```

Then open the URL shown in the terminal (usually http://localhost:5173).

## Demo Login
- Email: `admin@bank.com`
- Password: `Admin@123`

## Project Structure

```
src/
  components/   -> reusable UI pieces (Navbar, LoanCard, LoanForm, etc.)
  pages/        -> one file per page/route (Login, Home, Services, ...)
  styles/       -> custom.css (blue & white banking theme)
  assets/       -> place any images here
  App.jsx       -> all route definitions
  main.jsx      -> React app entry point
```

## Notes
- All loan application data is saved under the `loanApplications` key in
  Local Storage.
- Login status is saved under the `isLoggedIn` key.
- Clearing your browser's Local Storage will remove all saved data and
  log you out.
