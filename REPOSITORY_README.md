# FinSync AI - Repository Documentation

Multi-agent personal loan origination prototype built for EY Techathon 6.0.

[![GitHub](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ArshCipher/FinSyncAI)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

FinSync AI coordinates five role-specific agents (Master, Sales, Verification, Underwriting, and Sanction) behind a chat UI to collect applicant details, run eligibility and DTI checks, verify uploaded salary slips with client-side OCR, and generate a PDF sanction letter.

## Repository Structure

```
FinSyncAI/
├── src/                          # React + TypeScript frontend
│   ├── App.tsx                   # Main chat interface and FSM flow
│   ├── components/
│   │   ├── ChatMessage.tsx       # Chat bubble component
│   │   ├── LoanSummary.tsx       # Loan breakdown card
│   │   ├── PDFViewer.tsx         # Sanction letter preview
│   │   └── DocumentUpload.tsx    # OCR document upload
│   ├── utils/
│   │   ├── stateManager.ts       # 14-state conversation FSM
│   │   ├── underwritingEngine.ts # Eligibility & DTI rule engine
│   │   ├── ocrProcessor.ts       # Tesseract.js salary slip parser
│   │   ├── pdfGenerator.ts       # jsPDF sanction letter generator
│   │   └── apiServices.ts        # Backend HTTP client
│   └── styles/
│       └── tailwind.css
├── server/                       # Node.js + Express backend
│   ├── server.js                 # Express server entry point
│   ├── database.js               # MongoDB connection
│   ├── seed.js                   # Local DB seeder (11 demo customers)
│   ├── seedAtlas.js              # MongoDB Atlas seeder
│   ├── verifyAtlas.js            # Atlas verification script
│   ├── routes/
│   │   ├── chatRoutes.js         # /api/chat
│   │   ├── customerRoutes.js     # /api/customers/:id
│   │   └── loanRoutes.js         # /api/loan-applications
│   └── agents/
│       ├── masterAgent.js        # Orchestrator (Groq LLaMA)
│       ├── salesAgent.js         # Sales conversation flow
│       ├── verificationAgent.js  # CRM + KYC lookup
│       ├── underwritingAgent.js  # Credit and DTI checks
│       └── sanctionAgent.js      # PDF generation + email
├── public/
├── .env.example
├── package.json
├── vite.config.js
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

## Tech Stack

### Frontend
| Library | Version | Role |
|---------|---------|------|
| React | 18.2.0 | UI |
| TypeScript | 5.3.3 | Static typing |
| Vite | 5.0.0 | Dev server & bundler |
| Tailwind CSS | 3.3.0 | Styling |
| Tesseract.js | 6.0.0 | Client-side OCR |
| jsPDF | 3.0.0 | PDF generation |

### Backend
| Library | Version | Role |
|---------|---------|------|
| Node.js | 18+ | Runtime |
| Express | 4.18.2 | HTTP API |
| MongoDB | 6.3.0 | Database |
| Groq SDK | 0.3.0 | LLaMA 3.1 70B inference |

## Setup

### Prerequisites
- Node.js 18+ and npm 10+
- MongoDB (local or MongoDB Atlas)

### 1. Clone and Install
```bash
git clone https://github.com/ArshCipher/FinSyncAI.git
cd FinSyncAI
npm install
```

### 2. Configure Environment
Create a `.env` file based on `.env.example`:
```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/finsync?retryWrites=true&w=majority
GROQ_API_KEY=your_groq_api_key
PORT=3000
NODE_ENV=development
```
If `GROQ_API_KEY` is omitted, the server falls back to mock agent responses.

### 3. Seed Demo Data
```bash
node server/seedAtlas.js
node server/verifyAtlas.js
```
This seeds 11 sample customer records with credit scores (680-850), pre-approved limits (Rs. 2L-15L), and existing EMIs.

### 4. Run Locally
```bash
# Terminal 1: backend
npm run server

# Terminal 2: frontend
npm run dev
```
Open `http://localhost:5173`.

### 5. Build
```bash
npm run build
```

## Deployment (Railway)

1. Connect the repository at `https://railway.app/new` (Nixpacks detects Node.js automatically).
2. Add `MONGODB_URI` (and optionally `GROQ_API_KEY`) under **Variables**.
3. Deploy and test using one of the seeded phone numbers below.

## Underwriting Logic

Core eligibility check in `src/utils/underwritingEngine.ts`:
- `creditScore >= 750`, `requestedAmount <= preApprovedLimit`, and `dtiRatio <= 50%` -> `INSTANT_APPROVED`
- `creditScore >= 700`, `requestedAmount <= 2 * preApprovedLimit`, and `dtiRatio <= 50%` -> `CONDITIONAL_APPROVED` (prompts for salary slip upload)
- `dtiRatio > 50%` or `creditScore < 700` -> `REJECTED` with computed DTI and alternative loan amount suggestions

## Demo Test Accounts

| Phone | Name | Credit Score | Pre-Approved Limit | Expected Path |
|-------|------|--------------|--------------------|---------------|
| `9876543211` | Priya Sharma | 850 | Rs. 10L | Instant approval |
| `9876543212` | Amit Patel | 780 | Rs. 3L | Conditional (document upload) |
| `9876543214` | Vikram Singh | 680 | Rs. 2L | Rejected (DTI / credit score) |

## API Endpoints

### `POST /api/chat`
Routes a user message and conversation state through the Master Agent.

Request:
```json
{
  "message": "I need 5 lakhs",
  "sessionId": "abc123",
  "context": {
    "phone": "+91-9876543210",
    "state": "LOAN_DISCUSSION"
  }
}
```

Response:
```json
{
  "reply": "For Rs. 5,00,000, what tenure would you prefer?",
  "nextState": "TENURE",
  "quickReplies": ["12 months", "24 months", "36 months"],
  "data": {
    "amount": 500000,
    "emiOptions": {
      "12mo": 43520,
      "24mo": 23180,
      "36mo": 16420
    }
  }
}
```

### `GET /api/customers/:phone`
Returns the matching seeded CRM customer profile.

### `GET /api/health`
Returns server status, uptime, and database connection state.

## Implemented Features

- **Multi-Agent Flow:** Separate prompts and handlers for Master, Sales, Verification, Underwriting, and Sanction steps.
- **14-State FSM:** Enforces valid conversation transitions and persists state to `localStorage`.
- **Client-Side PDF Generation:** Generates a sanction letter with amortization schedule via `jsPDF`.
- **Client-Side OCR:** Extracts income details from uploaded salary slips using `Tesseract.js`.
- **Explainable Rejections:** Displays calculated DTI and suggested alternative loan parameters when rejected.

## Roadmap

- [ ] Integrate real credit bureau APIs (CIBIL / Experian)
- [ ] Add OTP verification and JWT authentication
- [ ] Add automated unit and integration tests
- [ ] Support additional Indian regional languages

## Author

Arshdeep Singh ([@ArshCipher](https://github.com/ArshCipher))

## License

MIT License. See [LICENSE](LICENSE) for details.
