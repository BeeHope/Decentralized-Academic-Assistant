# Decentralized Academic Assistant

This project is a blockchain-based academic assistant for managing course announcements, student acknowledgments, document verification, roles, groups, and an AI assistant.

It uses:

- Solidity smart contracts with Hardhat
- Express.js backend
- Ethers.js and MetaMask frontend integration
- Separate interfaces for student, professor, and admin users
- Local Hardhat blockchain network

## Interfaces

The app now has a main dashboard plus three separated role interfaces:

- Main dashboard: `http://localhost:3000/`
- Student portal: `http://localhost:3000/student`
- Professor dashboard: `http://localhost:3000/prof`
- Admin dashboard: `http://localhost:3000/admin`

The role interfaces are separated by URL. After connecting MetaMask, the frontend checks the connected wallet role and redirects users away from pages they should not access.

## Telegram Bot Interface

Students can now interact with the Academic Assistant through Telegram! Use the bot to:

- 📢 Get course announcements
- ❓ Ask academic questions powered by AI
- 📅 Check deadlines and course information
- 📍 View announcements for your group

### Telegram Bot Setup

1. **Create a Telegram Bot** (if you don't have one):
   - Chat with [@BotFather](https://t.me/botfather) on Telegram
   - Send `/newbot` and follow the instructions
   - Copy the bot token you receive

2. **Add the bot token to `.env`**:
   ```env
   TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN_HERE
   ```

3. **Start the backend** (the bot launches automatically):
   ```powershell
   node backend/server.js
   ```

### Using the Telegram Bot

Search for your bot on Telegram and start a conversation. Available commands:

- `/start` - Start the bot and see welcome message
- `/help` - Show all available commands
- `/setwallet <address>` - Link your Ethereum wallet for group-specific announcements
- `/group` - Check your assigned group
- `/announcements` - View recent announcements for your group
- Or just type any question and the AI will answer!

**Example:**
```
User: /setwallet 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
Bot: ✅ Wallet linked: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC

User: When is the next exam?
Bot: [AI-powered response from blockchain announcements]
```

## What Was Updated

The following fixes and improvements were made:

- Imported the project from the original zip archive.
- Restored missing `package.json` and missing dependency folders from the zip.
- Added explicit backend routes for `/`, `/student`, `/prof`, and `/admin`.
- Added a professional main dashboard where the user chooses a role interface.
- Removed the old visible cross-role navigation tabs from the role pages.
- Added route-aware frontend behavior so each role page opens its own interface.
- Added role-based access handling after MetaMask connects.
- Added a deployment script at `scripts/deploy.js`.
- Deployed the contracts to the local Hardhat chain.
- Improved the interface design with a professional academic color palette:
  - deep green
  - warm orange
  - soft yellow
  - light paper-like backgrounds
- Reduced emoji-heavy UI text for a cleaner academic look.
- Fixed the professor acknowledgment tracker.
- Improved acknowledgment display so professors can see which students signed an announcement.
- Added TypeScript contract tests with viem clients in `test/AcademicAssistant.test.ts`.
- Added on-chain group validation for acknowledgments.
- Added a structured LaTeX report in `report/main.tex` with placeholders for demo screenshots.
- Moved the Gemini API key to environment configuration and added an offline fallback response.
- **Added Telegram bot interface** for students to query the AI assistant directly from Telegram.

## Local Setup

Open a terminal in the project folder:

```powershell
cd C:\Users\jooar\Documents\Codex\2026-05-04\academic-assistant\project\files
```

Start the local Hardhat blockchain:

```powershell
.\node_modules\.bin\hardhat.cmd node
```

Keep that terminal running.

Open a second terminal in the same folder and deploy the contracts:

```powershell
.\node_modules\.bin\hardhat.cmd run scripts\deploy.js --network localhost
```

Then start the backend:

```powershell
node backend/server.js
```

Open the app:

```text
http://localhost:3000/
```

## MetaMask Network

MetaMask must be connected to the local Hardhat network.

Add this custom network in MetaMask:

```text
Network name: Hardhat Local
RPC URL: http://127.0.0.1:8545
Chain ID: 31337
Currency symbol: ETH
```

MetaMask may warn that the currency symbol or network name does not match. This is normal for a local Hardhat development network. The ETH here is fake local test ETH, not real money.

If MetaMask acts strangely after restarting Hardhat, reset the account transaction history:

```text
MetaMask -> Settings -> Advanced -> Reset account
```

This does not delete the wallet. It only clears old local transaction history.

## Test Accounts And Roles

Hardhat creates deterministic local test accounts. The deployment script assigns roles and groups to these accounts.

| Imported Key | Role | Address | Group |
| --- | --- | --- | --- |
| Key 1 / Account 0 | Admin | `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266` | Admin |
| Key 2 / Account 1 | Professor | `0x70997970C51812dc3A010C7d01b50e0d17dc79C8` | PROFESSOR |
| Key 3 / Account 2 | Student 1 | `0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC` | MF1 |
| Key 4 / Account 3 | Student 2 | `0x90F79bf6EB2c4f870365E785982E1f101E93b906` | MF2 |
| Key 5 / Account 4 | Student 3 | `0x15d34AAf54267DB7D7c367839AAf71A00a2C6A65` | MF1 |

Private keys are listed in:

```text
accounts
```

Import the matching private key into MetaMask:

```text
MetaMask -> Add account or hardware wallet -> Import account -> Private key
```

## How Groups Work

Groups are stored in the `RoleManager` smart contract.

When a student connects MetaMask:

1. The frontend reads the wallet address.
2. It asks the `RoleManager` contract for the wallet role.
3. It asks the `RoleManager` contract for the wallet group.
4. The UI displays the group and filters announcements.

Group filtering:

- MF1 students see announcements for `MF1` and `all`.
- MF2 students see announcements for `MF2` and `all`.
- Professors can publish announcements to `all`, `MF1`, or `MF2`.

## Professor Flow

Use the professor account:

```text
0x70997970C51812dc3A010C7d01b50e0d17dc79C8
```

Go to:

```text
http://localhost:3000/prof
```

Professor features:

- Publish announcements to the blockchain.
- Target announcements to all students, MF1, or MF2.
- Register documents on-chain.
- Select an announcement in the acknowledgment tracker.
- View which students acknowledged the announcement.

The acknowledgment tracker now displays:

- Student name
- Group
- Wallet address
- Timestamp
- Transaction hash

## Student Flow

Use a student account:

```text
Student 1 / MF1: 0x3C44CdDdB6a900fa2b585dd299e03d12FA4293BC
Student 2 / MF2: 0x90F79bf6EB2c4f870365E785982E1f101E93b906
```

Go to:

```text
http://localhost:3000/student
```

Student features:

- View announcements for their group.
- Acknowledge an announcement through MetaMask.
- Ask the AI assistant questions.
- Verify whether a document hash exists on-chain.

## Admin Flow

Use the admin account:

```text
0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
```

Go to:

```text
http://localhost:3000/admin
```

Admin features:

- Assign roles.
- Assign groups.
- View analytics.
- View audit logs.
- View user management information.

## Smart Contracts

The project contains four main contracts:

- `RoleManager.sol`
- `AnnouncementLog.sol`
- `DocumentRegistry.sol`
- `AcknowledgmentLog.sol`

Deployed addresses on the local Hardhat network:

| Contract | Address |
| --- | --- |
| RoleManager | `0x5FbDB2315678afecb367f032d93F642f64180aa3` |
| AnnouncementLog | `0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512` |
| DocumentRegistry | `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0` |
| AcknowledgmentLog | `0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9` |

These addresses are deterministic when deploying to a fresh Hardhat local node with the included deploy script.

## Verification Commands

Compile contracts:

```powershell
.\node_modules\.bin\hardhat.cmd compile
```

Run the TypeScript viem test suite:

```powershell
.\node_modules\.bin\hardhat.cmd test test\AcademicAssistant.test.ts
```

Run backend syntax check:

```powershell
node --check backend\server.js
```

Run the deployment script:

```powershell
.\node_modules\.bin\hardhat.cmd run scripts\deploy.js --network localhost
```

## Important Notes

- Hardhat resets the blockchain every time the Hardhat node restarts.
- After restarting Hardhat, redeploy the contracts.
- After redeploying, refresh the app.
- If MetaMask keeps old transactions, reset the MetaMask account history.
- The first account is admin, the second is professor, and the following accounts are students.
- Copy `.env.example` to `.env` and set:
  - `GEMINI_API_KEY` only if you want live Gemini answers. Without it, the backend returns local retrieval-based answers for the demo.
  - `TELEGRAM_BOT_TOKEN` to enable the Telegram bot interface (optional).
- The report source is `report\main.tex`. Put screenshots in `report\screenshots\` using the filenames shown in the placeholders.
- The Telegram bot starts automatically when the backend server starts if `TELEGRAM_BOT_TOKEN` is configured.
