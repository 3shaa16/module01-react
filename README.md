## 📌 Overview

This is a small project that uses:

* **Express (Node.js)** to run a local server
* **React (via CDN)** to render a simple list of employees on a webpage
* **Babel** to convert JSX into regular JavaScript

---

## 🚀 How to Run the Project

### 1. Install dependencies

```bash
npm install
```

### 2. Start the server

```bash
npm start
```

### 3. Compile React (JSX → JS)

In a separate terminal:

```bash
npm run watch
```

### 4. Open in browser

Go to:

```
http://localhost:5000
```

---

## 📁 Project Structure

```
module01-react-main/
│
├── app.js               # Express server
├── package.json        # Project config + scripts
│
├── src/
│   └── employees.jsx   # React JSX code (source)
│
├── public/
│   ├── index.html      # Webpage
│   └── employees.js    # Compiled React code (from Babel)
```

---

## ⚙️ How It Works

1. **Express server (`app.js`)**

   * Runs on port 5000
   * Serves files from the `public` folder

2. **React code (`employees.jsx`)**

   * Creates a list of employee names using JSX
   * Uses `ReactDOM.render()` to display it

3. **Babel**

   * Converts JSX → regular JavaScript
   * Outputs the result into `public/employees.js`

4. **HTML (`index.html`)**

   * Loads React via CDN
   * Loads the compiled `employees.js`
   * Displays content inside `<div id="content"></div>`

---

## 🧠 Key Concepts

* JSX is not understood by browsers → must be compiled with Babel
* React is used here without a build tool (via CDN)
* Express is just serving static files

---

## ✨ Example Output

A blue list of employee names displayed on the page.

---

## 🛠️ Scripts

```bash
npm start      # Run server with nodemon
npm run watch  # Compile JSX automatically
```

---

## 📚 Notes

* This is a beginner setup (no React build tools like Vite or CRA)
* Good for learning how React works under the hood

---
