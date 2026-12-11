# How to Run

You need [Node.js](https://nodejs.org) (LTS version) installed.

## 1. Install

From the project folder:

```bash
npm install
cd src/backend
npm install
cd ../..
```

## 2. Add the `.env` files

Create **`src/backend/.env`**:

```env
SUPABASE_URL=your-supabase-url
SUPABASE_PUBLISHABLE_KEY=your-publishable-key
SUPABASE_SECRET_KEY=your-secret-key
```

Create **`.env`** in the project folder:

```env
VITE_API_URL=http://localhost:3000
```

## 3. Run

Use two terminals.

**Terminal 1 – backend:**

```bash
cd src/backend
npm start
```

**Terminal 2 – frontend:**

```bash
npm run dev
```

Open **http://localhost:5173** in your browser.

## Build

To make a production build and preview it:

```bash
npm run build
npm run preview
```

Then open the address shown in the terminal (usually http://localhost:4173). The backend must still be running.
