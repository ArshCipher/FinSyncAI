# FinSync AI

Single-page multi-agent loan assistant web application built with React, TypeScript, Vite, and Tailwind CSS.

## Features

- Card-based chat interface with responsive desktop and mobile layout
- Multi-agent role tagging for Sales, Verification, Underwriting, and Sanction workflows
- Auto-scrolling chat history, typing indicators, timestamps, and quick-action buttons
- Backend proxy configured at `/api/chat` for connecting an Express + Groq server

## Prerequisites

- Node.js 16+ and npm

## Setup

```bash
git clone https://github.com/ArshCipher/FinSyncAI.git
cd FinSyncAI
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

## Backend Integration

The frontend sends chat history to `POST /api/chat`. Vite proxies `/api` requests to `http://localhost:5000` in development.

### Request Format

```json
{
  "messages": [
    { "role": "system", "content": "FinSync AI is a multi-agent NBFC loan assistant." },
    { "role": "user", "content": "Check my eligibility" }
  ]
}
```

### Expected Response

```json
{
  "reply": "I can help check your loan eligibility...",
  "agent": "sales"
}
```

### Example Express + Groq Server (`server.js`)

```javascript
import express from 'express';
import Groq from 'groq-sdk';

const app = express();
const groq = new Groq({ apiKey: process.env.GROQ_API_KEY });

app.use(express.json());

app.post('/api/chat', async (req, res) => {
  try {
    const { messages } = req.body;

    const completion = await groq.chat.completions.create({
      messages,
      model: 'llama-3.1-70b-versatile',
      temperature: 0.7,
      max_tokens: 1024,
    });

    res.json({
      reply: completion.choices[0]?.message?.content || 'No response',
      agent: 'master',
    });
  } catch (error) {
    console.error('Groq API error:', error);
    res.status(500).json({ error: 'Failed to process request' });
  }
});

app.listen(5000, () => console.log('Backend running on port 5000'));
```

## Project Structure

```
FinSyncAI/
├── src/
│   ├── api/
│   │   └── chat.ts            # API client
│   ├── components/
│   │   ├── ChatInput.tsx      # Auto-resizing input box
│   │   ├── ChatWindow.tsx     # Chat history view
│   │   ├── MessageBubble.tsx  # Message item with agent badge
│   │   └── Sidebar.tsx        # App info and quick panel
│   ├── types/
│   │   └── index.ts           # TypeScript definitions
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## Customization

- **Styling:** Update colors in `tailwind.config.js`, global styles in `src/index.css`, or component classes in `.tsx` files.
- **Agent types:** Extend `AgentType` in `src/types/index.ts`:
  ```typescript
  export type AgentType = 'master' | 'sales' | 'verification' | 'underwriting' | 'sanction' | 'custom';
  ```
- **Quick actions:** Edit the preset prompts in `src/components/ChatWindow.tsx`.

## Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build production bundle into `dist/`
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint

## License

MIT License. See [LICENSE](LICENSE) for details.
