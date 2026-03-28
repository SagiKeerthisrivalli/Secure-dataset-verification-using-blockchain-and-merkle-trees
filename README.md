# Verichain AI -  Trusted Data Integrity Platform

Verichain AI is a blockchain-based platform for ensuring the integrity and provenance of training datasets. It combines a React/Vite frontend with a Node.js/Hardhat backend.

## 📋 Prerequisites
- **Node.js** (v18 or higher)
- **Git**
- **Terminal** (PowerShell, Command Prompt, or Git Bash)

---

## 🛠️ Part 1: Initial Setup (Do this once)

### 1. Backend Dependencies
```bash
cd backend
npm install
# Create .env from example
cp .env.example .env
# Create data folders
mkdir -p data/uploads
```

### 2. Frontend Dependencies
```bash
cd ..
npm install
```

---

## 🚀 Part 2: Running the Project

Follow these steps in **3 separate terminals** every time you start fresh.

### 🖥️ Terminal 1: Local Blockchain
```bash
cd backend
npx hardhat node
```
> [!IMPORTANT]
> **Keep this running.** Look for "Account #0" and copy its **Private Key**.

### ⚙️ Terminal 2: Configuration & Backend
1. **Configure Environment:** Open `backend/.env` and paste your copied key into `BLOCKCHAIN_PRIVATE_KEY`.
2. **Automated Setup:**
```bash
cd backend
npm run deploy:contract
npm run setup-blockchain

```
*This deploys the contract and authorizes your wallet automatically.*

3. **Start the API:**
```bash
npm run dev
```
*Server runs on: `http://localhost:3001`*



### 💻 Terminal 3: Frontend UI
```bash
# In the root folder:
npm run dev
```
*App opens at: `http://localhost:8080`*

---

## 🔧 Troubleshooting

### "Port already in use" (EADDRINUSE: 3001)
If you get this error, an old server is still running in the background. To kill it:
1. **Find the PID:** `netstat -ano | findstr :3001`
2. **Stop it:** `taskkill /PID <NUMBER> /F` (Replace `<NUMBER>` with the ID found in step 1).

### "Contract not initialized"
1. Ensure **Terminal 1** (Hardhat node) is running.
2. Run `npm run setup-blockchain` in **Terminal 2**.
3. **Restart** the backend server (`npm run dev`).

### Permission Errors (Unauthorized)
The `setup-blockchain` script automatically authorizes the deployer. If using a different wallet, run:
```bash
npm run authorize-wallet <address> uploader
```

---
