# 📚 Book Library App

A simple React-based library tracker that lets you add, filter, and rate books.  
Built with **React**, **Zustand** for state management, and a clean, minimal UI.

---

## ✨ Features

- 🧾 **Add & Manage Books** — Title, author, genre, and status (TBR / Reading / Finished)
- 🔍 **Filters** — Search by title, author, or genre
- ⭐ **Ratings** — Set and display star ratings
- 📊 **Stats Panel** — Quick summary of reading progress
- 🎨 **UI** — Hybrid grid + paper-fiber background for a subtle textured look

---

## 🛠️ Tech Stack

- **React 18**
- **Vite** (or CRA)
- **Zustand** for global state
- **CSS** (custom + inline styles)
- **React Router** for navigation

---

## 🧩 Project Structure

src/
├── Components/
│ ├── BookCard.jsx
│ ├── StarRating.jsx
│ ├── FiltersBar.jsx
│ └── StatsPanel.jsx
├── Pages/
│ ├── Library.jsx
│ ├── AddBook.jsx
│ ├── BookDetail.jsx
│ └── Fun.jsx
├── utils/
│ └── images.js
└── state/
└── BooksStore.js

yaml
Copy code

---

## 🚀 Getting Started

1. **Clone this repo:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/book-library.git
   cd book-library
Install dependencies:

bash
npm install
Start the app:

bash
npm run dev
Open http://localhost:5173 (or 3000 for CRA)

