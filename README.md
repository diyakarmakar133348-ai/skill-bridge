# ⭐ SkillBridge – Real‑Time Freelance Marketplace

**SkillBridge** is a fully functional freelance marketplace like Fiverr, built with a clean glass‑morphism UI and real‑time sync. It handles user registration (Buyer/Seller), order management, live chat, ratings, and simulated payments – all in a single HTML file with an optional Firebase backend.

<img width="1600" height="867" alt="WhatsApp Image 2026-07-09 at 10 45 03 PM" src="https://github.com/user-attachments/assets/ca86a1dc-e059-47e0-8ba5-a7fc04d7d908" />
 <!-- If you have a screenshot, add it -->

---

## 🚀 Features

- **Authentication** – Register / Login with role selection (Buyer or Seller).
- **Seller Profiles** – Display bio, skills, hourly rate, rating, and reviews.
- **Order Lifecycle** – Create orders (pending) → Accept (in‑progress) → Complete → Pay.
- **Live Chat** – Per‑order real‑time messaging (supports multiple conversations).
- **Ratings & Reviews** – Buyers rate sellers; average rating updates instantly.
- **Dashboard** – Overview of total orders and average rating.
- **Simulated Payments** – Click‑to‑pay completes the order (demo only).
- **Real‑time Sync** – Firebase listeners + BroadcastChannel for multi‑tab / multi‑device updates.
- **Offline‑ready Fallback** – Uses IndexedDB if Firebase is not configured.

---

## 🛠️ Tech Stack

| Category           | Technologies                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| **Frontend**       | HTML5, CSS3 (Glass‑morphism), Vanilla JavaScript (ES6+)                     |
| **Database**       | Firebase Realtime Database (with IndexedDB fallback)                        |
| **Real‑time**      | Firebase `on('value')` listeners + BroadcastChannel API                     |
| **Icons & Fonts**  | Font Awesome 6, Google Fonts (Inter)                                        |
| **State & Session**| localStorage for user session persistence                                   |
| **Hosting**        | GitHub Pages (or any static host)                                           |

---

## 📁 File Structure

skillbridge-marketplace/
├── index.html # Complete application (HTML, CSS, JS)
└── README.md # This file


Everything is inside a **single HTML file** – no build tools, no server code, no extra dependencies.

---

## 🔧 Setup & Configuration

### 1. Running Locally (No Firebase – uses IndexedDB)
- Download `index.html` and open it in any modern browser.  
- All data is stored locally in your browser’s IndexedDB.  
- **All features work** out‑of‑the‑box.

### 2. Enabling Firebase Real‑time Sync (Optional)
1. Create a [Firebase](https://firebase.google.com) project.
2. Enable **Realtime Database** and set rules to `test mode` (for development).
3. In Firebase Console → Project Settings → Your apps → Add app (web) → copy the `firebaseConfig`.
4. Replace the placeholder config in `index.html` (search for `YOUR_API_KEY`).
5. Refresh – data will now sync to the cloud and across all devices.

### 3. Deploy to GitHub Pages
1. Push the repository to GitHub.
2. Go to Settings → Pages → Select `main` branch as source.
3. Your site will be live at `https://your-username.github.io/repo-name/`.

---

## 🧪 How to Test

1. **Open the app** in two different browsers or devices.
2. **Register** as a seller in one tab and as a buyer in another.
3. **Create an order** from the buyer’s account – it appears instantly on the seller’s dashboard.
4. **Accept, complete, and pay** – follow the order flow.
5. **Send chat messages** – they show up in real‑time.
6. **Leave a rating** – the seller’s average updates immediately.

---



## 🤝 Contributing

This project is open to improvements! If you find a bug or have a feature request, please open an issue or submit a pull request.

---

## 📄 License

MIT – free to use, modify, and distribute.

---

## 🌐 Live Demo
https://github.com/diyakarmakar133348-ai/skill-bridge

---

## 🙌 Acknowledgments

- Built as a learning project to demonstrate client‑side architecture with real‑time sync.
- Inspired by platforms like Fiverr and Upwork.

---

**Made with ❤️ by [Diya karmakar]**  
