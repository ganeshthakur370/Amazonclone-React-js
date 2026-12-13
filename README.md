# 🛒 Amazon Clone (React)

A practice project for learning React and frontend features, inspired by Amazon.

> ⚠️ Educational project. **Not** affiliated with Amazon.

## 🧰 Built with

- **React** for the user interface
- **Vite** for development and builds
- **npm** for dependencies

## 🚀 Getting started

You need [Node.js](https://nodejs.org/) installed.

```bash
git clone https://github.com/ganeshthakur370/Amazonclone-React-js.git
cd Amazonclone-React-js
npm install
npm run dev
```

Then open the local address shown in the terminal.

```mermaid
flowchart TD
    A([Clone the repo]) --> B[npm install]
    B --> C[npm run dev]
    C --> D([Open the local URL])
```

## 📁 Project structure

```text
Amazonclone-React-js/
├── public/             # Static files
├── src/                # Application source code
├── index.html          # HTML entry page
├── package.json        # Scripts and dependencies
├── package-lock.json   # Locked dependency versions
├── vite.config.js      # Vite configuration
└── .gitignore          # Files Git ignores
```

## 🧩 How it fits together

```mermaid
flowchart LR
    H[index.html] --> V[Vite]
    S[src/ code] --> V
    P[public/ files] --> V
    V --> B([App in the browser])
```

## 🎯 Purpose

Learning React by building a familiar shopping interface.

