# ☕ Tea–Sugar POS System

A lightweight Point of Sale (POS) web application designed for small tea stalls and shops.  
This system helps manage billing, authentication, and basic sales operations using a web-based interface.

---

## 🚀 Features

- 🔐 Login system (Firebase Authentication)
- 🧾 Simple POS billing interface
- ☕ Tea & sugar item handling
- ⚡ Fast and lightweight
- 🌐 Web-based (works on mobile & desktop)
- 🔥 Firebase integration
- 🧠 Node.js backend (Express)

---

## 🛠 Tech Stack

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript

### Backend
- Node.js
- Express.js

### Backend Services
- Firebase Authentication
- Firebase Hosting

---

## 📁 Project Structure

tea-sugar-pos/
│
├── public/
│ ├── index.html
│ ├── login.html
│ ├── css/
│ └── js/
│
├── server.js
├── package.json
├── firebase.json
├── .firebaserc
├── .env.example
└── README.md

yaml
Copy code

---

## 🔧 Installation & Setup (Local)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/tea-sugar-pos.git
cd tea-sugar-pos
2️⃣ Install Dependencies
bash
Copy code
npm install
3️⃣ Environment Variables
Create a .env file in the root directory:

env
Copy code
PORT=3000
FIREBASE_API_KEY=your_key_here
FIREBASE_PROJECT_ID=your_project_id
JWT_SECRET=your_secret
⚠️ Never commit .env to GitHub

4️⃣ Run Locally
bash
Copy code
node server.js
Server runs at:

arduino
Copy code
http://localhost:3000
🌍 Free Deployment
Frontend – Firebase Hosting
bash
Copy code
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
Live URL:

arduino
Copy code
https://your-project-id.web.app
Backend – Render (Free)
Build Command:

bash
Copy code
npm install
Start Command:

bash
Copy code
node server.js
Backend URL:

arduino
Copy code
https://your-app-name.onrender.com
🔗 Connect Frontend to Backend
Update API base URL in frontend JS:

js
Copy code
const API_BASE = "https://your-app-name.onrender.com";
🔐 Security Notes
Keep .env in .gitignore

Do not expose secrets in frontend files

Use HTTPS (default on Firebase & Render)

Review Firebase rules before production

📜 License
Free to use for educational and small business purposes.
y

Happy Coding ☕🚀

yaml
Copy code

---

If you want:
- **Your GitHub username added**
- **Project name changed**
- **Gujarati version**
- **Professional corporate README**

Tell me and I’ll regenerate it instantly.