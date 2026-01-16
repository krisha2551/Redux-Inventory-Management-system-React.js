📦 Inventory Management System (React + Redux Toolkit)

A modern Inventory Management System built using React JS, Redux Toolkit, and Vite.
This application helps manage products, track stock levels, and calculate total valuation in a clean dashboard UI.


🖼️ UI Preview

<img width="1920" height="1131" alt="image" src="https://github.com/user-attachments/assets/56d5959b-f7f6-499b-a381-32d22b8f39fa" />

🚀 Features

➕ Add new products

📊 Live inventory statistics

💰 Total valuation calculation

📈 High stock & 📉 Low stock detection

🗑 Delete products

⚡ Fast performance with Vite

🎨 Clean modern UI design

🧠 State management using Redux Toolkit

🛠 Tech Stack

| Technology    | Usage            |
| ------------- | ---------------- |
| React JS      | Frontend UI      |
| Redux Toolkit | State Management |
| Vite          | Build Tool       |
| CSS           | Styling          |
| React Icons   | Icons            |

📁 Project Structure

src/
│
├── components/
│   ├── InventoryStats.jsx
│   ├── ProductForm.jsx
│   └── ProductList.jsx
│
├── features/
│   └── product/
│       └── productSlice.js
│
├── store/
│   └── store.js
│
├── App.jsx
├── main.jsx
├── index.css

📊 Dashboard Includes

| Card            | Description                     |
| --------------- | ------------------------------- |
| All Product     | Total number of products        |
| Total Valuation | Total stock value (Qty × Price) |
| High Stocks     | Products with high quantity     |
| Low Stocks      | Products running low            |

🧠 How It Works

✔ Product data is stored in Redux store

✔ Inventory statistics are auto-calculated

✔ UI updates instantly on every action

⚙️ Installation & Run

npm install
npm run dev
