Here’s the full **project code and configs file-by-file**, now including a `.vercel.json` so Vercel deploys it without any extra setup. You can recreate the folder, copy each file into place, and then zip it up before uploading to **Vercel**.

---

## 📂 Project Structure
```
lucini-bus-website/
├── public/
│   ├── lucini-logo.png
│   ├── school-bus.jpg
│   ├── fleet.jpg
│   ├── driver-training.jpg
│   └── office.jpg
├── pages/
│   └── index.js
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── styles/
│   └── globals.css
├── .vercel.json
└── README.md
```

---

## 📄 package.json
```json
{
  "name": "lucini-bus-website",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "tailwindcss": "latest",
    "autoprefixer": "latest",
    "postcss": "latest"
  }
}
```

---

## 📄 tailwind.config.js
```js
module.exports = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

---

## 📄 postcss.config.js
```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

---

## 📄 styles/globals.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  font-family: sans-serif;
}
```

---

## 📄 pages/index.js
```jsx
import Image from 'next/image'

export default function Home() {
  return (
    <div className="min-h-screen bg-gray-100">
      <header className="bg-yellow-500 p-6 flex items-center justify-between shadow-md">
        <div className="flex items-center gap-4">
          <Image src="/lucini-logo.png" alt="Lucini Logo" width={60} height={60} />
          <h1 className="text-2xl font-bold text-white">Lucini Bus Lines (Discord)</h1>
        </div>
        <nav className="space-x-6 text-white">
          <a href="#about" className="hover:underline">About</a>
          <a href="#fleet" className="hover:underline">Fleet</a>
          <a href="#contact" className="hover:underline">Contact</a>
        </nav>
      </header>

      <main className="p-10">
        <section id="about" className="mb-12">
          <h2 className="text-xl font-semibold mb-4">About Us</h2>
          <p>Lucini Bus Lines (Discord Edition) is a community-driven virtual bus company inspired by Lucini Transportation of Bridgewater, MA. We provide a fun and engaging experience for school bus fans and drivers on Discord.</p>
        </section>

        <section id="fleet" className="mb-12">
          <h2 className="text-xl font-semibold mb-4">Our Fleet</h2>
          <Image src="/fleet.jpg" alt="Fleet" width={600} height={400} className="rounded shadow" />
        </section>

        <section id="contact">
          <h2 className="text-xl font-semibold mb-4">Join Us</h2>
          <p>Interested in joining our Discord bus company? Click below:</p>
          <a href="https://discord.gg/6JQgQC97" target="_blank" rel="noopener noreferrer" className="inline-block mt-4 px-6 py-3 bg-yellow-500 text-white font-bold rounded shadow hover:bg-yellow-600">Join our Discord</a>
        </section>
      </main>

      <footer className="bg-gray-800 text-white text-center p-4 mt-10">
        <p>© 2025 Lucini Bus Lines (Discord Edition). All rights reserved.</p>
      </footer>
    </div>
  )
}
```

---

## 📄 .vercel.json
```json
{
  "version": 2,
  "builds": [
    { "src": "package.json", "use": "@vercel/next" }
  ]
}
```

---

## 📄 README.md
```md
# Lucini Bus Website

This is a fan-made **Discord-based Lucini Bus Lines website**, inspired by Lucini Transportation in Bridgewater, MA.

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```

2. Run locally:
   ```bash
   npm run dev
   ```

3. Deploy easily to Vercel for a shareable link. The included `.vercel.json` ensures everything builds correctly.
```

---

👉 Now you can copy these into folders, zip them, and upload to **Vercel** for a live link — no extra config needed.

